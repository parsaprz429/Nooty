# NootyCLI Beta

![Version](https://img.shields.io/badge/v0.3.0-6f42c1?style=flat-square)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Platforms](https://img.shields.io/badge/macOS%20%7C%20Linux%20%7C%20Windows-2563eb?style=flat-square)
![Beta](https://img.shields.io/badge/Beta-e67e22?style=flat-square)

[فارسی](#persian) · [English](#english) · [Nooty](../../README.md)

---

<a name="persian"></a>

<h2 dir="rtl" align="right">فارسی</h2>

<p dir="rtl" align="right">نسخه آزمایشی دستیار ترمینال با انتخاب ارائه‌دهنده مدل و نقشه فضای کاری.</p>

<h3 dir="rtl" align="right">شروع کار</h3>

<p dir="rtl" align="right">Go را نصب کنید و از ریشه مخزن فرمان‌های زیر را اجرا کنید. در ویندوز نام خروجی را با پسوند exe انتخاب کنید.</p>

```bash
go build -trimpath -o nooty-beta NootyCLI/Beta/nooty.go
./nooty-beta
```

<h3 dir="rtl" align="right">استفاده</h3>

<p dir="rtl" align="right">با فرمان <code>/config</code> مدل را تنظیم کنید. مسیر پروژه را با <code>/workspace set &lt;path&gt;</code> انتخاب کنید. برای گفت‌وگو از <code>/mode chat</code> و برای کار تعاملی از <code>/mode cli</code> استفاده کنید.</p>

<p dir="rtl" align="right"><a href="../../docs/cli-fa.md">راهنمای فنی فارسی</a> شامل ساختار کد، فرمان‌ها و عیب‌یابی است.</p>

---

## English

The experimental terminal assistant with provider selection and a workspace map.

### Getting started

Install Go and run the commands above from the repository root. On Windows, use an `.exe` output name and launch it from PowerShell.

### Usage

Use `/config` to configure the model and `/workspace set <path>` to select an existing project directory. Choose `/mode chat` for conversation or `/mode cli` for interactive work. Run `/help` for the edition's command reference.

### Developer resources

- [Source code](nooty.go)
- [English developer guide](../../docs/cli-en.md)
- [Contributing](../../CONTRIBUTING.md)
- [License](../../LICENSE)
