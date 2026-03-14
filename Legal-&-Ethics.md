<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Legal &amp; Ethics</h1>
<blockquote>
<p><strong>This page is not optional reading. If you use <code>WinPower.hpp</code> or <code>WinKernel.hpp</code>, you have agreed to everything on this page.</strong></p>
</blockquote>
<hr>
<h2>The Honest Truth About This Library</h2>
<p>WinUtils contains code that is functionally identical to techniques found in:</p>
<ul>
<li>Professional penetration testing frameworks (Metasploit, Cobalt Strike)</li>
<li>Game anti-cheat systems (EasyAntiCheat, BattlEye, Vanguard)</li>
<li>Malware and rootkits</li>
</ul>
<p><strong>The difference between a security tool and malware is not the code. It is the intent and the authorization.</strong></p>
<p><code>Inject::InjectDLL</code> is used by both anti-cheat systems (to inject their monitoring module) and cheaters (to inject their cheat module). <code>Token::StealFromProcess</code> is used by both penetration testers (to demonstrate privilege escalation) and attackers (to escalate privilege). <code>Memory::Write</code> is used by both game trainers you run on your own PC and by malware that modifies other people's software without their knowledge.</p>
<p>This library does not know which one you are. The disclaimer and this page are how the author documents intent and shifts legal responsibility to the user.</p>
<hr>
<h2>✅ You Are Allowed To</h2>
<ul>
<li>Use any part of this library on <strong>systems you personally own</strong></li>
<li>Use this library to build <strong>Windows optimization tools, utilities, or applications</strong></li>
<li>Use this library to build <strong>anti-cheat or anti-tamper systems</strong> for software you develop</li>
<li>Use <code>WinPower.hpp</code> and <code>WinKernel.hpp</code> in a <strong>VM or isolated lab environment</strong> for learning and testing</li>
<li>Use this library as part of a <strong>penetration testing engagement</strong> where you have a <strong>signed, written scope-of-work agreement</strong> that explicitly covers the target systems</li>
<li>Use this library for <strong>security research</strong>, <strong>malware analysis</strong>, or <strong>AV/EDR development</strong> in controlled environments</li>
<li><strong>Modify, redistribute, and build on this library</strong> under the terms of the MIT License</li>
</ul>
<hr>
<h2>❌ You Are Not Allowed To</h2>
<ul>
<li>Use this library against <strong>any system you do not own</strong> and have not been explicitly authorized in writing to test</li>
<li>Use this library to create <strong>malware, ransomware, spyware, stalkerware</strong>, or any software designed to harm, surveil, extort, or defraud</li>
<li>Use <code>Admin::BypassUACComHijack</code>, <code>Inject::InjectDLL</code>, <code>Token::StealFromProcess</code>, or similar functions against systems or users <strong>without their knowledge and consent</strong></li>
<li>Use this library to <strong>bypass security controls</strong> on systems you are not authorized to modify</li>
<li>Distribute this library <strong>as part of a malicious payload</strong></li>
<li>Violate the <strong>Computer Fraud and Abuse Act (CFAA)</strong> (United States)</li>
<li>Violate the <strong>Computer Misuse Act 1990</strong> (United Kingdom)</li>
<li>Violate the <strong>EU Directive 2013/40/EU on Attacks Against Information Systems</strong></li>
<li>Violate <strong>equivalent computer crime law</strong> in your jurisdiction</li>
</ul>
<hr>
<h2>⚠️ For Penetration Testers</h2>
<p>If you are a professional or hobbyist penetration tester, this library gives you a lot of power. With that comes specific obligations:</p>
<p><strong>Before using any <code>WinPower.hpp</code> or <code>WinKernel.hpp</code> function on a client system:</strong></p>
<ul>
<li>You must have a <strong>signed Rules of Engagement (RoE) document</strong> or equivalent written authorization</li>
<li>You must confirm the target systems are <strong>within scope</strong></li>
<li>You must confirm you have permission to use <strong>privilege escalation, injection, and memory access</strong> techniques specifically — many RoE documents restrict these even on in-scope systems</li>
</ul>
<p><strong>Functions with the highest risk of scope creep:</strong></p>

Function | Risk | Notes
-- | -- | --
Inject::InjectDLL | High | Will be logged by EDR, may crash target process
Token::StealFromProcess | High | SYSTEM-level access — verify this is in scope
Admin::BypassUACComHijack | High | Modifies HKCU registry — leaves artifacts
Memory::Write | High | Can crash or corrupt target process
Inject::RemoteExecute | Critical | Raw shellcode execution — treat like weaponized payload
Driver::Load | Critical | Can BSOD the system — only use on test machines


<p><strong>The author is not liable for penetration testing engagements that go out of scope, cause unintended damage, or result in legal action.</strong></p>
<hr>
<h2>⚠️ For Security Researchers &amp; Malware Analysts</h2>
<p>If you are analyzing malware behavior, building detection signatures, or researching Windows internals:</p>
<ul>
<li>This library is intentionally well-documented so the techniques are understood clearly</li>
<li><strong>Use an isolated VM</strong> — see the <a href="https://claude.ai/chat/VM-Testing-Guide.md">VM Testing Guide</a> for setup</li>
<li>Snapshot before every test — kernel driver bugs can BSOD immediately and without warning</li>
<li>The author supports responsible disclosure — if you find a genuine vulnerability in Windows using techniques from this library, please report it through the appropriate channel (Microsoft Security Response Center, etc.)</li>
</ul>
<hr>
<h2>⚠️ For Game Developers Using the Anti-Cheat Features</h2>
<p>If you are using <code>WinKernel.hpp</code> to build anti-cheat for your game:</p>
<ul>
<li>The same detection techniques in <code>AntiCheat::RunFullScan</code> are used by cheaters to detect and evade anti-cheat — publishing detailed bypass guides using this library's own documentation as a reference is not the intent</li>
<li>Kernel driver anti-cheat requires a <strong>signed driver</strong> for distribution — test signing mode is for development only and should never be required by your end users</li>
<li>Be aware that aggressive anti-cheat (ring-0 drivers running at all times) is controversial — balance protection with user trust</li>
</ul>
<hr>
<h2>The Bottom Line</h2>
<blockquote>
<p><strong>If you have to ask whether what you're doing is authorized — it isn't. Stop.</strong></p>
</blockquote>
<blockquote>
<p><strong>If you are not sure whether a system is in scope — it isn't. Stop.</strong></p>
</blockquote>
<blockquote>
<p><strong>If someone asked you to run this on their computer and you are not sure they understand what it does — don't.</strong></p>
</blockquote>
<p>The author publishes this library in good faith for legitimate use. The MIT License gives you freedom. That freedom comes with full personal responsibility for how you use it.</p>
<hr>
<h2>No Warranty. No Liability.</h2>
<pre><code>THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
</code></pre>
<p>This means: <strong>if this library BSODs your computer, corrupts your data, gets you banned from a game, triggers an antivirus, causes a failed pen test, or results in legal action — that is entirely your responsibility.</strong></p>
<p>The author accepts zero liability for any of the above.</p>
<hr>
<p><em><a href="https://claude.ai/chat/Home.md">← Home</a></em></p></body></html><!--EndFragment-->
</body>
</html># Legal & Ethics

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
- **Use an isolated VM** — see the [[VM Testing Guide](https://claude.ai/chat/VM-Testing-Guide.md)](VM-Testing-Guide.md) for setup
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

*[[← Home](https://claude.ai/chat/Home.md)](Home.md)*