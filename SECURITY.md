<div align="center">
  <img src="logo.png" alt="Linko Logo" width="120">
  <h1>Linko Security Policy</h1>
  <p>Responsible vulnerability disclosure, privacy architecture, and abuse prevention standards.</p>

  <img src="https://img.shields.io/badge/Security-Active-111111?style=for-the-badge" alt="Security Active">
  <img src="https://img.shields.io/badge/Retention-Zero_Media_Storage-000000?style=for-the-badge" alt="Zero Media Storage">
  <img src="https://img.shields.io/badge/Powered_by-MyanCode-000000?style=for-the-badge" alt="Powered by MyanCode">
</div>

---

<details open>
<summary><b>Click here for English Security Policy</b></summary>

<br>

### Supported Versions

Only the current live production build of **Linko (`@Linko4UBot`)** deployed by **MyanCode Inc.** receives security patches and infrastructure updates.

| Version | Status |
| :--- | :--- |
| Production (`main` / Live Bot) | Supported |
| Older snapshots / unofficial forks | Not Supported |

### Reporting a Vulnerability

**Do not disclose security vulnerabilities publicly** in GitHub Issues, Telegram groups, or social media.

To report a security issue privately:
1. Submit a confidential report via [myancode.com/contact-us](https://www.myancode.com/contact-us) with the subject prefix `[SECURITY - LINKO]`, or use the [Feedback Form](https://forms.gle/4u6R2iG8vFj5A7Q77) marked as **Security**.
2. Include a clear description of the vulnerability, reproduction steps, and potential impact.
3. Allow reasonable time for verification and remediation before any public disclosure.

**Response Targets:**
- **Acknowledgment:** Within **48 hours**
- **Triage & Assessment:** Within **5 business days**
- **Fix Deployment:** Prioritized immediately for critical and high-severity issues

### Built-In Security & Privacy Architecture
- **Zero-Retention Media Processing:** Downloaded audio, video, and temporary files are permanently purged from local storage immediately after delivery to Telegram.
- **SSRF & Network Protection:** Strict domain allowlisting and DNS resolution checks block private IPs, loopback interfaces, link-local addresses, and unauthorized file extensions.
- **Anti-Spam & Rate Limiting:** Automated per-user cooldowns, concurrency semaphores, and strike-based muting protect server stability.
- **AI Safety Guardrails:** Input validation, prompt-injection filters, and safety thresholds block malicious code generation, offensive hacking requests, and abusive content.
- **Secret Isolation:** All API tokens, failover secrets, and credentials are stored strictly in runtime environment variables and excluded from version control.

### Out of Scope
- Rate-limiting behavior or anti-spam cooldowns working as intended.
- Issues originating from third-party platforms (Telegram, YouTube, TikTok, Cloudflare, Google Gemini, Groq).
- Denial-of-Service (DoS/DDoS) testing, automated flooding, or social engineering against maintainers.

</details>

<details>
<summary><b>မြန်မာဘာသာဖြင့် လုံခြုံရေးမူဝါဒ ဖတ်ရန် နှိပ်ပါ</b></summary>

<br>

### လုံခြုံရေး ချို့ယွင်းချက်များ သတင်းပေးပို့ခြင်း

Linko (`@Linko4UBot`) တွင် လုံခြုံရေးဆိုင်ရာ အားနည်းချက်တစ်စုံတစ်ရာ တွေ့ရှိပါက GitHub Issues သို့မဟုတ် အများမြင်သာသော နေရာများတွင် **လုံးဝ မတင်ပါနှင့်**။

လုံခြုံစွာ သတင်းပေးပို့ရန်-
1. [myancode.com/contact-us](https://www.myancode.com/contact-us) မှတစ်ဆင့် `[SECURITY - LINKO]` ဟု ခေါင်းစဉ်တပ်၍ သီးသန့် ပေးပို့ပါ။
2. ချို့ယွင်းချက်၏ အသေးစိတ်အချက်အလက်နှင့် စမ်းသပ်ပုံအဆင့်ဆင့်ကို ရှင်းလင်းစွာ ထည့်သွင်းပေးပါ။
3. ပြင်ဆင်ပြီးစီးသည်အထိ အများသိအောင် မထုတ်ပြန်ဘဲ စောင့်ဆိုင်းပေးပါ။

### လုံခြုံရေးနှင့် ကိုယ်ရေးလုံခြုံမှု စံနှုန်းများ
- **ဖိုင်များ သိမ်းဆည်းမထားခြင်း (Zero-Retention):** ဒေါင်းလုဒ်လုပ်ပြီး Telegram သို့ ပို့ပြီးသည်နှင့် ဖိုင်အားလုံးကို ဆာဗာပေါ်မှ ချက်ချင်း ဖျက်ပစ်ပါသည်။
- **ကွန်ရက်ကာကွယ်မှု:** Private network နှင့် အန္တရာယ်ရှိသော လင့်ခ်များကို စစ်ဆေးပိတ်ပင်ထားပါသည်။
- **Spam ကာကွယ်မှု:** အလွန်အကျွံ Request ပို့ခြင်းနှင့် Bot ကို နှောင့်ယှက်ခြင်းများကို အလိုအလျောက် တားဆီးပေးပါသည်။

</details>

---

<div align="center">
  Developed and maintained by <a href="https://www.htetzawpaing.site">Htet Zaw Paing</a> • A product by <a href="https://www.myancode.com">MyanCode</a>
</div>
