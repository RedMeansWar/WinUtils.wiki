Welcome to the WinUtils wiki. This library is a header-only Windows utility SDK for C++17 covering everything from basic dialogs and file I/O to kernel driver communication and anti-cheat systems.

---

## ⚠️ STOP AND READ THIS FIRST

**This library can cause serious, potentially irreversible damage to your PC if misused.**

Before you include a single header, understand what you are working with:

| File | Risk Level | What It Can Do |
|------|-----------|----------------|
| `WinUtils.hpp` | 🟢 Low | Dialogs, files, mouse, keyboard, registry basics |
| `WinHardware.hpp` | 🟢 Low | Read-only hardware queries |
| `WinExtra.hpp` | 🟡 Medium | Firewall rules, task scheduler, power plans |
| `WinPower.hpp` | 🔴 **HIGH** | Modify ACLs, bypass UAC, inject DLLs, steal tokens |
| `WinKernel.hpp` | 🔴 **HIGH** | Load kernel drivers, anti-cheat, memory scanning |

**The red files (`WinPower.hpp` and `WinKernel.hpp`) can:**
- Make Windows unbootable if used on wrong system files
- Trigger BSODs if a kernel driver has bugs
- Be flagged and quarantined by antivirus software
- Result in legal consequences if used on systems you don't own

**See the [Legal & Ethics](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-Legal-&-Ethics) page before using `WinPower.hpp` or `WinKernel.hpp`.**

---

## What Is This Library?

WinUtils is a single-header (or multi-header) Win32 utility library that wraps the Windows API in clean, modern C++17. No external dependencies. Everything compiles against the standard Windows SDK.

It started as a general utility helper and grew into something that covers:
- General purpose Windows app utilities (dialogs, files, UI, hotkeys)
- Full hardware information querying (CPU, GPU, RAM, disks, thermals)
- System administration tools (services, firewall, scheduler, power plans)
- Low-level security utilities (ACL manipulation, process memory, injection)
- Anti-cheat and kernel driver communication

---

## Quick Start

```cpp
// Minimal usage — just WinUtils.hpp
#include "WinUtils.hpp"

int main() {
    WinUtils::Dialog::Message("Hello from WinUtils!");
    WinUtils::File::Create("test.txt", "Hello World.");
    WinUtils::Process::OpenURL("https://github.com");
}
```

For the full feature set:
```cpp
#include "WinUtils.hpp"       // always first
#include "WinHardware.hpp"    // hardware queries
#include "WinExtra.hpp"       // pipes, firewall, scheduler, themes
#include "WinPower.hpp"       // ⚠️ admin/security features
#include "WinKernel.hpp"      // ⚠️ kernel + anti-cheat (needs both above)
```

---

## Wiki Pages

| Page | Contents |
|------|----------|
| [Compiler Setup](Compiler-Setup.md) | MSVC/MinGW flags, known errors and fixes |
| [Legal & Ethics](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-Legal-&-Ethics) | Authorized use policy, disclaimer, who this is for |
| [WinUtils Reference](WinUtils.md) | All 24 namespaces in WinUtils.hpp |
| [WinHardware Reference](WinHardware.md) | CPU, GPU, RAM, disk, monitor, network, sensors |
| [WinExtra Reference](WinExtra.md) | Mutex, pipes, event log, firewall, scheduler, theme, power |
| [WinPower Reference](WinPower.md) | Ownership, admin, services, memory, injection, anti-debug |
| [WinKernel Reference](WinKernel.md) | Driver interface, anti-cheat full reference |
| [Anti-Cheat Guide](Anti-Cheat-Guide.md) | Architecture, asset encryption, kernel IPC patterns |
| [VM Testing Guide](VM-Testing-Guide.md) | How to safely push the library to its limits |
| [Contributing](Contributing.md) | Code style, adding namespaces, PR guidelines |

---

## File Summary

```
WinUtils/
├── WinUtils.hpp       — General utilities (2,900+ lines, 24 namespaces)
├── WinHardware.hpp    — Hardware queries (750+ lines, 12 namespaces)
├── WinExtra.hpp       — Extended utilities (650+ lines, 8 namespaces)
├── WinPower.hpp       — Power/security (1,500+ lines, 9 namespaces)
├── WinKernel.hpp      — Kernel/anti-cheat (560+ lines, 2 namespaces)
├── example.cpp        — Usage examples for all files
└── README.md          — Quick reference
```

---

> **Copyright (c) 2026 RedMeansWar** — MIT License

*For bugs, questions, or contributions see [Contributing](https://github.com/RedMeansWar/WinUtils/wiki/WinUtils-Wiki-%E2%80%94-Contributing).*