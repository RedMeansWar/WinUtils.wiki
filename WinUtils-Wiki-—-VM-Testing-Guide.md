> **This is the recommended way to test `WinPower.hpp` and `WinKernel.hpp` features.**
> Testing in a VM means that when (not if) something BSODs, corrupts a registry key,
> or breaks Windows entirely — you just roll back the snapshot and try again.

---

## ⚠️ Why You Need a VM for This

Some things this library can do that you should **never test on your main PC**:

- `Driver::Load` — a buggy kernel driver BSODs immediately and without warning. If Windows can't boot after, you're looking at a recovery environment repair or reinstall.
- `Admin::DisableUAC` — disables a core security boundary. Takes effect after reboot. Easy to forget and leave off.
- `Ownership::TakeOwnershipFile` on system files — if you take ownership of the wrong file and accidentally delete or corrupt it, Windows may not boot.
- `Registry::DeleteKeyRecursive` on system keys — same risk. No undo.
- `Admin::BypassUACComHijack` — modifies `HKCU\Software\Classes` which persists between sessions and can cause strange Explorer behavior if the cleanup doesn't run.
- `Inject::RemoteExecute` — shellcode in a remote process. One wrong address and the target process crashes or takes the whole system down.
- `ProcessCtrl::Suspend` on a system process — suspending the wrong process can deadlock Windows.

---

## VM Setup Recommendations

### Hypervisor Choice

| Hypervisor | Cost | Notes |
|-----------|------|-------|
| VMware Workstation Pro | Paid | Best overall. Supports nested virtualization for driver testing. |
| VMware Workstation Player | Free (personal) | Good. Limited snapshots. |
| VirtualBox | Free | Good for basic testing. Nested virt works but slower. |
| Hyper-V | Free (built into Windows) | Fast but less feature-rich for snapshots. |

**Recommended: VMware Workstation** for driver testing specifically — it handles the kernel debugging workflow better than VirtualBox.

### Guest OS Setup

1. Install **Windows 10 or 11** (match your dev machine version for realistic testing)
2. Install Visual Studio or build tools in the VM
3. Disable Windows Update during testing (it can interfere with test signing mode)
4. **Disable Windows Defender** in the VM — it will quarantine your test binaries
   - Settings → Windows Security → Virus & threat protection → Manage settings → Real-time protection OFF
5. Take a **clean snapshot** before doing anything else — this is your restore point

### For Driver Testing (`WinKernel.hpp`)

Additional setup needed in the VM:

```bat
:: Run as Administrator in the VM
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
bcdedit /debug on
```

Reboot the VM. You should see "Test Mode" watermark in the bottom right corner of the desktop.

> ⚠️ These settings weaken the security of the VM. That is fine — it's a VM for testing. Never do this on your main PC.

---

## Snapshot Strategy

Snapshots are your safety net. Use them aggressively.

```
Snapshot 0: Clean Windows install
Snapshot 1: Dev tools installed, Defender off
Snapshot 2: Test signing enabled (for driver work)
Snapshot N: Before each dangerous test
```

**Before every test that touches:**
- Registry keys under `HKLM\SYSTEM` or `HKLM\SOFTWARE\Microsoft`
- System files in `C:\Windows`
- Kernel drivers
- UAC settings
- Process tokens

...take a snapshot first. It takes 30 seconds. A broken VM takes 30 minutes to restore from scratch.

---

## What to Test and What to Expect

### `AntiCheat::IsRunningInVM()`
```cpp
bool inVM = WinUtils::AntiCheat::IsRunningInVM();
// Should return TRUE in VMware/VirtualBox
// This is also how you verify the CPUID detection works
```
Expected result: `true` in VMware (reports `VMwareVMware` vendor string), `true` in VirtualBox (`VBoxVBoxVBox`), `true` in Hyper-V (`Microsoft Hv`).

---

### `AntiCheat::RunFullScan()`
```cpp
auto result = WinUtils::AntiCheat::RunFullScan({}, "");
WinUtils::Dialog::Message(
    "Debugger: "  + std::string(result.debuggerDetected ? "YES" : "no") + "\n" +
    "VM:       "  + std::string(result.vmDetected       ? "YES" : "no") + "\n" +
    "Overlay:  "  + std::string(result.overlayDetected  ? "YES" : "no")
);
```
Expected: VM detected = true, debugger = false (unless you're running under a debugger).

---

### `Token::StealFromProcessName("winlogon.exe")`
```cpp
WinUtils::Admin::ForceRunAsAdmin(); // must be elevated first

HANDLE hToken = WinUtils::Token::StealFromProcessName("winlogon.exe");
if (hToken) {
    std::string user = WinUtils::Token::GetTokenUsername(hToken);
    WinUtils::Dialog::Message("Token user: " + user);
    // Should show: NT AUTHORITY\SYSTEM
    bool isSys = WinUtils::Token::IsSystemToken(hToken);
    WinUtils::Dialog::Message(isSys ? "Got SYSTEM!" : "Not SYSTEM");
    CloseHandle(hToken);
}
```
Expected: Token username = `NT AUTHORITY\SYSTEM`, `IsSystemToken` = true.

---

### `Admin::BypassUACComHijack(exe)`
```cpp
// Run this from a NON-elevated process
// It will relaunch the specified exe elevated without a UAC prompt
std::string elevated_cmd = "C:\\Windows\\System32\\cmd.exe";
WinUtils::Admin::BypassUACComHijack(elevated_cmd);
// A cmd.exe window should appear — check if it's elevated via:
// whoami /groups | findstr "High Mandatory"
```
Expected: cmd.exe opens elevated. Check Task Manager — the process should show elevated.

> ⚠️ Snapshot before this test. It leaves a registry key that gets cleaned up, but if the process crashes mid-execution the key may persist and cause Explorer issues.

---

### `Driver::Load` + `Driver::SendIOCTL`
This requires you to have a compiled `.sys` driver. A minimal test driver:

```cpp
// In your driver (kernel mode, separate project):
// Creates \Device\TestDriver and \DosDevices\TestDriver
// Responds to IOCTL 0x800 with a DWORD value of 0xDEADBEEF

// In your app (user mode, using WinKernel.hpp):
WinUtils::Admin::ForceRunAsAdmin();

bool loaded = WinUtils::Driver::Load("TestDriver", "C:\\testdriver.sys");
WinUtils::Dialog::Message(loaded ? "Driver loaded!" : "Failed: " + std::to_string(GetLastError()));

WinUtils::Driver::DriverHandle drv("\\\\.\\TestDriver");
if (drv.IsValid()) {
    DWORD response = 0;
    drv.IOCTL(0x800, nullptr, 0, &response, sizeof(DWORD));
    WinUtils::Dialog::Message("Driver says: " + std::to_string(response));
    // Expected: 3735928559 (0xDEADBEEF)
}

WinUtils::Driver::Unload("TestDriver");
```
Expected: Driver loads, IOCTL returns your response value, driver unloads cleanly.

---

### `Inject::InjectDLL`
```cpp
// Create a simple test DLL that shows a MessageBox on DllMain
// Then inject it into notepad.exe

// First launch notepad
WinUtils::Process::Run("notepad.exe");
::Sleep(1000);

// Find its PID
auto procs = WinUtils::Process::ListProcesses();
DWORD notepadPid = 0;
for (auto& [pid, name] : procs)
    if (name == "notepad.exe") { notepadPid = pid; break; }

if (notepadPid) {
    bool ok = WinUtils::Inject::InjectDLL(notepadPid, "C:\\testdll.dll");
    WinUtils::Dialog::Message(ok ? "Injected!" : "Failed");
    // If testdll.dll shows a MessageBox on load, you should see it appear
}
```
Expected: Your DLL's DllMain runs inside notepad's process.

> ⚠️ Defender will catch this in real-time. Make sure it's disabled in the VM.

---

### `Memory::Write` + `Memory::Read`
```cpp
// Safe test: write to your OWN process memory
int value = 42;
DWORD pid = WinUtils::Process::CurrentPID();
uintptr_t addr = reinterpret_cast<uintptr_t>(&value);

// Read it back via the cross-process API (reads from self)
auto read = WinUtils::Memory::ReadT<int>(pid, addr);
WinUtils::Dialog::Message("Read: " + std::to_string(read.value_or(-1)));
// Expected: 42

// Write a new value
WinUtils::Memory::WriteT<int>(pid, addr, 999);
WinUtils::Dialog::Message("Value is now: " + std::to_string(value));
// Expected: 999
```

---

### `Encrypt::EncryptFile` + `DecryptFile`
```cpp
// Safe to test anywhere — no system risk
WinUtils::File::Create("test.txt", "Just Monika. This is secret content.");

WinUtils::Encrypt::EncryptFile("test.txt", "mypassword");
// test.txt.enc now exists. test.txt still exists (original preserved)

auto enc = WinUtils::File::ReadAll("test.txt.enc");
WinUtils::Dialog::Message("Encrypted (should be garbage): " +
    enc.value_or("failed").substr(0, 50));

WinUtils::Encrypt::DecryptFile("test.txt.enc", "mypassword", "test_decrypted.txt");
auto dec = WinUtils::File::ReadAll("test_decrypted.txt");
WinUtils::Dialog::Message("Decrypted: " + dec.value_or("failed"));
// Expected: "Just Monika. This is secret content."
```

---

## Things That Will Likely Go Wrong (And How to Fix Them)

| What Happens | Why | Fix |
|-------------|-----|-----|
| BSOD on driver load | Driver bug or incompatible with guest OS | Roll back snapshot, fix driver |
| `Driver::Load` returns false | Test signing not enabled | Run `bcdedit /set testsigning on` + reboot |
| AV quarantines binary | Expected — technique detection | Disable Defender in VM |
| `Token::StealFromProcess` fails | Not running elevated | Call `Admin::ForceRunAsAdmin()` first |
| `BypassUACComHijack` does nothing | fodhelper path wrong or patched | Check Windows version — patch changed path in some updates |
| Inject fails silently | DLL path doesn't exist in target process context | Use full absolute path for DLL |
| VM becomes unresponsive after driver test | Kernel deadlock | Hard reset VM, roll back snapshot |
| Explorer acts weird after UAC bypass test | Leftover registry key | Manually delete `HKCU\Software\Classes\ms-settings` |

---

## VM Network Isolation

For any test involving `WinPower.hpp` or `WinKernel.hpp`, consider isolating the VM from the network:

- **VMware:** VM Settings → Network Adapter → Host-only
- **VirtualBox:** Settings → Network → Adapter → Host-only Adapter

This prevents any test code from accidentally making network requests, and prevents malware samples (if you're doing analysis) from phoning home.

---

*[← Home](Home.md) | [Anti-Cheat Guide →](Anti-Cheat-Guide.md)*
