# Nooty | اکوسیستم متن‌باز نوتی

![Language](https://img.shields.io/badge/Language-Go%20%C2%B7%20PHP%20%C2%B7%20HTML-00ADD8?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Web%20%C2%B7%20CLI-2563eb?style=for-the-badge)


<p align="center">
  <a href="docs/cli-fa.md">📖 راهنمای فارسی</a> ·
  <a href="docs/cli-en.md">📘 English guide</a> ·
  <a href="CONTRIBUTING.md">🤝 Contribute</a>
</p>


Nooty مجموعه‌ای از ابزارهای وب و ابزارهای خط فرمان است. این مخزن کد منبع ابزارهای نوتی و دستیار برنامه‌نویسی NootyCLI را در بر می‌گیرد.

[وب‌سایت نوتی](https://nooty.ir) · [وب‌سایت CLI](https://cli.nooty.ir) · [گزارش مشکل](https://github.com/parsaprz429/Nooty/issues)

<div dir="rtl" lang="fa">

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

</div>

<div dir="ltr" lang="en">

## English overview

Nooty is an open-source collection of web utilities and a Go-based AI coding terminal. The repository groups independent tools under one project so users can browse their source and follow tool-specific guides.

| Project | Purpose | Guide |
| --- | --- | --- |
| NootyCLI | Terminal coding assistant | [CLI](NootyCLI/README.md) |
| NootyCLI Beta | Experimental CLI edition | [Beta](NootyCLI/Beta/README.md) |
| NootyPlus | PHP search interface | [Search](nooty-plus/README.md) |
| NootyCPS | Clicks-per-second test | [CPS](nooty-cps/README.md) |
| Frequency Generator | Browser audio playback | [Audio](Hearing%20test/README.md) |
| NootyHide | Browser text utility | [Source](nooty-hide/index.html) |
| NootySpeedTest | Website availability interface | [Source](nooty-speedtest/index.php) |
| NootyShield | Separate project directory | [Project README](NootyShield/ReadMe.md) |

## Getting started

Install Go to build either CLI edition from the repository root.

```bash
go build -o nooty NootyCLI/nooty.go
./nooty
```

For the experimental edition, build `NootyCLI/Beta/nooty.go` as a separate executable. Configure a compatible model provider before sending requests. The browser tools can be opened locally as described in their guides. PHP pages require a PHP runtime and any services they depend on.

## Developer resources

- [English CLI developer guide](docs/cli-en.md)
- [راهنمای فنی فارسی CLI](docs/cli-fa.md)
- [Contributing](CONTRIBUTING.md)
- [License](LICENSE)

[راهنمای مشارکت / Contributing](CONTRIBUTING.md)

</div>
