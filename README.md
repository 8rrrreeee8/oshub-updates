# OSHub Player

[فارسی](#فارسی) | [English](#english)

> **توجه درباره وضعیت فنی:** Android Auto فقط برنامه‌ای را روی مانیتور نشان می‌دهد که «Installed by: Google Play Store» باشد و درخواست نصب آن از طرف نصب‌کننده سیستم باشد (نه shell). به همین دلیل نصب و آپدیت OSHub Player باید فقط با **KingInstaller** انجام شود. نام دقیق گزینه‌ها در منوهای شیائومی/HyperOS یا نسخه‌های جدید Android Auto ممکن است کمی متفاوت باشد.

---

## فارسی

**OSHub Player** یک مرکز رسانه و همراه رانندگی برای گوشی‌های اندروید و مانیتور ماشین (**Android Auto**) است که برای استفاده روزمره، پخش محتوا و داشبورد رانندگی طراحی شده است. رابط کاربری آن با سبک شیشه‌ای (**Liquid Glass**)، بنر نئونی **OSHub**، مدیریت تنظیمات از راه دور از گیت‌هاب و کیلومترشمار زنده GPS شکل گرفته است.

### این برنامه دقیقاً چه کارهایی می‌کند؟
* **تجربه یکپارچه گوشی و مانیتور ماشین:** داشبورد ساده و خوانا روی مانیتور با سه بخش **پلیر**، **تلویزیون** و **وب‌هاب** و دکمه بازگشت در هر صفحه.
* **پخش‌کننده ویدیوی حرفه‌ای:** کنترل نور و صدا با سوایپ عمودی، ادامه پخش از آخرین ثانیه، تایمر خواب (۱۵، ۳۰ و ۶۰ دقیقه)، تصویر در تصویر (PiP) و تنظیم سرعت پخش.
* **تلویزیون و رادیو اینترنتی:** شبکه‌های صدا و سیما و ماهواره از لیست‌های M3U (iptv-org) با دسته‌بندی فارسی، جست‌وجو و علاقه‌مندی.
* **مرورگر داخلی WebHub:** باز کردن سریع سایت‌های پرکاربرد با تلاش برای کاهش تبلیغات و پاپ‌آپ‌های مزاحم.
* **کیلومترشمار عقربه‌ای GPS:** نمایش سرعت لحظه‌ای، حداکثر سرعت و مسافت طی‌شده در نمای داشبورد.
* **تم روشن پیش‌فرض + تم تیره دلخواه:** برنامه (هم روی گوشی و هم روی مانیتور Android Auto) به‌صورت پیش‌فرض با تم **روشن** باز می‌شود؛ هر وقت خواستید از دکمه تم در نوار بالا یا بخش «تنظیمات ← تم برنامه» می‌توانید بین **روشن**، **تیره** و **همراه سیستم** انتخاب کنید. انتخاب شما ذخیره می‌شود.
* **مدیریت از راه دور و آپدیت:** امکان تغییر بنر/پیکربندی و بررسی نسخه جدید از طریق مخزن `oshub-updates` (با قابلیت اجباری کردن آپدیت در صورت فعال بودن در تنظیمات سمت سرور).
* **مدل آزمایشی و لایسنس:** دوره تست ۲۰ روزه رایگان با سیستم فعال‌سازی اختصاصی قفل‌شده روی دستگاه (در صورت نیاز به راهنمای خرید و پشتیبانی، از طریق کانال/پیج رسمی OSHub اقدام کنید).

### پیش‌نیازها قبل از شروع
* گوشی اندرویدی سازگار با **Android Auto** و کابل یا اتصال بی‌سیم سالم به مانیتور خودرو.
* فایل نصبی `app-release.apk` مربوط به آخرین نسخه **OSHub Player**.
* دسترسی به اینترنت برای دانلود **KingInstaller** و (در صورت نیاز) **Shizuku-Next**.
* اگر نسخه قدیمی OSHub Player نصب است، آمادگی برای حذف آن قبل از نصب مجدد با KingInstaller.

### مراحل دقیق نصب و راه‌اندازی (گام‌به‌گام)

#### مرحله ۱: فعال‌سازی حالت توسعه‌دهنده (Developer Options)
1. وارد **Settings ← About phone** شوید.
2. روی **Build number** (یا در گوشی‌های شیائومی/HyperOS روی نسخه سیستم‌عامل) حدود ۷ بار بزنید تا پیام فعال شدن حالت توسعه‌دهنده ظاهر شود.
3. رمز قفل گوشی را در صورت درخواست وارد کنید.

#### مرحله ۲: دانلود و نصب KingInstaller (نسخه 2.6.3)
1. فایل **KingInstaller-v2.6.3.apk** را از لینک پایین صفحه دانلود کنید.
2. خود KingInstaller را می‌توانید به روش عادی نصب کنید؛ چون Android Auto قرار نیست او را نشان دهد، نصب عادی‌اش مشکلی ندارد.
3. در صورت درخواست، اجازه نصب از منابع ناشناس را برای مرورگر/فایل‌منیجر فعال کنید.

#### مرحله ۳: نصب OSHub Player با KingInstaller
1. **KingInstaller** را باز کنید.
2. دکمه **Select APK** را بزنید و فایل `app-release.apk` را انتخاب کنید.
3. دکمه **Install** را لمس کنید و منتظر پایان نصب بمانید.
4. ترتیب روش‌ها در KingInstaller: اول روش **Classic** (بدون هیچ سوئیچی). اگر Android Auto برنامه را قبول نکرد، **Shizuku Trick** را روشن کنید. اگر باز هم نشد، **Root Trick** (فقط برای گوشی روت‌شده).
5. KingInstaller را طوری نصب می‌کند که سیستم و Android Auto آن را «نصب‌شده از Google Play Store» ببینند.

#### مرحله ۴: Shizuku / Shizuku-Next (فقط اگر Shizuku Trick لازم شد)
1. اگر روش Classic جواب داد، این مرحله لازم نیست.
2. برنامه **Shizuku-Next** را نصب کنید و سرویسش را **Start** کنید (اتصال بی‌سیم ADB یا روت).
3. روی گوشی‌های شیائومی / POCO / Redmi حتماً در Developer options گزینه‌های **Install via USB** و **USB debugging (Security settings)** را روشن کنید، وگرنه نصب با Shizuku خطا می‌دهد.
4. در KingInstaller سوئیچ **Shizuku Trick** را روشن کنید و دوباره مراحل نصب مرحله ۳ را انجام دهید.

#### مرحله ۵: فعال‌سازی منابع ناشناس در Android Auto و تست در خودرو
1. وارد تنظیمات **Android Auto** روی گوشی شوید.
2. چندین بار روی **Version** بزنید تا **Developer settings** فعال شود (در بعضی نسخه‌ها حدود ده بار).
3. از منوی سه‌نقطه بالا وارد **Developer settings** شوید و گزینه **Unknown sources** را روشن کنید.
4. گوشی را به مانیتور ماشین وصل کنید و نمایش آیکون **OSHub Player** و داشبورد آن را بررسی کنید.

### آپدیت‌ها: فقط با KingInstaller
* Android Auto فقط برنامه‌ای را نشان می‌دهد که نصب‌کننده‌اش Google Play Store باشد؛ پس **هر نسخه جدید را هم باید با KingInstaller نصب کنید**.
* دکمه آپدیت داخل برنامه طوری تنظیم شده که اگر KingInstaller نصب باشد، فایل آپدیت را مستقیم به KingInstaller می‌دهد.
* اگر APK را دستی از مرورگر دانلود کردید، آن را از داخل KingInstaller (**Select APK**) نصب کنید، نه با نصب‌کننده معمولی؛ در غیر این صورت برنامه از روی مانیتور غیب می‌شود.
* راهنمای کامل و وضعیت زنده دستگاه (نصب بودن KingInstaller، Shizuku و منبع نصب فعلی) داخل خود برنامه در بخش **راهنمای نصب با KingInstaller** موجود است.

### عیب‌یابی سریع
* **عدم شناسایی در Android Auto:** مطمئن شوید *Unknown sources* روشن است، برنامه با KingInstaller نصب شده و Android Auto یک بار ری‌استارت شده است.
* **بعد از آپدیت، برنامه از روی مانیتور غیب شد:** یعنی نسخه جدید با نصب‌کننده معمولی/Shell نصب شده؛ آن را حذف و دوباره با KingInstaller نصب کنید.
* **خطای App not installed:** نسخه قدیمی را کامل حذف کنید، فضای کافی حافظه را چک کنید و دوباره با KingInstaller نصب کنید.
* **KingInstaller خطای دسترسی یا Shizuku داد:** Shizuku را باز و Start کنید، دسترسی KingInstaller را در Shizuku تأیید کنید؛ برای شیائومی گزینه‌های USB نصب را فعال کنید. اول روش Classic را امتحان کنید.
* **در Android Auto گزینه Unknown sources پیدا نمی‌شود:** در تنظیمات Android Auto روی Version ده بار بزنید تا Developer settings فعال شود؛ اگر باز هم نبود، Android Auto را در Settings ← Apps به‌روزرسانی/ری‌استارت کنید.

### لینک دانلود برنامه‌های مورد نیاز
* **KingInstaller 2.6.3 (APK مستقیم):** https://github.com/fcaronte/KingInstaller/releases/download/2.6.3/KingInstaller-v2.6.3.apk
* **KingInstaller (همه نسخه‌ها):** https://github.com/fcaronte/KingInstaller/releases
* **Shizuku-Next:** https://github.com/rushiranpise/Shizuku-Next/releases
* **Shizuku (اصلی):** https://github.com/RikkaApps/Shizuku/releases
* **آخرین نسخه OSHub Player (app-release.apk):** https://github.com/8rrrreeee8/MyCarPlayer/releases/download/latest/app-release.apk
* **مخزن آپدیت و نسخه‌های OSHub:** https://github.com/8rrrreeee8/oshub-updates/releases
* **راهنمای متنی KingInstaller:** https://blog.aahacks.com/kinginstaller/

---

## English

> **Technical Note:** Android Auto only lists apps whose installer is the Play Store (`com.android.vending`) and whose install request comes from the system installer, not from shell. That is why OSHub Player must be installed and updated through **KingInstaller** only. Exact menu labels (especially on Xiaomi/HyperOS or newer Android Auto builds) can vary.

**OSHub Player** is an all-in-one media hub and driving companion for Android phones and **Android Auto** head units, featuring a **Liquid Glass** UI, **OSHub** neon branding, GitHub-backed remote configuration, and a live GPS speedometer.

### What It Does
* **Phone & Head Unit Continuity:** A clean dashboard on the car monitor with **Player**, **TV**, and **Web Hub** sections and a back button on every screen.
* **Pro Video Player:** Vertical swipe gestures for brightness and volume, resume playback, sleep timer (15/30/60 min), PiP, and playback speed control.
* **TV & Internet Radio:** Iranian (IRIB) and satellite channels from iptv-org M3U lists with Persian categories, search, and favorites.
* **WebHub Browser:** Built-in browsing hub aimed at reducing intrusive ads and popups.
* **Live GPS Speedometer:** Real-time speed, peak speed, and distance readout for dashboard views.
* **Light theme by default + optional dark theme:** The app (phone and Android Auto head unit) opens in **light** mode by default. Anytime you want, switch between **Light**, **Dark** and **Follow system** from the theme button in the top bar or *Settings → App theme («تم برنامه»)*. Your choice is saved.
* **Remote Config & Updates:** Update banners/configs and check for newer builds via `oshub-updates` (including server-controlled forced updates when enabled).
* **Trial & Licensing:** 20-day free trial with device-bound activation keys (contact official OSHub channels for licensing details).

### Prerequisites
* An Android device supporting **Android Auto** and a reliable wired or wireless connection to the head unit.
* The latest `app-release.apk` build of **OSHub Player**.
* Internet access to download **KingInstaller** and, if needed, **Shizuku-Next**.
* Be ready to uninstall any previous standard install of OSHub Player before installing with KingInstaller.

### Step-by-Step Installation & Setup

#### Step 1: Enable Developer Options
1. Go to **Settings ← About phone**.
2. Tap **Build number** (or OS/MIUI version on Xiaomi/HyperOS devices) 7 times until Developer Options are unlocked.

#### Step 2: Download & Install KingInstaller (v2.6.3)
1. Download **KingInstaller-v2.6.3.apk** from the link below.
2. Install KingInstaller itself normally; Android Auto does not need to list it, so a normal install is fine.
3. Allow "install unknown apps" for your browser/file manager if prompted.

#### Step 3: Install OSHub Player with KingInstaller
1. Open **KingInstaller**.
2. Tap **Select APK** and choose `app-release.apk`.
3. Tap **Install** and wait for it to finish.
4. Method order in KingInstaller: try **Classic** first (no switches). If Android Auto still does not list the app, enable **Shizuku Trick**. If that fails too, try **Root Trick** (rooted phones only).
5. KingInstaller installs the APK so the system and Android Auto see it as "installed from Google Play Store".

#### Step 4: Shizuku / Shizuku-Next (only if Shizuku Trick is needed)
1. Skip this step if the Classic method worked.
2. Install **Shizuku-Next** and start its service (wireless ADB or root).
3. On Xiaomi / POCO / Redmi phones, enable **Install via USB** and **USB debugging (Security settings)** in Developer options, otherwise installation through Shizuku fails.
4. Enable the **Shizuku Trick** switch in KingInstaller and repeat the install steps from Step 3.

#### Step 5: Enable Unknown Sources in Android Auto & Test
1. Open **Android Auto** settings on your phone.
2. Tap **Version** repeatedly to unlock **Developer settings** (about 10 taps on newer builds).
3. Open the top-right menu **← Developer settings** and enable **Unknown sources**.
4. Connect the phone to the head unit and confirm the **OSHub Player** icon and dashboard appear.

### Updates: Always Through KingInstaller
* Android Auto only shows apps whose installer is the Play Store, so **every new version must be installed through KingInstaller as well**.
* The in-app update button is wired to hand the downloaded APK directly to KingInstaller when it is installed.
* If you download the APK manually in a browser, install it from inside KingInstaller (**Select APK**), never with the stock package installer; otherwise the app disappears from the head unit.
* A full guide with live device checks (KingInstaller installed, Shizuku status, current installer attribution) is available inside the app under **راهنمای نصب با KingInstaller**.

### Quick Troubleshooting
* **Not showing on head unit:** Verify **Unknown sources** is on, the app was installed with KingInstaller, and restart Android Auto.
* **App vanished after an update:** The new version was installed by the stock installer/shell; uninstall it and reinstall through KingInstaller.
* **"App not installed" error:** Fully uninstall the old version, free some storage, and retry with KingInstaller.
* **KingInstaller permission/Shizuku error:** Open Shizuku and start it, approve KingInstaller in Shizuku, and on Xiaomi enable both USB install options. Try Classic first.
* **Cannot find Unknown sources in Android Auto:** Tap **Version** ~10 times in Android Auto settings to unlock Developer settings; if it still does not appear, update/restart Android Auto from Settings ← Apps.

### Required Tools & Download Links
* **KingInstaller 2.6.3 (direct APK):** https://github.com/fcaronte/KingInstaller/releases/download/2.6.3/KingInstaller-v2.6.3.apk
* **KingInstaller (all releases):** https://github.com/fcaronte/KingInstaller/releases
* **Shizuku-Next:** https://github.com/rushiranpise/Shizuku-Next/releases
* **Shizuku (original):** https://github.com/RikkaApps/Shizuku/releases
* **Latest OSHub Player (app-release.apk):** https://github.com/8rrrreeee8/MyCarPlayer/releases/download/latest/app-release.apk
* **OSHub Updates & Releases:** https://github.com/8rrrreeee8/oshub-updates/releases
* **KingInstaller written guide:** https://blog.aahacks.com/kinginstaller/
