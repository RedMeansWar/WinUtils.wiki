# 🔴 DANGER — KERNEL-LEVEL ACCESS

**`WinKernel.hpp` loads and communicates with Windows kernel drivers (Ring 0).**

This is the most dangerous file in the entire library. Before you read anything else on this page:

| Risk | Cause | Recovery |
|------|-------|----------|
| **Immediate BSOD** | Buggy kernel driver — null pointer, bad memory access | Reboot (if lucky) |
| **Unbootable Windows** | Driver corrupts kernel data structures | Recovery environment or reinstall |
| **Permanent data loss** | Driver writes to wrong memory region | None |
| **Game account ban** | EAC/BattlEye/Vanguard detects driver signature | Contact support (often permanent) |
| **Secure Boot conflict** | Test signing requires Secure Boot off | Re-enable after testing |

**Every single kernel driver test happens in a VM with a snapshot taken immediately before.**
**Never. On. Your. Main. PC.**

See [VM Testing Guide](VM-Testing-Guide.md) for complete VM setup.

---

## What Is Ring 0?

Windows divides CPU execution into privilege rings:

```
Ring -2  SMM (System Management Mode)  — firmware, runs when OS is "off"
Ring -1  Hypervisor (Hyper-V, VBS)     — above the OS entirely
Ring  0  Kernel Mode                   — Windows kernel, your .sys driver
─────────────────────────────────────── (usermode/kernel boundary)
Ring  3  Usermode                      — everything else, including this library
```

Everything in this library except `WinKernel.hpp` runs in Ring 3. Even SYSTEM-level processes and TrustedInstaller run in Ring 3. The OS enforces a hard boundary between Ring 3 and Ring 0.

When your code calls `Driver::SendIOCTL` it crosses that boundary. The driver on the other side runs with the same privileges as the Windows kernel itself. A crash there does not return an error code. The entire system halts immediately with a blue screen.

---

## What WinKernel.hpp Actually Does

`WinKernel.hpp` is the **usermode companion** to a kernel driver. It does not contain kernel code. It provides:

1. **Load / unload** a `.sys` kernel driver via the Service Control Manager
2. **Open a communication channel** to the driver via a device object handle
3. **Send and receive data** via `DeviceIoControl` (IOCTL)
4. **Anti-cheat detection** via usermode techniques that complement the kernel driver

The actual kernel code lives in your `.sys` driver, compiled separately with the WDK (Windows Driver Kit). `WinKernel.hpp` is how your application talks to that driver.

---

## Kernel Driver Signing

Windows **will not load unsigned kernel drivers** in normal operation.

### Development — Test Signing Mode

```bat
:: Run as Administrator in your VM
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
:: Reboot required
```

After reboot you will see a **"Test Mode"** watermark in the bottom-right corner. This is expected and confirms test signing is active.

To disable:
```bat
bcdedit /set testsigning off
bcdedit /set nointegritychecks off
:: Reboot
```

> ⚠️ **Secure Boot must be disabled** for test signing to work.
> Disable it in BIOS/UEFI or VM settings before enabling test signing.

> ⚠️ **Never require your end users to enable test signing mode.**
> This is for your dev VM only.

### Production — EV Code Signing Certificate

For shipping software that loads a kernel driver you need an **Extended Validation (EV) code-signing certificate**. Standard OV certificates are not sufficient since Windows 10 version 1607. EV certificates cost roughly $200–500/year from CAs like DigiCert, Sectigo, or GlobalSign.

---

## Writing Your First Kernel Driver

Here is the minimal skeleton of a driver that `WinKernel.hpp` can communicate with.

### Required Tools

- **Windows Driver Kit (WDK)** — free, installs as a Visual Studio extension
- **Visual Studio** with C++ desktop development workload
- WDK version must match your Windows SDK version

Download: https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk

### Minimal Driver Skeleton

```cpp
// MyDriver.c — kernel mode, compiled with WDK
#include <ntddk.h>
#include <wdm.h>

#define DEVICE_NAME    L"\\Device\\MyDriver"
#define SYMBOLIC_LINK  L"\\DosDevices\\MyDriver"
#define IOCTL_MY_HELLO CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)

PDEVICE_OBJECT g_DeviceObject = NULL;

NTSTATUS DispatchCreate(PDEVICE_OBJECT dev, PIRP Irp) {
    Irp->IoStatus.Status = STATUS_SUCCESS;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return STATUS_SUCCESS;
}

NTSTATUS DispatchClose(PDEVICE_OBJECT dev, PIRP Irp) {
    Irp->IoStatus.Status = STATUS_SUCCESS;
    Irp->IoStatus.Information = 0;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return STATUS_SUCCESS;
}

NTSTATUS DispatchIoControl(PDEVICE_OBJECT dev, PIRP Irp) {
    PIO_STACK_LOCATION stack = IoGetCurrentIrpStackLocation(Irp);
    ULONG code = stack->Parameters.DeviceIoControl.IoControlCode;
    PVOID buffer = Irp->AssociatedIrp.SystemBuffer;
    ULONG outLen = stack->Parameters.DeviceIoControl.OutputBufferLength;
    NTSTATUS status = STATUS_SUCCESS;
    ULONG_PTR bytesReturned = 0;

    switch (code) {
        case IOCTL_MY_HELLO:
            if (outLen >= sizeof(ULONG)) {
                *(ULONG*)buffer = 0xDEADBEEF;
                bytesReturned = sizeof(ULONG);
            }
            break;
        default:
            status = STATUS_INVALID_DEVICE_REQUEST;
    }

    Irp->IoStatus.Status = status;
    Irp->IoStatus.Information = bytesReturned;
    IoCompleteRequest(Irp, IO_NO_INCREMENT);
    return status;
}

VOID DriverUnload(PDRIVER_OBJECT DriverObject) {
    UNICODE_STRING sym = RTL_CONSTANT_STRING(SYMBOLIC_LINK);
    IoDeleteSymbolicLink(&sym);
    if (g_DeviceObject) IoDeleteDevice(g_DeviceObject);
}

NTSTATUS DriverEntry(PDRIVER_OBJECT DriverObject, PUNICODE_STRING RegistryPath) {
    UNICODE_STRING devName = RTL_CONSTANT_STRING(DEVICE_NAME);
    UNICODE_STRING symLink = RTL_CONSTANT_STRING(SYMBOLIC_LINK);

    NTSTATUS status = IoCreateDevice(DriverObject, 0, &devName,
        FILE_DEVICE_UNKNOWN, FILE_DEVICE_SECURE_OPEN, FALSE, &g_DeviceObject);
    if (!NT_SUCCESS(status)) return status;

    status = IoCreateSymbolicLink(&symLink, &devName);
    if (!NT_SUCCESS(status)) { IoDeleteDevice(g_DeviceObject); return status; }

    DriverObject->DriverUnload                          = DriverUnload;
    DriverObject->MajorFunction[IRP_MJ_CREATE]         = DispatchCreate;
    DriverObject->MajorFunction[IRP_MJ_CLOSE]          = DispatchClose;
    DriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = DispatchIoControl;
    return STATUS_SUCCESS;
}
```

### Talking To It From Usermode

```cpp
// shared_ioctls.h — included in BOTH driver and usermode code
#define IOCTL_MY_HELLO CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)
```

```cpp
// Usermode (WinKernel.hpp)
#include "WinUtils.hpp"
#include "WinPower.hpp"
#include "WinKernel.hpp"
#include "shared_ioctls.h"

WinUtils::Admin::ForceRunAsAdmin();
WinUtils::Driver::Load("MyDriver", "C:\\mydriver.sys");

WinUtils::Driver::DriverHandle drv("\\\\.\\MyDriver");
if (drv.IsValid()) {
    DWORD response = 0;
    drv.IOCTL(IOCTL_MY_HELLO, nullptr, 0, &response, sizeof(DWORD));
    // response == 0xDEADBEEF
}

WinUtils::Driver::Unload("MyDriver");
```

---

## `Driver::` Reference

```cpp
// Load a .sys driver — requires Admin + test signing or EV signed cert
// !! BSOD risk if driver has bugs !!
Driver::Load(driverName, sysFilePath) -> bool

// Unload — stops + deletes the service
// !! Close ALL handles to the device first or risk BSOD !!
Driver::Unload(driverName) -> bool

// Check if loaded and running
Driver::IsLoaded(driverName) -> bool

// Open usermode handle to driver device
// devicePath must match the DosDevices symlink your driver registered
Driver::Open("\\\\.\\MyDriver") -> HANDLE

// Raw IOCTL
Driver::SendIOCTL(handle, code, inBuf, inSz, outBuf, outSz, &bytesRet) -> bool

// Typed IOCTL — cleaner for struct-based protocols
Driver::SendIOCTL<TIn, TOut>(handle, code, input, output) -> bool
```

### DriverHandle RAII

```cpp
WinUtils::Driver::DriverHandle drv("\\\\.\\MyDriver");
drv.IsValid()                                   // -> bool
drv.IOCTL(code, in, inSz, out, outSz)           // raw
drv.IOCTL<TIn,TOut>(code, inputStruct, outStruct) // typed
// handle closes automatically on destruction
```

### IOCTL Code Definition

```cpp
// Function codes 0x000-0x7FF are reserved by Microsoft
// Use 0x800+ for your own codes
#define MY_IOCTL CTL_CODE(
    FILE_DEVICE_UNKNOWN,  // device type
    0x800,                // your function code
    METHOD_BUFFERED,      // safest transfer method
    FILE_ANY_ACCESS       // access required
)
```

---

## `AntiCheat::` Reference

For the complete guide see [Anti-Cheat Guide](Anti-Cheat-Guide.md).

### Module Integrity

```cpp
// Scan loaded DLLs against a whitelist — returns unknown modules
std::vector<std::string> whitelist = {
    "game.exe", "d3d11.dll", "steam_api64.dll"
};
auto suspicious = AntiCheat::ScanModules(whitelist);

// Get your exe SHA-256 (store this server-side during build)
std::string hash = AntiCheat::GetSelfHash();

// Verify exe hasn't been patched at runtime
bool ok = AntiCheat::CheckSelfIntegrity("expected_hash_here");
```

### Memory Watching

```cpp
bool running = true;
int health = 100;
std::thread([&]{
    AntiCheat::WatchMemoryRegion(
        &health, sizeof(int),
        []{ ReportCheat("MEMORY_TAMPERED"); },
        &running, 50  // poll every 50ms
    );
}).detach();
running = false; // to stop
```

### Speed Hack Detection

```cpp
AntiCheat::SpeedHackDetector detector;
detector.threshold = 1.5;

// Call every frame
if (detector.Check(deltaTime))          ReportCheat("SPEED_HACK");
if (detector.CheckTickDrift(deltaTime)) ReportCheat("TICK_DRIFT");
```

### Overlay Detection

```cpp
auto overlays = AntiCheat::DetectOverlays();       // known overlay processes
bool esp      = AntiCheat::DetectTransparentOverlay(); // layered window over game
```

### Debugger Detection

```cpp
AntiDebug::IsDebuggerPresent()         // Win32 API
AntiDebug::IsRemoteDebugger()          // CheckRemoteDebuggerPresent
AntiDebug::CheckHeapFlags()            // PEB heap flags
AntiDebug::CheckNtGlobalFlag()         // PEB NtGlobalFlag
AntiDebug::CheckHardwareBreakpoints()  // DR0-DR3 debug registers
AntiDebug::CheckParentProcess()        // launched from debugger?
AntiDebug::AnyDebuggerDetected()       // all checks combined
```

### VM / Sandbox Detection

```cpp
AntiCheat::IsRunningInVM()         // CPUID + vendor (VMware, VBox, Hyper-V)
AntiCheat::DetectVMRegistry()      // Registry artifacts from VM tools
AntiCheat::DetectVMProcesses()     // vboxservice.exe, vmtoolsd.exe etc.
AntiCheat::IsVirtualEnvironment()  // All three combined
```

### Timing Detection

```cpp
AntiCheat::DetectSingleStep()        // Debugger single-step timing
AntiCheat::DetectTimeManipulation()  // Clock vs tick drift
```

### Full Scan

```cpp
auto result = AntiCheat::RunFullScan(moduleWhitelist, expectedExeHash);

if (AntiCheat::IsCheating(result)) {
    // result.debuggerDetected    bool
    // result.vmDetected          bool
    // result.overlayDetected     bool
    // result.integrityFailed     bool
    // result.timingAnomalies     bool
    // result.suspiciousModules   vector<string>
    // result.overlayProcesses    vector<string>
}
```

---

## Kernel Debugging

### Enable Local Kernel Debugging (VM Only)

```bat
bcdedit /debug on
bcdedit /dbgsettings local
:: Reboot
```

Open WinDbg as Administrator → File → Attach to kernel → Local.

### Reading a BSOD Dump

Crash dumps are written to `C:\Windows\Minidump\` automatically.
Open in WinDbg and run `!analyze -v` to get the faulting driver and address.

### Common BSOD Codes

| Code | Meaning | Common Cause |
|------|---------|-------------|
| `DRIVER_IRQL_NOT_LESS_OR_EQUAL` | Invalid memory at raised IRQL | Null pointer, use-after-free |
| `PAGE_FAULT_IN_NONPAGED_AREA` | Paged memory at wrong IRQL | Accessing user buffer from raised IRQL |
| `SYSTEM_SERVICE_EXCEPTION` | Exception in kernel code | Unhandled exception in IOCTL handler |
| `KMODE_EXCEPTION_NOT_HANDLED` | Unhandled kernel exception | Division by zero, bad pointer |
| `ATTEMPTED_WRITE_TO_READONLY_MEMORY` | Writing read-only page | Modifying protected kernel data |

---

## Common Kernel Patterns For Anti-Cheat

These are the kernel-side callbacks you implement in your `.sys` driver:

### Process Creation Monitoring

```cpp
// Detects when suspicious processes launch
VOID ProcessCallback(PEPROCESS Process, HANDLE Pid, PPS_CREATE_NOTIFY_INFO Info) {
    if (!Info) return; // process exiting
    // Check Info->ImageFileName against cheat tool list
    // Block or report via shared memory
}
// Register in DriverEntry:
PsSetCreateProcessNotifyRoutineEx(ProcessCallback, FALSE);
```

### Image Load Monitoring

```cpp
// Detects DLLs loading into your game process
VOID ImageLoadCallback(PUNICODE_STRING ImageName, HANDLE Pid, PIMAGE_INFO Info) {
    // Check if loading into your game PID
    // Validate against whitelist
    // Report unknown modules to usermode via IOCTL
}
// Register in DriverEntry:
PsSetLoadImageNotifyRoutine(ImageLoadCallback);
```

### Handle Stripping (Protect Your Process)

```cpp
// Deny PROCESS_VM_WRITE to external processes
// Prevents Cheat Engine from writing to your game memory
OB_PREOP_CALLBACK_STATUS HandleCallback(PVOID Ctx, POB_PRE_OPERATION_INFORMATION Info) {
    if (Info->ObjectType == *PsProcessType) {
        Info->Parameters->CreateHandleInformation.DesiredAccess
            &= ~(PROCESS_VM_WRITE | PROCESS_VM_READ);
    }
    return OB_PREOP_SUCCESS;
}
```

---

## Full IOCTL Protocol Example

```cpp
// ============================================================
// shared_ac_protocol.h — include in BOTH driver and game
// ============================================================
#define IOCTL_AC_PROTECT CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)
#define IOCTL_AC_SCAN    CTL_CODE(FILE_DEVICE_UNKNOWN, 0x801, METHOD_BUFFERED, FILE_ANY_ACCESS)
#define IOCTL_AC_STATUS  CTL_CODE(FILE_DEVICE_UNKNOWN, 0x802, METHOD_BUFFERED, FILE_ANY_ACCESS)

struct AC_ProtectRequest { DWORD pid; DWORD flags; };
struct AC_ScanResponse   { BOOL clean; DWORD violations; WCHAR module[260]; };
struct AC_StatusResponse { BOOL driverLoaded; DWORD version; };
```

```cpp
// Game side (usermode)
#include "shared_ac_protocol.h"

WinUtils::Driver::DriverHandle drv("\\\\.\\MyAntiCheat");
if (drv.IsValid()) {
    // Protect this process
    AC_ProtectRequest req{ GetCurrentProcessId(), 0 };
    drv.IOCTL(IOCTL_AC_PROTECT, req);

    // Request kernel scan
    AC_ScanResponse resp{};
    if (drv.IOCTL<AC_ProtectRequest, AC_ScanResponse>(IOCTL_AC_SCAN, req, resp)) {
        if (!resp.clean)
            LogViolation("KERNEL: " + WinUtils::Str::ToNarrow(resp.module));
    }
}
```

---

## Further Reading

- **WDK Samples** — https://github.com/microsoft/Windows-driver-samples
- **Windows Internals (book)** — Russinovich, Solomon, Ionescu — the definitive reference
- **OSR Online** — https://www.osronline.com — kernel developer community
- **WinDbg Docs** — https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/
- **Driver Verifier** — `verifier.exe` — built into Windows, catches bugs before BSOD

---

*[← WinPower Reference](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-WinPower.hpp-Reference) | [Anti-Cheat Guide →](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-Anti%E2%80%90Cheat-Guide)*
