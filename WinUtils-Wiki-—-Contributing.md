## Code Style

WinUtils follows a consistent style throughout. If you add a namespace or function, match it.

### Namespace structure
```cpp
// ============================================================
//  SECTION N — Namespace Name
// ============================================================
namespace MyNamespace {

    /// Brief description of what this function does.
    /// Any important notes about requirements or side effects.
    inline ReturnType FunctionName(ParamType param, ParamType2 param2 = default) {
        // implementation
    }

} // namespace MyNamespace
```

### Naming conventions
- Namespaces: `PascalCase` — `Mouse::`, `FileAttr::`, `AntiCheat::`
- Functions: `PascalCase` — `GetInfo()`, `SetEnabled()`, `RunFullScan()`
- Structs: `PascalCase` with descriptive names — `CPUInfo`, `AdapterInfo`
- Internal helpers: prefix with `_` — `_EnablePrivilege()`, `_HW::WMISession`
- Private/internal namespaces: prefix with `_` — `namespace _enc {`, `namespace _HW {`

### Return types
- Use `std::optional<T>` for functions that can fail and return a value
- Use `bool` for functions that just succeed/fail
- Use `std::vector<T>` for functions returning collections
- Avoid throwing exceptions — return empty/nullopt instead
- Avoid output parameters — prefer return values

### Comments
- Triple-slash `///` for function documentation
- Double-slash `//` for inline comments
- Mark dangerous functions clearly:
```cpp
/// !! DANGEROUS on system files — can break Windows !!
/// Requires Administrator + SeTakeOwnershipPrivilege
inline bool TakeOwnershipFile(const std::string& path) {
```

---

## Adding a New Namespace

1. Decide which file it belongs in:
   - General utility with no admin requirement → `WinUtils.hpp`
   - Hardware/sensor queries → `WinHardware.hpp`
   - System config that might need admin → `WinExtra.hpp`
   - Security boundary / destructive operations → `WinPower.hpp`
   - Kernel interface / anti-cheat → `WinKernel.hpp`

2. Add a section header comment with the next section number

3. Add all functions as `inline` (header-only requirement)

4. Add any required `#include` and `#pragma comment(lib, ...)` to the top of the file

5. Add the namespace to the Quick Reference comment at the bottom of the file

6. Update the relevant wiki page

---

## Adding a New Header File

If a new file is needed:

1. Copy the banner comment from an existing file, update the filename and description
2. Add the `#pragma once` and `#ifndef` guard
3. Add the `#error` dependency check if it depends on another header
4. Add it to the include order in `Home.md` and `README.md`
5. Create a new wiki page for it

---

## What Belongs Where

### ✅ Good additions
- New Win32 API wrappers that are missing and genuinely useful
- Better implementations of existing functionality
- Bug fixes for compiler errors or incorrect behavior
- New platforms/compilers tested (MinGW fixes, Clang-CL support)
- Documentation improvements

### ❌ Not a good fit
- Boot sector / MBR / VBR manipulation — intentionally excluded
- Network packet crafting / raw socket manipulation — out of scope
- External dependencies of any kind — this is a zero-dependency library
- Platform support beyond Windows — this is Win32-specific by design
- Anything that has no legitimate use case outside of malware

---

## Testing

Before submitting changes:

1. Test on a clean VM (see [VM Testing Guide](VM-Testing-Guide.md))
2. Test both x86 and x64 builds if your change touches pointer arithmetic or PEB offsets
3. Test with both MSVC and MinGW if possible
4. Verify dangerous functions still show appropriate warnings in comments

---

## File Size Reference

Current sizes as of last update:

| File | Lines | Namespaces |
|------|-------|-----------|
| `WinUtils.hpp` | ~2,900 | 24 |
| `WinHardware.hpp` | ~750 | 12 |
| `WinExtra.hpp` | ~650 | 8 |
| `WinPower.hpp` | ~1,500 | 9 |
| `WinKernel.hpp` | ~560 | 2 |

---

*[← Home](https://github.com/RedMeansWar/WinUtils/wiki)*
