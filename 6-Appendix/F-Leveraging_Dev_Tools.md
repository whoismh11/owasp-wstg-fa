# بهره‌گیری از ابزارهای توسعه

*Leveraging Dev Tools*

این پیوست جزئیات گوناگونی دربارهٔ نحوهٔ استفاده از ابزارهای توسعهٔ درون مرورگر برای کمک به فعالیت‌های آزمایش امنیتی ارائه می‌دهد.

بدیهی است قابلیت‌های درون مرورگر جایگزینی برای ابزارهای DAST (آزمایش امنیتی پویای برنامه)، ابزارهای SAST (آزمایش امنیتی ایستای برنامه)، یا تجربهٔ یک آزمایش‌کننده نیستند، اما می‌توانند برای برخی فعالیت‌های آزمایش و وظایف مرتبط با تولید گزارش به کار روند.

## دسترسی به ابزارهای توسعه

باز کردن ابزارهای توسعه را می‌توان به روش‌های متعددی انجام داد.

1. از طریق میانبر صفحه‌کلید `F12`.
2. از طریق میانبر صفحه‌کلید `ctrl` + `shift` + `i` در ویندوز.
3. از طریق میانبر صفحه‌کلید `cmd` + `option` + `i` در مک.
4. از طریق منوی زمینهٔ راست‌کلیک روی صفحه وب و سپس انتخاب `Inspect` در گوگل کروم.
5. از طریق منوی زمینهٔ راست‌کلیک روی صفحه وب و سپس انتخاب `Inspect Element` در موزیلا فایرفاکس.
6. از طریق منوی سه‌نقطه‌ای 'kabob' در گوگل کروم و سپس انتخاب `More Tools` و بعد `Developer Tools`.
7. از طریق منوی سه‌خطی 'hamburger' (یا 'pancake') در موزیلا فایرفاکس و سپس انتخاب `Web Developer` و بعد `Toggle Tools`.
8. از طریق منوی تنظیمات با آیکون چرخ‌دنده در Edge/IE و سپس انتخاب `Developer Tools`.

> توجه: بیشتر دستورالعمل‌های زیر فرض می‌کنند ابزارهای توسعه از قبل باز یا فعال هستند.

## قابلیت‌ها

| قابلیت | کروم* | فایرفاکس | Edge/IE | سفاری |
|-----------------------|:-------:|:-------:|:-------:|:------:|
| تعویض User-Agent | Y | Y | Y | Y |
| ویرایش/ارسال مجدد درخواست‌ها | N | Y | N | N |
| ویرایش کوکی | Y | Y | Y | N |
| ویرایش ذخیره‌سازی محلی | Y | Y | Y | N |
| غیرفعال کردن CSS | Y | Y | Y | Y |
| غیرفعال کردن جاوااسکریپت | Y | Y | N | Y |
| مشاهده هدرهای HTTP | Y | Y | Y | Y |
| اسکرین‌شات | Y | Y | Y | N |
| حالت آفلاین | Y | Y | N | N |
| کدگذاری و رمزگشایی | Y | Y | Y | Y |
| حالت طراحی واکنش‌گرا | Y | Y | Y | Y |

`*` هر چیزی که برای گوگل کروم صدق می‌کند باید برای همهٔ برنامه‌های مبتنی بر Chromium هم صدق کند. (که شامل تغییر برند Edge توسط مایکروسافت حدود سال‌های 2019/2020 می‌شود.)

## تعویض User-Agent

### آزمایش مرتبط

- [آزمایش ضعف‌های کش مرورگر](../4-Web_Application_Security_Testing/04-Authentication_Testing/06-Testing_for_Browser_Cache_Weaknesses.md)

### گوگل کروم

1. روی منوی سه‌نقطه‌ای 'kabob' در سمت راست پنجرهٔ ابزارهای توسعه کلیک کنید و سپس `More tools` و بعد `Network conditions` را انتخاب کنید.
2. چک‌باکس «Select automatically» را بردارید.
3. عامل کاربر را از منوی کشویی انتخاب کنید یا یک عامل کاربر سفارشی وارد کنید.

![منوی کشویی انتخاب User-Agent در گوگل کروم](images/f_chrome_devtools_ua_switch.png)\
*شکل 6.F-1: قابلیت تعویض User-Agent در ابزارهای توسعهٔ گوگل کروم*

### موزیلا فایرفاکس

1. به صفحهٔ `about:config` فایرفاکس بروید و روی `I accept the risk!` کلیک کنید.
2. `general.useragent.override` را در فیلد جست‌وجو وارد کنید.
3. به‌دنبال `general.useragent.override` بگردید؛ اگر این ترجیح را نمی‌بینید، گزینه‌ای را پیدا کنید که دکمه‌های رادیویی `Boolean, Number, String` را نشان می‌دهد، `String` را انتخاب کنید و سپس روی دکمهٔ به‌علاوه (`Add`) در صفحهٔ `about:config` کلیک کنید.
4. مقدار `general.useragent.override` را روی هر [User-Agent](https://developers.whatismybrowser.com/useragents/explore/) که ممکن است نیاز داشته باشید تنظیم کنید.

![ترجیح پیکربندی User-Agent در موزیلا فایرفاکس](images/f_firefox_ua_switch.png)\
*شکل 6.F-2: قابلیت تعویض User-Agent در موزیلا فایرفاکس*

بعداً روی دکمهٔ حذف `Delete` (آیکون سطل زباله) در سمت راست ترجیح `general.useragent.override` کلیک کنید تا بازنویسی حذف شود و به عامل کاربر پیش‌فرض برگردید.

## ویرایش/ارسال مجدد درخواست‌ها

### آزمایش مرتبط

- [آزمایش احراز هویت](../4-Web_Application_Security_Testing/04-Authentication_Testing/README.md)
- [آزمایش مجوزدهی](../4-Web_Application_Security_Testing/05-Authorization_Testing/README.md)
- [آزمایش مدیریت نشست](../4-Web_Application_Security_Testing/06-Session_Management_Testing/README.md)
- [آزمایش اعتبارسنجی ورودی](../4-Web_Application_Security_Testing/07-Input_Validation_Testing/README.md)
- [آزمایش منطق کسب‌وکار](../4-Web_Application_Security_Testing/10-Business_Logic_Testing/README.md)

### موزیلا فایرفاکس

1. تب `Network` را انتخاب کنید.
2. هر اقدامی را در برنامهٔ وب انجام دهید.
3. روی درخواست HTTP مورد نظر در فهرست راست‌کلیک کنید و `Edit and Resend` را انتخاب کنید.
4. تغییرات دلخواه را انجام دهید و روی دکمهٔ `Send` کلیک کنید.
5. روی درخواست تغییریافته راست‌کلیک کنید و `Open in New Tab` را انتخاب کنید.

## ویرایش کوکی

### آزمایش مرتبط

- [آزمایش احراز هویت](../4-Web_Application_Security_Testing/04-Authentication_Testing/README.md)
- [آزمایش مجوزدهی](../4-Web_Application_Security_Testing/05-Authorization_Testing/README.md)
- [آزمایش مدیریت نشست](../4-Web_Application_Security_Testing/06-Session_Management_Testing/README.md)
- [آزمایش ویژگی‌های کوکی](../4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.md)

### گوگل کروم

1. روی تب `Application` کلیک کنید.
2. `Cookies` را زیر تیتر `Storage` گسترش دهید.
3. نام دامنهٔ مرتبط را انتخاب کنید.
4. در ستون `Value` دوبار کلیک کنید تا هر مقدار کوکی را ویرایش کنید.

> نکته: پس از انتخاب کوکی‌ها، می‌توانید با فشار دادن کلید `delete` یا از طریق منوی راست‌کلیک آن‌ها را حذف کنید.

### موزیلا فایرفاکس

1. روی تب `Storage` کلیک کنید.
2. بخش `Cookies` را گسترش دهید.
3. نام دامنهٔ مرتبط را انتخاب کنید.
4. در ستون `Value` دوبار کلیک کنید تا هر مقدار کوکی را ویرایش کنید.

> نکته: پس از انتخاب کوکی‌ها، می‌توانید با فشار دادن کلید `delete` یا از طریق گزینه‌های مختلف منوی راست‌کلیک آن‌ها را حذف کنید.

![قابلیت ویرایش کوکی در موزیلا فایرفاکس](images/f_firefox_cookie_edit.png)\
*شکل 6.F-3: قابلیت ویرایش کوکی در موزیلا فایرفاکس*

## ویرایش ذخیره‌سازی محلی

### آزمایش مرتبط

- [آزمایش ذخیره‌سازی مرورگر](../4-Web_Application_Security_Testing/11-Client-side_Testing/12-Testing_Browser_Storage.md)

### گوگل کروم

1. روی تب `Application` کلیک کنید.
2. `Local Storage` را زیر تیتر `Storage` گسترش دهید.
3. نام دامنهٔ مرتبط را انتخاب کنید.
4. در ستون `Value` دوبار کلیک کنید تا هر مقدار کوکی را ویرایش کنید.
5. در سلول مناسب دوبار کلیک کنید تا `Key` یا `Value` را ویرایش کنید.

> توجه: ویرایش `Session Storage` یا `Index DB` اساساً همان مراحل را دنبال می‌کند.
>
> توجه: آیتم‌ها را می‌توان از طریق منوی زمینهٔ راست‌کلیک اضافه یا حذف کرد.

### موزیلا فایرفاکس

1. روی تب `Storage` کلیک کنید.
2. بخش `Local Storage` را گسترش دهید.
3. نام دامنهٔ مرتبط را انتخاب کنید.
4. در سلول مناسب دوبار کلیک کنید تا `Key` یا `Value` را ویرایش کنید.

> توجه: ویرایش `Session Storage` یا `Index DB` اساساً همان مراحل را دنبال می‌کند.
>
> توجه: آیتم‌ها را می‌توان از طریق منوی زمینهٔ راست‌کلیک اضافه یا حذف کرد.

## غیرفعال کردن CSS

### آزمایش مرتبط

- [آزمایش دست‌کاری منابع سمت کاربر](../4-Web_Application_Security_Testing/11-Client-side_Testing/06-Testing_for_Client-side_Resource_Manipulation.md)

### عمومی

همهٔ مرورگرهای اصلی از دست‌کاری CSS با بهره‌گیری از کنسول ابزارهای توسعه و قابلیت جاوااسکریپت پشتیبانی می‌کنند:

- برای حذف همهٔ شیوه‌نامه‌های خارجی: `$('style,link[rel="stylesheet"]').remove();`
- برای حذف همهٔ شیوه‌نامه‌های داخلی: `$('style').remove();`
- برای حذف همهٔ سبک‌های درون‌خطی: `Array.prototype.forEach.call(document.querySelectorAll('*'),function(el){el.removeAttribute('style');});`
- برای حذف همه‌چیز از تگ head: `$('head').remove();`

## غیرفعال کردن جاوااسکریپت

### گوگل کروم

1. روی منوی سه‌نقطه‌ای 'kabob' در سمت راست نوار ابزار توسعه‌دهنده وب کلیک کنید و روی `Settings` کلیک کنید.
2. در تب `Preferences`، زیر بخش `Debugger`، چک‌باکس `Disable JavaScript` را تیک بزنید.

### موزیلا فایرفاکس

1. در تب `Debugger` ابزارهای توسعه، روی دکمهٔ چرخ‌دندهٔ تنظیمات در گوشهٔ بالای راست نوار ابزار توسعه‌دهنده کلیک کنید.
2. `Disable JavaScript` را از منوی کشویی انتخاب کنید (این گزینه به‌صورت کلید فعال/غیرفعال است؛ وقتی جاوااسکریپت غیرفعال باشد کنار آن تیک می‌خورد).

## مشاهده هدرهای HTTP

### آزمایش مرتبط

- [جمع‌آوری اطلاعات](../4-Web_Application_Security_Testing/01-Information_Gathering/README.md)

### گوگل کروم

1. در تب `Networking` در ابزارهای توسعه هر URL یا درخواستی را انتخاب کنید.
2. در پنجرهٔ پایین سمت راست تب `Headers` را انتخاب کنید.

![نمای هدرها در گوگل کروم](images/f_chrome_devtools_headers.png)\
*شکل 6.F-4: نمای هدرها در گوگل کروم*

### موزیلا فایرفاکس

1. در تب `Networking` در ابزارهای توسعه هر URL یا درخواستی را انتخاب کنید.
2. در پنجرهٔ پایین سمت راست تب `Headers` را انتخاب کنید.

![نمای هدرها در موزیلا فایرفاکس](images/f_firefox_devtools_headers.png)\
*شکل 6.F-5: نمای هدرها در موزیلا فایرفاکس*

## اسکرین‌شات

### آزمایش مرتبط

- [گزارش‌نویسی](../5-Reporting/README.md)

### گوگل کروم

1. روی دکمهٔ `Toggle Device Toolbar` کلیک کنید یا `ctrl` + `shift` + `m` را فشار دهید.
2. روی منوی سه‌نقطه‌ای 'kabob' در نوار ابزار دستگاه کلیک کنید.
3. `Capture screenshot` یا `Capture full size screenshot` را انتخاب کنید.

### موزیلا فایرفاکس

1. روی دکمهٔ سه‌نقطه‌ای `ellipsis` در نوار نشانی کلیک کنید.
2. `Take a Screenshot` را انتخاب کنید.
3. یا گزینهٔ `Save full page` یا `Save visible` را انتخاب کنید.

## حالت آفلاین

### گوگل کروم

1. به تب `Network` بروید.
2. در منوی کشویی `Throttle` گزینهٔ `Offline` را انتخاب کنید.

![گزینهٔ آفلاین در گوگل کروم](images/f_chrome_devtools_offline.png)\
*شکل 6.F-6: گزینهٔ آفلاین در گوگل کروم*

### موزیلا فایرفاکس

1. از منوی سه‌خطی 'hamburger' (یا 'pancake') گزینهٔ `Web Developer` و بعد `Work Offline` را انتخاب کنید.

![گزینهٔ آفلاین در موزیلا فایرفاکس](images/f_firefox_devtools_offline.png)\
*شکل 6.F-7: گزینهٔ آفلاین در موزیلا فایرفاکس*

## کدگذاری و رمزگشایی

### آزمایش مرتبط

- بسیاری (شاید حتی بیشتر) از انواع [آزمایش امنیت برنامه وب](../4-Web_Application_Security_Testing/README.md) می‌توانند از انواع مختلف کدگذاری بهره‌مند شوند.

### عمومی

همهٔ مرورگرهای اصلی از کدگذاری و رمزگشایی رشته‌ها به روش‌های مختلف با بهره‌گیری از کنسول ابزارهای توسعه و قابلیت جاوااسکریپت پشتیبانی می‌کنند:

- کدگذاری Base64: ‏`btoa("string-to-encode")`
- رمزگشایی Base64: ‏`atob("string-to-decode")`
- کدگذاری URL: ‏`encodeURIComponent("string-to-encode")`
- رمزگشایی URL: ‏`decodeURIComponent("string-to-decode")`
- کدگذاری HTML: ‏`escape("string-to-encode")`
- رمزگشایی HTML: ‏`unescape("string-to-decode")`

## حالت طراحی واکنش‌گرا

### آزمایش مرتبط

- [آزمایش ضعف‌های کش مرورگر](../4-Web_Application_Security_Testing/04-Authentication_Testing/06-Testing_for_Browser_Cache_Weaknesses.md)
- [آزمایش احراز هویت ضعیف‌تر در کانال جایگزین](../4-Web_Application_Security_Testing/04-Authentication_Testing/10-Testing_for_Weaker_Authentication_in_Alternative_Channel.md)
- [آزمایش Clickjacking](../4-Web_Application_Security_Testing/11-Client-side_Testing/09-Testing_for_Clickjacking.md)

### گوگل کروم

1. روی دکمهٔ `Toggle device toolbar` کلیک کنید یا `ctrl` + `shift` + `m` را فشار دهید.

![حالت طراحی واکنش‌گرا در گوگل کروم](images/f_chrome_responsive_design_mode.png)\
*شکل 6.F-8: حالت طراحی واکنش‌گرا در گوگل کروم*

### موزیلا فایرفاکس

1. روی دکمهٔ `Responsive Design Mode` کلیک کنید یا `ctrl` + `shift` + `m` را فشار دهید.

![حالت طراحی واکنش‌گرا در موزیلا فایرفاکس](images/f_firefox_responsive_design_mode.png)\
*شکل 6.F-9: حالت طراحی واکنش‌گرا در موزیلا فایرفاکس*

## منابع

- [Web App Security Testing with Browsers](https://getmantra.com/web-app-security-testing-with-browsers/)
- [Black Hills Information Security - Webcast: Free Tools! How to Use Developer Tools and JavaScript in Webapp Pentests](https://www.blackhillsinfosec.com/webcast-free-tools-how-to-use-developer-tools-and-javascript-in-webapp-pentests/)
- [Greg Malcolm - Chrome Developer Tools: Raiding the Armory](https://github.com/gregmalcolm/wacky-wandas-wicked-weapons-frontend/blob/fix-it/README.md)
- [List of UserAgent Strings](http://user-agent-string.info/list-of-ua)
