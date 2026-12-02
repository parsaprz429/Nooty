# 🛡️ سپر نوتی (NootyShield v1.3.0)

**افزونهٔ رایگان، متن‌باز و بدون نیاز به اشتراک برای حفاظت از حریم خصوصی مرورگر (Manifest V3)**

سپر نوتی یک افزونهٔ کاملاً مستقل و بدون مبهم‌سازی (Unminified ES2022+) برای مرورگرهای مبتنی بر Chromium (کروم، بریو، اج، ویوالدی) است که هویت مرورگر شما را با کشور خروجی هماهنگ می‌کند، از نشت **WebRTC** و **DNS** جلوگیری می‌نماید، اثرانگشت دیجیتال را به‌صورت قطعی و مخصوص هر دامنه محافظت می‌کند و روی وب‌سایت‌ها و درگاه‌های بانکی ایران (`.ir`) به‌طور خودکار غیرفعال می‌شود.

- وب‌سایت: [shield.nooty.ir](https://shield.nooty.ir)
- کانال تلگرام: [t.me/nootyinfo](https://t.me/nootyinfo)
- مخزن گیت‌هاب: [github.com/parsaprz429/Nooty](https://github.com/parsaprz429/Nooty/)

---

## 📸 پیش‌نمایش رابط کاربری

### ۱. پنل سریع فارسی و ممیزی زندهٔ صفحه
نمایش وضعیت لحظه‌ای سپرها روی تب فعال، انتخابگر حالت VPN / بدون VPN و تغییر پویای آیکون (روشن و خاموش):

<p align="center">
  <img width="342" height="520" alt="پنل اصلی فارسی سپر نوتی" src="https://github.com/user-attachments/assets/6c740a74-a887-4524-8338-4f18bf4a1eb3" />
</p>

### ۲. صفحهٔ تنظیمات پیشرفته، امنیت IP/DNS و تست سرعت
کنترل کامل ۱۲ سپر هویت و اثرانگشت، قفل نشت DNS، بازگشایی Google Flow، حالت مخفی‌کاری (Stealth) و تست لحظه‌ای پینگ و سرعت دانلود:

<p align="center">
  <img width="1470" height="881" alt="صفحه تنظیمات پیشرفته سپر نوتی" src="https://github.com/user-attachments/assets/202d4722-a911-4d1c-b6f2-4a59425c495d" />
</p>

### ۳. پنل تحریم‌شکن هوشمند و تست DoH (حالت بدون VPN)
جستجوگر خودکار DNSهای تحریم‌شکن (شکن، الکترو، ۴۰۳، بگذر، رادار) و تنظیمات پروکسی هوشمند (Split Proxy) برای دامنه‌های تحریم‌شده:

<p align="center">
  <img width="343" height="399" alt="پنل DNS و تحریم‌شکن سپر نوتی" src="https://github.com/user-attachments/assets/23d718c9-ac6d-4227-b9ba-065f421f322e" />
</p>

---

## 🚀 آموزش نصب و استفاده (در ۳ مرحله)

بدون نیاز به `npm`، Webpack یا هرگونه مرحلهٔ ساخت (Zero-Build):

1. **دانلود و استخراج:** فایل فشرده (`nootyshield.zip` یا `NS.zip`) را دانلود کرده و در یک پوشهٔ مشخص روی سیستم خود Extract کنید.
2. **فعال‌سازی حالت برنامه‌نویس:** در مرورگر خود آدرس `chrome://extensions` را باز کرده و از گوشهٔ بالا گزینهٔ **Developer mode** را روشن کنید.
3. **بارگذاری افزونه:** روی **Load unpacked** بزنید و پوشهٔ استخراج‌شده را انتخاب کنید. آیکون سپر نوتی بلافاصله در نوار ابزار فعال می‌شود.

> **نکتهٔ استفاده از حالت بدون VPN (آزمایشی):** در صفحهٔ تنظیمات، روی **«تلاش هوشمند خودکار»** کلیک کنید تا سریع‌ترین سرور DoH پیدا و آدرس آن کپی شود؛ سپس با دکمهٔ **«کپی DoH + باز کردن تنظیمات DNS»** آن را در بخش `Use secure DNS` مرورگر قرار دهید (یا در صورت داشتن پروکسی محلی، **Split Proxy** را روشن کنید).

---

## ⚙️ معماری فنی و جزئیات امنیتی (برای توسعه‌دهندگان)

### ۱. تحویل پیکربندی بدون نشت و بدون تأخیر (DNR + `Server-Timing`)
- سرویس‌ورکر پس‌زمینه (`background.js`) از طریق `chrome.declarativeNetRequest` قوانین پویا را مدیریت کرده و پیکربندی لحظه‌ای (پروفایل کشور، وضعیت ۱۲ سپر و `noiseBase`) را در هدر `server-timing` (`nooty_cfg`) تزریق می‌کند تا `shield.js` در `document_start` و در محیط `MAIN` world **پیش از اجرای هر اسکریپت سایت** به آن دسترسی داشته باشد.
- در صورت فعال بودن **Stealth Mode**، ویژگی‌های `PerformanceNavigationTiming.prototype.serverTiming` و `toJSON` بازنویسی می‌شوند تا هدر داخلی `nooty_cfg` از دید اسکریپت‌های صفحه پنهان بماند.

### ۲. بازگشایی اختصاصی Google Flow (`flow.google.com` و `labs.google`)
- **مسدودسازی و بازیابی مسیر:** قانون `flowBlockRoute` در `declarativeNetRequest` به همراه شنونده‌های `webNavigation` و `flow-freeze.js` (`ISOLATED` world) از انتقال مرورگر به مسیر `/unsupported-country` جلوگیری کرده و در صورت بروز ریدایرکت، تب را به‌صورت کنترل‌شده (با محدودیت نرخ ۲ بار در ۶۰ ثانیه) به ریشهٔ حساب (`/u/{index}/`) بازمی‌گرداند.
- **اصلاح زندهٔ RPCهای `batchexecute`:** اسکریپت `flow-unlock.js` (`MAIN` world) متدهای `window.fetch` و `XMLHttpRequest` (`responseText` / `response`) را برای مسیر `/data/batchexecute` رهگیری کرده و پاسخ‌های دو RPC کلیدی **`cPZSdc`** (پیکربندی ویژگی‌ها) و **`KV2T2d`** (وضعیت دسترسی منطقه‌ای) را — هم در قالب **آرایه‌های JSON** و هم در قالب **فریم‌های باینری Protobuf-Base64 (Varint)** — با بازمحاسبهٔ دقیق طول بایت فریم‌های طول‌دار (`length-prefixed frames`) اصلاح می‌کند.

### ۳. محافظت از اثرانگشت دیجیتال و جلوگیری از نشت IP/DNS
- **بذر قطعی مخصوص هر دامنه:** کلید محلی ۲۵۶ بیتی (`installSecret` در `storage.local`) با نام دامنهٔ ثبت‌شده (eTLD+1) و الگوریتم **FNV-1a 32-bit** ترکیب شده و یک PRNG از نوع **Mulberry32** را برای هر دامنه مقداردهی می‌کند؛ بنابراین خروجی `Canvas`، `AudioContext`، `ClientRects / TextMetrics` و `WebGL / GPUAdapterInfo` در یک سایت کاملاً پایدار و بین سایت‌های مختلف متفاوت است.
- **مخفی‌کاری بومی (`Function.prototype.toString`):** تمام توابع و Getterهای بازنویسی‌شده در یک `WeakSet` ثبت می‌شوند تا خروجی `toString()` دقیقاً به شکل `[native code]` برگردد.
- **قفل WebRTC و DNS Prefetch:** از طریق `chrome.privacy.network` سیاست `webRTCIPHandlingPolicy` روی `disable_non_proxied_udp` (به همراه `iceTransportPolicy: "relay"` در `RTCPeerConnection`) و `networkPredictionEnabled` روی `false` تنظیم می‌شود تا از نشت آی‌پی واقعی و ارسال پیش‌واکشی نام دامنه‌ها به DNS مخابرات جلوگیری شود.
- **محافظت غیرمسدودکننده از Web Workers:** بدون استفاده از درخواست‌های همگام مسدودکننده (`Sync XHR`)، ورکرهای هم‌مبدا از طریق `Blob` + `importScripts` با پوستهٔ محافظت زمان و زبان راه‌اندازی می‌شوند.
- **پشتیبانی از DoH (`RFC 8484`) و Split Proxy (`PAC`):** ماژول `shared/dns.js` بسته‌های استاندارد `DNS Wireformat (A-Record)` را کدگذاری و با هر دو متد `GET ?dns=...` و `POST application/dns-message` ارسال می‌کند. همچنین در حالت `Split Proxy`، یک اسکریپت PAC پویا از طریق `chrome.proxy.settings` فقط دامنه‌های تحریم‌شده را از پروکسی محلی عبور می‌دهد.

### ۴. استثنای خودکار ایران و حفظ حریم خصوصی
- تمام دامنه‌های `.ir` به‌صورت بومی و فهرست روزانهٔ [`bootmortis/iran-hosted-domains`](https://github.com/bootmortis/iran-hosted-domains) از طریق `chrome.alarms` با مکانیزم کاهش ایمن قوانین DNR مستثنا می‌شوند.
- **صفر تله‌متری:** هیچ داده، تاریخچه یا کلیدی به هیچ سروری ارسال نمی‌شود.
