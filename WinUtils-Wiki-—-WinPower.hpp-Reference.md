# WinPower.hpp Reference

---

# 🔴 DANGER — READ BEFORE USING THIS FILE

**`WinPower.hpp` operates at the Windows security boundary.**

Functions in this file can:

- **Make Windows completely unbootable** if used on wrong system files or registry keys
- **Cause immediate BSODs** if used incorrectly with kernel objects
- **Be detected and flagged** by antivirus and EDR products — this is expected
- **Result in legal consequences** if used on systems you do not own or are not authorized to test
- **Permanently corrupt data** if ACL or memory operations target the wrong address

**Before using any function in this file:**
1. Read the [Legal & Ethics](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-Legal-&-Ethics) page
2. Test in a VM with snapshots — see [VM Testing Guide](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-VM-Testing-Guide)
3. Understand exactly what the function does before calling it
4. Never run untested `WinPower` code on your main PC

**Minimum requirement for most functions: Administrator privileges.**
If `IsRunningAsAdmin()` returns false, most of these functions will silently fail or return false.

---

## `Ownership::`

> 🔴 **DANGEROUS.** Modifying ownership/ACLs on system files can make Windows unbootable.
> Always snapshot your VM before using these on anything in `C:\Windows` or `HKLM\SYSTEM`.

```cpp
// Call this before any other Ownership function
Ownership::EnableOwnershipPrivileges()

// File / directory ownership
Ownership::TakeOwnershipFile(path)          // set owner to current user
Ownership::GrantFullControlFile(path)       // give current user full access
Ownership::UnlockFileForEveryone(path)      // !! Everyone gets full access — very dangerous
Ownership::GetFileOwner(path) -> string     // "DOMAIN\\User"
Ownership::CanRead(path) -> bool
Ownership::CanWrite(path) -> bool

// Registry key ownership
Ownership::TakeOwnershipKey(HKEY_LOCAL_MACHINE, "subkey")
Ownership::GrantFullControlKey(root, subkey)

// Token privileges
Ownership::ListPrivileges() -> map<name, enabled>
Ownership::EnablePrivilege("SeDebugPrivilege")
Ownership::DisablePrivilege("SeDebugPrivilege")
Ownership::HasPrivilege(name) -> bool

// Integrity level
Ownership::GetIntegrityLevel() -> IntegrityLevel enum
Ownership::GetIntegrityLevelStr() -> string  // "Medium", "High", "System"
Ownership::IsElevated() -> bool
```

**Example — unlock a stubborn file:**
```cpp
Ownership::EnableOwnershipPrivileges();
Ownership::TakeOwnershipFile("C:\\locked\\file.dll");
Ownership::GrantFullControlFile("C:\\locked\\file.dll");
WinUtils::File::Delete("C:\\locked\\file.dll");
```

---

## `Admin::`

> ⚠️ UAC bypass and DisableUAC are security-sensitive. Use only on systems you own.

```cpp
// Check / request elevation
Admin::IsRunningAsAdmin() -> bool
Admin::ForceRunAsAdmin()        // UAC prompt, kills non-elevated instance if accepted
Admin::RelaunchElevated(args)   // spawn elevated copy, keep current running
Admin::RunElevated(exe, args, wait)  // run any exe elevated

// UAC configuration (requires Admin, takes effect after reboot)
Admin::DisableUAC()             // !! removes UAC entirely — reboot required
Admin::EnableUAC()              // re-enable UAC — reboot required
Admin::SetUACLevel(0-5)         // 0=silent elevate(!!) 2=cred prompt 5=default

// UAC bypass — no prompt required
Admin::BypassUACComHijack(exePath)  // !! fodhelper technique — flagged by AV

// AppCompatFlags — mark exe to always run elevated
Admin::SetRequireAdminFlag(exePath)
Admin::ClearRequireAdminFlag(exePath)
```

---

## `Service::`

> ⚠️ Installing/uninstalling services requires Administrator.
> Stopping system services can affect Windows stability.

```cpp
Service::Exists("wuauserv") -> bool
Service::GetState("wuauserv") -> ServiceState
// States: Stopped, StartPending, StopPending, Running,
//         ContinuePending, PausePending, Paused, Unknown

Service::Start("wuauserv")
Service::Stop("wuauserv")
Service::Pause("wuauserv")
Service::Resume("wuauserv")

// Install a new service (requires Admin)
Service::Install(
    "MyService",              // service name
    "My Service Display",     // display name
    "C:\\myservice.exe",      // executable path
    SERVICE_DEMAND_START      // or SERVICE_AUTO_START, SERVICE_DISABLED
)

Service::Uninstall("MyService")   // stop it first
Service::SetStartType("wuauserv", SERVICE_DISABLED)  // disable Windows Update
Service::InstallAndStart("MySvc", "My Svc", "C:\\svc.exe")
Service::ListAll() -> map<string, string>  // name -> display name
```

---

## `ProcessCtrl::`

> ⚠️ Suspending the wrong system process can deadlock Windows. Use carefully.

```cpp
ProcessCtrl::Suspend(pid)     // freeze all threads of a process
ProcessCtrl::Resume(pid)      // unfreeze

// Spawn a process paused — resume manually
auto pi = ProcessCtrl::CreateSuspended("notepad.exe");
if (pi) {
    // do setup work here
    ResumeThread(pi->hThread);
    CloseHandle(pi->hProcess);
    CloseHandle(pi->hThread);
}

ProcessCtrl::GetEntryPoint(pid) -> uintptr_t   // PE entry point address
ProcessCtrl::WaitAndGetExitCode(pid, timeoutMs) -> DWORD

// Scheduling
ProcessCtrl::SetPriority(pid, HIGH_PRIORITY_CLASS)
// Classes: IDLE, BELOW_NORMAL, NORMAL, ABOVE_NORMAL, HIGH, REALTIME
ProcessCtrl::SetAffinity(pid, 0b0011)  // pin to cores 0 and 1
```

---

## `Token::`

> 🔴 **EXTREMELY POWERFUL.** Stealing the SYSTEM token gives unrestricted OS access.
> Only use in a VM or on systems you own with full understanding of the consequences.


### TrustedInstaller Functions

> 🔴 **THE MOST DANGEROUS CAPABILITY IN THIS LIBRARY.**
> TrustedInstaller owns core Windows OS files. Impersonating it gives unrestricted write access to everything.
> See [[Legal & Ethics — TrustedInstaller](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-Legal-&-Ethics)] before using these.
> **VM + snapshot required. Never on your main PC.**

```cpp
// Get the TrustedInstaller token
// Automatically starts the TI service, waits for it, steals its token
HANDLE hTI = Token::GetTrustedInstallerToken();
// Returns nullptr if anything in the chain fails
// Caller must CloseHandle(hTI) when done

// Impersonate TrustedInstaller — current thread becomes TI
Token::ImpersonateTrustedInstaller()
Token::RevertImpersonation()  // always call this when done

// Spawn a process running as TrustedInstaller
Token::CreateProcessAsTrustedInstaller("C:\Windows\System32\cmd.exe")
// That cmd.exe can modify ANY file on the system

// Check if a token is TrustedInstaller
Token::IsTrustedInstallerToken(hToken) -> bool

// Convenience — take ownership of any file as TrustedInstaller
// Combines ImpersonateTrustedInstaller + TakeOwnershipFile + GrantFullControl
Token::TakeOwnershipAsTrustedInstaller("C:\Windows\System32\somefile.dll")
// !! If you pick the wrong file Windows will not boot !!
```

**Privilege chain to reach TrustedInstaller:**
```
Your Process (Admin)
    → Steal winlogon.exe token → SYSTEM
        → Start TrustedInstaller service
            → Steal TrustedInstaller.exe token → TrustedInstaller
                → Unrestricted access to all OS files
```

```cpp
// Steal a token from another process
HANDLE hToken = Token::StealFromProcess(pid)
HANDLE hToken = Token::StealFromProcessName("winlogon.exe")  // gets SYSTEM token

// Impersonate — run current thread as that user
Token::Impersonate(hToken)
Token::RevertImpersonation()  // revert when done

// Launch a process under stolen identity
Token::CreateProcessWithToken(hToken, "cmd.exe")

// Token inspection
Token::GetTokenUsername(hToken) -> string  // "NT AUTHORITY\\SYSTEM"
Token::IsSystemToken(hToken) -> bool
```

---

## `Memory::`

> ⚠️ Writing to the wrong address in a remote process will crash it.
> Requires SeDebugPrivilege — call `Ownership::EnablePrivilege("SeDebugPrivilege")` first.

```cpp
// Read / write
Memory::Read(pid, address, buffer, size) -> bool
Memory::Write(pid, address, buffer, size) -> bool

// Typed helpers
Memory::ReadT<int>(pid, address) -> optional<int>
Memory::WriteT<float>(pid, address, 1.5f) -> bool

// String helpers
Memory::ReadString(pid, address, maxLen) -> string    // null-terminated ASCII
Memory::ReadWString(pid, address, maxChars) -> wstring
Memory::WriteString(pid, address, "hello")

// Allocation
Memory::Alloc(pid, size, PAGE_EXECUTE_READWRITE) -> uintptr_t
Memory::Free(pid, address) -> bool
Memory::Protect(pid, address, size, newProtect, &oldProtect)

// Enumeration
Memory::EnumerateRegions(pid) -> vector<MemoryRegion>
// MemoryRegion: {base, size, protect, state, type}

// Pattern scanning
Memory::FindPattern(pid, start, size, pattern, mask) -> uintptr_t
Memory::FindPatternAll(pid, pattern, mask) -> uintptr_t  // scans all regions

// Dump
Memory::DumpRegion(pid, address, size, outputFile)
Memory::GetModuleBase(pid, "ntdll.dll") -> uintptr_t
Memory::ListModules(pid) -> vector<string>  // full paths
```

---

## `AntiDebug::`

> Used to detect debuggers attached to your own process. Same techniques used by anti-cheat.

```cpp
// Detection
AntiDebug::IsDebuggerPresent() -> bool          // Win32 API check
AntiDebug::IsRemoteDebugger() -> bool           // CheckRemoteDebuggerPresent
AntiDebug::CheckHeapFlags() -> bool             // PEB heap flags check
AntiDebug::CheckNtGlobalFlag() -> bool          // PEB NtGlobalFlag check
AntiDebug::CheckHardwareBreakpoints() -> bool   // DR0-DR3 debug registers
AntiDebug::CheckParentProcess() -> bool         // detects debugger as parent
AntiDebug::CheckExceptionHandler() -> bool      // timing-based detection
AntiDebug::AnyDebuggerDetected() -> bool        // runs ALL checks above

// Evasion (for your own process)
AntiDebug::HideFromDebugger()      // NtSetInformationThread - ThreadHideFromDebugger
AntiDebug::BlockDebuggerAttach()   // NtSetInformationProcess - ProcessBreakOnTermination

// Conditional execution
AntiDebug::TriggerIfDebugged(
    []{ ExitProcess(0); },     // called if debugger detected
    []{ /* normal path */ }    // called if clean
)
```

---

## `Inject::`

> 🔴 **FLAGGED BY ALL ANTIVIRUS PRODUCTS.** Research/personal use only.
> Only inject into processes you own or are explicitly authorized to modify.
> See [Legal & Ethics](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-Legal-&-Ethics).

```cpp
// Classic LoadLibrary injection — spawns a new remote thread
Inject::InjectDLL(pid, "C:\\mymod.dll") -> bool

// Eject a loaded DLL
Inject::EjectDLL(pid, "mymod.dll") -> bool

// Thread hijacking — redirects existing thread to LoadLibrary
// Less detectable than InjectDLL (no new thread created)
Inject::HijackThread(pid, "C:\\mymod.dll") -> bool

// Raw shellcode execution — !! EXTREMELY DANGEROUS !!
// Wrong shellcode will crash the target process or the whole system
Inject::RemoteExecute(pid, shellcodeBytes) -> bool
```

---

## `WMI::`

Quick hardware/system queries. For full hardware information use `WinHardware.hpp` instead.

```cpp
// Raw WQL query
WMI::Query("SELECT * FROM Win32_Process", {"Name","ProcessId"})
// -> WMIResult { rows: vector<map<string,string>>, success: bool }

// Convenience shortcuts
WMI::GetCPUName()       -> string
WMI::GetGPUName()       -> string
WMI::GetBIOSVersion()   -> string
WMI::GetWindowsSerial() -> string
WMI::GetTotalRAM_GB()   -> double
WMI::GetDiskDrives()    -> vector<string>
WMI::GetMotherboard()   -> pair<manufacturer, product>
WMI::GetMACAddresses()  -> vector<string>
```

---

*[[← Home](https://github.com/RedMeansWar/WinUtils/wiki) | [[WinKernel Reference →](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-WinKernel.hpp-Reference)]