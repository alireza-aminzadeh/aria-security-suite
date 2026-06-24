<p align="center">
  <a href="https://ariacoder.ir/aria-security-suite-wordpress/">
    <img src="aria-security-suite.png" alt="Aria Security Suite — Enterprise-grade security for WordPress" width="100%">
  </a>
</p>

<h1 align="center">Aria Security Suite</h1>

<p align="center">
  <strong>Enterprise-grade security for WordPress.</strong><br>
  Protect your site like an enterprise — without the performance penalty.
</p>

<p align="center">
  <a href="https://wordpress.org/plugins/aria-security-suite/"><img src="https://img.shields.io/wordpress/plugin/v/aria-security-suite?style=for-the-badge&logo=wordpress&logoColor=white" alt="WordPress Plugin"></a>
  <a href="https://wordpress.org/plugins/aria-security-suite/"><img src="https://img.shields.io/wordpress/plugin/dt/aria-security-suite?style=for-the-badge&logo=wordpress&logoColor=white" alt="Downloads"></a>
  <a href="https://www.gnu.org/licenses/gpl-2.0.html"><img src="https://img.shields.io/badge/License-GPL%20v2%2B-blue?style=for-the-badge" alt="License GPL v2+"></a>
  <a href="https://www.php.net/"><img src="https://img.shields.io/badge/PHP-%3E%3D7.4-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP 7.4+"></a>
  <a href="https://wordpress.org/"><img src="https://img.shields.io/badge/WordPress-6.2%2B-21759B?style=for-the-badge&logo=wordpress&logoColor=white" alt="WordPress 6.2+"></a>
</p>

<p align="center">
  <a href="https://ariacoder.ir/aria-security-suite-wordpress/">Website</a> ·
  <a href="https://wordpress.org/plugins/aria-security-suite/">WordPress.org</a> ·
  <a href="https://github.com/alireza-aminzadeh/aria-security-suite/issues">Issues</a> ·
  <a href="#فارسی">فارسی</a>
</p>

---

## At a Glance

| | |
|---|---|
| **Version** | `1.2.5` |
| **Requires** | WordPress 6.2+ · PHP 7.4+ · `openssl` |
| **License** | [GPL-2.0-or-later](https://www.gnu.org/licenses/gpl-2.0.html) |
| **Author** | [Alireza Aminazdeh](https://github.com/alireza-aminzadeh) |
| **Website** | [ariacoder.ir](https://ariacoder.ir/) |
| **Plugin Directory** | [wordpress.org/plugins/aria-security-suite](https://wordpress.org/plugins/aria-security-suite/) |

### Why Aria?

| Pillar | What it means |
|--------|---------------|
| 🛡️ **All-in-One Protection** | Firewall, login hardening, malware scanning, honeypots, sessions & live traffic — one plugin |
| 🔒 **Privacy First** | No outbound calls until you configure and enable each feature |
| ⚡ **Zero Performance Penalty** | Heavy scans & log sync run in the background via WP-Cron / Action Scheduler |
| `</>` **Developer Friendly** | PSR-4 modules, REST API, HMAC-signed client, GPL-licensed |
| ✅ **WordPress Ready** | Tested up to WordPress 6.7 |

---

## Architecture

```mermaid
flowchart TB
    subgraph Request["Incoming HTTP Request"]
        R[Visitor / Bot]
    end

    subgraph Edge["Edge & Network Layer"]
        CF[Cloudflare Sync]
        GEO[Geo-Blocking]
        UA[User-Agent Filter]
        WAF[Local WAF]
    end

    subgraph Auth["Authentication Layer"]
        HL[Hide Login]
        BF[Brute-Force Protection]
        TFA[2FA · Magic Link]
        SES[Session Manager]
    end

    subgraph Detect["Detection Layer"]
        HP[Honeypots]
        MAL[Malware Scanner]
        FIM[File Integrity]
        BEH[Behavioral Analysis]
    end

    subgraph Observe["Monitoring & Alerts"]
        TRF[Live Traffic Monitor]
        SQL[SQL Query Analyzer]
        WH[Slack · Telegram · Webhooks]
        API[Enterprise API*]
    end

    R --> WAF --> GEO --> UA
    WAF --> HL --> BF
    BF --> HP --> MAL
    MAL --> TRF
    TRF --> WH
    TRF -.-> API
    WAF -.-> CF

    style API stroke-dasharray: 5 5
```

> `*` Enterprise API, Cloudflare, geo lookups, vulnerability scanning, and webhooks are **opt-in only**.

---

## Security Dashboard Preview

The admin **Security Overview** gives you real-time posture at a glance:

| Metric | Example | Description |
|--------|---------|-------------|
| **Security Score** | `92 / 100` · Grade **A** | Analyzes enabled protections & misconfigurations |
| **Threats Blocked (24h)** | `342` (+28% vs yesterday) | Aggregate of all defense layers |
| ↳ Firewall Blocks | `210` | WAF & rule-based blocks |
| ↳ Login Attacks | `86` | Brute-force & credential stuffing |
| ↳ Honeypot Traps | `46` | Bot & spam traps triggered |
| **Active Sessions** | `3` (2 trusted · 1 other) | Remote session control |

**Live Traffic Monitor** — Wordfence-style real-time log:

| Time | IP | Method | Path | Status | Country |
|------|-----|--------|------|--------|---------|
| 14:32:01 | `203.0.113.42` | GET | `/` | 200 | US |
| 14:32:05 | `198.51.100.7` | POST | `/wp-login.php` | 403 | RU |
| 14:32:11 | `192.0.2.15` | GET | `/xmlrpc.php` | 404 | DE |

---

## Feature Matrix

| Module | Feature | Standalone | Cloud API* |
|--------|---------|:----------:|:----------:|
| **Firewall** | Local WAF rules | ✅ | ✅ offload |
| | Cloudflare IP ban sync | ✅ | — |
| | Geo-blocking (24h cache) | ✅ | — |
| | PHP execution blocker (uploads) | ✅ | — |
| | User-Agent filtering | ✅ | — |
| | XML-RPC control | ✅ | — |
| **Login** | Hide login page | ✅ | — |
| | Passwordless (magic link) | ✅ | — |
| | Two-Factor Authentication | ✅ | ✅ |
| | Session manager | ✅ | — |
| | Device fingerprinting | ✅ | — |
| | Brute-force protection | ✅ | — |
| **Scanners** | Heuristic malware scanner | ✅ | — |
| | File integrity monitor | ✅ | — |
| | Hash scanner | ✅ | ✅ |
| | Vulnerability scanner | — | ✅ opt-in |
| **IDS** | Invisible honeypots | ✅ | — |
| | Behavioral analysis | ✅ | — |
| | Global ban sync | — | ✅ |
| **Monitoring** | Live traffic monitor | ✅ | — |
| | SQL query analyzer | ✅ | — |
| | Log rotation | ✅ | — |
| | Webhooks (Slack / Telegram) | ✅ | — |
| | Central reporting | — | ✅ |
| **Hardening** | Security headers (CSP, HSTS, XFO) | ✅ | — |
| | Crypto vault for secrets | ✅ | — |
| | Table prefix advisor | ✅ | — |

> `*` Optional Enterprise Security API — HMAC-SHA256 signed requests. Disabled by default.

---

## Admin Menu

| Section | Capabilities |
|---------|-------------|
| **Dashboard** | Security score, threat overview, connection status |
| **Firewall** | WAF rules, Cloudflare, geo-blocking, fail modes |
| **Login Security** | Hide login, 2FA, magic link, sessions, XML-RPC |
| **Scanners** | Malware scan, integrity, hash & vulnerability checks |
| **Honeypots** | Registration, comments, login, Contact Form 7 traps |
| **Traffic Monitor** | Real-time request log with IP, path, status, UA |
| **Sessions** | Active devices, trusted fingerprint, remote kill |
| **Logs & Alerts** | SQL analyzer, retention, Slack / Telegram / webhooks |
| **Settings** | Presets, hardening, performance, headers |
| **API & Connection** | Base URL, Site ID, Secret Key, health test |
| **Tools** | MU-loader helper, diagnostics |
| **Help** | Setup reference & documentation |

---

## Onboarding Wizard

Three presets — configured in seconds via AJAX modal:

| Preset | Best for | Enables |
|--------|----------|---------|
| **Basic** | Blogs & small sites | Hide login, brute-force, headers |
| **Medium** | Business sites | + honeypots, malware scan, traffic log |
| **Strict** | High-security | + geo-blocking, PHP blocker, full WAF |

---

## Installation

### From WordPress.org (recommended)

1. **Plugins → Add New** → search **Aria Security Suite**
2. **Install** → **Activate**
3. Complete the **3-step Onboarding Wizard**

### From GitHub

```bash
cd wp-content/plugins
git clone https://github.com/alireza-aminzadeh/aria-security-suite.git
cd aria-security-suite
# PSR-4 fallback autoloader is built-in; composer is optional:
composer install --no-dev
```

Activate under **Plugins** and run the onboarding wizard.

### MU-Plugin early load (optional)

```bash
cp extras/aria-security-suite-mu-loader.php ../mu-plugins/
```

Loads protection before regular plugins. Do **not** double-activate.

### Action Scheduler (recommended)

```bash
composer require woocommerce/action-scheduler
```

More reliable background jobs than WP-Cron alone.

---

## Enterprise API (HMAC-SHA256)

All API requests are cryptographically signed:

```text
signing_input = "{timestamp}\n{METHOD}\n{path}\n{body_sha256_hex}"
X-Signature   = hex( HMAC-SHA256(site_secret, signing_input) )
```

Full specification: [`openapi/openapi.yaml`](openapi/openapi.yaml)

---

## Privacy & External Services

| Service | Trigger | Data sent | Default |
|---------|---------|-----------|---------|
| Enterprise API | Credentials saved + feature on | Request metadata, events, hashes | **Off** |
| Cloudflare | Integration enabled + IP ban | Blocked IP addresses | **Off** |
| ip-api.com | Geo-blocking enabled | Visitor IP (cached 24h) | **Off** |
| Webhooks | URL configured + event | Alert JSON payload | **Off** |

**Nothing is sent by default.** See [readme.txt](readme.txt) for the full WordPress.org disclosure.

---

## Project Structure

```
aria-security-suite/
├── aria-security-suite.php    # Bootstrap
├── aria-security-suite.png    # Banner & branding
├── src/                       # PSR-4 modules
│   ├── Admin/                 # UI, REST, wizard, security score
│   ├── Api/                   # HMAC client & signer
│   ├── Auth/                  # Login, 2FA, sessions
│   ├── Firewall/              # WAF, geo, Cloudflare
│   ├── Integrity/             # Scanners, file monitor
│   ├── Ids/                   # Brute-force, XML-RPC
│   ├── Honeypot/              # Form & login traps
│   ├── Logging/               # Traffic, remote logs
│   └── ...
├── assets/                    # Admin & frontend CSS/JS
├── extras/                    # MU-loader helper
└── openapi/                   # API specification
```

---

## Development

```bash
composer install          # dev dependencies (PHPCS)
vendor/bin/phpcs          # coding standards
wp plugin check aria-security-suite   # WordPress.org Plugin Check
```

---

## Changelog

| Version | Highlights |
|---------|------------|
| **1.2.5** | Initial WordPress.org release · tested up to WP 6.7 |
| 1.2.4 | Tested up to WordPress 6.7 |
| 1.2.3 | Privacy fixes, Plugin Check compliance, external services docs |
| 1.2.0 | Live traffic, security score, onboarding wizard, hide login |
| 1.1.0 | Enterprise API client, WAF offload, HMAC signing |

Full changelog: [readme.txt](readme.txt)

---

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/alireza-aminzadeh/aria-security-suite).

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes
4. Push and open a Pull Request

---

## License

**GNU General Public License v2.0 or later** — see [LICENSE](https://www.gnu.org/licenses/gpl-2.0.html).

---

<br>

<p align="center">
  <img src="aria-security-suite.png" alt="Aria Security Suite Banner" width="600">
</p>

<h1 align="center">Aria Security Suite — راهنمای فارسی</h1>

<p align="center">
  <strong>امنیت سطح سازمانی برای وردپرس</strong><br>
  سایت خود را مثل یک سازمان بزرگ محافظت کنید — بدون افت سرعت.
</p>

<p align="center">
  <a href="https://ariacoder.ir/">وب‌سایت</a> ·
  <a href="https://wordpress.org/plugins/aria-security-suite/">مخزن وردپرس</a> ·
  <a href="https://github.com/alireza-aminzadeh/aria-security-suite">گیت‌هاب</a>
</p>

---

## معرفی کوتاه

| | |
|---|---|
| **نسخه** | `۱.۲.۵` |
| **نیازمندی** | وردپرس ۶.۲+ · PHP ۷.۴+ · افزونه `openssl` |
| **مجوز** | GPL-2.0-or-later |
| **توسعه‌دهنده** | [علیرضا امین‌زاده](https://github.com/alireza-aminzadeh) |
| **وب‌سایت** | [ariacoder.ir](https://ariacoder.ir/) |
| **مخزن وردپرس** | [wordpress.org/plugins/aria-security-suite](https://wordpress.org/plugins/aria-security-suite/) |

**Aria Security Suite** یک پلاگین امنیتی **کامل و ماژولار** برای وردپرس است. فایروال، سخت‌سازی ورود، اسکن بدافزار، هانی‌پات، مدیریت نشست و مانیتورینگ زنده ترافیک — همه از یک داشبورد زیبا با **نمره امنیتی لحظه‌ای (A تا F)**.

برخلاف پلاگین‌هایی که به‌صورت پیش‌فرض داده ارسال می‌کنند، آریا **حریم‌خصوصی‌محور** است: API ابری، کلودفلر، جستجوی جغرافیایی، اسکن آسیب‌پذیری و وب‌هوک‌ها **تا زمانی که خودتان فعال نکنید، خاموش می‌مانند**.

---

## چهار اصل کلیدی

| اصل | توضیح |
|-----|-------|
| 🛡️ **حفاظت همه‌جانبه** | فایروال، ورود، اسکنر، هانی‌پات، نشست و ترافیک — در یک پلاگین |
| 🔒 **حریم خصوصی** | هیچ تماس خروجی تا زمانی که هر قابلیت را پیکربندی و فعال نکنید |
| ⚡ **بدون افت سرعت** | اسکن‌ها و همگام‌سازی لاگ در پس‌زمینه (WP-Cron / Action Scheduler) |
| `</>` **دوست‌دار توسعه‌دهنده** | معماری PSR-4، REST API، امضای HMAC-SHA256، مجوز GPL |

---

## معماری امنیتی

```mermaid
flowchart LR
    A[درخواست HTTP] --> B[فایروال WAF]
    B --> C[مسدودسازی جغرافیایی]
    C --> D[فیلتر User-Agent]
    D --> E[احراز هویت و ورود]
    E --> F[هانی‌پات و اسکنر]
    F --> G[مانیتورینگ ترافیک]
    G --> H[هشدار و وب‌هوک]

    B -.-> I[کلودفلر]
    G -.-> J[API سازمانی]
```

---

## داشبورد امنیتی

| شاخص | نمونه | توضیح |
|------|-------|-------|
| **نمره امنیت** | `۹۲ از ۱۰۰` · درجه **A** | تحلیل تنظیمات فعال و نقاط ضعف |
| **تهدیدات مسدود (۲۴ ساعت)** | `۳۴۲` | مجموع تمام لایه‌های دفاعی |
| ↳ بلاک فایروال | `۲۱۰` | قوانین WAF |
| ↳ حملات ورود | `۸۶` | Brute-Force |
| ↳ تله هانی‌پات | `۴۶` | ربات و اسپم |
| **نشست‌های فعال** | `۳` | کنترل از راه دور دستگاه‌ها |

---

## جدول امکانات

| ماژول | قابلیت | مستقل | API ابری* |
|-------|--------|:-----:|:---------:|
| **فایروال** | WAF محلی | ✅ | ✅ |
| | همگام‌سازی IP با کلودفلر | ✅ | — |
| | مسدودسازی جغرافیایی | ✅ | — |
| | مسدودسازی PHP در uploads | ✅ | — |
| **ورود** | مخفی‌سازی wp-login | ✅ | — |
| | ورود با لینک جادویی | ✅ | — |
| | ورود دو مرحله‌ای (2FA) | ✅ | ✅ |
| | مدیریت نشست‌ها | ✅ | — |
| | محافظت Brute-Force | ✅ | — |
| **اسکنر** | اسکن بدافزار Heuristic | ✅ | — |
| | مانیتور یکپارچگی فایل | ✅ | — |
| | اسکنر هش | ✅ | ✅ |
| | اسکنر آسیب‌پذیری | — | ✅ opt-in |
| **IDS** | هانی‌پات نامرئی | ✅ | — |
| | تحلیل رفتاری | ✅ | — |
| **مانیتورینگ** | ترافیک زنده | ✅ | — |
| | تحلیلگر SQL | ✅ | — |
| | وب‌هوک (Slack / تلگرام) | ✅ | — |
| **سخت‌سازی** | هدرهای امنیتی (CSP, HSTS) | ✅ | — |
| | Crypto Vault | ✅ | — |

> `*` API سازمانی اختیاری — امضای HMAC-SHA256. پیش‌فرض: **خاموش**

---

## نصب

### از مخزن وردپرس

۱. **افزونه‌ها → افزودن** → جستجوی «Aria Security Suite»  
۲. نصب و فعال‌سازی  
۳. تکمیل **ویزارد ۳ مرحله‌ای**

### از گیت‌هاب

```bash
cd wp-content/plugins
git clone https://github.com/alireza-aminzadeh/aria-security-suite.git
cd aria-security-suite
composer install --no-dev
```

### بارگذاری زودهنگام (MU-Plugin)

```bash
cp extras/aria-security-suite-mu-loader.php ../mu-plugins/
```

---

## حریم خصوصی

| سرویس | زمان فعال‌سازی | داده ارسالی | پیش‌فرض |
|-------|----------------|-------------|---------|
| API سازمانی | پس از ذخیره کلیدها | متادیتا، رویدادها، هش | **خاموش** |
| کلودفلر | پس از فعال‌سازی + بن IP | آدرس IP مسدود | **خاموش** |
| ip-api.com | مسدودسازی جغرافیایی | IP بازدیدکننده (کش ۲۴س) | **خاموش** |
| وب‌هوک | پس از تنظیم URL | JSON هشدار | **خاموش** |

---

## مشارکت

ایشو و Pull Request در [گیت‌هاب](https://github.com/alireza-aminzadeh/aria-security-suite) خوش‌آمد است.

---

## مجوز

**GNU General Public License v2.0 or later**

**توسعه‌دهنده:** [علیرضا امین‌زاده](https://github.com/alireza-aminzadeh) · [syeedalireza](https://profiles.wordpress.org/syeedalireza/)  
**وب‌سایت:** [ariacoder.ir](https://ariacoder.ir/) · [aryait.net](https://aryait.net/)
