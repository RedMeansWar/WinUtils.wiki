# Legal & Ethics

> **This page is not optional reading. If you use `WinPower.hpp` or `WinKernel.hpp`, you have agreed to everything on this page.**

---

## Why This Library Exists

WinUtils was not created as a hacking toolkit. It was not designed to be a penetration testing framework. It was not built with any malicious intent.

It was built by a developer who wanted to see **how far you could push Windows programming in C++** — starting with simple things like dialog boxes and file creation and gradually going deeper and deeper into the Win32 API until it turned into something that could talk to the kernel.

That is the honest origin. A learning project. An experiment in seeing where the limits are. The kind of project that starts with `Dialog::Message("Hello World")` and ends up with `Token::StealFromProcessName("winlogon.exe")` because each step naturally led to the next and the Windows API just kept having more to explore.

The uncomfortable reality is that once you go deep enough into Windows programming, **the techniques used by legitimate system software and the techniques used by malware become the same techniques.** There is no separate "safe" API for system administrators and a "dangerous" API for attackers. There is just the Windows API, and what you do with it.

This library ended up covering a lot of that territory. That is not something the author is ashamed of — it is a reflection of how Windows actually works under the hood, and understanding it makes you a better Windows developer regardless of what you build.

But it does mean that the same library that can help you build an optimization tool, an anti-cheat system, or a security research utility **could also be used to build malware.** The author cannot stop that. The disclaimer and this page are the author's documentation that the intent was always legitimate, and that responsibility for misuse falls entirely on the user.

---

## The Worst Things This Library Can Do To Your PC

This section exists so that no one can claim they were not warned.

The following are not theoretical risks. These are real, tested, consequences of using specific functions incorrectly or on the wrong targets. **Every single one of these has happened to someone testing Windows internals tools.**

### 🔴 Immediate, Unrecoverable BSOD

**Caused by:** `Driver::Load` with a buggy `.sys` driver

A kernel driver runs at ring 0 — the same privilege level as the Windows kernel itself. A single null pointer dereference, a stack overflow, or an invalid memory access in your driver code crashes the entire operating system **immediately and without warning.** No error message. No dialog. The screen goes blue and the system reboots.

If Windows cannot complete startup after the BSOD (because the driver is set to auto-start and crashes before Windows fully loads), **you may not be able to boot Windows at all** without using the recovery environment to remove the driver manually.

There is no "undo." There is no error log you can check while it is happening. It just crashes.

### 🔴 Windows Refuses To Boot

**Caused by:** `Registry::DeleteKeyRecursive` or `Ownership::TakeOwnershipFile` on system components

The Windows registry is not a simple config file. Certain keys under `HKLM\SYSTEM\CurrentControlSet` and `HKLM\SOFTWARE\Microsoft\Windows NT` are read by the bootloader, the kernel, and critical system services before Windows even reaches the desktop.

Delete the wrong key — or corrupt a critical system file by taking ownership and accidentally writing to it — and Windows will fail to start. The error messages you see in the recovery environment are often cryptic. Sometimes the fix is a registry restore from a backup. Sometimes the only fix is reinstalling Windows.

`Registry::DeleteKeyRecursive(HKEY_LOCAL_MACHINE, "SYSTEM\CurrentControlSet\Services")` would delete every driver and service registration on the system. Windows would not boot.

### 🔴 Permanent Data Loss

**Caused by:** `Encrypt::EncryptDirectory` with a lost or forgotten password, `Encrypt::SecureDelete`, or `File::DeleteDir` on important directories

`SecureDelete` overwrites files with random data three times before deleting them. This is intentional and irreversible. There is no recycle bin. There is no recovery. The data is gone.

`EncryptDirectory` with a machine-specific key derived from `Board::GetMachineUUID()` means that if the machine changes hardware, or if the OS is reinstalled, **the UUID changes and the decryption key is gone.** The encrypted files become permanently unreadable.

### 🔴 Unrestricted OS File Modification / Complete System Destruction

**Caused by:** `Token::ImpersonateTrustedInstaller` + writing to wrong system files

TrustedInstaller impersonation removes the last protection layer on OS files. Deleting or corrupting `ntdll.dll`, `kernel32.dll`, `winload.exe`, or any other file Windows needs to boot will result in a completely unbootable system. No error. No warning. No recovery without reinstall.

This is the nuclear option. It exists to demonstrate how Windows security works, not to be used carelessly.

### 🔴 Silent Privilege Escalation and Account Compromise

**Caused by:** `Token::StealFromProcess` + `Token::CreateProcessWithToken`

If used against your own PC inadvertently — for example in a test that targets the wrong PID — you can spawn processes running as SYSTEM with no UAC prompt and no warning. Processes running as SYSTEM can modify any file, any registry key, any security setting on the machine.

### 🟠 Antivirus Quarantine of Your Own Files

**Caused by:** Compiling any project that includes `WinPower.hpp` or `WinKernel.hpp`

Windows Defender and most third-party AV products use heuristic and behavioral detection. The moment your compiled binary calls `CreateRemoteThread`, `VirtualAllocEx`, or reads the PEB structure, it matches patterns associated with known malware families. Your binary will be quarantined. Your source files may be flagged. This can happen mid-build, which can corrupt your build output.

This is not a false positive in the traditional sense — these are genuinely the same patterns. The AV is working correctly. You need to add exclusions for your development directory.

### 🟠 Game Account Bans

**Caused by:** Running any binary that includes `WinKernel.hpp` or `Inject::` functions while a game with kernel anti-cheat is running

EasyAntiCheat, BattlEye, and Riot Vanguard scan for driver signatures, suspicious processes, and injection patterns. They do not care about your intent. If your anti-cheat test binary loads a kernel driver while Fortnite or Valorant is running, you may receive a permanent hardware ban.

### 🟠 UAC and Security Boundary Damage

**Caused by:** `Admin::DisableUAC()` — and then forgetting to re-enable it

UAC is an important security boundary that limits the blast radius of malware and compromised software. Disabling it means every process you run has implicit administrator rights. This takes effect after reboot and is easy to forget. If you browse the web, run untrusted software, or open a malicious file while UAC is disabled, **there is no sandboxing.** Malware runs with full system access immediately.

### 🟡 Unstable System / Deadlocked Windows

**Caused by:** `ProcessCtrl::Suspend` on a system process

Suspending `svchost.exe`, `lsass.exe`, `csrss.exe`, or similar processes that Windows depends on for basic operation can cause the system to become unresponsive. The mouse stops moving. The keyboard stops responding. The only recovery is a hard reset, which risks filesystem corruption on any files that were open and being written to.

---

The point of this section is not to make you afraid of the library. It is to make you **respect it.** These are real risks, they are avoidable, and the way you avoid them is the same way any professional avoids them: **test in a VM, take snapshots, understand what a function does before you call it.**

---

## The Honest Truth About This Library

WinUtils contains code that is functionally identical to techniques found in:

- Professional penetration testing frameworks (Metasploit, Cobalt Strike)
- Game anti-cheat systems (EasyAntiCheat, BattlEye, Vanguard)
- Malware and rootkits

**The difference between a security tool and malware is not the code. It is the intent and the authorization.**

`Inject::InjectDLL` is used by both anti-cheat systems (to inject their monitoring module) and cheaters (to inject their cheat module). `Token::StealFromProcess` is used by both penetration testers (to demonstrate privilege escalation) and attackers (to escalate privilege). `Memory::Write` is used by both game trainers you run on your own PC and by malware that modifies other people's software without their knowledge.

This library does not know which one you are. The disclaimer and this page are how the author documents intent and shifts legal responsibility to the user.



---

## Windows Privilege Hierarchy

It helps to understand exactly where each part of this library sits in the Windows privilege model:

```
Ring -2  SMM (System Management Mode)
         Firmware level — runs even when OS is powered off
         Completely outside scope of this library

Ring -1  Hypervisor (Hyper-V, VBS, Credential Guard)
         Above the OS — Windows doesn't fully control this level
         Completely outside scope of this library

Ring 0   Kernel Mode
         Your .sys driver via WinKernel.hpp
         Can do anything the OS can do
         Crashes here = immediate BSOD

─────────────────────────────────────────────── (usermode boundary)

Ring 3   TrustedInstaller          ← Token::GetTrustedInstallerToken()
         Owns core OS files in System32 and WinSxS
         Highest usermode privilege
         Even SYSTEM cannot modify TI-owned files without impersonating TI

         SYSTEM                    ← Token::StealFromProcessName("winlogon.exe")
         NT AUTHORITY\SYSTEM
         Can do almost anything in usermode
         Spawned by the OS for services and kernel callbacks

         Administrator (High IL)   ← Admin::ForceRunAsAdmin()
         Elevated user processes
         Can install software, modify most system settings

         Standard User (Medium IL) ← Most applications run here
         Limited system access
         Cannot modify system files or most registry keys

         Low Integrity             ← Browser sandboxes, some UWP apps
         Very limited access

         Untrusted                 ← Most restricted usermode level
```

This library covers **Ring 3 entirely** (Untrusted through TrustedInstaller)
and the **usermode side of Ring 0** via kernel driver communication in `WinKernel.hpp`.

The Ring -1 and Ring -2 levels are out of scope — they require firmware-level access
that is beyond what any Windows application can reach through normal means.


---

## A Note On TrustedInstaller

`Token::GetTrustedInstallerToken()`, `Token::ImpersonateTrustedInstaller()`, and related functions represent the highest privilege level achievable in Windows usermode. This warrants its own explanation.

### What TrustedInstaller Is

TrustedInstaller is not a user account. It is a Windows service (`TrustedInstaller.exe`) that owns the most sensitive files on the system — `C:\Windows\System32`, `C:\Windows\WinSxS`, and core OS components. Microsoft designed it as a security boundary that prevents even Administrator and SYSTEM from accidentally or maliciously modifying protected OS files. You can see it as the owner if you check the properties of files like `ntdll.dll` or `kernel32.dll`.

### Why This Code Exists

This is included as a **proof of concept** and an **educational demonstration** of how Windows privilege levels actually work. Specifically it demonstrates:

- That the Windows security model has layers beyond just "Administrator" and "SYSTEM"
- How service tokens work and why they are more powerful than user tokens in certain contexts
- Why TrustedInstaller ownership is meaningful as a protection mechanism
- How legitimate system tools (Windows Update, DISM, SFC) actually get write access to protected OS files — they use this exact mechanism

This is **not a vulnerability**. Everything this code does uses documented, public Win32 API calls. Microsoft is aware that SYSTEM-level processes can obtain the TrustedInstaller token — it is the intended design.

### Legitimate Uses

- **System repair tools** — replacing corrupt OS files that Windows cannot repair itself
- **OS modding and customization** — replacing system DLLs, patching binaries
- **Security research** — understanding Windows file protection mechanisms
- **Malware analysis** — understanding how malware achieves persistence in protected locations
- **Windows internals education** — this is exactly the kind of thing you learn in a Windows internals course

### The Risk

**This is the single most dangerous capability in the entire library.**

With TrustedInstaller impersonation you can write to, replace, or delete any file on the system. There are no more guardrails. Windows trusts TrustedInstaller completely.

Deleting `ntdll.dll` or `kernel32.dll` from System32 while impersonating TrustedInstaller will make Windows immediately and completely unbootable. There is no recovery short of a reinstall or restoring from a backup. The files cannot be recovered from the Recycle Bin. Windows cannot repair them with SFC because the SFC database may also be affected.

**Test this exclusively in a VM with a snapshot taken immediately before. Never on your main PC.**

---

---

## ✅ You Are Allowed To

- Use any part of this library on **systems you personally own**
- Use this library to build **Windows optimization tools, utilities, or applications**
- Use this library to build **anti-cheat or anti-tamper systems** for software you develop
- Use `WinPower.hpp` and `WinKernel.hpp` in a **VM or isolated lab environment** for learning and testing
- Use this library as part of a **penetration testing engagement** where you have a **signed, written scope-of-work agreement** that explicitly covers the target systems
- Use this library for **security research**, **malware analysis**, or **AV/EDR development** in controlled environments
- **Modify, redistribute, and build on this library** under the terms of the MIT License

---

## ❌ You Are Not Allowed To

- Use this library against **any system you do not own** and have not been explicitly authorized in writing to test
- Use this library to create **malware, ransomware, spyware, stalkerware**, or any software designed to harm, surveil, extort, or defraud
- Use `Admin::BypassUACComHijack`, `Inject::InjectDLL`, `Token::StealFromProcess`, or similar functions against systems or users **without their knowledge and consent**
- Use this library to **bypass security controls** on systems you are not authorized to modify
- Distribute this library **as part of a malicious payload**
- Violate the **Computer Fraud and Abuse Act (CFAA)** (United States)
- Violate the **Computer Misuse Act 1990** (United Kingdom)
- Violate the **EU Directive 2013/40/EU on Attacks Against Information Systems**
- Violate **equivalent computer crime law** in your jurisdiction

---

## ⚠️ For Penetration Testers

If you are a professional or hobbyist penetration tester, this library gives you a lot of power. With that comes specific obligations:

**Before using any `WinPower.hpp` or `WinKernel.hpp` function on a client system:**
- You must have a **signed Rules of Engagement (RoE) document** or equivalent written authorization
- You must confirm the target systems are **within scope**
- You must confirm you have permission to use **privilege escalation, injection, and memory access** techniques specifically — many RoE documents restrict these even on in-scope systems

**Functions with the highest risk of scope creep:**

| Function | Risk | Notes |
|----------|------|-------|
| `Inject::InjectDLL` | High | Will be logged by EDR, may crash target process |
| `Token::StealFromProcess` | High | SYSTEM-level access — verify this is in scope |
| `Admin::BypassUACComHijack` | High | Modifies HKCU registry — leaves artifacts |
| `Memory::Write` | High | Can crash or corrupt target process |
| `Inject::RemoteExecute` | Critical | Raw shellcode execution — treat like weaponized payload |
| `Driver::Load` | Critical | Can BSOD the system — only use on test machines |

**The author is not liable for penetration testing engagements that go out of scope, cause unintended damage, or result in legal action.**

---

## ⚠️ For Security Researchers & Malware Analysts

If you are analyzing malware behavior, building detection signatures, or researching Windows internals:

- This library is intentionally well-documented so the techniques are understood clearly
- **Use an isolated VM** — see the [VM Testing Guide](VM-Testing-Guide.md) for setup
- Snapshot before every test — kernel driver bugs can BSOD immediately and without warning
- The author supports responsible disclosure — if you find a genuine vulnerability in Windows using techniques from this library, please report it through the appropriate channel (Microsoft Security Response Center, etc.)

---

## ⚠️ For Game Developers Using the Anti-Cheat Features

If you are using `WinKernel.hpp` to build anti-cheat for your game:

- The same detection techniques in `AntiCheat::RunFullScan` are used by cheaters to detect and evade anti-cheat — publishing detailed bypass guides using this library's own documentation as a reference is not the intent
- Kernel driver anti-cheat requires a **signed driver** for distribution — test signing mode is for development only and should never be required by your end users
- Be aware that aggressive anti-cheat (ring-0 drivers running at all times) is controversial — balance protection with user trust

---

## The Bottom Line

> **If you have to ask whether what you're doing is authorized — it isn't. Stop.**

> **If you are not sure whether a system is in scope — it isn't. Stop.**

> **If someone asked you to run this on their computer and you are not sure they understand what it does — don't.**

The author publishes this library in good faith for legitimate use. The MIT License gives you freedom. That freedom comes with full personal responsibility for how you use it.

---

## No Warranty. No Liability.

```
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

This means: **if this library BSODs your computer, corrupts your data, gets you banned from a game, triggers an antivirus, causes a failed pen test, or results in legal action — that is entirely your responsibility.**

The author accepts zero liability for any of the above.

---

*[← Home](Home.md)*
