# NootyCLI · 0.2.2

![Version: 0.2.2](https://img.shields.io/badge/Version-0.2.2-6f42c1?style=for-the-badge)
![Language: Go](https://img.shields.io/badge/Language-Go-00ADD8?style=for-the-badge&logo=go)
![Platform: macOS · Linux · Windows](https://img.shields.io/badge/Platform-macOS%20%C2%B7%20Linux%20%C2%B7%20Windows-2563eb?style=for-the-badge)

[🇮🇷 راهنمای فارسی](../docs/cli-fa.md) · [🇬🇧 English guide](../docs/cli-en.md)


<p align="center">
  <a href="../docs/cli-fa.md">📖 راهنمای فارسی</a> ·
  <a href="../docs/cli-en.md">📘 English guide</a> ·
  <a href="../CONTRIBUTING.md">🤝 Contribute</a>
</p>


NootyCLI یک دستیار برنامه‌نویسی در ترمینال است که با Go نوشته شده است. نسخه این پوشه در کد با نام **v0.2.2 Radin Pro** معرفی می‌شود.

[خانه مخزن](../README.md) · [نسخه بتا](Beta/README.md) · [وب‌سایت CLI](https://cli.nooty.ir)

## قابلیت‌ها

- گفت‌وگو با مدل و نمایش پاسخ به‌صورت جریانی
- حالت CLI برای کار با فایل‌های پروژه و اجرای ابزارها
- تنظیم مدل، نقطه اتصال API و مسیر پروژه
- مدیریت یادداشت‌های ماندگار و مشاهده تاریخچه نشست
- پیاده‌سازی تک‌فایلی با کتابخانه استاندارد Go

## پیش‌نیاز و ساخت

Go را نصب کنید. از ریشه مخزن اجرا کنید.

```bash
go build -o nooty NootyCLI/nooty.go
./nooty
```

یا در پوشه `NootyCLI` دستور `go build -o nooty nooty.go` را اجرا کنید. در ویندوز می‌توانید نام خروجی را `nooty.exe` بگذارید.

نصب‌کننده Bash در [install.sh](install.sh) قرار دارد. پیش از اجرا محتوای آن را بررسی کنید.

## شروع کار

در محیط تعاملی از `/config` برای تنظیم API و مدل استفاده کنید. با `/workspace set <path>` مسیر پروژه را تعیین کنید. حالت پیش‌فرض گفت‌وگو است و با `/mode cli` می‌توانید حالت کار با ابزارها را انتخاب کنید. از وارد کردن کلید API در گزارش‌های عمومی خودداری کنید.

| دستور | کاربرد |
| --- | --- |
| `/help` | نمایش راهنما |
| `/mode chat` یا `/mode cli` | تغییر حالت |
| `/model list` | نمایش مدل‌های ارائه‌دهنده |
| `/model show` | نمایش مدل فعلی |
| `/workspace show` | نمایش مسیر پروژه |
| `/memory list` | نمایش یادداشت‌ها |
| `/history` | نمایش تاریخچه نشست |
| `/clear` | پاک کردن صفحه |
| `/exit` | خروج |

## English guide

NootyCLI is a single-file Go terminal assistant for chat and project tasks. Build with `go build -o nooty nooty.go` from this directory. Launch `./nooty`, use `/config` to configure the API and model, and select `/mode cli` for agent mode. Run `/help` for the command reference.

## بازخورد

[GitHub Issues](https://github.com/parsaprz429/Nooty/issues) · [مجوز مخزن](../LICENSE)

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

- [🇮🇷 راهنمای فارسی](../docs/cli-fa.md) — ساخت، جریان اجرا، توابع و داده‌های محلی
- [🇬🇧 English developer guide](../docs/cli-en.md) — build, execution flow, functions and local state
