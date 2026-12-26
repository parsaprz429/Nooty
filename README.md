# Nooty | اکوسیستم متن‌باز نوتی

<p align="center">
  <img src="assets/nooty-banner.png" alt="NootyCLI — AI coding assistant | دستیار برنامه‌نویسی نوتی" width="100%">
</p>

<p align="center">
  <a href="docs/cli-fa.md">📖 راهنمای فارسی</a> ·
  <a href="docs/cli-en.md">📘 English guide</a> ·
  <a href="CONTRIBUTING.md">🤝 Contribute</a>
</p>


Nooty مجموعه‌ای از ابزارهای وب و ابزارهای خط فرمان است. این مخزن کد منبع ابزارهای نوتی و دستیار برنامه‌نویسی NootyCLI را در بر می‌گیرد.

[وب‌سایت نوتی](https://nooty.ir) · [وب‌سایت CLI](https://cli.nooty.ir) · [گزارش مشکل](https://github.com/parsaprz429/Nooty/issues)

## ابزارها

| ابزار | کاربرد | کد منبع |
| --- | --- | --- |
| NootyCLI | دستیار هوش مصنوعی در ترمینال برای کار با پروژه‌های برنامه‌نویسی | [CLI](NootyCLI/README.md) |
| NootyCLI Beta | نسخه آزمایشی دستیار ترمینال با تنظیم ارائه‌دهنده مدل و حالت‌های کاری | [Beta](NootyCLI/Beta/README.md) |
| NootyPlus | رابط جستجوی وب | [راهنما](nooty-plus/README.md) |
| NootyCPS | سنجش تعداد کلیک در ثانیه در مرورگر | [راهنما](nooty-cps/README.md) |
| NootyHide | ابزار پردازش متن در مرورگر | [رابط وب](nooty-hide/index.html) |
| NootySpeedTest | بررسی دسترس‌پذیری وب‌سایت‌ها | [رابط وب](nooty-speedtest/index.php) |
| Frequency Generator | تولید فرکانس صوتی در مرورگر | [راهنما](Hearing%20test/README.md) |
| NootyShield | پروژه مستقل در پوشه NootyShield | [مستندات](NootyShield/ReadMe.md) |

## شروع کار با CLI

نسخه موردنظر را انتخاب کنید و راهنمای همان پوشه را بخوانید.

- [راهنمای NootyCLI](NootyCLI/README.md)
- [راهنمای NootyCLI Beta](NootyCLI/Beta/README.md)

هر نسخه یک فایل مستقل Go دارد. برای ساخت از ریشه مخزن، Go را نصب کرده و دستور مناسب را اجرا کنید.

```bash
go build -o nooty NootyCLI/nooty.go
go build -o nooty-beta NootyCLI/Beta/nooty.go
```

برای اجرای فایل ساخته‌شده در macOS یا Linux از `./nooty` یا `./nooty-beta` استفاده کنید. استفاده از مدل‌های میزبانی‌شده به حساب و تنظیمات ارائه‌دهنده نیاز دارد.

## ساختار مخزن

- `NootyCLI/` — نسخه اصلی CLI و نصب‌کننده
- `NootyCLI/Beta/` — نسخه آزمایشی و نصب‌کننده مستقل
- `nooty-cps/`، `nooty-hide/` و `Hearing test/` — ابزارهای مرورگر
- `nooty-plus/` و `nooty-speedtest/` — صفحات PHP
- `NootyShield/` — فایل‌های پروژه NootyShield
- `index.html` — صفحه معرفی اکوسیستم

## مشارکت و مجوز

برای گزارش اشکال، [Issue](https://github.com/parsaprz429/Nooty/issues) باز کنید و نام ابزار، نسخه و مراحل بازتولید را بنویسید. پیش از ارسال تغییرات، شاخه جداگانه بسازید و شرح تغییرات را در Pull Request درج کنید.

مجوز مخزن در [LICENSE](LICENSE) آمده است. برای اطلاعات مربوط به گزارش‌های حساس، [SECURITY.md](SECURITY.md) را ببینید.

## English overview

Nooty is a collection of web utilities and a Go-based AI coding terminal. Browse the [CLI guide](NootyCLI/README.md) and [beta guide](NootyCLI/Beta/README.md) for builds, commands and configuration. Web tools include a click-per-second test, search interface and frequency generator. See the table above for source locations.

Repository license terms are in [LICENSE](LICENSE).

### Browse the source

| Project | Purpose | Guide |
| --- | --- | --- |
| NootyCLI | Go terminal coding assistant | [CLI](NootyCLI/README.md) |
| NootyCLI Beta | Experimental terminal assistant | [Beta](NootyCLI/Beta/README.md) |
| NootyPlus | PHP search interface | [Search](nooty-plus/README.md) |
| NootyCPS | Browser click speed test | [CPS](nooty-cps/README.md) |
| Frequency Generator | Browser audio frequency playback | [Audio](Hearing%20test/README.md) |

### Build the CLI

From the repository root, with Go installed:

```bash
go build -o nooty NootyCLI/nooty.go
go build -o nooty-beta NootyCLI/Beta/nooty.go
```

See the individual guides for configuration and usage. Report issues with the tool name, version and reproduction steps. License terms are in [LICENSE](LICENSE).

[راهنمای مشارکت / Contributing](CONTRIBUTING.md)
