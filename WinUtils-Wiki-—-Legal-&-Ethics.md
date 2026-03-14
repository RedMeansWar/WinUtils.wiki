> **This page is not optional reading. If you use `WinPower.hpp` or `WinKernel.hpp`, you have agreed to everything on this page.**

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
