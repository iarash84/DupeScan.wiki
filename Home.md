# ویکی DupeScan | DupeScan Wiki

[فارسی](#فارسی) · [English](#english)

**مخزن پروژه / Project Repository:** https://github.com/iarash84/DupeScan

---

# فارسی

<div dir="rtl" align="right">

## معرفی

**DupeScan** یک ابزار خط فرمان سریع و امن برای Windows است که با زبان Rust نوشته شده و برای پیدا کردن فایل‌های تکراری بر اساس محتوای واقعی فایل طراحی شده است.

DupeScan فقط نام فایل‌ها را مقایسه نمی‌کند. ابتدا فایل‌ها را بر اساس اندازه دسته‌بندی می‌کند و سپس برای فایل‌های هم‌اندازه، هش **BLAKE3** محاسبه می‌کند. فقط فایل‌هایی که هم اندازه و هم هش یکسان داشته باشند به‌عنوان فایل تکراری در نظر گرفته می‌شوند.

این ابزار فقط عملیات اسکن و گزارش‌گیری انجام می‌دهد و **هیچ فایل یا پوشه‌ای را حذف، جابه‌جا یا تغییر نمی‌دهد**.

**نسخه فعلی:** `0.1.0`

## قابلیت‌ها

- اسکن بازگشتی یک پوشه یا چند مسیر
- اسکن تمام دیسک‌های محلی Windows
- امکان درنظر گرفتن درایوهای removable
- تشخیص فایل‌های تکراری بر اساس اندازه و BLAKE3
- هش‌گذاری موازی با تعداد thread قابل تنظیم
- پردازش دو مرحله‌ای برای کاهش مصرف حافظه
- پشتیبانی از فیلترهای `include` و `exclude`
- تشخیص hard link در فایل‌سیستم Windows
- جلوگیری از محاسبه چندباره فضای قابل‌بازیابی برای hard linkها
- گزارش متنی خوانا
- خروجی JSON برای اسکریپت‌ها و ابزارهای دیگر
- نمایش progress bar هنگام اسکن و هش‌گذاری
- لغو امن عملیات با `Ctrl+C`
- ثبت خطاهای غیرمرگبار در بخش warnings
- جلوگیری از ایجاد فایل گزارش ناقص هنگام لغو یا خطای نوشتن

## DupeScan چگونه کار می‌کند؟

فرآیند تشخیص فایل‌های تکراری در چند مرحله انجام می‌شود:

1. **اسکن اولیه:** مسیرها به‌صورت بازگشتی پیمایش می‌شوند و تعداد فایل‌ها بر اساس اندازه ثبت می‌شود.
2. **انتخاب کاندیداها:** فایل‌هایی با اندازه منحصربه‌فرد کنار گذاشته می‌شوند، چون امکان تکراری بودن ندارند.
3. **اسکن دوم:** مسیر فایل‌هایی که اندازه مشترک دارند جمع‌آوری می‌شود.
4. **هش‌گذاری:** محتوای فایل‌های کاندیدا به‌صورت stream و موازی با BLAKE3 هش می‌شود.
5. **گروه‌بندی:** فایل‌هایی که اندازه و هش یکسان دارند در یک گروه تکراری قرار می‌گیرند.
6. **بررسی فایل فیزیکی:** شناسه فایل بررسی می‌شود تا hard linkها از کپی‌های مستقل تشخیص داده شوند.
7. **گزارش:** گروه‌های تکراری، فضای قابل‌بازیابی، آمار عملکرد و warningها نمایش داده می‌شوند.

> DupeScan یک ابزار read-only است و هیچ فایل یا پوشه‌ای را تغییر نمی‌دهد.

## پیش‌نیازها

برای ساخت پروژه به موارد زیر نیاز دارید:

- Windows
- Rust toolchain
- Cargo
- PowerShell یا یک terminal سازگار

برای نصب Rust می‌توانید از وب‌سایت رسمی Rust استفاده کنید:

https://www.rust-lang.org/tools/install

## دریافت و ساخت پروژه

مخزن را clone کنید:

<div dir="ltr" align="left">

```powershell
git clone https://github.com/iarash84/DupeScan.git
cd DupeScan
```

</div>

نسخه release را build کنید:

<div dir="ltr" align="left">

```powershell
cargo build --release
```

</div>

فایل اجرایی در مسیر زیر ایجاد می‌شود:

<div dir="ltr" align="left">

```text
target\release\dupescan.exe
```

</div>

همچنین می‌توانید برنامه را مستقیماً با Cargo اجرا کنید:

<div dir="ltr" align="left">

```powershell
cargo run --release -- scan .
```

</div>

## استفاده پایه

نمایش راهنمای اصلی:

<div dir="ltr" align="left">

```powershell
dupescan --help
```

</div>

نمایش راهنمای دستور scan:

<div dir="ltr" align="left">

```powershell
dupescan scan --help
```

</div>

اسکن پوشه فعلی:

<div dir="ltr" align="left">

```powershell
dupescan scan .
```

</div>

اسکن یک پوشه مشخص:

<div dir="ltr" align="left">

```powershell
dupescan scan "C:\Users\Admin\Downloads"
```

</div>

## مثال‌های کاربردی

### اسکن تمام دیسک‌های محلی

<div dir="ltr" align="left">

```powershell
dupescan scan --all-disks
```

</div>

### اسکن تمام دیسک‌ها همراه با درایوهای removable

<div dir="ltr" align="left">

```powershell
dupescan scan --all-disks --include-removable
```

</div>

### نادیده گرفتن فایل‌های کوچک‌تر از 10 MiB

<div dir="ltr" align="left">

```powershell
dupescan scan . --min-size 10 MB
```

</div>

### اسکن فقط تصاویر JPEG و PNG

<div dir="ltr" align="left">

```powershell
dupescan scan . --include "*.jpg" --include "*.png"
```

</div>

### اسکن چند فرمت ویدیویی

<div dir="ltr" align="left">

```powershell
dupescan scan . --include "*.{mp4,mkv,avi,mov}"
```

</div>

### نادیده گرفتن پوشه‌های توسعه

<div dir="ltr" align="left">

```powershell
dupescan scan . --exclude node_modules --exclude target --exclude .git
```

</div>

### ترکیب include و exclude

<div dir="ltr" align="left">

```powershell
dupescan scan . --include "*.jpg" --exclude "**/thumbnails/**"
```

</div>

در صورت تطابق هم‌زمان، `exclude` اولویت دارد.

### استفاده از 8 thread برای هش‌گذاری

<div dir="ltr" align="left">

```powershell
dupescan scan . --threads 8
```

</div>

### نمایش هش BLAKE3 در گزارش

<div dir="ltr" align="left">

```powershell
dupescan scan . --show-hash
```

</div>

### ذخیره گزارش متنی

<div dir="ltr" align="left">

```powershell
dupescan scan . --output duplicates.txt
```

</div>

### تولید خروجی JSON

<div dir="ltr" align="left">

```powershell
dupescan scan . --format json --output duplicates.json
```

</div>

### اجرا بدون progress bar

برای اسکریپت‌ها و محیط‌های CI:

<div dir="ltr" align="left">

```powershell
dupescan scan . --no-progress --format json --output duplicates.json
```

</div>

## فیلترها

گزینه `--include` فقط روی فایل‌ها اعمال می‌شود و مانع پیمایش پوشه‌ها نمی‌شود.

گزینه `--exclude` روی فایل‌ها و پوشه‌ها اعمال می‌شود. اگر یک پوشه exclude شود، زیرشاخه آن نیز پیمایش نخواهد شد.

هر دو گزینه را می‌توان چند بار استفاده کرد.

| الگو | کاربرد |
|---|---|
| `*.jpg` | فایل‌های JPEG در هر عمق |
| `*.{jpg,png}` | فایل‌های JPEG و PNG |
| `node_modules` | هر ورودی با این نام |
| `**/target/**` | محتوای پوشه‌های `target` |
| `documents/**/*.pdf` | فایل‌های PDF زیر `documents` |
| `C:/Windows/**` | شاخه Windows هنگام اسکن کامل دیسک |

## حداقل اندازه فایل

گزینه `--min-size` یک عدد صحیح همراه با یکی از واحدهای زیر می‌پذیرد:

`B`, `KB`, `MB`, `GB`, `TB`, `KiB`, `MiB`, `GiB`, `TiB`

محاسبه واحدها بر پایه 1024 انجام می‌شود.

نمونه‌ها:

<div dir="ltr" align="left">

```text
500
500B
10KB
25MB
2GB
1TB
```

</div>

مقادیر اعشاری مانند `1.5GB` پشتیبانی نمی‌شوند.

## Hard Link و فضای قابل‌بازیابی

در Windows ممکن است چند مسیر متفاوت به یک فایل فیزیکی واحد اشاره کنند. این مسیرها hard link هستند.

DupeScan این وضعیت را تشخیص می‌دهد و مسیرهای hard link را چند بار در محاسبه فضای قابل‌بازیابی حساب نمی‌کند.

اگر شناسه فیزیکی یک فایل قابل خواندن نباشد، DupeScan آن فایل را قابل حذف فرض نمی‌کند. به همین دلیل تخمین فضای قابل‌بازیابی محافظه‌کارانه است.

## خروجی

DupeScan دو قالب اصلی خروجی دارد.

### خروجی متنی

قالب پیش‌فرض `text` شامل موارد زیر است:

- خلاصه اسکن
- گروه‌های فایل تکراری
- فضای قابل‌بازیابی
- آمار عملکرد
- warnings

### خروجی JSON

قالب `json` برای استفاده در اسکریپت‌ها، automation و ابزارهای دیگر مناسب است و شامل اطلاعات ساختاریافته درباره نتایج اسکن است.

اگر گزینه `--output` مشخص نشود، گزارش روی standard output نوشته می‌شود و پیام‌های شروع و progress روی standard error قرار می‌گیرند.

## کدهای خروج

| کد | معنی |
|---|---|
| `0` | اجرای موفق |
| `1` | خطای برنامه |
| `130` | لغو توسط `Ctrl+C` |

در صورت لغو هنگام اسکن یا هش‌گذاری، فایل گزارش ناقص ایجاد نمی‌شود.

## امنیت داده

DupeScan برای شناسایی فایل‌های تکراری طراحی شده است، نه حذف آن‌ها.

این برنامه:

- فایل‌ها را حذف نمی‌کند.
- فایل‌ها را تغییر نمی‌دهد.
- فایل‌ها را جابه‌جا نمی‌کند.
- فقط metadata و محتوای لازم برای محاسبه hash را می‌خواند.
- در صورت لغو، گزارش ناقص باقی نمی‌گذارد.

تصمیم درباره حذف فایل‌های تکراری کاملاً بر عهده کاربر است.

## بررسی و توسعه

قبل از ارسال تغییرات، دستورات زیر را اجرا کنید:

<div dir="ltr" align="left">

```powershell
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

</div>

## ساختار کلی پروژه

کد منبع در پوشه `src` قرار دارد و بخش‌های اصلی پروژه شامل ماژول‌های مربوط به موارد زیر است:

- CLI
- Scanner
- Duplicate detection
- Hashing
- Reporting
- System and Windows filesystem handling
- Progress reporting
- Cancellation
- Diagnostics and error handling

## مشارکت

برای مشارکت در پروژه:

1. مخزن را fork کنید.
2. یک branch جدید بسازید.
3. تغییرات را اعمال کنید.
4. تست‌ها و بررسی‌های کد را اجرا کنید.
5. commit واضح ایجاد کنید.
6. Pull Request ارسال کنید.

برای گزارش اشکال یا پیشنهاد قابلیت جدید می‌توانید از بخش Issues مخزن استفاده کنید.

## مجوز

DupeScan تحت مجوز **MIT** منتشر شده است.

استفاده، تغییر و بازتوزیع پروژه با رعایت شرایط فایل `LICENSE` مجاز است.

## لینک‌ها

- مخزن پروژه: https://github.com/iarash84/DupeScan
- Issues: https://github.com/iarash84/DupeScan/issues
- License: https://github.com/iarash84/DupeScan/blob/main/LICENSE
- README: https://github.com/iarash84/DupeScan/blob/main/README.md

---

</div>

# English

## Overview

**DupeScan** is a fast and safe Windows command-line tool written in Rust for finding duplicate files by their actual content.

DupeScan does not rely on filenames alone. It first groups files by size and then calculates a **BLAKE3** hash for same-size candidates. Files are considered duplicates only when both their size and hash match.

The tool only scans and reports results. It **never deletes, moves, or modifies files or directories**.

**Current version:** `0.1.0`

## Features

- Recursive scanning of directories and multiple filesystem roots
- Automatic scanning of all local Windows disks
- Optional inclusion of removable drives
- Duplicate detection using file size and BLAKE3
- Parallel hashing with a configurable worker count
- Memory-conscious two-pass candidate discovery
- Repeatable `include` and `exclude` filters
- Windows hard-link detection
- Conservative recoverable-space calculation
- Human-readable text reports
- Structured JSON output
- Progress indicators during scanning and hashing
- Safe cancellation with `Ctrl+C`
- Non-fatal filesystem errors collected as warnings
- Protection against incomplete report files after cancellation or write failures

## How DupeScan Works

Duplicate detection is performed in several stages:

1. **First pass:** filesystem roots are traversed and file counts are recorded by size.
2. **Candidate selection:** sizes seen only once are discarded because those files cannot have duplicates.
3. **Second pass:** paths are retained only for files with repeated sizes.
4. **Hashing:** candidate contents are streamed and hashed in parallel using BLAKE3.
5. **Grouping:** files are considered duplicates only when both size and hash match.
6. **Physical-file analysis:** file identities are inspected to distinguish independent copies from hard-link aliases.
7. **Reporting:** duplicate groups, recoverable space, performance statistics, and warnings are rendered.

> DupeScan is a read-only scanner and reporter. It does not modify files or directories.

## Requirements

To build the project you need:

- Windows
- Rust toolchain
- Cargo
- PowerShell or another compatible terminal

Install Rust from the official Rust website:

https://www.rust-lang.org/tools/install

## Clone and Build

Clone the repository:

```powershell
git clone https://github.com/iarash84/DupeScan.git
cd DupeScan
```

Build the release version:

```powershell
cargo build --release
```

The executable will be created at:

```text
target\release\dupescan.exe
```

You can also run the project directly through Cargo:

```powershell
cargo run --release -- scan .
```

## Basic Usage

Show general help:

```powershell
dupescan --help
```

Show scan command help:

```powershell
dupescan scan --help
```

Scan the current directory:

```powershell
dupescan scan .
```

Scan a specific directory:

```powershell
dupescan scan "C:\Users\Admin\Downloads"
```

## Practical Examples

### Scan all local disks

```powershell
dupescan scan --all-disks
```

### Include removable drives

```powershell
dupescan scan --all-disks --include-removable
```

### Ignore files smaller than 10 MiB

```powershell
dupescan scan . --min-size 10 MB
```

### Scan only JPEG and PNG images

```powershell
dupescan scan . --include "*.jpg" --include "*.png"
```

### Scan multiple video formats

```powershell
dupescan scan . --include "*.{mp4,mkv,avi,mov}"
```

### Exclude common development directories

```powershell
dupescan scan . --exclude node_modules --exclude target --exclude .git
```

### Combine include and exclude filters

```powershell
dupescan scan . --include "*.jpg" --exclude "**/thumbnails/**"
```

When both match, `exclude` takes precedence.

### Use 8 hashing workers

```powershell
dupescan scan . --threads 8
```

### Show BLAKE3 hashes in the report

```powershell
dupescan scan . --show-hash
```

### Save a text report

```powershell
dupescan scan . --output duplicates.txt
```

### Generate JSON output

```powershell
dupescan scan . --format json --output duplicates.json
```

### Run without progress output

Useful for scripts and CI environments:

```powershell
dupescan scan . --no-progress --format json --output duplicates.json
```

## Filters

The `--include` option applies only to files and does not stop directory traversal.

The `--exclude` option applies to both files and directories. Excluding a directory prevents traversal of its entire subtree.

Both options may be repeated.

| Pattern | Matches |
|---|---|
| `*.jpg` | JPEG files at any depth |
| `*.{jpg,png}` | JPEG and PNG files |
| `node_modules` | Any entry named `node_modules` |
| `**/target/**` | Everything inside `target` directories |
| `documents/**/*.pdf` | PDF files below `documents` |
| `C:/Windows/**` | The Windows tree during a full-disk scan |

## Minimum File Size

The `--min-size` option accepts an integer followed by one of these units:

`B`, `KB`, `MB`, `GB`, `TB`, `KiB`, `MiB`, `GiB`, `TiB`

Units use binary multiples based on 1024.

Examples:

```text
500
500B
10KB
25MB
2GB
1TB
```

Decimal values such as `1.5GB` are not supported.

## Hard Links and Recoverable Space

On Windows, multiple paths may refer to the same physical file. These paths are hard links.

DupeScan detects this condition and does not count hard-link aliases multiple times when estimating recoverable space.

If a physical file identity cannot be read, DupeScan does not assume that path is removable. This keeps the recoverable-space estimate conservative.

## Output

DupeScan provides two primary output formats.

### Text Output

The default `text` format contains:

- Scan summary
- Duplicate groups
- Recoverable space
- Performance statistics
- Warnings

### JSON Output

The `json` format provides structured output suitable for scripts, automation, and integration with other tools.

Without `--output`, reports are written to standard output while startup and progress messages are written to standard error.

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | Successful execution |
| `1` | Application error |
| `130` | Cancelled with `Ctrl+C` |

Cancellation during scanning or hashing does not create an incomplete report file.

## Data Safety

DupeScan is designed to identify duplicate files, not delete them.

The application:

- Does not delete files.
- Does not modify files.
- Does not move files.
- Reads only the metadata and content required for duplicate detection and hashing.
- Does not leave incomplete report files after cancellation.

The decision to remove any duplicate file remains entirely with the user.

## Development Checks

Before submitting changes, run:

```powershell
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

## Project Structure

Source code is located under `src`. The main modules cover:

- CLI
- Scanner
- Duplicate detection
- Hashing
- Reporting
- System and Windows filesystem handling
- Progress reporting
- Cancellation
- Diagnostics and error handling

## Contributing

To contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Run formatting, linting, and tests.
5. Create a clear commit.
6. Open a Pull Request.

Use the repository Issues section to report bugs or suggest new features.

## License

DupeScan is released under the **MIT License**.

Use, modification, and redistribution are permitted under the terms described in the repository `LICENSE` file.

## Links

- Project repository: https://github.com/iarash84/DupeScan
- Issues: https://github.com/iarash84/DupeScan/issues
- License: https://github.com/iarash84/DupeScan/blob/main/LICENSE
- README: https://github.com/iarash84/DupeScan/blob/main/README.md
