<div dir="rtl">

<div align="center">

# ⚡ Worker Proxy Client & Cloudflare Edge Relay

**[🌐 English Version](#english-version)**

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,wasm,cloudflare,linux,androidstudio,git" alt="Tech Stack Icons" />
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
