This page covers how to build a layered anti-cheat system using `WinKernel.hpp`, `WinPower.hpp`, and `WinUtils.hpp` together. This is the same architectural approach used by professional game anti-cheat systems.

---

## Architecture Overview

A production anti-cheat has three layers:

```
┌─────────────────────────────────────────┐
│           Game Process (Ring 3)         │
│  WinKernel.hpp — AntiCheat::RunFullScan │
│  WinPower.hpp  — AntiDebug, Memory      │
│  WinUtils.hpp  — Encrypt (asset prot.)  │
└───────────────┬─────────────────────────┘
                │ DeviceIoControl (IOCTL)
┌───────────────▼─────────────────────────┐
│        Your .sys Driver (Ring 0)        │
│  Process/image load callbacks           │
│  Memory access monitoring               │
│  Kernel-level module validation         │
└─────────────────────────────────────────┘
                │ Reports to
┌───────────────▼─────────────────────────┐
│         Backend Server (optional)       │
│  Ban decisions, telemetry, logging      │
└─────────────────────────────────────────┘
```

The usermode layer (your game process) handles detection that doesn't need kernel access. The kernel driver handles things that cheaters can't easily fake from usermode. The backend makes ban decisions so cheaters can't reverse-engineer the thresholds.

---

## Layer 1 — Usermode Detection

### Basic startup scan

```cpp
#include "WinUtils.hpp"
#include "WinPower.hpp"
#include "WinKernel.hpp"

void AntiCheatStartup() {
    // Store your exe hash on first run
    // On subsequent runs, verify it hasn't been patched
    static const std::string EXPECTED_HASH = "abc123..."; // set this on build

    // Build your module whitelist — only YOUR game's DLLs should be loaded
    static const std::vector<std::string> WHITELIST = {
        "game.exe",
        "d3d11.dll",
        "xinput1_4.dll",
        "steam_api64.dll",
        // ... add all legitimate modules
    };

    auto result = WinUtils::AntiCheat::RunFullScan(WHITELIST, EXPECTED_HASH);

    if (WinUtils::AntiCheat::IsCheating(result)) {
        // Log what was detected before taking action
        if (result.debuggerDetected)
            LogViolation("DEBUGGER_ATTACHED");
        if (result.vmDetected)
            LogViolation("VIRTUAL_MACHINE");
        if (result.integrityFailed)
            LogViolation("EXE_TAMPERED");
        for (auto& mod : result.suspiciousModules)
            LogViolation("SUSPICIOUS_MODULE: " + mod);

        // Take action — don't just exit silently, report to server first
        ReportToServer(result);
        ExitProcess(0);
    }
}
```

### Continuous background scanning

Run this on a dedicated thread — not the main game thread:

```cpp
void AntiCheatThread(bool* running) {
    while (*running) {
        // Scan every 30 seconds
        ::Sleep(30000);

        // Check for new injected modules
        auto suspicious = WinUtils::AntiCheat::ScanModules(WHITELIST);
        if (!suspicious.empty()) {
            for (auto& mod : suspicious)
                LogViolation("LATE_INJECTION: " + mod);
            ReportToServer(suspicious);
        }

        // Check for debugger attach since last scan
        if (WinUtils::AntiDebug::AnyDebuggerDetected())
            LogViolation("DEBUGGER_ATTACHED_LATE");

        // Check for transparent overlay windows
        if (WinUtils::AntiCheat::DetectTransparentOverlay())
            LogViolation("OVERLAY_DETECTED");
    }
}
```

### Memory region watching

Watch your critical game data for external modification:

```cpp
// Protect player health, ammo, position — whatever cheaters target
struct PlayerData {
    int   health;
    int   ammo;
    float posX, posY, posZ;
};

PlayerData player{ 100, 30, 0.0f, 0.0f, 0.0f };
bool watching = true;

std::thread([&]{
    WinUtils::AntiCheat::WatchMemoryRegion(
        &player, sizeof(PlayerData),
        [&]{
            LogViolation("MEMORY_TAMPERED");
            ReportToServer("player_data_modified");
        },
        &watching,
        50  // check every 50ms
    );
}).detach();
```

---

## Layer 2 — Asset Protection

Encrypt your game files so they can't be read, modified, or replaced. Decryption happens in memory at runtime — the decrypted data never touches disk.

### On install — encrypt everything

```cpp
void EncryptAssets() {
    // Use a machine-specific key so encrypted files only work on this install
    std::string machineKey = WinUtils::Board::GetMachineUUID();

    // Optionally mix in a game-specific salt
    std::string key = machineKey + "MyGame_v1.0_salt";

    int count = WinUtils::Encrypt::EncryptDirectory(
        "assets/",   // directory
        key,         // derived from machine UUID
        ".pak"       // only encrypt .pak files
    );

    // Store the key derivation method, not the key itself
    // The key is always re-derived from GetMachineUUID() at runtime
}
```

### At runtime — decrypt to memory only

```cpp
std::vector<BYTE> LoadAsset(const std::string& encPath) {
    std::string machineKey = WinUtils::Board::GetMachineUUID() + "MyGame_v1.0_salt";

    std::ifstream f(encPath, std::ios::binary);
    std::vector<BYTE> enc(
        std::istreambuf_iterator<char>(f),
        std::istreambuf_iterator<char>()
    );

    auto dec = WinUtils::Encrypt::DecryptData(enc, machineKey);
    if (dec.empty()) {
        // File tampered, wrong machine, or wrong key
        LogViolation("ASSET_DECRYPT_FAILED: " + encPath);
        ExitProcess(0);
    }

    return dec; // Use this in memory — never write to disk
}
```

### Config file protection

Protect game config from manipulation (no-recoil configs, FOV hacks, etc.):

```cpp
void SaveConfig(const GameConfig& cfg) {
    std::string json = cfg.ToJSON();
    std::string key  = WinUtils::Board::GetMachineUUID();

    // Encrypt and save
    WinUtils::Encrypt::EncryptFile("config.json", key, "config.dat");
    WinUtils::File::Delete("config.json"); // never leave plaintext on disk
}

GameConfig LoadConfig() {
    std::string key = WinUtils::Board::GetMachineUUID();
    auto plain = WinUtils::Encrypt::DecryptString(
        WinUtils::File::ReadAll("config.dat").value_or(""), key);
    if (plain.empty()) return GameConfig::Default();
    return GameConfig::FromJSON(plain);
}
```

---

## Layer 3 — Kernel Driver

The kernel driver is where you catch things usermode can't. A minimal anti-cheat driver does three things:

1. **Process creation callback** — detect when suspicious processes launch
2. **Image load callback** — detect when DLLs load into your game process
3. **Handle stripping** — deny other processes `PROCESS_VM_WRITE` access to your game

### Communicating with your driver from WinKernel.hpp

```cpp
// Define your IOCTL codes (must match what the driver registers)
#define IOCTL_AC_SCAN_PROCESS    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)
#define IOCTL_AC_GET_VIOLATIONS  CTL_CODE(FILE_DEVICE_UNKNOWN, 0x801, METHOD_BUFFERED, FILE_ANY_ACCESS)
#define IOCTL_AC_SET_PROTECTED   CTL_CODE(FILE_DEVICE_UNKNOWN, 0x802, METHOD_BUFFERED, FILE_ANY_ACCESS)

// Shared structs (include this header in both driver and game code)
struct ScanRequest {
    DWORD targetPid;
    DWORD flags;
};

struct ScanResponse {
    BOOL  suspiciousModulesFound;
    BOOL  handleStripped;
    DWORD violationCount;
    WCHAR firstViolation[260];
};

// In your game:
void InitKernelProtection() {
    // Load driver (requires test signing or signed driver)
    if (!WinUtils::Driver::IsLoaded("MyAntiCheat"))
        WinUtils::Driver::Load("MyAntiCheat", "C:\\game\\driver\\ac.sys");

    WinUtils::Driver::DriverHandle drv("\\\\.\\MyAntiCheat");
    if (!drv.IsValid()) {
        // Driver unavailable — fall back to usermode only
        return;
    }

    // Tell driver to protect this process
    DWORD pid = WinUtils::Process::CurrentPID();
    drv.IOCTL(IOCTL_AC_SET_PROTECTED, pid);

    // Request a kernel-level scan
    ScanRequest req{ pid, 0 };
    ScanResponse resp{};
    if (drv.IOCTL(IOCTL_AC_SCAN_PROCESS, req, resp)) {
        if (resp.suspiciousModulesFound)
            LogViolation("KERNEL_MODULE_SCAN_FAIL");
        if (resp.handleStripped)
            LogViolation("SUSPICIOUS_HANDLE_FOUND");
    }
}
```

---

## Speed Hack Detection

```cpp
WinUtils::AntiCheat::SpeedHackDetector detector;
detector.threshold = 1.4; // flag if game time runs 40% faster than real time

// Call each frame
void GameUpdate(double deltaTime) {
    if (detector.Check(deltaTime)) {
        LogViolation("SPEED_HACK_DETECTED");
    }

    // ... rest of game update
}
```

---

## What Each Check Catches

| Check | Catches |
|-------|---------|
| `AntiDebug::AnyDebuggerDetected()` | Cheat Engine, x64dbg, WinDbg attached |
| `AntiCheat::ScanModules(whitelist)` | Injected DLLs, overlays, hook libraries |
| `AntiCheat::CheckSelfIntegrity()` | Patched executable, byte-patched functions |
| `AntiCheat::WatchMemoryRegion()` | External memory editors (Cheat Engine writes) |
| `AntiCheat::DetectTransparentOverlay()` | ESP/aimbot overlay windows |
| `AntiCheat::DetectOverlays()` | Known overlay process names |
| `AntiCheat::IsVirtualEnvironment()` | VM-based cheat bypasses |
| `SpeedHackDetector::Check()` | Speed hacks, game time manipulation |
| `AntiCheat::DetectTimeManipulation()` | System clock manipulation |
| Encrypted assets | Config hacks, asset replacement |
| Machine-bound encryption | File sharing / piracy |
| Kernel handle stripping | External memory access denial |
| Kernel image load callback | DLL injection at kernel level |

---

## Important Notes

- **Don't ban immediately on first detection.** Log violations, collect multiple data points, and make ban decisions server-side. False positives happen.
- **Don't tell the cheat what you detected.** Log it silently and act later. If the cheat knows it was detected it will adapt.
- **Rotate detection logic.** Hardcoded detection thresholds and patterns get reverse-engineered. Make some values server-configurable.
- **Kernel drivers are a double-edged sword.** A buggy driver BSODs every user who runs your game. Test extensively before shipping.
- **Test signing mode is for development only.** Ship with a properly signed driver.

---

*[← VM Testing Guide](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-Anti%E2%80%90Cheat-Guide) | [Home →](https://github.com/RedMeansWar/WinUtils/wiki)*
