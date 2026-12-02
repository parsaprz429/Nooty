<p align="center">
  <img width="96" height="96" alt="NootyShield Logo" src="[https://shield.nooty.ir/logo.png](https://shield.nooty.ir/logo.png)" />
</p>

<h1 align="center">🛡️ سپر نوتی | NootyShield <code>v1.5.51</code></h1>

<p align="center">
  <strong>مرکز رایگان، متن‌باز و پیشرفتهٔ حریم خصوصی، امنیت وب، ابرتبلیغ‌شکن و ضدردیابی مرورگر (Manifest V3)</strong><br/>
  <sub>Protect · Detect · Control — محافظت · تشخیص · کنترل</sub>
</p>

<p align="center">
  <a href="https://github.com/parsaprz429/Nooty/"><img src="https://img.shields.io/badge/Version-1.5.51-5b9bd5?style=for-the-badge" alt="Version 1.5.51" /></a>
  <a href="https://shield.nooty.ir"><img src="https://img.shields.io/badge/Manifest-V3-2ea87e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Manifest V3" /></a>
  <a href="https://github.com/parsaprz429/Nooty/"><img src="https://img.shields.io/badge/Open%20Source-100%25%20Unminified-334155?style=for-the-badge&logo=github" alt="Open Source" /></a>
  <a href="https://shield.nooty.ir"><img src="https://img.shields.io/badge/Telemetry-Zero%20%7C%20Local--First-2ea87e?style=for-the-badge" alt="Zero Telemetry" /></a>
  <a href="https://t.me/nootyinfo"><img src="https://img.shields.io/badge/Telegram-@nootyinfo-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
</p>

<p align="center">
  <a href="https://shield.nooty.ir"><strong>وب‌سایت رسمی (shield.nooty.ir)</strong></a> ·
  <a href="https://t.me/nootyinfo"><strong>کانال تلگرام (@nootyinfo)</strong></a> ·
  <a href="https://github.com/parsaprz429/Nooty/"><strong>مخزن گیت‌هاب</strong></a>
</p>

---

**سپر نوتی (NootyShield)** یک افزونهٔ کاملاً رایگان، بدون اشتراک، بدون مبهم‌سازی (`Unminified ES2022+`) و ۱۰۰٪ متن‌باز برای مرورگرهای مبتنی بر **Chromium** (گوگل کروم، بریو، مایکروسافت اج، ویوالدی و اپرا) است. نسخهٔ **`1.5.51`** علاوه بر هماهنگ‌سازی کامل هویت مرورگر با کشور خروجی، **همزیستی بدون تداخل با افزونه‌های VPN کروم**، جلوگیری از نشت **WebRTC و DNS**، محافظت از **اثرانگشت دیجیتال (Anti-Fingerprinting)** و بازگشایی **Google Flow و Gemini**، به یک **ابرتبلیغ‌شکن (Ad Blocker)**، **ضدردیابی (Anti-Tracker)**، **ضدفیشینگ (Anti-Phishing)**، **پایشگر مجوزها** و **ابزار پاک‌سازی مرورگر** با رابط کاربری مینیمال و رنگ‌های آرام‌بخش مجهز شده است — در حالی که روی وب‌سایت‌ها و درگاه‌های بانکی ایران (`.ir`) به‌طور خودکار غیرفعال می‌ماند.

## 📑 فهرست مطالب

- [پیش‌نمایش رابط کاربری](#-پیش‌نمایش-رابط-کاربری)
- [قابلیت‌های کلیدی نسخه ۱.۵.۵۱](#-قابلیت‌های-کلیدی-نسخه-۱۵۵۱)
- [جدول خلاصه سپرها و ماژول‌ها](#-جدول-خلاصه-سپرها-و-ماژول‌ها)
- [آموزش نصب سریع (۳ مرحله)](#-آموزش-نصب-سریع-در-۳-مرحله)
- [معماری فنی و جزئیات امنیتی](#-معماری-فنی-و-جزئیات-امنیتی-برای-توسعه‌دهندگان)
- [پرسش‌های متداول (FAQ)](#-پرسش‌های-متداول-faq)
- [English Summary](#-english-summary--seo-overview)

---

## 📸 پیش‌نمایش رابط کاربری

### ۱. پنل سریع مینیمال، سوییچ حالت VPN و وضعیت زندهٔ صفحه
طراحی آرام، خلوت و غیرخسته‌کننده برای کنترل فوری محافظت مرورگر، جابه‌جایی نرم بین **حالت VPN** و **بدون VPN (آزمایشی)** همراه با صفحهٔ صبر و لودینگ، نمایش هماهنگی با افزونه‌های VPN کروم، انتخاب کشور خروجی، وضعیت HTTPS، تعمیر فوری سایت (حالت سازگاری) و استثنا کردن دامنه:

<p align="center">
  <img width="342" height="520" alt="پنل اصلی فارسی سپر نوتی NootyShield Popup UI" src="https://github.com/user-attachments/assets/6c740a74-a887-4524-8338-4f18bf4a1eb3" />
</p>

### ۲. مرکز تنظیمات پیشرفته، پروفایل‌ها، گزارش فعالیت‌ها و پاک‌سازی
داشبورد ۴تایی امتیاز حریم خصوصی و امنیت، آمار لحظه‌ای تبلیغات و ردیاب‌های مسدودشده، پروفایل‌های محافظتی یک‌کلیکی، گزارش محلی تجمیع‌شده، پاک‌سازی مرورگر، کنترل ۱۲ سپر اثرانگشت، صفحهٔ لودینگ نرم و تست سرعت:

<p align="center">
  <img width="1470" height="881" alt="صفحه تنظیمات پیشرفته سپر نوتی NootyShield Dashboard" src="https://github.com/user-attachments/assets/202d4722-a911-4d1c-b6f2-4a59425c495d" />
</p>

### ۳. پنل تحریم‌شکن هوشمند، DoH و Split Proxy
جستجوگر خودکار DNSهای تحریم‌شکن (شکن، الکترو، ۴۰۳، بگذر، رادار) با انیمیشن و صفحهٔ انتقال نرم بین حالت VPN و بدون VPN و تنظیمات پروکسی هوشمند برای دامنه‌های تحریم‌شده:

<p align="center">
  <img width="343" height="399" alt="پنل DNS تحریم‌شکن و Split Proxy سپر نوتی NootyShield" src="https://github.com/user-attachments/assets/23d718c9-ac6d-4227-b9ba-065f421f322e" />
</p>

---

## ✨ قابلیت‌های کلیدی نسخهٔ ۱.۵.۵۱

### ۱. هماهنگی هوشمند و بدون تداخل با افزونه‌های VPN کروم (`Chrome VPN Extension Harmony`)
- **همزیستی ایمن پروکسی (`levelOfControl`):** پیش از هر تغییر در `chrome.proxy.settings`، سطح کنترل مرورگر بررسی می‌شود؛ در صورت فعال بودن هر افزونهٔ VPN کروم (مانند Windscribe، Browsec، VeePN، UrbanVPN، SwitchyOmega و...)، سپر نوتی هرگز پروکسی آن را بازنویسی یا قطع نمی‌کند.
- **حفظ تنظیمات WebRTC و DNS افزونهٔ VPN:** سیاست‌های `webRTCIPHandlingPolicy` و `networkPredictionEnabled` تنها در صورت قابل‌کنترل بودن تنظیم می‌شوند و هنگام خاموش شدن سپر نوتی نیز فقط تنظیمات اختصاصی خود افزونه پاک می‌گردند.
- **همگام‌سازی آنی هنگام تغییر سرور (`proxy.settings.onChange`):** به‌محض اتصال، قطع اتصال یا تغییر کشور در افزونهٔ VPN کروم، سپر نوتی تغییر پروکسی را به‌صورت خودکار تشخیص داده، کشور خروجی جدید را سریع (تایم‌اوت ۴.۵ ثانیه) شناسایی و قوانین هویت و آیکون نوار ابزار را فوری به‌روزرسانی می‌کند.
- **نشانگر زندهٔ هماهنگی:** هنگام اتصال با افزونهٔ VPN کروم، وضعیت *«هماهنگ با افزونهٔ VPN کروم»* همراه با پرچم و نام کشور در پنل نمایش داده می‌شود.

### ۲. رابط کاربری آرام‌بخش، سریع و با صفحهٔ لودینگ نرم
- **پالت رنگ روانشناسی آرام‌بخش:** طراحی مینیمال با پس‌زمینهٔ سرمه‌ای‌زغالی نرم، آبی ملایم و سبز مریم‌گلی برای کاهش خستگی چشم در استفادهٔ طولانی، با پشتیبانی کامل فارسی (`RTL`) و انگلیسی (`LTR`).
- **صفحهٔ صبر و لودینگ در انتقال‌ها:** نمایش لایهٔ لودینگ مات و آرام با توضیحات دوزبانه هنگام جابه‌جایی بین **حالت VPN / بدون VPN**، تغییر پروفایل‌های محافظتی و بارگذاری اولیهٔ تنظیمات.
- **سرعت بالا و بدون لگ:** همگام‌سازی غیرمسدودکننده و تجمیعی قوانین شبکه (`scheduleSyncProtectionRules`)، به‌روزرسانی درجای سپرها بدون بازسازی کل DOM و بهینه‌سازی رندر برای واکنش آنی رابط کاربری.

### ۳. ابرتبلیغ‌شکن و ضدردیابی (Ad Blocker & Anti-Tracker)
- **مسدودسازی در لایهٔ شبکه (`declarativeNetRequest`):** مسدودسازی شبکه‌های تبلیغاتی، اسکریپت‌های تبلیغاتی (`ads.js`، `pagead.js`، `adsbygoogle.js`)، بنرهای تصویری/GIF/Flash، ردیاب‌ها و آنالیتیکس، پیکسل‌های شبکه‌های اجتماعی و تله‌متری دستگاه‌ها بدون مصرف پردازنده.
- **مخفی‌سازی ظاهری و پویای تبلیغات (`guard.js`):** حذف کادرهای خالی تبلیغاتی، بنرهای اسپانسری، پنجره‌های `Interstitial` و اخطارهای `Anti-Adblock` با CSS سبک و `MutationObserver` همگام با `requestAnimationFrame`.
- **مسدودساز پاپ‌آپ (`Pop-up Blocker`):** جلوگیری از باز شدن ناخواستهٔ تب‌ها و پنجره‌های تبلیغاتی بدون تعامل واقعی کاربر (`userActivation`).
- **حذف خودکار ردیاب‌های لینک (`URL Tracker Stripper`):** پاک‌سازی پارامترهای ردیابی (`utm_*`، `fbclid`، `gclid`، `dclid`، `msclkid`، `mc_cid`، `mc_eid`، `igshid`، `igsh`، `_hsenc`، `_hsmi`، `ref_src`، `yclid`) پیش از بارگذاری صفحه.
- **فهرست مسدودسازی اختصاصی (`Custom Blocklist`) و لیست سفید (`Allowlist`):** کنترل کامل روی دامنه‌های مسدود یا مستثنا.

### ۴. محافظت امنیتی وب و پایش مجوزها (Security & Permission Guard)
- **تشخیص فیشینگ و دامنه‌های مشابه (`Lookalike / Homograph`):** شناسایی دامنه‌های مخرب، دامنه‌های Punycode (`xn--`)، آدرس‌های IP مستقیم و دامنه‌های جعلی مشابه برندهای معتبر با الگوریتم فاصلهٔ Levenshtein.
- **بررسی زندهٔ امنیت صفحه:** نمایش وضعیت `HTTPS`، تشخیص منابع ناامن ترکیبی (`Mixed Content`)، شناسایی فرم‌های ناامن (`action="http://..."` یا فیلد رمز عبور روی HTTP) و شمارش دامنه‌های شخص ثالث.
- **محافظ مجوزها (`Permission Guard`):** پایش دسترسی به دوربین، میکروفون، اعلان‌ها و کلیپ‌بورد و ثبت آنی در گزارش امنیتی.
- **تفکیک واقعی امتیازها:** محاسبهٔ جداگانهٔ **امتیاز حریم خصوصی (`/100`)** و **امتیاز امنیت (`/100`)** بر اساس وضعیت واقعی تنظیمات و صفحهٔ فعلی.

### ۵. پروفایل‌های محافظتی، گزارش محلی تجمیع‌شده و ابزارهای کاربردی
- **پروفایل‌های یک‌کلیکی:** جابه‌جایی سریع بین **متعادل (Balanced)**، **سخت‌گیرانه (Strict)**، **مورد اعتماد (Trusted)** و **حالت اضطراری سخت‌گیرانه (Emergency Strict Mode)**.
- **تعمیر فوری سایت (`Compatibility Mode`):** اگر سایتی به دلیل سپرهای سنگین فینگرپرینت دچار اختلال شد، با یک کلیک فقط سپرهای سنگین (`Canvas`، `WebGL`، `Workers`، `Fonts`، `Audio`، `ClientRects`) روی همان دامنه متوقف می‌شوند و منطقه زمانی، WebRTC و Flow فعال می‌مانند.
- **گزارش فعالیت‌های امنیتی (کاملاً محلی و تجمیع‌شده):** ثبت رویدادهای اخیر با فیلتر دسته‌بندی، برچسب‌های فارسی (*مسدود شد*، *به‌روزرسانی*، *پاک‌سازی*) و تجمیع خودکار رویدادهای تکراری پشت‌سرهم (`×N`).
- **پاک‌سازی هوشمند مرورگر (`browsingData`):** حذف انتخابی کوکی‌ها، کش مرورگر و حافظهٔ سایت‌ها (`LocalStorage` / `IndexedDB`) در بازهٔ ۱ ساعت اخیر، ۲۴ ساعت اخیر یا کل زمان‌ها.
- **تست سرعت و کیفیت اتصال:** اندازه‌گیری زندهٔ پینگ (Ping)، سرعت دانلود (Mbps) و کیفیت اتصال.
- **پشتیبان‌گیری و انتقال تنظیمات (`Export / Import JSON`):** ذخیره و بازیابی کل تنظیمات، لیست سفید، فهرست مسدودسازی، DNS و حالت سازگاری در قالب فایل سبک JSON.

---

## 📊 جدول خلاصه سپرها و ماژول‌ها

| بخش | قابلیت‌ها و فناوری‌ها | وضعیت |
| :--- | :--- | :---: |
| **ابرتبلیغ‌شکن و ضدردیابی** | مسدودسازی شبکه (DNR)، مخفی‌سازی ظاهری بنرها، مسدودساز پاپ‌آپ، حذف پارامترهای ردیابی URL | ✅ فعال |
| **همزیستی با VPN کروم** | عدم تداخل در پروکسی و WebRTC، همگام‌سازی فوری کشور خروجی با `proxy.settings.onChange` | ✅ جدید در `1.5.51` |
| **امنیت وب و مجوزها** | ضد‌فیشینگ و تشخیص دامنه‌های مشابه (Levenshtein / Punycode)، بررسی HTTPS و Mixed Content، پایشگر مجوزها | ✅ فعال |
| **هویت و ضدنشت IP/DNS** | هماهنگی منطقه زمانی، تقویم و زبان، قفل WebRTC، قطع DNS Prefetch، بازگشایی Google Flow و Gemini | ✅ فعال |
| **۱۲ سپر اثرانگشت دیجیتال** | Canvas، WebGL/WebGPU، AudioContext، ClientRects، Fonts، Voices، Keyboard، Workers با بذر قطعی هر دامنه | ✅ فعال |
| **تحریم‌شکن بدون VPN** | جستجوگر خودکار سریع‌ترین DoH (شکن، الکترو، ۴۰۳، بگذر، رادار) + پروکسی هوشمند Split Proxy (PAC) | ✅ آزمایشی |
| **استثنای خودکار ایران** | استثنای بومی `.ir` + به‌روزرسانی روزانهٔ `bootmortis/iran-hosted-domains` برای درگاه‌ها و سایت‌های ایرانی | ✅ خودکار |

---

## 🚀 آموزش نصب سریع (در ۳ مرحله)

بدون نیاز به `npm`، Webpack یا هرگونه مرحلهٔ ساخت (**Zero-Build**):

1. **دانلود و استخراج:** فایل فشردهٔ آخرین نسخه را از بخش Releases دانلود کرده و در یک پوشهٔ مشخص روی سیستم خود Extract کنید.
2. **فعال‌سازی حالت برنامه‌نویس:** در مرورگر کروم (یا بریو/اج/ویوالدی) آدرس `chrome://extensions` را باز کرده و از گوشهٔ بالا گزینهٔ **Developer mode** را روشن کنید.
3. **بارگذاری افزونه:** روی **Load unpacked** بزنید و پوشهٔ استخراج‌شده را انتخاب کنید. آیکون سپر نوتی بلافاصله در نوار ابزار فعال می‌شود.

> **نکتهٔ استفاده:** اگر از VPN سیستمی یا **افزونهٔ VPN کروم** استفاده می‌کنید، روی **«حالت VPN»** بمانید تا همه چیز خودکار هماهنگ شود. برای استفاده از **حالت بدون VPN (آزمایشی)**، در صفحهٔ تنظیمات روی **«تلاش هوشمند خودکار»** کلیک کنید تا سریع‌ترین سرور DoH پیدا و کپی شود؛ سپس آن را در بخش `Use secure DNS` مرورگر قرار دهید (یا **Split Proxy** را روشن کنید).

---

## ⚙️ معماری فنی و جزئیات امنیتی (برای توسعه‌دهندگان)

### ۱. تحویل پیکربندی بدون نشت و بدون تأخیر (DNR + `Server-Timing`)
- سرویس‌ورکر پس‌زمینه (`background.js` و `shared/v15-engine.js`) قوانین پویا را در `chrome.declarativeNetRequest` نصب کرده و پیکربندی لحظه‌ای (پروفایل کشور، وضعیت ۱۲ سپر، `noiseBase` و پرچم‌های گارد صفحه) را از طریق هدر `server-timing` (`nooty_cfg`) تحویل می‌دهد تا `shield.js` در `document_start` و محیط `MAIN` world **پیش از اجرای هر اسکریپت سایت** فعال شود.
- در حالت **Stealth Mode**، ویژگی‌های `PerformanceNavigationTiming.prototype.serverTiming` و `toJSON` بازنویسی می‌شوند تا هدر داخلی `nooty_cfg` از دید اسکریپت‌های صفحه پنهان بماند.

### ۲. بازگشایی اختصاصی Google Flow (`flow.google.com` و `labs.google`)
- قانون `flowBlockRoute` در `declarativeNetRequest` به همراه شنونده‌های `webNavigation` و `flow-freeze.js` از انتقال به `/unsupported-country` جلوگیری کرده و در صورت ریدایرکت، تب را به‌صورت کنترل‌شده (حداکثر ۲ بار در ۶۰ ثانیه) به ریشهٔ حساب (`/u/{index}/`) بازمی‌گرداند.
- اسکریپت `flow-unlock.js` (`MAIN` world) متدهای `window.fetch` و `XMLHttpRequest` را برای `/data/batchexecute` رهگیری کرده و پاسخ‌های RPCهای **`cPZSdc`** و **`KV2T2d`** را در هر دو قالب **JSON** و **Protobuf-Base64 (Varint)** با بازمحاسبهٔ دقیق طول فریم‌ها اصلاح می‌کند.

### ۳. محافظت بهینه از اثرانگشت دیجیتال و جلوگیری از نشت IP/DNS
- **بذر قطعی مخصوص هر دامنه:** کلید محلی ۲۵۶ بیتی (`installSecret` در `storage.local`) با نام دامنهٔ ثبت‌شده (eTLD+1) و الگوریتم **FNV-1a 32-bit** ترکیب شده و یک PRNG از نوع **Mulberry32** را مقداردهی می‌کند؛ بنابراین خروجی `Canvas` (بهینه‌سازی‌شده با گام مستقیم و `{ willReadFrequently: true }`)، `AudioContext`، `ClientRects / TextMetrics` و `WebGL / GPUAdapterInfo` در یک سایت کاملاً پایدار و بین سایت‌های مختلف متفاوت است.
- **مخفی‌کاری بومی (`Function.prototype.toString`):** تمام توابع و Getterهای بازنویسی‌شده در یک `WeakSet` ثبت می‌شوند تا خروجی `toString()` دقیقاً به شکل `[native code]` برگردد.
- **قفل هوشمند WebRTC و DNS Prefetch:** با بررسی `levelOfControl` در `chrome.privacy.network`، سیاست `webRTCIPHandlingPolicy` روی `disable_non_proxied_udp` (همراه با `iceTransportPolicy: "relay"`) و `networkPredictionEnabled` روی `false` تنظیم می‌شود تا بدون تداخل با افزونه‌های VPN دیگر، از نشت IP و DNS جلوگیری شود.
- **مدیریت هوشمند CSP در Web Workers:** ورکرهای هم‌مبدا بدون `Sync XHR` از طریق `Blob` + `importScripts` با آزادسازی خودکار حافظه (`URL.revokeObjectURL`) و رعایت سیاست سخت‌گیرانهٔ `worker-src` محافظت می‌شوند.
- **پشتیبانی از DoH (`RFC 8484`) و Split Proxy (`PAC`):** ماژول `shared/dns.js` بسته‌های استاندارد `DNS Wireformat (A-Record)` را کدگذاری و با هر دو متد `GET` و `POST` تست می‌کند. در حالت `Split Proxy`، اسکریپت PAC پویا فقط دامنه‌های تحریم‌شده را از پروکسی محلی عبور می‌دهد و در حضور افزونه‌های VPN کروم، کنترل پروکسی را به آن‌ها واگذار می‌کند.

### ۴. استثنای خودکار ایران و معماری کاملاً محلی (`Zero Telemetry`)
- تمام دامنه‌های `.ir` به‌صورت بومی و فهرست روزانهٔ [`bootmortis/iran-hosted-domains`](https://github.com/bootmortis/iran-hosted-domains) از طریق `chrome.alarms` با مکانیزم کاهش ایمن قوانین DNR مستثنا می‌شوند.
- **صفر تله‌متری:** تمام پردازش‌ها، امتیازدهی‌ها، گزارش‌های فعالیت و تنظیمات به‌صورت ۱۰۰٪ محلی روی دستگاه کاربر انجام و ذخیره می‌شوند و هیچ داده‌ای به هیچ سروری ارسال نمی‌گردد.

---

## ❓ پرسش‌های متداول (FAQ)

- **آیا سپر نوتی با افزونه‌های VPN کروم تداخل دارد؟**
  خیر؛ از نسخهٔ `1.5.51` سپر نوتی سطح کنترل پروکسی و WebRTC را بررسی می‌کند، هرگز تنظیمات افزونهٔ VPN شما را قطع یا بازنویسی نمی‌کند و هنگام تغییر سرور VPN به‌طور خودکار با کشور جدید هماهنگ می‌شود.
- **چرا روی سایت‌های ایرانی و درگاه‌های بانکی کار نمی‌کند؟**
  برای جلوگیری از اختلال در پرداخت‌های بانکی و سرویس‌های داخلی، تمام دامنه‌های `.ir` و فهرست سایت‌های میزبانی‌شده در ایران به‌صورت خودکار مستثنا هستند.
- **اگر یک سایت خارجی به هم ریخت چه کار کنم؟**
  پنجرهٔ افزونه را باز کنید و روی دکمهٔ **«تعمیر سایت»** بزنید؛ سپرهای سنگین اثرانگشت فقط روی همان دامنه متوقف می‌شوند و امنیت اصلی حفظ می‌شود.

---

## 🌍 English Summary & SEO Overview

**NootyShield (`v1.5.51`)** is a **free, 100% open-source, zero-build Manifest V3 Chromium extension** for **Ad Blocking, Anti-Tracking, Anti-Phishing, WebRTC/DNS Leak Protection, Deterministic Anti-Fingerprinting, Google Flow/Gemini Unblocking, and seamless Chrome VPN Extension Harmony**.

- **Zero-Conflict Chrome VPN Extension Coexistence:** Respects `levelOfControl` on `chrome.proxy.settings` & `chrome.privacy.network` and auto-syncs exit country immediately via `proxy.settings.onChange`.
- **Network & Cosmetic Ad Blocker:** Zero-CPU `declarativeNetRequest` ad/tracker/social-pixel blocking, dynamic cosmetic element hiding, pop-up blocker, and automatic URL tracking parameter stripper (`utm_*`, `fbclid`, `gclid`, etc.).
- **12 Anti-Fingerprinting Shields:** Deterministic per-domain seeds (FNV-1a + Mulberry32) for Timezone, Locale, Geolocation, Fonts, WebRTC, Voices, Keyboard, Workers, Canvas, WebGL/WebGPU, AudioContext, and ClientRects with native `toString()` stealth.
- **Local-First & Zero Telemetry:** All activity logs, privacy/security scores, custom blocklists, and JSON backups stay 100% local on your device. Auto-exempts `.ir` and Iran-hosted domains.

> **Keywords:** `NootyShield`, `سپر نوتی`, `Ad Blocker Chrome Extension`, `تبلیغ شکن کروم`, `Anti-Fingerprinting Manifest V3`, `WebRTC Leak Protection`, `DNS Leak Protection`, `Chrome VPN Extension Compatible`, `Google Flow Unblocker`, `Anti-Phishing Extension`, `Privacy Shield`, `تحریم شکن بدون VPN`, `DoH`, `Split Proxy`, `Open Source Privacy Extension`
