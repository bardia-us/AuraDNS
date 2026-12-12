# AuraDNS

[فارسی](#فارسی) · [English](#english) · [دانلود / Download](https://github.com/bardia-us/AuraDNS/releases/latest)

## فارسی

AuraDNS ابزار سبک تغییر DNS در ویندوز است. می‌تونی برای کارت شبکهٔ دلخواهت یک پروفایل آماده انتخاب کنی یا آدرس‌های IPv4 را دستی وارد کنی.

1. یکی از دو فایل ZIP مخصوص Windows x64 را از [بخش Releases](https://github.com/bardia-us/AuraDNS/releases) دانلود و استخراج کن. **Portable** با ‎.NET همراه برنامه اجرا می‌شود. **Lite** کوچک‌تر است و به [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) نصب‌شده نیاز دارد.
2. `AuraDNS.exe` را اجرا کن. هر دو نسخه بدون نصاب AuraDNS اجرا می‌شوند.
3. کارت شبکه و پروفایل DNS را انتخاب کن، **Apply DNS** را بزن و درخواست دسترسی ویندوز را تأیید کن.
4. برای پاک کردن DNS دستی، همان کارت را انتخاب کن و **Automatic** را بزن. بعد از تأیید، پیام **Automatic DNS confirmed** نمایش داده می‌شود.

وضعیت واقعی DNS کارت جدا از پروفایل انتخابی نمایش داده می‌شود. تغییرها فقط روی DNS نسخهٔ IPv4 کارت انتخابی اعمال می‌شوند. عدد ICMP زمان پاسخ پینگ به آدرس DNS اصلی است.

در نسخهٔ ۱.۱.۱، چرخ‌دندهٔ بالای پنجره تنظیمات را باز می‌کند. گزینه‌های ورود به ویندوز، شروع کوچک‌شده و ماندن کنار ساعت از بخش **General** قابل تنظیم‌اند. در **Tools** می‌توانی کش DNS ویندوز را پاک کنی یا با پرس‌وجوی واقعی DNS پروفایل‌ها را مقایسه کنی. پیشنهاد سریع‌ترین پروفایل به‌صورت خودکار اعمال نمی‌شود. **Backup** برای خروجی و ادغام پروفایل‌های دلخواه و **About** برای بررسی آپدیت است.

## English

AuraDNS is a lightweight DNS changer for Windows. Choose a preset or enter custom IPv4 DNS addresses for the network adapter you want to configure.

1. Download either Windows x64 ZIP from [Releases](https://github.com/bardia-us/AuraDNS/releases) and extract it. **Portable** includes its .NET runtime. The smaller **Lite** build uses an installed [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
2. Run `AuraDNS.exe`. Both editions run without an AuraDNS installer.
3. Select a network adapter and DNS profile, click **Apply DNS**, and approve the Windows prompt.
4. To clear manually set DNS, select the same adapter and click **Automatic**. AuraDNS shows **Automatic DNS confirmed** after verification.

The current adapter DNS is displayed separately from the selected profile. Changes apply to IPv4 DNS on the selected adapter. The ICMP value shows ping round-trip time to the primary DNS address.

In version 1.1.1, the gear in the title bar opens Settings. **General** controls Windows startup, starting minimized, and staying in the system tray when closing. Use **Tools** to clear the Windows DNS cache or benchmark profiles with real DNS queries. The recommended profile is applied only if you choose it. **Backup** exports and merges custom profiles, and **About** checks for updates.
