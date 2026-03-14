# Compiler Setup

---

## Requirements

- Windows (Win32 API)
- C++17 or later
- MSVC 2019+, MinGW-w64, or Clang-CL

---

## MSVC (Visual Studio)

### Minimum flags
```
/std:c++17 /DUNICODE /D_UNICODE
```

### Recommended project settings
```
/std:c++17
/DUNICODE
/D_UNICODE
/W3
/WX-
/MP          — parallel compilation
/Zi          — debug info
```

### What you do NOT need
- `/EHa` — all `__try/__except` SEH blocks have been replaced with portable equivalents
- Any special linker flags — all `#pragma comment(lib, ...)` are handled automatically

---

## MinGW / GCC

`#pragma comment(lib, ...)` is MSVC-only. MinGW users must link manually:

```bash
g++ -std=c++17 -DUNICODE -D_UNICODE yourfile.cpp \
    -luser32 -lshell32 -lwininet -lgdi32 -ladvapi32 \
    -lole32 -lcomdlg32 -ldwmapi -lbcrypt -lwbemuuid \
    -lws2_32 -liphlpapi -lpdh -lsetupapi -lpowrprof \
    -lwevtapi -ltaskschd -lntdll
```

Add only the libs for the headers you include. Minimum for `WinUtils.hpp` only:
```bash
g++ -std=c++17 -DUNICODE -D_UNICODE yourfile.cpp \
    -luser32 -lshell32 -lwininet -lgdi32 -ladvapi32 \
    -lole32 -lcomdlg32 -ldwmapi -lbcrypt
```

---

## Include Order

**This matters.** Headers depend on each other and must be included in order:

```cpp
#include "WinUtils.hpp"       // 1. Always first
#include "WinHardware.hpp"    // 2. Needs WinUtils
#include "WinExtra.hpp"       // 3. Needs WinUtils
#include "WinPower.hpp"       // 4. Needs WinUtils
#include "WinKernel.hpp"      // 5. Needs WinUtils + WinPower
```

Each file has a `#error` directive that will fire if you include it without its dependencies:
```
error: WinKernel.hpp requires WinPower.hpp — #include "WinPower.hpp" first.
```

---

## Known Errors & Fixes

### `PROCESS_SYNCHRONIZE` is undefined
**Cause:** `WIN32_LEAN_AND_MEAN` strips it from `<windows.h>`
**Fix:** Already handled — `WinPower.hpp` defines it via `#ifndef` guard

---

### `PROCESS_BASIC_INFORMATION` has no member `Reserved3`
**Cause:** Some SDK versions expose the struct differently via `winternl.h`
**Fix:** Already handled — reads by raw byte offset instead of member name

---

### `IWbemLocator` / `IWbemServices` has no member `Release`
**Cause:** WMI COM headers included *inside* a namespace, pulling interfaces into `WinUtils::`
**Fix:** Already handled — `<comdef.h>` and `<wbemidl.h>` are included at the top of the file before any namespace opens

---

### `auto` cannot deduce type (NtSetInformationThread / NtSetInformationProcess)
**Cause:** `using T = NTSTATUS(NTAPI*)...` followed by `auto f = reinterpret_cast<T>(...)` confuses some MSVC versions
**Fix:** Already handled — replaced with explicit `typedef`

---

### `__try` block requires at least one handler
**Cause:** SEH `__try/__except` requires `/EHa` compiler flag which most projects don't use
**Fix:** Already handled — replaced with `OutputDebugString` timing trick

---

### `auto*` cannot deduce type from `uintptr_t` cast
**Cause:** `auto*` needs to deduce a pointer type but `uintptr_t` is an integer
**Fix:** Already handled — replaced with explicit `LPTHREAD_START_ROUTINE`

---

### `FSCTL_LOCK_VOLUME` / `IOCTL_STORAGE_EJECT_MEDIA` undefined
**Cause:** `<winioctl.h>` not included
**Fix:** Already handled — `WinUtils.hpp` includes `<winioctl.h>`

---

### `IP_ADAPTER_INFO` has no member `DnsServerList`
**Cause:** `IP_ADAPTER_INFO` is a legacy struct that never had DNS fields
**Fix:** Already handled — `WinHardware.hpp` uses `GetAdaptersAddresses` with `IP_ADAPTER_ADDRESSES` instead, which has all fields

---

### Antivirus flags / quarantines the compiled binary
**This is expected behavior** for any binary that includes `WinPower.hpp` or `WinKernel.hpp`.
Detection is technique-based, not intent-based. See [[Legal & Ethics](https://claude.ai/chat/Legal-and-Ethics.md)](Legal-and-Ethics.md).

Options:
- Add an AV exclusion for your build output directory during development
- Sign your binary with a code-signing certificate
- Accept that security tools are detected — most legitimate security software is

---

### Driver fails to load (`Driver::Load` returns false)
**Cause:** Windows requires drivers to be signed
**Fix:** Enable test signing mode for development:
```bat
bcdedit /set testsigning on
```
Then reboot. To disable:
```bat
bcdedit /set testsigning off
```
Reboot again. **Secure Boot must be disabled for test signing to work.**

> ⚠️ Never ship software that requires end users to enable test signing mode.
> For production, use a proper EV code-signing certificate.

---

### `WinKernel.hpp` shows no errors but driver IOCTL always fails
**Likely cause:** The device object name doesn't match what your driver registered
**Fix:** Verify the device name your `.sys` driver creates matches what you pass to `Driver::Open`:
```cpp
// In your driver (kernel mode):
IoCreateDevice(..., L"\\Device\\MyDriver", ...);
IoCreateSymbolicLink(L"\\DosDevices\\MyDriver", L"\\Device\\MyDriver");

// In your app (user mode):
auto drv = WinUtils::Driver::DriverHandle("\\\\.\\MyDriver");
```

---

## Precompiled Headers (PCH)

If your project uses precompiled headers, add WinUtils to your PCH:
```cpp
// pch.h
#include "WinUtils.hpp"
#include "WinHardware.hpp"  // if needed
// etc.
```

This significantly reduces compile times since the Win32 headers are large.

---

*[[← Home](https://claude.ai/chat/Home.md)](Home.md)*