حق با شماست، عذرخواهی می‌کنم. کد HTML و Markdownها در هم تداخل پیدا کرده بودند
<div dir="rtl">

<div align="center">

# ⚡ Worker Proxy Client & Cloudflare Edge Relay

**[🌐 English Version](#english-version)**

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,cloudflare,linux,androidstudio,git" alt="Tech Stack Icons" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-tokio%20%2B%20rustls-dea584?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Edge-Cloudflare%20Workers-f38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Protocol-SOCKS5%20%2F%20WSS-00ADD8?style=for-the-badge" alt="SOCKS5 & WSS" />
  <img src="https://img.shields.io/badge/Security-Nonce%20XOR%20%2B%20HMAC--SHA256-2ea44f?style=for-the-badge" alt="Security" />
  <a href="https://github.com/Gol-pesar/PVPN/releases">
    <img src="https://img.shields.io/badge/Android-PVPN%20Releases-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android Client" />
  </a>
</p>

</div>

> 📱 **کلاینت اندروید:** نسخه اندروید این برنامه را می‌توانید از مخزن رسمی [Gol-pesar/PVPN Releases](https://github.com/Gol-pesar/PVPN/releases) دریافت کنید.

پروژه‌ای سبک، ماژولار و پرسرعت شامل یک **کلاینت SOCKS5 نوشته شده با Rust (`worker_client`)** و یک **رله لبه روی Cloudflare Workers (`worker.js`)** که ترافیک را از طریق WebSocket امن (`wss://`) همراه با رمزنگاری XOR مبتنی بر Nonce و احراز هویت `HMAC-SHA256` منتقل می‌کند. این کلاینت به‌صورت خودکار IPهای یک دامنه را از طریق DoH استخراج می‌کند، آن‌ها را بر اساس کشور گروه‌بندی می‌کند، پینگ TCP روی پورت `443` می‌گیرد و پس از انتخاب `PROXY_IP`، یک سرور SOCKS5 محلی روی `127.0.0.1:40446` راه‌اندازی می‌کند.

---

## ✨ ویژگی‌های کلیدی

| قابلیت | توضیح فنی | ابزار / منبع استفاده شده |
| :--- | :--- | :--- |
| 🌐 **دریافت خودکار IP** | دریافت رکوردهای `A` از DoH با fallback به DNS سیستم | Cloudflare DNS & Google DNS |
| 🗺️ **گروه‌بندی کشورها** | تشخیص `country_code` و نام کشور هر IP و مرتب‌سازی بر اساس تعداد | `api.ip.sb/geoip` |
| 📡 **تست پینگ TCP** | سنجش تاخیر اتصال روی پورت `443` با timeout قابل تنظیم | `tokio::net::TcpStream` |
| 🏊 **Pool آماده WebSocket** | نگهداری چند اتصال آماده (`WS_POOL_SIZE = 4`) برای کاهش تاخیر اولیه | `tokio::sync::mpsc` + `tokio-tungstenite` |
| 🔐 **رمزنگاری و تایید دست‌دهی** | کلید `16-byte` مشتق‌شده از `SECRET ^ nonce` + رمزنگاری XOR + تایید `HMAC-SHA256` | `hmac`, `sha2`, `WebCrypto` |
| 🔀 **مسیردهی هوشمند در Worker** | پشتیبانی از `proxyip`، حل رکوردهای `TXT`/`A`/`AAAA` با کش DoH و fallback مستقیم | `cloudflare:sockets` |

---

## 🏗️ معماری و جریان عملکرد

```text
[ Local App (SOCKS5) ]
         │  127.0.0.1:40446
         ▼
[ Rust Client (worker_client) ]
  ├─ DoH (Cloudflare / Google) ──► استخراج IPهای دامنه
  ├─ api.ip.sb/geoip ──────────► گروه‌بندی کشورها
  ├─ TCP Probe (:443) ─────────► مرتب‌سازی بر اساس پینگ و انتخاب PROXY_IP
  ├─ WS Pool (chat.v2) ────────► ساخت nonce (16B) + کلید XOR + ارسال Init Frame
  └─ Chunk Relay (64KB) ───────► انتقال دوطرفه رمزنگاری‌شده
         │  wss:// (TLS via rustls)
         ▼
[ Cloudflare Worker (worker.js) ]
  ├─ رمزگشایی Init & تایید HMAC-SHA256("OK")
  ├─ حل آدرس (TXT / A / AAAA + DoH Cache) و Dial هم‌زمان
  └─ اتصال خروجی از طریق cloudflare:sockets
```

1. آماده‌سازی و انتخاب PROXY_IP در کلاینت Rust:
   · کلاینت ابتدا IPهای دامنه هدف (DOMAIN) را از DoH می‌گیرد و با api.ip.sb/geoip بر اساس کشور دسته‌بندی می‌کند.
   · پس از انتخاب کشور توسط کاربر، پینگ TCP روی پورت 443 اجرا می‌شود تا بهترین IP انتخاب شود (یا عدد 0 برای اتصال بدون PROXY_IP).
   · سپس سرور SOCKS5 روی 127.0.0.1:40446 فعال شده و یک Pool از اتصالات WebSocket با ساب‌پروتکل chat.v2 آماده می‌شود.
2. دست‌دهی (Handshake) و انتقال داده:
   · پس از دریافت درخواست SOCKS5 (IPv4، Domain یا IPv6 و port)، کلاینت یک nonce تصادفی 16-byte می‌سازد و کلید 16-byte را با XOR بین SECRET و nonce تولید می‌کند.
   · فریم اولیه شامل cmd، port، نوع آدرس، آدرس مقصد، proxyip و payload پس از XOR شدن همراه با nonce ارسال می‌شود.
   · Worker پس از رمزگشایی و برقراری اتصال TCP به مقصد یا proxyip، 16 بایت ابتدایی HMAC-SHA256(key, "OK") را پس از XOR بازمی‌گرداند.
   · پس از تایید، انتقال دوطرفه داده‌ها به‌صورت chunkهای 64KB انجام می‌شود.

---

🚀 راه‌اندازی و استفاده

۱. استقرار روی Cloudflare Workers

1. در داشبورد Cloudflare یک Worker جدید ایجاد کنید.
2. کد موجود در worker.js را وارد کرده و منتشر (Deploy) کنید.
3. در صورت نیاز متغیر محیطی SECRET را تنظیم کنید (مقدار پیش‌فرض: "1234").
4. درخواست‌های HTTP معمولی (غیر از WebSocket) پاسخ ساده Welcome to nginx! برمی‌گردانند.

۲. تنظیم و کامپایل کلاینت Rust (worker_client)

ثابت‌های اصلی را در ابتدای فایل کد Rust مطابق نیاز خود بررسی کنید:

ثابت کاربرد مقدار پیش‌فرض
SECRET کلید مشترک احراز هویت و رمزنگاری "1234"
WORKER_HOST مقدار هدر Host برای Worker "irib3music.aliahmadipisc1.workers.dev"
WORKER_URL آدرس WebSocket سرور Worker "wss://irib3music.aliahmadipisc1.workers.dev/"
DOMAIN دامنه مرجع برای استخراج لیست IPها "Bpb.yousef.isegaro.com"
CLEAN_IP آدرس/IP تمیز اختیاری برای اتصال اولیه WS ""
LISTEN آدرس و پورت سرور SOCKS5 محلی "127.0.0.1:40446"

کامپایل نسخه بهینه‌سازی‌شده (Release):

```bash
cargo build --release
```

اجرای کلاینت:

```bash
./target/release/worker_client
```

۳. اتصال کلاینت‌ها و اندروید

· سیستم / مرورگر / ابزارهای دسکتاپ: پروکسی SOCKS5 را روی آدرس 127.0.0.1 و پورت 40446 قرار دهید.
· اندروید: فایل‌های عرضه شده کلاینت اندروید در Gol-pesar/PVPN Releases در دسترس هستند.

---

🛠️ جزئیات فنی

· بهینه‌سازی باینری (Cargo.toml): تنظیم شده با opt-level = 3، lto = true، codegen-units = 1 و panic = "abort".
· پشته TLS: استفاده از rustls همراه با ring و webpki-roots.
· محدودیت‌های ایمنی در Worker: کش DoH با سقف 256 ورودی (MAX_DOH_CACHE_ENTRIES = 256) و محدودیت صف پیش از ایجاد writer روی 8MB (MAX_QUEUE_BYTES = 8 * 1024 * 1024).

</div>

---

<div dir="ltr" id="english-version">

<div align="center">

⚡ Worker Proxy Client & Cloudflare Edge Relay

🇮🇷 نسخه فارسی (Scroll to top for Persian)

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,cloudflare,linux,androidstudio,git" alt="Tech Stack Icons" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-tokio%20%2B%20rustls-dea584?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Edge-Cloudflare%20Workers-f38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Protocol-SOCKS5%20%2F%20WSS-00ADD8?style=for-the-badge" alt="SOCKS5 & WSS" />
  <img src="https://img.shields.io/badge/Security-Nonce%20XOR%20%2B%20HMAC--SHA256-2ea44f?style=for-the-badge" alt="Security" />
  <a href="https://github.com/Gol-pesar/PVPN/releases">
    <img src="https://img.shields.io/badge/Android-PVPN%20Releases-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android Client" />
  </a>
</p>

</div>

📱 Android Client: Download the Android client builds from Gol-pesar/PVPN Releases.

A lightweight, high-throughput proxy architecture pairing a Rust SOCKS5 client (worker_client) with a Cloudflare Workers relay (worker.js) over secure WebSocket (wss://), using per-session nonces, XOR stream masking, and HMAC-SHA256 handshake verification. The client fetches domain IPs via DoH, groups them by country via GeoIP, probes TCP latency on port 443, and serves a local SOCKS5 proxy at 127.0.0.1:40446.

---

✨ Core Features

Feature Technical Summary Stack / Source Used
🌐 DoH IP Discovery Queries JSON DoH for A records with system DNS fallback Cloudflare DNS & Google DNS
🗺️ GeoIP Country Grouping Resolves country codes/names and ranks groups by IP count api.ip.sb/geoip
📡 TCP Latency Probing Measures port 443 TCP connect latency with timeouts tokio::net::TcpStream
🏊 Pre-warmed WS Pool Keeps ready WebSocket connections (WS_POOL_SIZE = 4) in background tokio::sync::mpsc + tokio-tungstenite
🔐 Nonce XOR + HMAC Auth Derives a 16-byte key (SECRET ^ nonce), masks data with XOR, and verifies OK via HMAC-SHA256 hmac, sha2, WebCrypto
🔀 Smart Worker Dialing Supports proxyip, TXT/A/AAAA resolution with DoH cache, concurrent racing, and fallback cloudflare:sockets

---

🏗️ Architecture & Data Flow

```text
[ Local App (SOCKS5) ]
         │  127.0.0.1:40446
         ▼
[ Rust Client (worker_client) ]
  ├─ DoH (Cloudflare / Google) ──► Fetch domain IPs
  ├─ api.ip.sb/geoip ──────────► Group IPs by country
  ├─ TCP Probe (:443) ─────────► Rank by latency & pick PROXY_IP
  ├─ WS Pool (chat.v2) ────────► Generate 16B nonce + XOR key + send Init Frame
  └─ Chunk Relay (64KB) ───────► Bidirectional masked stream
         │  wss:// (TLS via rustls)
         ▼
[ Cloudflare Worker (worker.js) ]
  ├─ Unmask Init & verify HMAC-SHA256("OK")
  ├─ Resolve target/proxyip (TXT/A/AAAA + DoH Cache) & race dials
  └─ Open outbound TCP socket via cloudflare:sockets
```

1. Client IP Discovery & PROXY_IP Selection:
   · Queries DoH for DOMAIN IPs and groups them by country via api.ip.sb/geoip.
   · Probes port 443 TCP latency for the chosen country's IPs and lets you pick a PROXY_IP (or 0 for direct worker dialing).
   · Starts a local SOCKS5 server on 127.0.0.1:40446 and pre-warms wss:// connections using the chat.v2 subprotocol.
2. Handshake & Bidirectional Relay:
   · After local SOCKS5 negotiation (IPv4, domain, or IPv6 + port), the client creates a 16-byte nonce and derives a 16-byte key (SECRET ^ nonce).
   · It sends [nonce][XOR(cmd + port + atype + addr + proxyip_len + proxyip + payload)].
   · The Worker unmasks the init frame, connects to the target or proxyip via cloudflare:sockets, and returns XOR(HMAC-SHA256(key, "OK")[0..16], key).
   · Once verified, traffic flows bidirectionally in 64KB chunks.

---

🚀 Setup & Usage

1. Deploy the Cloudflare Worker

1. Create a new Worker in your Cloudflare dashboard.
2. Paste worker.js, deploy it, and optionally set the SECRET environment variable (default: "1234").
3. Standard non-WebSocket HTTP requests respond with Welcome to nginx!.

2. Configure & Build the Rust Client (worker_client)

Review and adjust the constants at the top of the Rust source file as needed:

Constant Purpose Default
SECRET Shared secret between client and Worker "1234"
WORKER_HOST Host header sent to the Worker "irib3music.aliahmadipisc1.workers.dev"
WORKER_URL WebSocket endpoint of the Worker "wss://irib3music.aliahmadipisc1.workers.dev/"
DOMAIN Domain queried for PROXY_IP candidates "Bpb.yousef.isegaro.com"
CLEAN_IP Optional clean IP/host override for initial WS dial ""
LISTEN Local SOCKS5 bind address "127.0.0.1:40446"

Build the release binary:

```bash
cargo build --release
```

Run the client:

```bash
./target/release/worker_client
```

3. Connect Clients & Android App

· Desktop / Apps: Configure your SOCKS5 proxy to 127.0.0.1:40446.
· Android: Grab the Android client builds from Gol-pesar/PVPN Releases.

---

🛠️ Technical Notes

· Release Profile (Cargo.toml): Configured with opt-level = 3, lto = true, codegen-units = 1, and panic = "abort".
· TLS Implementation: Powered by rustls with ring and webpki-roots.
· Worker Guardrails: Uses a bounded DoH cache (MAX_DOH_CACHE_ENTRIES = 256) and a pre-writer byte queue cap (MAX_QUEUE_BYTES = 8 * 1024 * 1024).

</div>
``` it, and optionally set the SECRET environment variable (default: "1234").
 3. Standard non-WebSocket HTTP requests respond with Welcome to nginx!.
### 2. Configure & Build the Rust Client (worker_client)
Review and adjust the constants at the top of the Rust source file as needed:
| Constant | Purpose | Default |
|---|---|---|
| SECRET | Shared secret between client and Worker | "1234" |
| WORKER_HOST | Host header sent to the Worker | "irib3music.aliahmadipisc1.workers.dev" |
| WORKER_URL | WebSocket endpoint of the Worker | "wss://irib3music.aliahmadipisc1.workers.dev/" |
| DOMAIN | Domain queried for PROXY_IP candidates | "Bpb.yousef.isegaro.com" |
| CLEAN_IP | Optional clean IP/host override for initial WS dial | "" |
| LISTEN | Local SOCKS5 bind address | "127.0.0.1:40446" |
Build the release binary:
```bash
cargo build --release

```
Run the client:
```bash
./target/release/worker_client

```
### 3. Connect Clients & Android App
 * **Desktop / Apps:** Configure your SOCKS5 proxy to 127.0.0.1:40446.
 * **Android:** Grab the Android client builds from Gol-pesar/PVPN Releases.
## 🛠️ Technical Notes
 * **Release Profile (Cargo.toml):** Configured with opt-level = 3, lto = true, codegen-units = 1, and panic = "abort".
 * **TLS Implementation:** Powered by rustls with ring and webpki-roots.
 * **Worker Guardrails:** Uses a bounded DoH cache (MAX_DOH_CACHE_ENTRIES = 256) and a pre-writer byte queue cap (MAX_QUEUE_BYTES = 8 * 1024 * 1024).
</div>
```

در سربرگ هر دو بخش، آیکون‌های تکنولوژی‌های استفاده شده (`Rust`، `Cloudflare`، `Linux`، `Android`، `Git`، `SOCKS5/WSS` و امنیت `Nonce XOR + HMAC-SHA256`) همراه با دکمه پرش به نسخه انگلیسی در همان ابتدا قرار گرفته‌اند[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span).

```
