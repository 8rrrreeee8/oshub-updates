# OSHub Player

[فارسی](#فارسی) | [English](#english)

> **توجه درباره وضعیت فنی:** برخی جزئیات زیر (مثل نام دقیق گزینه‌ها در منوهای شیائومی/HyperOS یا نسخه‌های جدید Android Auto) ممکن است بسته به رام گوشی و آپدیت‌های گوگل کمی متفاوت باشد؛ و در نسخه‌های جدید اندروید، تغییر `Installer` همیشه روی همه دستگاه‌ها بدون محدودیت عمل نمی‌کند.

---

## فارسی

**OSHub Player** یک مرکز رسانه و همراه رانندگی برای گوشی‌های اندروید و مانیتور ماشین (**Android Auto**) است که برای استفاده روزمره، پخش محتوا و داشبورد رانندگی طراحی شده است. رابط کاربری آن با سبک شیشه‌ای (**Liquid Glass**)، بنر نئونی **OSHub**، مدیریت تنظیمات از راه دور از گیت‌هاب و کیلومترشمار زنده GPS شکل گرفته است.

### این برنامه دقیقاً چه کارهایی می‌کند؟
* **تجربه یکپارچه گوشی و مانیتور ماشین:** دسترسی سریع به بخش‌های اصلی، پخش زنده/لیست‌های M3U و جابه‌جایی ساده بین علاقه‌مندی‌ها در فضای Android Auto.
* **پخش‌کننده ویدیوی حرفه‌ای:** کنترل نور و صدا با سوایپ عمودی، ادامه پخش از آخرین ثانیه، تایمر خواب (۱۵، ۳۰ و ۶۰ دقیقه)، تصویر در تصویر (PiP) و تنظیم سرعت پخش.
* **مرورگر داخلی WebHub:** باز کردن سریع سایت‌های پرکاربرد با تلاش برای کاهش تبلیغات و پاپ‌آپ‌های مزاحم.
* **کیلومترشمار عقربه‌ای GPS:** نمایش سرعت لحظه‌ای، حداکثر سرعت و مسافت طی‌شده در نمای داشبورد.
* **مدیریت از راه دور و آپدیت:** امکان تغییر بنر/پیکربندی و بررسی نسخه جدید از طریق مخزن `oshub-updates` (با قابلیت اجباری کردن آپدیت در صورت فعال بودن در تنظیمات سمت سرور).
* **مدل آزمایشی و لایسنس:** دوره تست ۲۰ روزه رایگان با سیستم فعال‌سازی اختصاصی قفل‌شده روی دستگاه (در صورت نیاز به راهنمای خرید و پشتیبانی، از طریق کانال/پیج رسمی OSHub اقدام کنید).

### پیش‌نیازها قبل از شروع
* گوشی اندرویدی سازگار با **Android Auto** و کابل یا اتصال بی‌سیم سالم به مانیتور خودرو.
* اتصال **Wi-Fi** پایدار روی گوشی (برای جفت‌سازی اشکال‌زدایی بی‌سیم در صورت استفاده از ابزارهای ADB).
* فایل نصبی `app-release.apk` مربوط به آخرین نسخه **OSHub Player**.
* در صورت وجود نسخه قدیمیِ نصب‌شده به‌صورت عادی، آمادگی برای حذف آن قبل از نصب با نصب‌کننده هدف.

### مراحل دقیق نصب و راه‌اندازی (گام‌به‌گام)

#### مرحله ۱: فعال‌سازی حالت توسعه‌دهنده (Developer Options)
1. وارد **Settings ← About phone** شوید.
2. روی **Build number** (یا در گوشی‌های شیائومی/HyperOS روی نسخه سیستم‌عامل) حدود ۷ بار بزنید تا پیام فعال شدن حالت توسعه‌دهنده ظاهر شود.
3. رمز قفل گوشی را در صورت درخواست وارد کنید.

#### مرحله ۲: روشن کردن اشکال‌زدایی بی‌سیم (Wireless Debugging)
1. گوشی را به شبکه Wi-Fi وصل کنید.
2. به **Settings ← System ← Developer options** (یا مسیر معادل در برند گوشی شما) بروید.
3. گزینه‌های **USB debugging** و **Wireless debugging** را روشن کنید. (در برخی رام‌ها برای جفت‌سازی بی‌سیم، فعال بودن گزینه امنیتی مرتبط با ADB هم لازم است.)

#### مرحله ۳: دانلود و آماده‌سازی App Manager (روش پیشنهادی)
1. از لینک پایین، آخرین نسخه **App Manager** را دانلود و نصب کنید.
2. برنامه را باز کنید و وارد **Settings** شوید.
3. در بخش **Mode of operation** حالت **ADB / Wireless Debugging** را انتخاب کنید.
4. اگر درخواست جفت‌سازی (Pairing) داد، وارد **Developer options ← Wireless debugging ← Pair device with pairing code** شوید و کد ۶ رقمی را وارد کنید تا اتصال برقرار شود.

#### مرحله ۴: تنظیم Installer و نصب مجدد OSHub Player
1. در تنظیمات **App Manager** وارد بخش تنظیمات نصب/Installer شوید.
2. نصب‌کننده پیش‌فرض را روی **Google Play Store (`com.android.vending`)** قرار دهید و مطمئن شوید گزینه دست‌کاری امضا یا **Sign APK** روشن نباشد تا امضای اصلی برنامه خراب نشود.
3. اگر **OSHub Player** را از قبل نصب کرده‌اید، آن را **Uninstall** کنید.
4. فایل `app-release.apk` را از طریق **App Manager** نصب کنید و پس از اتمام، در صورت امکان وضعیت نصب‌کننده را بررسی کنید.

#### مرحله ۵: فعال‌سازی منابع ناشناس در Android Auto و تست در خودرو
1. وارد تنظیمات **Android Auto** روی گوشی شوید.
2. چندین بار روی **Version** بزنید تا **Developer settings** فعال شود.
3. از منوی سه‌نقطه بالا وارد **Developer settings** شوید و گزینه **Unknown sources** را روشن کنید.
4. گوشی را به مانیتور ماشین وصل کنید و نمایش آیکون **OSHub Player** را بررسی کنید.

#### روش جایگزین: Shizuku
اگر ترجیح می‌دهید از **Shizuku** استفاده کنید، پس از مراحل ۱ و ۲، برنامه **Shizuku** را با کد ۶ رقمی Pair و Start کنید تا وضعیت روی حالت در حال اجرا قرار بگیرد؛ سپس طبق جریان پیش‌بینی‌شده در راهنما برای دسترسی/نصب اقدام کنید.

### عیب‌یابی سریع
* **عدم شناسایی در Android Auto:** مطمئن شوید *Unknown sources* روشن است، نسخه قبلی بدون تداخل پاک شده و Android Auto یک بار ری‌استارت شده است.
* **قطع شدن اتصال ADB بی‌سیم:** وای‌فای را بررسی کنید، *Wireless debugging* را خاموش/روشن کنید و در صورت نیاز دوباره Pair بگیرید.
* **خطای امضا یا نصب نشدن:** فایل APK را مجدداً از منبع معتبر دانلود کنید و از خاموش بودن گزینه‌های تغییر امضا مطمئن شوید.

### لینک دانلود برنامه‌های مورد نیاز
* **App Manager (پیشنهادی):** https://github.com/MuntashirAkon/AppManager/releases
* **Shizuku (جایگزین):** https://github.com/RikkaApps/Shizuku/releases
* **مخزن آپدیت و نسخه‌های OSHub:** https://github.com/8rrrreeee8/oshub-updates/releases

---

## English

> **Technical Note:** Exact menu labels (especially on Xiaomi/HyperOS or newer Android Auto builds) can vary, and installer/ADB workflows do not behave identically on every Android version or OEM skin.

**OSHub Player** is an all-in-one media hub and driving companion for Android phones and **Android Auto** head units, featuring a **Liquid Glass** UI, **OSHub** neon branding, GitHub-backed remote configuration, and a live GPS speedometer.

### What It Does
* **Phone & Head Unit Continuity:** Quick access to media hubs, M3U/stream workflows, and favorite switching inside Android Auto.
* **Pro Video Player:** Vertical swipe gestures for brightness and volume, resume playback, sleep timer (15/30/60 min), PiP, and playback speed control.
* **WebHub Browser:** Built-in browsing hub aimed at reducing intrusive ads and popups.
* **Live GPS Speedometer:** Real-time speed, peak speed, and distance readout for dashboard views.
* **Remote Config & Updates:** Update banners/configs and check for newer builds via `oshub-updates` (including server-controlled forced updates when enabled).
* **Trial & Licensing:** 20-day free trial with device-bound activation keys (contact official OSHub channels for licensing details).

### Prerequisites
* An Android device supporting **Android Auto** and a reliable wired or wireless connection.
* Stable **Wi-Fi** for wireless ADB pairing steps.
* Latest `app-release.apk` build of **OSHub Player**.

### Step-by-Step Installation & Setup

#### Step 1: Enable Developer Options
1. Go to **Settings ← About phone**.
2. Tap **Build number** (or OS/MIUI version on Xiaomi/HyperOS devices) 7 times until Developer Options are unlocked.

#### Step 2: Enable Wireless Debugging
1. Connect the phone to Wi-Fi.
2. Open **Developer options** and enable **USB debugging** and **Wireless debugging**.

#### Step 3: Install & Pair App Manager (Recommended)
1. Download and install **App Manager** from the link below.
2. Open **Settings** inside App Manager and set **Mode of operation** to **ADB / Wireless Debugging**.
3. Pair using the 6-digit code from **Wireless debugging ← Pair device with pairing code** if prompted.

#### Step 4: Configure Installer & Reinstall OSHub Player
1. In **App Manager** settings, open the installer options.
2. Set the installer app to **Google Play Store (`com.android.vending`)** and keep any re-signing/APK-signing toggle off so the original signature stays intact.
3. Uninstall any previous standard install of **OSHub Player**, then install `app-release.apk` via **App Manager**.

#### Step 5: Enable Unknown Sources in Android Auto
1. Open **Android Auto** settings on your phone.
2. Tap **Version** repeatedly to unlock **Developer settings**.
3. Open the top-right menu **← Developer settings** and enable **Unknown sources**, then reconnect to your head unit.

#### Alternative: Shizuku
After Steps 1–2, pair and start **Shizuku** so the service is running, then follow the in-app/guided activation flow.

### Quick Troubleshooting
* **Not showing on head unit:** Verify **Unknown sources**, remove conflicting installs, and restart Android Auto.
* **ADB drops:** Re-toggle **Wireless debugging** on the same Wi-Fi network and re-pair.
* **Install/signature errors:** Re-download the APK and ensure signature modification is disabled.

### Required Tools & Download Links
* **App Manager (Recommended):** https://github.com/MuntashirAkon/AppManager/releases
* **Shizuku (Alternative):** https://github.com/RikkaApps/Shizuku/releases
* **OSHub Updates & Releases:** https://github.com/8rrrreeee8/oshub-updates/releases
