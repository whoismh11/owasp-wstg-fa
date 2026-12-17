# بررسی محتوای صفحه وب برای نشت اطلاعات

*Review Webpage Content for Information Leakage*

|شناسه|
|---|
|WSTG-INFO-05|

## خلاصه

بسیار رایج است — و حتی توصیه می‌شود — که برنامه‌نویسان کامنت‌ها و متادیتای دقیق را در کد منبع خود بگنجانند. بااین‌حال، کامنت‌ها و متادیتایی که در کد HTML قرار می‌گیرند ممکن است اطلاعات داخلی‌ای را لو بدهند که نباید در دسترس مهاجمان بالقوه باشد. پس کامنت‌ها و متادیتا را باید بررسی کرد تا مشخص شود آیا اطلاعاتی نشت می‌کند یا نه.

در برنامه‌های وب مدرن، استفاده از جاوااسکریپت سمت کاربر برای فرانت‌اند روزبه‌روز محبوب‌تر می‌شود. فناوری‌های محبوب ساخت فرانت‌اند — مثل ReactJS، AngularJS یا Vue — هم از جاوااسکریپت سمت کاربر استفاده می‌کنند. مثل کامنت‌ها و متادیتای HTML، خیلی از برنامه‌نویسان اطلاعات حساس را هم در متغیرهای جاوااسکریپت فرانت‌اند هاردکد می‌کنند. این اطلاعات حساس می‌تواند شامل موارد زیر باشد (اما به این‌ها محدود نیست): کلیدهای API خصوصی (مثلاً یک کلید API نقشه Google بدون محدودیت)، آدرس‌های IP داخلی، مسیرهای حساس (مثلاً مسیر رسیدن به صفحات مدیریت مخفی یا قابلیت‌های مخفی)، یا حتی اعتبارنامه‌ها. این اطلاعات را می‌توان از همین کد جاوااسکریپت فرانت‌اند بیرون کشید. پس باید بررسی کرد آیا اطلاعات حساسی نشت کرده است که مهاجمان بتوانند از آن سوءاستفاده کنند یا نه.

در برنامه‌های وب بزرگ، عملکرد یکی از دغدغه‌های اصلی برنامه‌نویسان است. آن‌ها برای بهینه‌کردن عملکرد فرانت‌اند از روش‌های مختلفی استفاده کرده‌اند؛ از جمله SASS (Syntactically Awesome Style Sheets)، SCSS (Sassy CSS) و webpack. با این فناوری‌ها، کد فرانت‌اند گاهی سخت‌تر فهمیده می‌شود و اشکال‌زدایی‌اش دشوارتر است. به همین دلیل، برنامه‌نویسان اغلب برای اشکال‌زدایی، فایل‌های source map را در محیط تولید مستقر می‌کنند. «نقشه منبع» (source map) فایل ویژه‌ای است که نسخه مینیفای‌شده یا ناخوانای یک فایل (CSS یا جاوااسکریپت) را به نسخه اصلی نوشته‌شده توسط توسعه‌دهنده وصل می‌کند. برنامه‌نویسان هنوز بحث می‌کنند که آیا باید فایل‌های source map را وارد محیط تولید کرد یا نه. بااین‌حال، انکارناپذیر است که اگر فایل‌های source map یا فایل‌های اشکال‌زدایی در محیط تولید منتشر شوند، کد منبع خواناتر می‌شود. آن‌وقت مهاجمان راحت‌تر می‌توانند در فرانت‌اند آسیب‌پذیری پیدا کنند یا اطلاعات حساس جمع‌آوری کنند. پس باید کد جاوااسکریپت را بررسی کرد تا معلوم شود آیا فایل اشکال‌زدایی‌ای از فرانت‌اند در معرض دید قرار گرفته است یا نه. بسته به زمینه و حساسیت پروژه، یک کارشناس امنیتی باید تصمیم بگیرد که آیا این فایل‌ها باید در محیط تولید باشند یا نه.

## اهداف آزمایش

- کامنت‌های صفحهٔ وب و متادیتاها را برای یافتن هرگونه نشت اطلاعات بررسی کنید.
- فایل‌های جاوااسکریپت را جمع‌آوری کنید و کد JS را برای درک بهتر برنامه و یافتن هرگونه نشت اطلاعات بررسی کنید.
- مشخص کنید که آیا فایل‌های نقشه منبع یا سایر فایل‌های اشکال‌زدایی فرانت‌اند وجود دارند یا خیر.

## چگونه آزمایش کنیم

### کامنت‌ها و متادیتا‌های صفحه وب را مرور کنید (Review Web Page Comments and Metadata)

توسعه‌دهندگان اغلب از کامنت‌های HTML برای گذاشتن اطلاعات اشکال‌زدایی درباره برنامه استفاده می‌کنند. گاهی این کامنت‌ها را فراموش می‌کنند و در محیط تولید رهایشان می‌کنند. دنبال کامنت‌های HTML بگردید؛ این کامنت‌ها با `<!--` شروع می‌شوند.

کد منبع HTML را برای کامنت‌هایی بررسی کنید که اطلاعات حساسی دارند و به مهاجم کمک می‌کنند بیشتر از برنامه سر دربیاورد. این اطلاعات ممکن است کد SQL، نام کاربری و رمز عبور، آدرس IP داخلی یا اطلاعات اشکال‌زدایی باشد.

```html
...
<div class="table2">
  <div class="col1">1</div><div class="col2">Mary</div>
  <div class="col1">2</div><div class="col2">Peter</div>
  <div class="col1">3</div><div class="col2">Joe</div>

<!-- Query: SELECT id, name FROM app.users WHERE active='1' -->

</div>
...
```

آزمایش‌کننده حتی ممکن است چیزی شبیه به این پیدا کند:

```html
<!-- Use the DB administrator password for testing:  f@keP@a$$w0rD -->
```

در اطلاعات نسخه HTML، شماره نسخه‌های معتبر و URLهای تعریف نوع داده (DTD) را بررسی کنید.

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
```

- `strict.dtd` -- DTD سخت‌گیرانه پیش‌فرض
- `loose.dtd` -- DTD با قیود کمتر
- `frameset.dtd` -- DTD برای اسناد فریم‌ست

برخی از تگ‌های `META` بردار حمله فعالی به دست نمی‌دهند؛ در عوض، به مهاجم اجازه می‌دهند برنامه را نیم‌رخ‌برداری (پروفایل) کند:

```html
<META name="Author" content="Andrew Muller">
```

یک تگ رایج `META` — که با [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/) هم سازگار نیست — تگ [Refresh](https://en.wikipedia.org/wiki/Meta_refresh) است.

```html
<META http-equiv="Refresh" content="15;URL=https://www.owasp.org/index.html">
```

کاربرد رایج دیگر تگ `META` این است که کلیدواژه‌هایی را مشخص کنید تا موتور جست‌وجو با آن‌ها کیفیت نتایج را بهتر کند.

```html
<META name="keywords" lang="en-us" content="OWASP, security, sunshine, lollipops">
```

بیشتر وب‌سرورها ایندکس‌کردن توسط موتورهای جست‌وجو را با فایل `robots.txt` مدیریت می‌کنند، اما با تگ‌های `META` هم می‌شود این کار را کرد. تگ زیر به ربات‌ها می‌گوید صفحه HTMLای را که این تگ را دارد ایندکس نکنند و لینک‌هایش را دنبال نکنند.

```html
<META name="robots" content="none">
```

[Platform for Internet Content Selection (PICS)](https://www.w3.org/PICS/) و [Protocol for Web Description Resources (POWDER)](https://www.w3.org/2007/powder/) زیرساختی فراهم می‌کنند تا متادیتا را به محتوای اینترنتی وصل کنید.

### شناسایی کد جاوااسکریپت و جمع‌آوری فایل‌های جاوااسکریپت (Identifying JavaScript Code and Gathering JavaScript Files)

برنامه‌نویسان اغلب اطلاعات حساس را در متغیرهای جاوااسکریپت فرانت‌اند هاردکد می‌کنند. کد منبع HTML را بررسی کنید و دنبال کد جاوااسکریپت بین تگ‌های `<script>` و `</script>` بگردید. فایل‌های جاوااسکریپت خارجی را هم برای بررسی کد پیدا کنید؛ این فایل‌ها پسوند `.js` دارند و نامشان معمولاً در ویژگی `src` یک تگ `<script>` می‌آید.

کد جاوااسکریپت را از نظر نشت اطلاعات حساس بررسی کنید؛ اطلاعاتی که مهاجمان می‌توانند برای سوءاستفاده بیشتر یا دست‌کاری سیستم به کار ببرند. دنبال مقادیری مثل این‌ها بگردید: کلیدهای API، آدرس‌های IP داخلی، مسیرهای حساس یا اعتبارنامه‌ها. مثلاً:

```javascript
const myS3Credentials = {
  accessKeyId: config('AWSS3AccessKeyID'),
  secretAcccessKey: config('AWSS3SecretAccessKey'),
};
```

آزمایش‌کننده حتی ممکن است چیزی شبیه به این پیدا کند:

```javascript
var conString = "tcp://postgres:1234@localhost/postgres";
```

وقتی یک کلید API پیدا کردید، بررسی کنید محدودیت‌های آن برای هر سرویس چطور تنظیم شده‌اند؛ بر اساس IP، ارجاع‌دهنده HTTP، برنامه، SDK و مانند آن.

مثلاً اگر یک کلید Google Map API پیدا کردید، بررسی کنید آیا کلید بر اساس IP محدود شده است یا فقط به APIهای Google Map محدود شده است. اگر محدودیت کلید فقط بر اساس APIهای Google Map باشد، مهاجمان همچنان می‌توانند با آن کلید، APIهای Google Map را که محدود نشده‌اند فراخوانی کنند و مالک برنامه باید هزینه‌اش را بپردازد.

```html
<script type="application/json">
...
{"GOOGLE_MAP_API_KEY":"AIzaSyDUEBnKgwiqMNpDplT6ozE4Z0XxuAbqDi4", "RECAPTCHA_KEY":"6LcPscEUiAAAAHOwwM3fGvIx9rsPYUq62uRhGjJ0"}
...
</script>
```

در بعضی موارد، ممکن است در کد جاوااسکریپت مسیرهای حساسی پیدا کنید؛ مثل لینک‌هایی به صفحات مدیریت داخلی یا مخفی.

```html
<script type="application/json">
...
"runtimeConfig":{"BASE_URL_VOUCHER_API":"https://staging-voucher.victim.net/api", "BASE_BACKOFFICE_API":"https://10.10.10.2/api", "ADMIN_PAGE":"/hidden_administrator"}
...
</script>
```

### شناسایی فایل‌های نقشه منبع (Identifying Source Map Files)

فایل‌های نقشه منبع معمولاً وقتی DevTools باز می‌شود بارگذاری می‌شوند. راه دیگر پیدا کردنشان این است که بعد از پسوند هر فایل جاوااسکریپت خارجی، پسوند `.map` بگذارید. مثلاً اگر فایلی مثل `/static/js/main.chunk.js` دیدید، فایل نقشه منبعش را در `/static/js/main.chunk.js.map` بررسی کنید.

#### آزمایش جعبه‌سیاه (Black-Box Testing)

فایل‌های نقشه منبع را از نظر اطلاعات حساس بررسی کنید؛ اطلاعاتی که به مهاجم کمک می‌کند بیشتر از برنامه سر دربیاورد. مثلاً:

  ```json
{
  "version": 3,
  "file": "static/js/main.chunk.js",
  "sources": [
    "/home/sysadmin/cashsystem/src/actions/index.js",
    "/home/sysadmin/cashsystem/src/actions/reportAction.js",
    "/home/sysadmin/cashsystem/src/actions/cashoutAction.js",
    "/home/sysadmin/cashsystem/src/actions/userAction.js",
    "..."
  ],
  "..."
}
```

وقتی سایت‌ها فایل‌های نقشه منبع را بارگذاری می‌کنند، کد منبع فرانت‌اند خوانا می‌شود و اشکال‌زدایی‌اش هم آسان‌تر.

## ابزارها

- [Wget](https://www.gnu.org/software/wget/wget.html)
- Browser "view source" function
- Eyeballs
- [Curl](https://curl.haxx.se/)
- [Burp Suite](https://portswigger.net/burp)
- [Waybackurls](https://github.com/tomnomnom/waybackurls)
- [Google Maps API Scanner](https://github.com/ozguralp/gmapsapiscanner/)

## منابع

- [KeyHacks](https://github.com/streaak/keyhacks)

### کاغذهای سفید (Whitepapers)

- [HTML version 4.01](https://www.w3.org/TR/1999/REC-html401-19991224)
- [XHTML](https://www.w3.org/TR/2010/REC-xhtml-basic-20101123/)
- [HTML version 5](https://www.w3.org/TR/html5/)
