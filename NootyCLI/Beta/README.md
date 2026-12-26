# 🌌 NootyCLI Beta

![Version](https://img.shields.io/badge/Version-0.3.0-6f42c1?style=for-the-badge)
![Go](https://img.shields.io/badge/Language-Go-00ADD8?style=for-the-badge&logo=go)
![Platforms](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux%20%7C%20Windows-2563eb?style=for-the-badge)

[🇮🇷 فارسی](#فارسی) · [🇬🇧 English](#english) · [🏠 Nooty](../../README.md)

<div dir="rtl" lang="fa">

## فارسی

### 🎯 معرفی

نسخه آزمایشی دستیار ترمینال با انتخاب ارائه‌دهنده، نقشه پروژه و حالت‌های کاری بیشتر.

### 📦 پیش‌نیاز

Go را نصب کنید. برای استفاده از مدل میزبانی‌شده به حساب و تنظیمات API نیاز دارید. کد هر نسخه مستقل و مبتنی بر کتابخانه استاندارد Go است.

### 🚀 شروع کار

از ریشه مخزن فرمان ساخت زیر را اجرا کنید. در ویندوز خروجی را با پسوند `.exe` بسازید و از PowerShell اجرا کنید.

</div>

```bash
go build -trimpath -o nooty-beta NootyCLI/Beta/nooty.go
./nooty-beta
```

<div dir="rtl" lang="fa">

### 💻 استفاده

با فرمان `/config` مدل را تنظیم کنید. مسیر پروژه را با `/workspace set <path>` انتخاب کنید. برای گفت‌وگو از `/mode chat` و برای کار تعاملی از `/mode cli` استفاده کنید. فرمان `/help` راهنمای نسخه جاری را نمایش می‌دهد.

### 📚 راهنمای تخصصی

[راهنمای فنی فارسی](../../docs/cli-fa.md) شامل ساختار کد، جریان اجرا، فرمان‌ها و عیب‌یابی است. نصب‌کننده Bash نیز در همین پوشه قرار دارد. پیش از اجرا محتوای آن را بخوانید.

</div>

<div dir="ltr" lang="en">

## English

### 🎯 Overview

The experimental terminal assistant with provider selection, a workspace map and additional modes.

### 📦 Requirements

Install Go. Hosted models require a compatible API account and configuration. Each edition is a standalone Go source file using the standard library. The repository does not pin a minimum Go version in a go.mod file.

### 🚀 Getting started

Run the build and launch commands above from the repository root. On Windows, use an `.exe` output name and launch it in PowerShell.

### 💻 Usage

Use `/config` to configure the model and `/workspace set <path>` to select a project. Choose `/mode chat` for conversation or `/mode cli` for interactive work. Run `/help` for the edition's command reference.

### 📚 Developer reference

[English developer guide](../../docs/cli-en.md) covers the source layout, execution flow, commands and troubleshooting. A Bash installer is available in this directory. Read it before running it.

</div>

[🤝 Contributing](../../CONTRIBUTING.md) · [📄 License](../../LICENSE)
