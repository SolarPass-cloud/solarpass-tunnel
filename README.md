<div align="center">

<img src="./assets/hero.svg" alt="SolarPass Tunnel" width="100%" />

<br />

[![Latest Release](https://img.shields.io/github/v/release/SolarPass-cloud/solarpass-tunnel?style=for-the-badge&color=f59e0b&labelColor=0f172a)](https://github.com/SolarPass-cloud/solarpass-tunnel/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/SolarPass-cloud/solarpass-tunnel/total?style=for-the-badge&color=38bdf8&labelColor=0f172a)](https://github.com/SolarPass-cloud/solarpass-tunnel/releases)
[![Platform](https://img.shields.io/badge/Linux-amd64%20%7C%20arm64-22c55e?style=for-the-badge&labelColor=0f172a)](#پیش‌نیازها)
[![Binary](https://img.shields.io/badge/Static%20musl-Zero%20Deps-a78bfa?style=for-the-badge&labelColor=0f172a)](#نصب-سریع)

### ⚡ We are SolarPass — the game changer. ⚡

**سریع‌ترین تونل معکوس برای گیم، تماس زنده و عبور از سخت‌ترین فیلترینگ‌ها.**

[🚀 نصب سریع](#-نصب-سریع) • [🗺️ معماری](#-معماری-انتقال-پکت) • [🔑 راه‌اندازی](#-راه‌اندازی-گام‌به‌گام) • [🧪 انتخاب Transport](#-انتخاب-transport) • [🔄 آپدیت یک‌خطی](#-به‌روزرسانی) • [🌐 پنل لایسنس](https://solarpass.org/dashboard/tunnel)

</div>

---

<div dir="rtl">

## ✨ چرا SolarPass Tunnel؟

**SolarPass Tunnel** با زبان **Rust** ساخته شده و به صورت **باینری استاتیک (musl)** بدون هیچ وابستگی سیستمی روی هر سرور لینوکسی اجرا می‌شود. تمام معماری آن برای **کمترین پینگ، صفر پکت‌لاست در بازی و پایداری در برابر DPI ایران** طراحی شده است:

| ویژگی | توضیح |
|---|---|
| 🎮 **موتور گیمینگ ArenaPass v2** | ارسال دو-مسیره (**Dual-Tuple Race**) پکت‌های UDP گیمینگ تا ۸۰۰ بایت + حذف خودکار پکت‌های تکراری در سرور خارج (`SeqWindow Dedup`) برای کمترین Jitter و صفر فریز |
| 🛡️ **ضد فیلترینگ و Active-Probe** | پشتیبانی از **Port-Hopping**، **ECH**، **TLS Fragment**، **UltimatePass (AEAD)** و **TUN-over-Hop** برای عبور از محدودیت‌های شدید شبکه |
| ⚡ **باینری استاتیک و فوق‌سریع** | کامپایل‌شده با `LTO=fat` و `opt-level=3` روی musl — مصرف CPU و RAM بسیار پایین، بدون نیاز به Docker یا کتابخانه اضافی |
| 🧩 **راه‌اندازی یک‌دقیقه‌ای بدون فایل پیچیده** | منوی تعاملی + انتقال خودکار کل تنظیمات از سرور ایران به خارج فقط با کپی کردن یک کد **Base64** |
| 🔌 **چند پورت و Layer-3 TUN** | عبور هم‌زمان WireGuard، Xray/V2Ray، تلگرام و بازی‌های آنلاین روی یک یا چند تونل مجزا (`skytunN`) |
| 🔄 **آپدیت و Verify خودکار** | آپدیت تک‌دستوری همراه با چک‌سام SHA-256 و ثبت خودکار هش در سیستم لایسنس SolarPass |

</div>

---

<div align="center">

## 🗺️ معماری انتقال پکت

<img src="./assets/architecture.svg" alt="SolarPass Tunnel Architecture" width="100%" />

</div>

---

<div dir="rtl">

## 🚀 نصب سریع

روی **هر دو** سرور (ایران و خارج) این دستور یک‌خطی را اجرا کنید:

```bash
curl -fsSL https://raw.githubusercontent.com/SolarPass-cloud/solarpass-tunnel/main/install.sh | sudo bash
```

> این اسکریپت آخرین باینری رسمی (`amd64` یا `arm64`) را از **Releases** دانلود می‌کند، در `/usr/local/bin/solarpass-tun` نصب می‌کند، بهینه‌سازی کرنل (**BBR** و بافرهای شبکه) را اعمال می‌کند و دستور `solarpass-tun-update` را می‌سازد.

سپس فقط اجرا کنید:

```bash
solarpass-tun
```

---

## 🔑 راه‌اندازی گام‌به‌گام

ترتیب کار: **۱. دریافت لایسنس → ۲. تنظیم سرور ایران → ۳. تنظیم سرور خارج**.

| مرحله | محل اجرا | توضیح |
|---|---|---|
| **۱ — دریافت لایسنس** | [پنل SolarPass](https://solarpass.org/dashboard/tunnel) | پلن را انتخاب کنید، **IP سرور ایران** را ثبت کنید و `license key` بگیرید |
| **۲ — سرور ایران** | ترمینال سرور ایران | `solarpass-tun` ← گزینه‌ی **Setup Iran side** ← آدرس خارج، transport و پورت‌ها را وارد کنید. در پایان یک **کد Base64** نمایش داده می‌شود — آن را کپی کنید |
| **۳ — سرور خارج** | ترمینال سرور خارج | `solarpass-tun` ← گزینه‌ی **Setup Kharej side** ← کد **Base64** را Paste کنید و سپس `license key` را وارد کنید |
| **۴ — اتصال آماده است** | — | هر دو سمت به عنوان سرویس `systemd` بالا می‌آیند و کاربران به IP سرور ایران وصل می‌شوند |

> 📄 نمونه‌ی کامل کانفیگ JSON و توضیحات فنی در **[CONFIG.example.md](./CONFIG.example.md)**.

---

## 🔄 به‌روزرسانی

برای ارتقا به آخرین نسخه بدون از دست رفتن تنظیمات:

```bash
sudo solarpass-tun-update
```

این دستور آخرین باینری را دریافت، جایگزین و تمامی تونل‌های فعال را به صورت خودکار روی نسخه جدید ری‌استارت می‌کند.

---

## 🧪 انتخاب Transport

| Transport | بهترین کاربرد | توضیح |
|---|---|---|
| **`arenapass`** ⭐ | **گیمینگ + V2Ray + TUN (پیشنهادی)** | پشتیبانی از **Port-Hopping**، **Dual-Tuple Gaming Race**، حذف پکت تکراری (`Dedup`) و مسیر لایه ۳ (`TUN`) |
| **`ultimategamepass`** | گیم کم‌تأخیر (UDP باز) | موتور KCP بهینه‌شده برای جبران سریع پکت‌لاست بدون دوبرابر شدن پینگ |
| **`gamepass`** | گیم و تماس زنده روی TCP/WS | ارسال Datagram روی WebSocket شبیه HTTPS بدون Head-of-Line Blocking |
| **`ultimatepass`** | محیط‌های با DPI شدید | ترافیک AEAD کاملاً درهم‌ریخته و مقاوم در برابر Active-Probe |
| **`tcp` / `tcpmux`** | مصرف عمومی و پایدار | ساده، سبک و مطمئن |
| **`ws` / `wss`** | عبور از CDN و ریورس‌پروکسی | سازگار با کلودفلر و CDNها (همراه با پشتیبانی ECH) |
| **`quic` / `hysteria`** | لینک‌های پرافت‌وخیز (UDP باز) | مبتنی بر QUIC با کنترل ازدحام تهاجمی |
| **`spoof`** | مسیرهای بسیار محدود | ارسال UDP خام با IP-Spoofing (لینوکس + root) |

---

## 📋 پیش‌نیازها

- **سیستم‌عامل:** Linux (`amd64` / `arm64`) — Ubuntu 22.04+ یا Debian 12+ توصیه می‌شود
- **دسترسی:** `root`
- **لایسنس:** یک کلید فعال از [پنل کاربری SolarPass](https://solarpass.org/dashboard/tunnel) (فقط روی سرور خارج وارد می‌شود)

---

## ❓ پرسش‌های متداول

<details>
<summary><b>لایسنس را روی کدام سرور وارد کنم؟</b></summary>

فقط روی **سرور خارج (`kharej`)**. سرور ایران نیازی به وارد کردن لایسنس ندارد.
</details>

<details>
<summary><b>چرا نسخه جدید برای گیم روان‌تر است؟</b></summary>

در `arenapass` نسخه `3.1.8+` پکت‌های UDP گیمینگ تا ۸۰۰ بایت به صورت هم‌زمان روی دو مسیر مستقل ارسال می‌شوند (`Dual-Race`) و سرور خارج اولین کپی رسیده را تحویل داده و دومی را حذف می‌کند؛ در نتیجه اسپایک‌ها و فریزهای لحظه‌ای حذف می‌شوند.
</details>

<details>
<summary><b>اگر IP سرور ایران تغییر کرد چه کنم؟</b></summary>

از طریق [پنل لایسنس](https://solarpass.org/dashboard/tunnel) IP جدید را ثبت کنید و سرویس سرور خارج را یک بار ری‌استارت کنید.
</details>

<details>
<summary><b>آیا بعد از آپدیت باید تنظیمات را دوباره انجام دهم؟</b></summary>

خیر — `sudo solarpass-tun-update` با حفظ تمام فایل‌های `/etc/solarpass/*.json` فقط باینری را آپدیت و سرویس‌ها را ری‌استارت می‌کند.
</details>

---

## 🛟 پشتیبانی و لینک‌ها

- 🌐 **پنل کاربری و دریافت لایسنس:** [solarpass.org/dashboard/tunnel](https://solarpass.org/dashboard/tunnel)
- 📦 **آخرین نسخه‌ها و چک‌سام‌ها:** [GitHub Releases](https://github.com/SolarPass-cloud/solarpass-tunnel/releases)

</div>

<div align="center">

<sub>Built with ❤️ by the SolarPass Team</sub>

</div>
