# NootyCLI Beta · 0.3.0

![Version: 0.3.0](https://img.shields.io/badge/Version-0.3.0-6f42c1?style=for-the-badge)
![Language: Go](https://img.shields.io/badge/Language-Go-00ADD8?style=for-the-badge&logo=go)
![Platform: macOS · Linux · Windows](https://img.shields.io/badge/Platform-macOS%20%C2%B7%20Linux%20%C2%B7%20Windows-2563eb?style=for-the-badge)
![Status: Beta](https://img.shields.io/badge/Status-Beta-e67e22?style=for-the-badge)

[🇮🇷 راهنمای فارسی](../../docs/cli-fa.md) · [🇬🇧 English guide](../../docs/cli-en.md)


<p align="center">
  <a href="../../docs/cli-fa.md">📖 راهنمای فارسی</a> ·
  <a href="../../docs/cli-en.md">📘 English guide</a> ·
  <a href="../../CONTRIBUTING.md">🤝 Contribute</a>
</p>


نسخه آزمایشی دستیار برنامه‌نویسی NootyCLI با پیاده‌سازی تک‌فایلی Go. نام نسخه در کد **v0.3.0 Titan** است. رفتار و فرمان‌های این نسخه ممکن است تغییر کنند.

[خانه مخزن](../../README.md) · [نسخه اصلی CLI](../README.md) · [وب‌سایت CLI](https://cli.nooty.ir)

## قابلیت‌ها

- گفت‌وگو و حالت‌های `chat`، `cli` و `auto`
- تنظیم ارائه‌دهنده مدل با گزینه‌های Groq، Gemini، DeepSeek، OpenRouter، Ollama، OpenAI و API سفارشی سازگار
- نمایش نقشه پروژه با `/map`
- انتخاب مسیر پروژه، مدیریت یادداشت‌ها و مشاهده تاریخچه
- پاسخ جریانی و رابط متنی تعاملی

فهرست مدل‌ها و دسترسی به سرویس‌ها به حساب و تنظیمات ارائه‌دهنده بستگی دارد. حالت `auto` می‌تواند برخی اقدامات را خودکار تأیید کند. برای شروع از `cli` استفاده کنید و تغییرات پیشنهادی را بررسی کنید.

## ساخت و اجرا

با نصب Go، از ریشه مخزن اجرا کنید.

```bash
go build -trimpath -o nooty-beta NootyCLI/Beta/nooty.go
./nooty-beta
```

در ویندوز نام خروجی را `nooty-beta.exe` انتخاب کنید. نصب‌کننده Bash نیز در [install.sh](install.sh) موجود است. پیش از اجرا آن را بخوانید. نصب‌کننده ممکن است وابستگی‌ها را نصب کند و فایل اجرایی را در مسیر سیستمی قرار دهد.

## پیکربندی

۱. فرمان `/provider` را برای انتخاب ارائه‌دهنده اجرا کنید.

۲. در صورت نیاز با `/config` تنظیمات API و مدل را وارد کنید.

۳. با `/workspace set <path>` مسیر پروژه را تعیین کنید.

۴. با `/mode cli` حالت تعاملی عامل را فعال کنید.

| دستور | کاربرد |
| --- | --- |
| `/help` | راهنمای فرمان‌ها |
| `/model list` | فهرست مدل‌ها |
| `/model set <id>` | انتخاب مدل |
| `/mode chat`، `/mode cli`، `/mode auto` | تغییر حالت |
| `/map` | نمایش نقشه پروژه |
| `/workspace show` | نمایش مسیر پروژه |
| `/memory add <note>` | ذخیره یادداشت |
| `/memory list` | نمایش یادداشت‌ها |
| `/history` | تاریخچه نشست |
| `/exit` | خروج |

## English guide

NootyCLI Beta is the experimental Go version of the Nooty terminal assistant. Build `nooty.go` with Go, launch the binary, and select a provider using `/provider`. Use `/mode cli` for interactive agent tasks and `/map` to view the workspace map. The `auto` mode can approve actions automatically.

## گزارش مشکل

در [GitHub Issues](https://github.com/parsaprz429/Nooty/issues) نام نسخه، سیستم‌عامل و مراحل بازتولید را ثبت کنید. کلید API را منتشر نکنید. [مجوز مخزن](../../LICENSE)

## 💻 سیستم‌عامل‌ها / Platforms

| سیستم‌عامل / OS | روش اجرا / Build and run |
| --- | --- |
| 🍎 macOS | Go build · Terminal |
| 🐧 Linux | Go build · Terminal |
| 🪟 Windows | Go build · PowerShell · `.exe` |

### 🐹 نسخه Go / Go version

کد از کتابخانه استاندارد Go استفاده می‌کند. نسخه حداقل دقیق در فایل go.mod این پوشه مشخص نشده است. با `go version` نسخه نصب‌شده را ببینید.

The source uses the Go standard library. No minimum Go version is pinned in a go.mod file in this directory. Run `go version` to check your installation.

## 📚 مستندات فنی / Technical reference

- [🇮🇷 راهنمای فارسی](../../docs/cli-fa.md) — ساخت، جریان اجرا، توابع و داده‌های محلی
- [🇬🇧 English developer guide](../../docs/cli-en.md) — build, execution flow, functions and local state
