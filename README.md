# OSHub Player

[فارسی](#فارسی) | [English](#english)

**نسخه فعلی:** ۲.۳ (`versionCode 6`) · **بسته:** `com.mycar.player` · **حجم APK:** حدود ۴۵٫۸ مگابایت · **اندروید:** ۹ (API 28) و بالاتر

📥 **دانلود آخرین نسخه:** [app-release.apk](https://github.com/8rrrreeee8/MyCarPlayer/releases/download/latest/app-release.apk)

> **نکته خیلی مهم درباره اندروید اتو:** نسخه‌های جدید Android Auto (از جمله ۱۷.x) فقط برنامه‌هایی را در لانچر مانیتور نشان می‌دهند که نصب‌کننده‌شان «Google Play Store» باشد. پس برای اجرا روی مانیتور ماشین، OSHub Player (و هر آپدیت آن) **باید با KingInstaller** نصب شود؛ نصب معمولی روی گوشی کار می‌کند ولی برنامه در لانچر Android Auto ظاهر نمی‌شود. راهنمای کامل در بخش [نصب با KingInstaller](#نصب-با-kinginstaller-برای-مانیتور-android-auto) آمده است.

---

## فارسی

### OSHub Player چیست؟

**OSHub Player** یک پخش‌کننده و مرکز رسانه برای گوشی اندروید است که همان تجربه را روی **مانیتور ماشین (Android Auto)** هم می‌دهد: یک APK واحد، رابط کاربری فارسی راست‌به‌چپ، داشته‌های مشترک بین گوشی و مانیتور (علاقه‌مندی‌ها، لینک‌های من، تم، آخرین ویدیو) و داشبوردی ساده و خوانا برای رانندگی.

### امکانات (نسخه ۲.۳)

**داشبورد مانیتور Android Auto**
* صفحه اصلی با سه کارت اصلی: **پلیر** (ویدیوها و لینک‌ها)، **تلویزیون** (شبکه‌های زنده) و **وب‌هاب** (یوتیوب، اینستاگرام و ...).
* پوشه **امکانات بیشتر** با شش مورد: **موسیقی من**، **رادیو آنلاین**، **لینک‌های من**، **شبکه‌های اجتماعی و وب**، **وب** (مرورگر داخلی) و **کیلومترشمار حرفه‌ای**.
* دکمه **بازگشت** در هر صفحه؛ کلید برگشت خودرو هم همین کار را می‌کند.

**پخش تلویزیون و رادیو زنده**
* شبکه‌های صدا و سیما و ماهواره از لیست‌های M3U (iptv-org) با دسته‌بندی فارسی، جست‌وجو و علاقه‌مندی.
* پخش زندهٔ HLS/M3U **بدون کش** و مستقیم از لبهٔ پخش زنده (نه از ثانیه‌های قدیمی).
* **اتصال مجدد خودکار** اگر اینترنت قطع شود: تلاش‌های ۱، ۲، ۴ و ۵ ثانیه‌ای با پیام فارسی «اتصال قطع شد، در حال تلاش مجدد…»؛ در صورت نیاز پخش‌کننده از نو ساخته می‌شود و از لحظهٔ زنده ادامه می‌دهد.
* **کیفیت تطبیقی (ABR) برای اینترنت ضعیف:** اگر استریم چند کیفیت داشته باشد، پخش‌کننده خودش کیفیت را پایین می‌آورد تا تصویر قطع نشود؛ بافر هم بزرگ‌تر شده (زنده تا حدود ۱۵ ثانیه، معمولی تا حدود ۴۰ ثانیه) و آستانهٔ صبر از ۱۲ به ۲۰ ثانیه رسیده است.
* صادقانه: خیلی از شبکه‌های لیست iptv-org فقط یک کیفیت دارند؛ آنجا چیزی برای پایین آوردن نیست و فقط همین بافر بزرگ‌تر و اتصال مجدد خودکار کمک می‌کند.

**پخش‌کننده ویدیو (گوشی و مانیتور)**
* کنترل‌های پخش (بازگشت و عنوان در بالا؛ **−۱۰ ثانیه**، **پخش/توقف** و **+۱۰ ثانیه** در پایین صفحه بالای نوار پیشرفت) بعد از حدود **۳ ثانیه** خودکار مخفی می‌شوند و با یک لمس روی تصویر برمی‌گردند؛ وسط تصویر خالی می‌ماند. در پخش زنده فقط دکمهٔ پخش/توقف پایین صفحه است و دکمه‌های جلو/عقب و نوار پیشرفت جایی ندارند.
* ویدیوهای گوشی از طریق `content://` (رفع خطای ۲۰۰۱)، ادامهٔ پخش از آخرین ثانیه، تایمر خواب (۱۵، ۳۰ و ۶۰ دقیقه)، تصویر در تصویر (PiP)، تنظیم سرعت پخش، نسبت تصویر (زوم) و قفل صفحه.
* لینک‌های دلخواه ذخیره‌شدنی و پخش موسیقی از حافظهٔ گوشی.

**سایر امکانات**
* **مرورگر داخلی WebHub:** باز کردن سریع سایت‌های پرکاربرد با تلاش برای کاهش تبلیغات و پاپ‌آپ‌های مزاحم.
* **کیلومترشمار عقربه‌ای GPS:** سرعت لحظه‌ای، حداکثر سرعت و مسافت طی‌شده.
* **تم روشن پیش‌فرض:** برنامه (هم گوشی، هم مانیتور و هم پیش‌نمایش) پیش‌فرض با تم **روشن** باز می‌شود؛ از دکمهٔ تم در نوار بالا یا «تنظیمات ← تم برنامه» می‌توانید **روشن**، **تیره** یا **همراه سیستم** را انتخاب کنید و ذخیره می‌شود.
* **آپدیت داخل برنامه:** بررسی نسخه جدید از مخزن `oshub-updates` و تحویل مستقیم فایل به KingInstaller.
* **مدیریت از راه دور:** بنر و آدرس لیست‌های M3U از `oshub-updates/remote_config.json` خوانده می‌شوند.
* **لایسنس:** دورهٔ تست ۲۰ روزهٔ رایگان با فعال‌سازی قفل‌شده روی دستگاه (برای خرید و پشتیبانی به کانال/پیج رسمی OSHub مراجعه کنید).

**تست داشبورد ماشین روی خود گوشی (بدون مانیتور)**
* در انتهای صفحهٔ اصلی برنامهٔ گوشی، زیر همهٔ کارت‌ها، ردیف کم‌رنگ **«🚗 پیش‌نمایش داشبورد ماشین (تست روی گوشی)»** قرار دارد.
* با لمس آن همان داشبورد واقعی مانیتور تمام‌صفحه روی گوشی باز می‌شود (سه کارت، امکانات بیشتر، تلویزیون/رادیو زنده با تلاش مجدد خودکار، موسیقی و ویدیوهای گوشی، لینک‌های من، وب‌هاب، کیلومترشمار و کنترل‌های پایین صفحه).
* کلید بازگشت اول داخل داشبورد عقب می‌رود و از منوی اصلی داشبورد به برنامهٔ گوشی برمی‌گردد.
* `CarDashboard` دیگر به API اختصاصی اندروید اتو وابسته نیست و فقط `Context` می‌گیرد؛ همین کلاس هم روی مانیتور و هم در پیش‌نمایش اجرا می‌شود (`CarDashboardPreviewActivity`، در کد با برچسب `TEST_ONLY`).

### پیش‌نیازها
* گوشی اندروید **۹ (API 28) یا بالاتر**.
* برای مانیتور: گوشی سازگار با **Android Auto** با نسخه **۱۷.x** (یا جدیدتر)، اتصال کابلی یا بی‌سیم سالم به مانیتور.
* اینترنت برای دانلود APK، **KingInstaller** و در صورت نیاز **Shizuku-Next**.
* اگر نسخهٔ قدیمی نصب است: حذف آن قبل از نصب مجدد با KingInstaller.

### دانلود و نصب سریع

1. فایل [app-release.apk](https://github.com/8rrrreeee8/MyCarPlayer/releases/download/latest/app-release.apk) را دانلود کنید (حدود ۴۵٫۸ مگابایت).
2. **فقط برای استفاده روی گوشی:** همان APK را به‌روش عادی نصب کنید؛ همهٔ امکانات گوشی و «پیش‌نمایش داشبورد ماشین» کار می‌کند.
3. **برای نمایش روی مانیتور Android Auto:** حتماً طبق راهنمای پایین با **KingInstaller** نصب کنید.

---

### نصب با KingInstaller (برای مانیتور Android Auto)

#### چرا KingInstaller لازم است؟
Android Auto در نسخه‌های جدید (از جمله ۱۷.x) فقط برنامه‌هایی را در لانچر ماشین فهرست می‌کند که «Installed by: Google Play Store» باشند. APK ساخته‌شده در گیت‌هاب چنین نشانه‌ای ندارد؛ KingInstaller با استفاده از **Shizuku** یا روت، APK را طوری نصب می‌کند که سیستم آن را «نصب‌شده از Google Play Store» ببیند. بدون این کار برنامه روی گوشی نصب می‌شود ولی روی مانیتور ظاهر نمی‌شود.

#### مرحله ۱: فعال‌سازی حالت توسعه‌دهنده (Developer options)
1. **تنظیمات ← دربارهٔ گوشی (About phone)**.
2. هفت بار روی **Build number** (در شیائومی/HyperOS روی **OS version**) بزنید تا پیام فعال شدن حالت توسعه‌دهنده ظاهر شود.
3. در صورت درخواست، رمز قفل گوشی را وارد کنید.

#### مرحله ۲: دانلود و نصب KingInstaller 2.6.3
1. دانلود: [KingInstaller-v2.6.3.apk](https://github.com/fcaronte/KingInstaller/releases/download/2.6.3/KingInstaller-v2.6.3.apk) ([همهٔ نسخه‌ها](https://github.com/fcaronte/KingInstaller/releases)).
2. خود KingInstaller را می‌توانید عادی نصب کنید؛ Android Auto قرار نیست او را نشان دهد.
3. اگر خواست، اجازهٔ نصب از منابع ناشناس را برای مرورگر/فایل‌منیجر بدهید.

#### مرحله ۳: Shizuku-Next و فعال‌سازی Shizuku (برای روش Shizuku Trick)
اگر روش Classic کافی نبود (که روی اکثر گوشی‌های شیائومی/HyperOS لازم است):
1. [Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next/releases) را نصب کنید (یا [Shizuku اصلی](https://github.com/RikkaApps/Shizuku/releases)).
2. در **Developer options** گوشی‌های شیائومی/POCO/Redmi این گزینه‌ها را روشن کنید: **USB debugging**، **Install via USB** و **USB debugging (Security settings)**؛ در غیر این صورت نصب با Shizuku خطا می‌دهد. (در HyperOS ممکن است به حساب شیائومی وارد شده و سیم‌کارت داخل گوشی لازم باشد.)
3. Shizuku را باز کنید، سرویس را **Start** کنید (حالت بی‌سیم/ADB روی همان گوشی یا روت) و اگر خواست، دسترسی KingInstaller را در Shizuku تأیید کنید.

#### مرحله ۴: نصب OSHub Player با KingInstaller
1. **KingInstaller** را باز کنید.
2. **Select APK** را بزنید و فایل `app-release.apk` را انتخاب کنید.
3. **Install** را لمس کنید و منتظر پایان نصب بمانید.
4. ترتیب روش‌ها: اول **Classic** (بدون هیچ سوئیچی). اگر Android Auto برنامه را قبول نکرد، **Shizuku Trick** را روشن کنید و دوباره نصب کنید. اگر باز هم نشد، **Root Trick** (فقط گوشی روت‌شده).
5. نتیجه: سیستم برنامه را «نصب‌شده از Google Play Store» می‌بیند.

#### مرحله ۵: فعال‌سازی در Android Auto
1. اپلیکیشن **Android Auto** گوشی را باز کنید.
2. حدود **ده بار** روی **Version** بزنید تا حالت توسعه‌دهنده فعال شود.
3. منوی سه‌نقطه ← **Developer settings** ← گزینهٔ **Unknown sources** را روشن کنید.
4. اگر گزینهٔ **Customize launcher** (شخصی‌سازی لانچر) را دیدید، تیک **OSHub Player** را بزنید.
5. در **تنظیمات ← برنامه‌ها**، Android Auto را **Force Stop** کنید (یا گوشی را یک بار ری‌استارت کنید) تا لانچر تازه ساخته شود.

#### مرحله ۶: اتصال به مانیتور و تست
1. گوشی را با کابل USB (یا اتصال بی‌سیم) به مانیتور خودرو وصل کنید.
2. آیکون **OSHub Player** باید در لانچر Android Auto ظاهر شود؛ با لمس آن داشبورد باز می‌شود.

#### راهنمای داخل برنامه
داخل برنامهٔ گوشی بخش **«راهنمای نصب با KingInstaller»** وجود دارد که همین مراحل را گام‌به‌گام همراه با **وضعیت زندهٔ دستگاه** (نصب بودن KingInstaller، وضعیت Shizuku، منبع نصب فعلی) و دکمه‌های دانلود/باز کردن نشان می‌دهد. اگر جایی گیر کردید، اول همان را ببینید.

---

### آپدیت‌ها: همیشه فقط با KingInstaller

* Android Auto فقط برنامه‌ای را نشان می‌دهد که نصب‌کننده‌اش Google Play Store باشد؛ پس **هر نسخهٔ جدید را هم باید با KingInstaller نصب کنید**. آپدیت عادی، برنامه را از روی مانیتور غیب می‌کند.
* دکمهٔ آپدیت داخل برنامه، فایل را دانلود می‌کند و اگر KingInstaller نصب باشد، آن را مستقیم به KingInstaller می‌دهد (نه به نصب‌کنندهٔ معمولی).
* اگر APK را دستی از مرورگر دانلود کردید، آن را از داخل KingInstaller (**Select APK**) نصب کنید.
* اگر آپدیت «اجباری» باشد (`forceUpdate` در `version.json`)، پنجرهٔ آپدیت تا نصب نسخهٔ جدید بسته نمی‌شود و گزینهٔ دانلود دستی APK هم دارد.

### مخزن آپدیت (`oshub-updates`)

مخزن [8rrrreeee8/oshub-updates](https://github.com/8rrrreeee8/oshub-updates) دو فایل دارد که برنامه از طریق GitHub می‌خواند:

* **`version.json`** برای بررسی آپدیت: `versionCode`، `versionName`، `apkUrl` (لینک دانلود APK) و `changelog` (متن تغییرات) و `forceUpdate` (اجباری بودن آپدیت). فایل APK آپدیت از Releases همین مخزن (`releases/latest/download/app-release.apk`) یا از Releases مخزن اصلی قابل دریافت است.
* **`remote_config.json`** برای مدیریت از راه دور: `bannerTitle`، `bannerSubtitle`، `bannerUrl` (بنر صفحهٔ اصلی)، `iribM3u` و `satM3u` (آدرس لیست‌های شبکه‌ها).

برای انتشار نسخهٔ جدید کافی است APK را در Releases بگذارید و `versionCode`/`versionName`/`changelog` را در `version.json` به‌روز کنید؛ برنامه‌های نصب‌شده در اولین اجرا یا با زدن «بررسی آپدیت» آن را می‌بینند.

### ساخت و انتشار (Build)

* **ساخت خودکار:** هر push روی شاخهٔ `main` توسط GitHub Actions با گردش‌کار **Build Release APK** (`.github/workflows/build.yml`) ساخته می‌شود و خروجی `app-release.apk` (حدود ۴۵٫۸ مگابایت) روی Release با برچسب `latest` قرار می‌گیرد.
* **ابزارها:** Android Gradle Plugin 8.5، Kotlin 1.9.24، Jetpack Compose (فقط برای اپ گوشی)، Media3/ExoPlayer 1.4.1، `aauto-sdk` v4.4 برای Android Auto، `compileSdk 34`، `minSdk 28`.
* **داشبورد مانیتور** (`CarDashboard.kt`) کاملاً با Viewهای سادهٔ اندروید ساخته شده (بدون Compose و Fragment) و با `MyCarAppService`/`CarPlayerActivity` در Android Auto اجرا می‌شود.
* **امضای نسخه:** با کلید موجود در مخزن (`app/oshub.jks`)؛ `minifyEnabled` خاموش است.

### عیب‌یابی سریع
* **برنامه در Android Auto نیست:** مطمئن شوید با KingInstaller نصب شده، `Unknown sources` روشن است، در Customize launcher تیک خورده و Android Auto بعد از نصب Force Stop/ری‌استارت شده است.
* **بعد از آپدیت از روی مانیتور غیب شد:** نسخهٔ جدید با نصب‌کنندهٔ معمولی/Shell نصب شده؛ حذف کنید و با KingInstaller دوباره نصب کنید.
* **خطای App not installed:** نسخهٔ قدیمی را کامل حذف کنید، فضای کافی حافظه را بررسی کنید و دوباره با KingInstaller نصب کنید.
* **KingInstaller خطای دسترسی یا Shizuku داد:** Shizuku را باز و Start کنید، دسترسی KingInstaller را تأیید کنید و در شیائومی گزینه‌های USB را روشن کنید؛ اول Classic را امتحان کنید.
* **گزینهٔ Unknown sources پیدا نیست:** ده بار روی Version در تنظیمات Android Auto بزنید؛ اگر باز هم نبود، Android Auto را از تنظیمات ← برنامه‌ها به‌روزرسانی/ری‌استارت کنید.
* **تلویزیون زنده قطع و وصل می‌شود:** این رفتار مورد انتظار است؛ پخش‌کننده خودش با فاصله‌های ۱ تا ۵ ثانیه دوباره وصل می‌شود و از لحظهٔ زنده ادامه می‌دهد. با اینترنت ضعیف هم کیفیت خودکار پایین می‌آید (اگر استریم چند کیفیت داشته باشد).
* **ویدیوی گوشی پخش نمی‌شود:** یک بار در برنامهٔ گوشی به «ویدیوهای من» بروید و اجازهٔ دسترسی به ویدیوها را بدهید.

### لینک‌های دانلود
* **آخرین نسخهٔ OSHub Player (app-release.apk):** https://github.com/8rrrreeee8/MyCarPlayer/releases/download/latest/app-release.apk
* **نسخه‌ها و تغییرات OSHub Player:** https://github.com/8rrrreeee8/MyCarPlayer/releases
* **مخزن آپدیت و تنظیمات از راه دور:** https://github.com/8rrrreeee8/oshub-updates
* **KingInstaller 2.6.3 (APK مستقیم):** https://github.com/fcaronte/KingInstaller/releases/download/2.6.3/KingInstaller-v2.6.3.apk
* **KingInstaller (همهٔ نسخه‌ها):** https://github.com/fcaronte/KingInstaller/releases
* **Shizuku-Next:** https://github.com/rushiranpise/Shizuku-Next/releases
* **Shizuku (اصلی):** https://github.com/RikkaApps/Shizuku/releases
* **راهنمای متنی KingInstaller:** https://blog.aahacks.com/kinginstaller/

---

## English

### What is OSHub Player?

**OSHub Player** is an Android media player and in-car dashboard built for both the **phone** and the **Android Auto head unit**, shipped as a single APK. It has a Persian right-to-left interface and shares data between the phone and the car (favorites, saved links, theme, last video), with a simple, readable dashboard designed for driving.

**Current version:** 2.3 (`versionCode 6`) · **Package:** `com.mycar.player` · **APK size:** about 45.8 MB · **Android:** 9 (API 28) and newer

📥 **Download the latest build:** [app-release.apk](https://github.com/8rrrreeee8/MyCarPlayer/releases/download/latest/app-release.apk)

> **Important note about Android Auto:** Recent Android Auto versions (including 17.x) only list apps in the car launcher whose installer is the **Google Play Store**. To use OSHub Player on the head unit (and for every update), it **must be installed through KingInstaller**. A normal install works on the phone but the app will not appear in the Android Auto launcher. See [Installing with KingInstaller](#installing-with-kinginstaller-for-android-auto) below.

### Features (version 2.3)

**Android Auto dashboard**
* Home screen with three cards: **Player** (videos and links), **TV** (live channels) and **Web Hub** (YouTube, Instagram, etc.).
* A **More** folder with six items: **My Music**, **Online Radio**, **My Links**, **Social & Web** (YouTube, Instagram, Telegram, Rubika, Shad, Eitaa, ...), **Web** (built-in browser) and **Pro Speedometer**.
* A **Back** button on every screen; the car's hardware back key does the same.

**Live TV and radio**
* Iranian (IRIB) and satellite channels from iptv-org M3U lists, with Persian categories, search and favorites.
* Live HLS/M3U playback with **no caching**, started at the live edge instead of replaying old seconds.
* **Automatic reconnect** when the connection drops: retries after 1, 2, 4 and 5 seconds with a Persian status message, rebuilding the player when needed and resuming at the live edge.
* **Adaptive quality (ABR) for weak internet:** when a stream has multiple renditions, ExoPlayer lowers the quality automatically so playback keeps going. Buffers were enlarged (live up to about 15 s, regular playback up to about 40 s) and the live watchdog waits 20 s before reconnecting.
* Honest note: many channels in the iptv-org lists only have a single rendition. There is nothing to lower there; only the larger buffer and automatic reconnect help.

**Player (phone and head unit)**
* Playback controls (back and title at the top; **-10 s**, **play/pause** and **+10 s** at the bottom above the progress bar) auto-hide after about **3 seconds** and return on a tap, leaving the center of the picture clear. In live mode only the play/pause button sits at the bottom; seek buttons and the progress bar are hidden.
* Local phone videos through `content://` (fixes the old error 2001), resume from the last position, sleep timer (15, 30 and 60 minutes), picture-in-picture (PiP), playback speed, aspect ratio (zoom) and screen lock.
* Saved custom links and music playback from phone storage.

**Other features**
* **Built-in Web Hub browser:** quick access to popular sites with an attempt to suppress ads and pop-ups.
* **GPS speedometer:** current speed, top speed and distance travelled on a needle-style gauge.
* **Light theme by default:** the app (phone, head unit and preview) opens in the light theme; pick **Light**, **Dark** or **Follow system** from the theme button in the top bar or *Settings → App theme*, and the choice is saved.
* **In-app updates:** checks `oshub-updates` for a new version and hands the APK straight to KingInstaller.
* **Remote management:** banner and M3U list URLs come from `oshub-updates/remote_config.json`.
* **License:** 20-day free trial with device-bound activation (see the official OSHub channel/page for purchase and support).

**Test the car dashboard right on the phone (no head unit needed)**
* At the bottom of the phone app's home screen, below all cards, there is a discreet row: **"Car dashboard preview (test on phone)"**.
* Tapping it opens the real head-unit dashboard full-screen on the phone (three cards, More folder, live TV/radio with auto-reconnect, phone music and videos, saved links, Web Hub, speedometer and bottom-positioned auto-hiding controls).
* Back first navigates inside the dashboard and, from the dashboard home, returns to the phone app.
* `CarDashboard` no longer depends on Android Auto-only APIs and takes a plain `Context`, so the same class runs both on the head unit and in the preview (`CarDashboardPreviewActivity`, marked `TEST_ONLY` in the code).

### Requirements
* Phone running **Android 9 (API 28) or newer**.
* For the head unit: an **Android Auto** capable phone on version **17.x** (or newer) and a working wired or wireless connection to the car.
* Internet access to download the APK, **KingInstaller** and, if needed, **Shizuku-Next**.
* If an older version is installed, uninstall it before reinstalling through KingInstaller.

### Quick download and install

1. Download [app-release.apk](https://github.com/8rrrreeee8/MyCarPlayer/releases/download/latest/app-release.apk) (about 45.8 MB).
2. **Phone use only:** install the APK normally; all phone features and the car dashboard preview work.
3. **To show it on the Android Auto head unit:** install it with **KingInstaller** as described below.

---

### Installing with KingInstaller (for Android Auto)

#### Why KingInstaller is required
Recent Android Auto builds (including 17.x) only list apps in the car launcher whose installer is **Google Play Store**. An APK downloaded from GitHub does not carry that attribution. KingInstaller uses **Shizuku** or root to install the APK so the system records it as *installed by Google Play Store*. Without it, the app installs on the phone but never shows up on the head unit.

#### Step 1: Enable Developer options
1. **Settings → About phone**.
2. Tap **Build number** (on Xiaomi/HyperOS tap **OS version**) about seven times until Developer mode is enabled.
3. Enter the lock screen PIN if asked.

#### Step 2: Download and install KingInstaller 2.6.3
1. Download [KingInstaller-v2.6.3.apk](https://github.com/fcaronte/KingInstaller/releases/download/2.6.3/KingInstaller-v2.6.3.apk) ([all releases](https://github.com/fcaronte/KingInstaller/releases)).
2. Install KingInstaller normally; Android Auto does not need to list it.
3. Allow installs from unknown sources for your browser or file manager if prompted.

#### Step 3: Shizuku-Next and Shizuku (for the Shizuku Trick method)
Needed on most Xiaomi/HyperOS phones if Classic mode is not enough:
1. Install [Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next/releases) (or the [original Shizuku](https://github.com/RikkaApps/Shizuku/releases)).
2. On Xiaomi/POCO/Redmi enable **USB debugging**, **Install via USB** and **USB debugging (Security settings)** in Developer options; otherwise installing through Shizuku fails. On HyperOS you may need a signed-in Xiaomi account and a SIM card in the phone.
3. Open Shizuku, start the service (wireless ADB debugging on the same phone, or root) and approve KingInstaller in Shizuku if asked.

#### Step 4: Install OSHub Player with KingInstaller
1. Open **KingInstaller**.
2. Tap **Select APK** and choose `app-release.apk`.
3. Tap **Install** and wait for it to finish.
4. Order of methods: try **Classic** first (no switches). If Android Auto still ignores the app, enable **Shizuku Trick** and reinstall. If that fails too, try **Root Trick** (rooted phones only).
5. The system now reports the app as installed by Google Play Store.

#### Step 5: Enable it in Android Auto
1. Open the **Android Auto** app on the phone.
2. Tap **Version** about **ten** times until developer mode is unlocked.
3. Three-dot menu → **Developer settings** → enable **Unknown sources**.
4. If you see **Customize launcher**, tick **OSHub Player**.
5. Go to **Settings → Apps**, **Force stop** Android Auto (or reboot the phone) so the launcher is rebuilt.

#### Step 6: Connect to the head unit and test
1. Connect the phone to the car's head unit over USB (or wireless Android Auto).
2. The **OSHub Player** icon should appear in the Android Auto launcher; tap it to open the dashboard.

#### In-app guide
The phone app includes a **"KingInstaller install guide"** screen with the same steps, **live device status** (KingInstaller installed, Shizuku status, current installer source) and download/open buttons. Check it first if you get stuck.

---

### Updates: always through KingInstaller

* Android Auto only shows apps whose installer is Google Play Store, so **every new version must be installed through KingInstaller**. Installing an update the normal way makes the app disappear from the head unit.
* The in-app update button downloads the APK and, when KingInstaller is installed, hands the file straight to KingInstaller instead of the stock installer.
* If you download the APK manually in a browser, install it from inside KingInstaller (**Select APK**).
* When an update is mandatory (`forceUpdate` in `version.json`), the update dialog stays until the new version is installed and offers a manual APK download as a fallback.

### The update repository (`oshub-updates`)

[8rrrreeee8/oshub-updates](https://github.com/8rrrreeee8/oshub-updates) holds two files the app reads from GitHub:

* **`version.json`** for update checks: `versionCode`, `versionName`, `apkUrl` (APK download link), `changelog` and `forceUpdate`. The APK itself is served from Releases (`releases/latest/download/app-release.apk` in that repo, or the main repo's Releases).
* **`remote_config.json`** for remote configuration: `bannerTitle`, `bannerSubtitle`, `bannerUrl` (home banner) and `iribM3u` / `satM3u` (channel list URLs).

To publish a new version, upload the APK to Releases and bump `versionCode`, `versionName` and `changelog` in `version.json`; installed apps pick it up on launch or via "Check for updates".

### Build and release

* **Automated builds:** every push to `main` runs the **Build Release APK** GitHub Actions workflow (`.github/workflows/build.yml`), which builds `app-release.apk` (about 45.8 MB) and publishes it to the `latest` release.
* **Toolchain:** Android Gradle Plugin 8.5, Kotlin 1.9.24, Jetpack Compose (phone UI only), Media3/ExoPlayer 1.4.1, `aauto-sdk` v4.4 for Android Auto, `compileSdk 34`, `minSdk 28`.
* **Car dashboard** (`CarDashboard.kt`) is built from plain Android Views (no Compose, no fragments) and runs inside Android Auto through `MyCarAppService` / `CarPlayerActivity`.
* **Signing:** release builds are signed with the keystore in the repository (`app/oshub.jks`); `minifyEnabled` is off.

### Quick troubleshooting
* **App missing in Android Auto:** make sure it was installed with KingInstaller, `Unknown sources` is on, it is ticked in Customize launcher, and Android Auto was force-stopped or restarted after installing.
* **App vanished from the head unit after an update:** the new version was installed by the stock installer or shell; uninstall it and reinstall through KingInstaller.
* **"App not installed" error:** fully uninstall the old version, check free storage and try again with KingInstaller.
* **KingInstaller permission or Shizuku error:** open Shizuku and start it, approve KingInstaller, enable the Xiaomi USB install options, and try Classic first.
* **No Unknown sources option:** tap Version ten times in Android Auto settings; if it still does not appear, update or restart Android Auto from Settings → Apps.
* **Live TV keeps dropping and reconnecting:** this is expected; the player reconnects by itself after 1 to 5 seconds and resumes at the live edge. On weak internet it also lowers the quality automatically when the stream has multiple renditions.
* **Phone videos will not play:** open "My Videos" once in the phone app and grant the video permission.

### Download links
* **Latest OSHub Player (app-release.apk):** https://github.com/8rrrreeee8/MyCarPlayer/releases/download/latest/app-release.apk
* **OSHub Player releases:** https://github.com/8rrrreeee8/MyCarPlayer/releases
* **Update and remote config repo:** https://github.com/8rrrreeee8/oshub-updates
* **KingInstaller 2.6.3 (direct APK):** https://github.com/fcaronte/KingInstaller/releases/download/2.6.3/KingInstaller-v2.6.3.apk
* **KingInstaller (all releases):** https://github.com/fcaronte/KingInstaller/releases
* **Shizuku-Next:** https://github.com/rushiranpise/Shizuku-Next/releases
* **Shizuku (original):** https://github.com/RikkaApps/Shizuku/releases
* **KingInstaller written guide:** https://blog.aahacks.com/kinginstaller/
