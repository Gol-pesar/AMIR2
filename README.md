🌐 Worker Client - TCP over WebSocket Proxy

<div align="center">

🏳️ فارسی | 🇬🇧 English

https://img.shields.io/badge/Rust-1.70+-orange?style=for-the-badge&logo=rust
https://img.shields.io/badge/Cloudflare-Workers-F38020?style=for-the-badge&logo=cloudflare
https://img.shields.io/badge/License-MIT-blue?style=for-the-badge

یک پروکسی TCP سبک و سریع که ترافیک را از طریق Cloudflare Workers تونل می‌کند

A lightweight TCP proxy that tunnels traffic through Cloudflare Workers

</div>

---

🏳️ فارسی

📖 معرفی

Worker Client یک ابزار پروکسی است که دو بخش اصلی دارد:

1. سرور Cloudflare Worker (worker.js) - یک اسکریپت JavaScript که روی Cloudflare Workers اجرا می‌شود
2. کلاینت Rust (main.rs) - یک برنامه دسکتاپ که روی سیستم شما اجرا شده و یک پروکسی SOCKS5 محلی فراهم می‌کند

این پروژه به شما اجازه می‌دهد ترافیک TCP خود را از طریق زیرساخت Cloudflare عبور دهید. این کار باعث می‌شود اتصالات شما از فیلترینگ مبتنی بر IP مستقیم عبور کنند و از پایداری شبکه Cloudflare بهره‌مند شوند.

⚠️ توجه: این پروژه برای اهداف آموزشی و استفاده شخصی است. استفاده از آن باید مطابق با قوانین محلی و شرایط سرویس Cloudflare باشد.

---

🏗️ معماری پروژه

```
┌─────────────┐      SOCKS5       ┌──────────────┐     WebSocket     ┌──────────────────┐      TCP       ┌──────────┐
│ Application │ ───────────────►  │ Rust Client  │ ───────────────►  │ Cloudflare       │ ────────────►  │  Target  │
│  (Browser)  │  127.0.0.1:40446  │              │   wss:// (TLS)    │ Worker (worker.js)│   (direct)    │  Server  │
└─────────────┘                   └──────────────┘                   └──────────────────┘                └──────────┘
```

جریان داده

1. کلاینت Rust یک listener SOCKS5 محلی روی 127.0.0.1:40446 بالا می‌آورد.
2. برنامه‌ها (مرورگر، تلگرام، و...) درخواست‌هایشان را به این SOCKS5 می‌فرستند.
3. Rust درخواست را در یک پیام WebSocket بسته‌بندی می‌کند (Nonce تصادفی 16 بایتی + بدنه XOR شده).
4. Worker پیام را دریافت، رمزگشایی و به TCP مقصد وصل می‌شود.
5. پاسخ با HMAC-SHA256 تأیید می‌شود تا از صحت اتصال مطمئن شویم.
6. داده‌های بعدی با XOR استریم رمزنگاری می‌شوند.

ویژگی‌های کلیدی

ویژگی توضیح
🔐 رمزنگاری سبک XOR + HMAC-SHA256 برای تأیید دست‌دهی
🚀 WebSocket Pool استخر اتصال‌های آماده برای کاهش تأخیر
🌍 انتخاب جغرافیایی تشخیص کشور IPها و انتخاب دستی از لیست
📡 DoH داخلی resolve کردن دامنه PROXY_IP بدون DNS محلی
🔁 Fallback هوشمند اگر اتصال مستقیم شکست خورد، از PROXY_IP استفاده می‌شود
🧵 همزمانی (Race) چند اتصال همزمان و انتخاب سریع‌ترین
🎯 سازگاری IPv4/IPv6 پشتیبانی از هر دو پروتکل

---

📱 کلاینت اندروید

برای کاربران اندروید، یک کلاینت اختصاصی در دسترس است:

PVPN - Android Client

این اپلیکیشن اندروید به شما اجازه می‌دهد بدون نیاز به کامپیوتر، مستقیماً از گوشی خود به پروکسی متصل شوید. کافیست آخرین نسخه APK را از صفحه Releases دانلود و نصب کنید.

💡 نکته: برای استفاده از کلاینت اندروید، همچنان به یک Cloudflare Worker مستقر شده و SECRET یکسان نیاز دارید.

---

📁 ساختار فایل‌ها

```
worker_client/
├── Cargo.toml        # وابستگی‌های Rust
├── main.rs           # کلاینت SOCKS5 به WebSocket
└── worker.js         # کد Cloudflare Worker (سرور)
```

---

🛠️ نصب و راه‌اندازی

پیش‌نیازها

· Rust نسخه 1.70 یا بالاتر → نصب Rust
· حساب Cloudflare (رایگان) → ثبت‌نام

---

مرحله ۱: استقرار Cloudflare Worker

1. وارد Cloudflare Dashboard شوید.
2. به بخش Workers & Pages بروید.
3. روی Create Application → Create Worker کلیک کنید.
4. یک نام دلخواه بدهید و Deploy کنید.
5. روی Edit Code بزنید، محتوای فایل worker.js را جایگزین کنید و Deploy کنید.
6. به Settings → Variables بروید و متغیر محیطی زیر را اضافه کنید:
   · Name: SECRET
   · Value: یک رمز قوی (مثلاً my-super-secret-key-123)
   · سپس Encrypt را بزنید.

💡 نکته امنیتی: حتماً SECRET را تغییر دهید. مقدار پیش‌فرض 1234 فقط برای تست است.

---

مرحله ۲: پیکربندی کلاینت Rust

فایل main.rs را باز کرده و ثابت‌های بالای فایل را تنظیم کنید:

```rust
const SECRET: &str = "your-strong-secret";        // ← همان SECRET که در Worker تنظیم کردید
const WORKER_HOST: &str = "my-proxy.YOUR-SUBDOMAIN.workers.dev";  // ← آدرس Worker
const WORKER_URL: &str = "wss://my-proxy.YOUR-SUBDOMAIN.workers.dev/";
const DOMAIN: &str = "example.yourdomain.com";    // ← دامنه‌ای برای دریافت IPهای PROXY_IP
const LISTEN: &str = "127.0.0.1:40446";           // ← آدرس و پورت SOCKS5 محلی
const CLEAN_IP: &str = "";                         // ← IP کلین (اختیاری)
```

---

مرحله ۳: ساخت و اجرا

```bash
# ساخت نسخه release
cargo build --release

# اجرا
./target/release/worker_client
```

خروجی نمونه:

```
[*] Fetching IPs from example.yourdomain.com...
[*] Found 8 IPs. Detecting and grouping countries...

=== Grouped Countries ===
  1. Germany (DE) - 3 IPs: 1.2.3.4, 1.2.3.5, 1.2.3.6
  2. Netherlands (NL) - 2 IPs: 5.6.7.8, 5.6.7.9
  0. No PROXY_IP (direct worker dial)

Select a country number: 1
[+] Selected PROXY_IP: 1.2.3.4 (45.3 ms)

[*] SOCKS5 127.0.0.1:40446 -> my-proxy.workers.dev (secret=***, proxy_ip=1.2.3.4)
```

🎉 تمام شد! حالا SOCKS5 شما آماده است.

---

💻 نحوه استفاده

مرورگر (Firefox)

1. به Settings → Network Settings بروید.
2. Manual proxy configuration را انتخاب کنید.
3. SOCKS Host: 127.0.0.1، Port: 40446، SOCKS v5 را انتخاب کنید.
4. تیک "Proxy DNS when using SOCKS v5" را بزنید.

تلگرام

Settings → Advanced → Connection Type → Add Proxy → SOCKS5

· Server: 127.0.0.1
· Port: 40446

ابزارهای CLI

```bash
curl --socks5-hostname 127.0.0.1:40446 https://ifconfig.me
```

---

⚙️ نحوه عملکرد جزئیات فنی

پروتکل دست‌دهی (Handshake)

```
Client → Worker:  [16B Nonce][Encrypted Body]
                   │
                   └─► key = SECRET[i % len] XOR nonce[i]  (برای i=0..15)

Body (پس از رمزگشایی):
  [1B cmd=1][2B port][1B atype][addr][2B proxyLen][proxyip][payload]

Worker → Client:  [16B HMAC-SHA256(key, "OK")[0..16]] XOR key
```

انواع آدرس (atype)

کد نوع
1 IPv4 (4 بایت)
2 دامنه (1 بایت طول + رشته)
3 IPv6 (16 بایت)

استخر WebSocket

کلاینت ۴ اتصال WebSocket آماده نگه می‌دارد تا زمان دست‌دهی TLS و اتصال به Worker از مسیر بحرانی حذف شود. این کار تأخیر اولیه هر اتصال SOCKS5 را به شدت کاهش می‌دهد.

اتصال همزمان (Concurrent Dial)

در Worker، هنگام اتصال به مقصد یا PROXY_IP، از Promise.any استفاده می‌شود تا اولین اتصال موفق برنده شود.

مکانیزم PROXY_IP

اگر اتصال مستقیم Worker به مقصد شکست بخورد، Worker از یک IP واسط (PROXY_IP) استفاده می‌کند. این IP از منابع زیر به دست می‌آید:

1. رکورد TXT: مثل "1.2.3.4:443,5.6.7.8:443"
2. رکورد A/AAAA: خود دامنه به چند IP resolve می‌شود
3. چندین IP جداشده با کاما

---

🔧 عیب‌یابی

مشکل راه‌حل
connection refused در SOCKS5 مطمئن شوید کلاینت اجراست و پورت درست است
Worker handshake failed SECRET در Rust و Worker باید یکسان باشد
dial all failed CLEAN_IP را تنظیم کنید یا یک PROXY_IP انتخاب کنید
کندی در اتصال WS_POOL_SIZE را افزایش دهید یا CLEAN_IP را ست کنید

---

⚠️ سوالات متداول

<details>
<summary><b>آیا این ابزار رایگان است؟</b></summary>
بله. Cloudflare Workers دارای پلن رایگان با ۱۰۰هزار درخواست در روز است که برای استفاده شخصی کافی است.
</details>

<details>
<summary><b>آیا ترافیک رمزنگاری شده است؟</b></summary>
بله، لایه WebSocket روی TLS اجرا می‌شود (wss://). علاوه بر این، داده‌ها یک لایه XOR اضافه هم دارند.
</details>

<details>
<summary><b>تفاوت PROXY_IP و CLEAN_IP چیست؟</b></summary>
<ul>
<li><b>CLEAN_IP</b>: IP یا دامنه‌ای که <i>کلاینت</i> برای اتصال به Worker استفاده می‌کند.</li>
<li><b>PROXY_IP</b>: IP واسطی که <i>Worker</i> برای اتصال به مقصد نهایی استفاده می‌کند.</li>
</ul>
</details>

<details>
<summary><b>آیا روی موبایل کار می‌کند؟</b></summary>
بله! برای اندروید از <a href="https://github.com/Gol-pesar/PVPN/releases">PVPN Android Client</a> استفاده کنید.
</details>

---

📜 مجوز

این پروژه تحت مجوز MIT منتشر می‌شود.

---

<div align="center">

⭐ اگر این پروژه برایتان مفید بود، یک ستاره به آن بدهید! ⭐

</div>

---

🇬🇧 English Documentation

📖 Introduction

Worker Client is a proxy tool consisting of two main parts:

1. Cloudflare Worker Server (worker.js) - A JavaScript script running on Cloudflare Workers
2. Rust Client (main.rs) - A desktop application that provides a local SOCKS5 proxy

This project allows you to tunnel TCP traffic through Cloudflare's infrastructure. This helps your connections bypass direct IP-based filtering and benefits from Cloudflare's network stability.

⚠️ Note: This project is for educational and personal use. Usage must comply with local laws and Cloudflare's Terms of Service.

---

🏗️ Architecture

```
┌─────────────┐      SOCKS5       ┌──────────────┐     WebSocket     ┌──────────────────┐      TCP       ┌──────────┐
│ Application │ ───────────────►  │ Rust Client  │ ───────────────►  │ Cloudflare       │ ────────────►  │  Target  │
│  (Browser)  │  127.0.0.1:40446  │              │   wss:// (TLS)    │ Worker (worker.js)│   (direct)    │  Server  │
└─────────────┘                   └──────────────┘                   └──────────────────┘                └──────────┘
```

Data Flow

1. Rust Client starts a local SOCKS5 listener on 127.0.0.1:40446.
2. Applications (browser, Telegram, etc.) send their requests to this SOCKS5 proxy.
3. Rust packages the request into a WebSocket message (random 16-byte Nonce + XOR-encrypted body).
4. The Worker receives, decrypts, and connects to the target TCP destination.
5. The response is verified with HMAC-SHA256 to ensure connection integrity.
6. Subsequent data is encrypted with stream XOR.

Key Features

Feature Description
🔐 Lightweight Encryption XOR + HMAC-SHA256 for handshake verification
🚀 WebSocket Pool Pre-established connections to reduce latency
🌍 Geographic Selection Country detection and manual IP selection
📡 Internal DoH Resolve PROXY_IP domains without local DNS
🔁 Smart Fallback Uses PROXY_IP if direct connection fails
🧵 Concurrent Dial Multiple simultaneous connections, fastest wins
🎯 IPv4/IPv6 Support Compatible with both protocols

---

📱 Android Client

For Android users, a dedicated client is available:

PVPN - Android Client

This Android app allows you to connect directly from your phone without needing a computer. Simply download and install the latest APK from the Releases page.

💡 Note: To use the Android client, you still need a deployed Cloudflare Worker and matching SECRET.

---

📁 File Structure

```
worker_client/
├── Cargo.toml        # Rust dependencies
├── main.rs           # SOCKS5 to WebSocket client
└── worker.js         # Cloudflare Worker code (server)
```

---

🛠️ Installation & Setup

Prerequisites

· Rust 1.70+ → Install Rust
· Cloudflare Account (free) → Sign Up

---

Step 1: Deploy Cloudflare Worker

1. Go to Cloudflare Dashboard.
2. Navigate to Workers & Pages.
3. Click Create Application → Create Worker.
4. Give it a name and Deploy.
5. Click Edit Code, replace the content with worker.js, and Deploy.
6. Go to Settings → Variables and add:
   · Name: SECRET
   · Value: A strong password (e.g., my-super-secret-key-123)
   · Click Encrypt.

💡 Security Note: Always change SECRET. The default 1234 is for testing only.

---

Step 2: Configure Rust Client

Open main.rs and configure the constants at the top:

```rust
const SECRET: &str = "your-strong-secret";        // ← Same SECRET as Worker
const WORKER_HOST: &str = "my-proxy.YOUR-SUBDOMAIN.workers.dev";  // ← Worker address
const WORKER_URL: &str = "wss://my-proxy.YOUR-SUBDOMAIN.workers.dev/";
const DOMAIN: &str = "example.yourdomain.com";    // ← Domain for PROXY_IP IPs
const LISTEN: &str = "127.0.0.1:40446";           // ← Local SOCKS5 address
const CLEAN_IP: &str = "";                         // ← Clean IP (optional)
```

---

Step 3: Build & Run

```bash
# Build release version
cargo build --release

# Run
./target/release/worker_client
```

Sample output:

```
[*] Fetching IPs from example.yourdomain.com...
[*] Found 8 IPs. Detecting and grouping countries...

=== Grouped Countries ===
  1. Germany (DE) - 3 IPs: 1.2.3.4, 1.2.3.5, 1.2.3.6
  2. Netherlands (NL) - 2 IPs: 5.6.7.8, 5.6.7.9
  0. No PROXY_IP (direct worker dial)

Select a country number: 1
[+] Selected PROXY_IP: 1.2.3.4 (45.3 ms)

[*] SOCKS5 127.0.0.1:40446 -> my-proxy.workers.dev (secret=***, proxy_ip=1.2.3.4)
```

🎉 Done! Your SOCKS5 proxy is now ready.

---

💻 Usage

Browser (Firefox)

1. Go to Settings → Network Settings.
2. Select Manual proxy configuration.
3. SOCKS Host: 127.0.0.1, Port: 40446, select SOCKS v5.
4. Check "Proxy DNS when using SOCKS v5".

Telegram

Settings → Advanced → Connection Type → Add Proxy → SOCKS5

· Server: 127.0.0.1
· Port: 40446

CLI Tools

```bash
curl --socks5-hostname 127.0.0.1:40446 https://ifconfig.me
```

---

⚙️ Technical Details

Handshake Protocol

```
Client → Worker:  [16B Nonce][Encrypted Body]
                   │
                   └─► key = SECRET[i % len] XOR nonce[i]  (for i=0..15)

Body (after decryption):
  [1B cmd=1][2B port][1B atype][addr][2B proxyLen][proxyip][payload]

Worker → Client:  [16B HMAC-SHA256(key, "OK")[0..16]] XOR key
```

Address Types (atype)

Code Type
1 IPv4 (4 bytes)
2 Domain (1 byte length + string)
3 IPv6 (16 bytes)

WebSocket Pool

The client maintains 4 pre-established WebSocket connections to remove TLS handshake and Worker connection from the critical path. This significantly reduces the initial latency of each SOCKS5 connection.

Concurrent Dial

In the Worker, Promise.any is used when connecting to the target or PROXY_IP, so the first successful connection wins.

PROXY_IP Mechanism

If the Worker's direct connection to the target fails, it uses an intermediate IP (PROXY_IP). This IP comes from:

1. TXT records: e.g., "1.2.3.4:443,5.6.7.8:443"
2. A/AAAA records: The domain itself resolves to multiple IPs
3. Multiple comma-separated IPs

---

🔧 Troubleshooting

Issue Solution
connection refused on SOCKS5 Ensure the client is running and the port is correct
Worker handshake failed SECRET in Rust and Worker must match
dial all failed Set CLEAN_IP or select a PROXY_IP
Slow connections Increase WS_POOL_SIZE or set CLEAN_IP

---

⚠️ FAQ

<details>
<summary><b>Is this tool free?</b></summary>
Yes. Cloudflare Workers has a free tier with 100,000 requests/day, sufficient for personal use.
</details>

<details>
<summary><b>Is traffic encrypted?</b></summary>
Yes. The WebSocket layer runs over TLS (wss://). Additionally, data has an extra XOR encryption layer.
</details>

<details>
<summary><b>What's the difference between PROXY_IP and CLEAN_IP?</b></summary>
<ul>
<li><b>CLEAN_IP</b>: The IP/domain the <i>client</i> uses to connect to the Worker.</li>
<li><b>PROXY_IP</b>: The intermediate IP the <i>Worker</i> uses to connect to the final destination.</li>
</ul>
</details>

<details>
<summary><b>Does it work on mobile?</b></summary>
Yes! For Android, use the <a href="https://github.com/Gol-pesar/PVPN/releases">PVPN Android Client</a>.
</details>

---

📜 License

This project is released under the MIT License.

---

<div align="center">

⭐ If this project helped you, please give it a star! ⭐

Made with ❤️ and ☕

</div>
