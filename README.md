# Nooty

**Open-source developer tools and browser utilities**

[فارسی](#persian) · [English](#english) · [Documentation](docs/README.md)

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![License](https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square)

---

<a name="persian"></a>

<h2 dir="rtl" align="right">فارسی</h2>

<p dir="rtl" align="right">نوتی مجموعه‌ای متن‌باز از ابزارهای وب و دستیار برنامه‌نویسی ترمینالی است. در این مخزن می‌توانید کد منبع، راهنمای اجرا و مستندات فنی هر ابزار را پیدا کنید.</p>

<h3 dir="rtl" align="right">ابزارها</h3>

<ul dir="rtl" align="right">
  <li><a href="NootyCLI/README.md">NootyCLI</a> — دستیار برنامه‌نویسی در ترمینال، نوشته‌شده با Go.</li>
  <li><a href="NootyCLI/Beta/README.md">NootyCLI Beta</a> — نسخه آزمایشی با انتخاب ارائه‌دهنده مدل و نقشه فضای کاری.</li>
  <li><a href="nooty-plus/README.md">NootyPlus</a> — رابط جستجوی وب مبتنی بر PHP.</li>
  <li><a href="nooty-cps/README.md">NootyCPS</a> — آزمون تعداد کلیک در ثانیه در مرورگر.</li>
  <li><a href="Hearing%20test/README.md">مولد فرکانس صوتی</a> — پخش فرکانس انتخابی در مرورگر با هشدارهای استفاده.</li>
  <li><a href="nooty-speedtest/README.md">NootySpeedTest</a> — نمایش نتیجه بررسی دسترس‌پذیری وب‌سایت.</li>
  <li><a href="nooty-hide/index.html">NootyHide</a> — رابط وب پروژه.</li>
  <li><a href="NootyShield/ReadMe.md">NootyShield</a> — مستندات پروژه مستقل.</li>
</ul>

<h3 dir="rtl" align="right">شروع کار</h3>

<p dir="rtl" align="right">برای شروع با دستیار ترمینال، Go را نصب کنید و از ریشه مخزن فرمان ساخت زیر را اجرا کنید. راهنمای هر نسخه شامل روش پیکربندی و فرمان‌های تعاملی است.</p>

```bash
go build -o nooty NootyCLI/nooty.go
./nooty
```

[راهنمای فنی فارسی CLI](docs/cli-fa.md) · [راهنمای مشارکت](CONTRIBUTING.md)

---

<div dir="ltr">

## English

Nooty is an open-source collection of developer tools and browser utilities. This repository contains the Go-based NootyCLI coding assistant, a PHP search interface and several standalone web tools.

### Tools

| Project | Purpose |
| --- | --- |
| [NootyCLI](NootyCLI/README.md) | Go-based terminal coding assistant |
| [NootyCLI Beta](NootyCLI/Beta/README.md) | Experimental CLI with provider selection and workspace mapping |
| [NootyPlus](nooty-plus/README.md) | PHP web search interface |
| [NootyCPS](nooty-cps/README.md) | Browser clicks-per-second test |
| [Frequency Generator](Hearing%20test/README.md) | Browser audio frequency playback |
| [NootySpeedTest](nooty-speedtest/README.md) | Website availability results interface |
| [NootyHide](nooty-hide/index.html) | Web interface |
| [NootyShield](NootyShield/ReadMe.md) | Separate project documentation |

### Getting started

Install Go and build the CLI from the repository root using the commands above. For PHP tools, see their individual setup guides.

### Documentation

- [CLI developer guide](docs/cli-en.md) — architecture, commands and troubleshooting
- [Contributing](CONTRIBUTING.md) — reporting issues and submitting changes
- [License](LICENSE) — GNU Affero General Public License v3.0

### Project links

[Website](https://nooty.ir) · [CLI website](https://cli.nooty.ir) · [Issues](https://github.com/parsaprz429/Nooty/issues)

</div>
