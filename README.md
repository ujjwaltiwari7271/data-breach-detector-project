# 🛡 LinkShield — Fake Link Detector with Dark Web Breach Intelligence
### B.Sc. IT / Computer Science — Final Year Project

---

## 📁 Project Structure

```
LinkShield/
├── index.html          → Main HTML (all 3 sections: Scanner, Breach, About)
├── css/
│   └── style.css       → Complete cyberpunk dark theme styling
├── js/
│   ├── scanner.js      → 15+ URL threat detection engine + risk scoring
│   ├── breach.js       → Dark Web breach intelligence (HIBP API + offline DB)
│   └── ui.js           → Navigation, animations, UI utilities
└── README.md           → This file
```

---

## 🚀 How to Run

**Option 1 — Direct Browser (Easiest)**
1. Download / unzip all files
2. Double-click `index.html`
3. Opens in any modern browser — no server needed!

**Option 2 — Live Server (Recommended for development)**
```bash
# Using Python
python -m http.server 8080

# Using Node.js
npx serve .
```
Then open: `http://localhost:8080`

---

## ⚙️ Features

### 🔍 URL Scanner (15+ Checks)
| # | Check | Description |
|---|-------|-------------|
| 1 | HTTPS Protocol | Checks for secure connection |
| 2 | IP-Based URL | Flags IP addresses used as domains |
| 3 | URL Length | Detects abnormally long URLs |
| 4 | Suspicious Keywords | login, verify, free, winner, etc. |
| 5 | Suspicious TLD | .tk, .ml, .xyz, .gq, etc. |
| 6 | Special Character Abuse | @ symbols, excessive dots/hyphens |
| 7 | Redirect Patterns | Embedded redirect params |
| 8 | Brand Impersonation | PayPal, Apple, SBI, HDFC fakes |
| 9 | Domain Length | Unusually long domain names |
| 10 | Subdomain Count | Too many subdomains |
| 11 | Non-Standard Port | Unusual port numbers |
| 12 | Path Depth | Deeply nested URL paths |
| 13 | Suspicious Query Params | token, session, pass in URL |
| 14 | Hex / URL Encoding | Obfuscated characters |
| 15 | Known Safe Domain | Whitelist of trusted domains |

### 🌑 Dark Web Breach Intelligence
- Powered by **HaveIBeenPwned API v3**
- Offline demo database with 12+ major breaches
- Shows: breach date, accounts affected, data types exposed
- Domains: adobe.com, yahoo.com, linkedin.com, facebook.com, twitter.com, etc.

---

## 🔧 Technology Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Structure and semantic markup |
| CSS3 | Cyberpunk dark theme, animations, responsive design |
| JavaScript (ES6+) | URL analysis, risk scoring, UI interactions |
| Regular Expressions | Pattern matching for threat detection |
| HaveIBeenPwned API | Real-time Dark Web breach data |
| Fetch API | Async HTTP requests to HIBP |

---

## 💡 Test URLs

**Safe:**
- `https://google.com`
- `https://github.com`

**Suspicious:**
- `https://paypal-login.online/account`
- `https://amazon-deals.top/free`

**Dangerous:**
- `http://free-iphone-winner.tk`
- `http://192.168.1.1/bank-login`
- `http://paypal-secure-verify.gq@evil.com`

---

## 📚 References

1. HaveIBeenPwned API v3 — https://haveibeenpwned.com/API/v3
2. OWASP Phishing Prevention — https://owasp.org/www-community/
3. Google Safe Browsing — https://developers.google.com/safe-browsing
4. MDN Web Docs — https://developer.mozilla.org
5. VirusTotal — https://www.virustotal.com
6. CISA Cybersecurity — https://www.cisa.gov

---

*Built for B.Sc. IT/CS Final Year Project — Cybersecurity Awareness Tool*
