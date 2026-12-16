# آزمایش خط‌مشی دامنه متقابل RIA

*Test RIA Cross Domain Policy*

|شناسه|
|---|
|WSTG-CONF-08|

## خلاصه

برنامه‌های اینترنتی غنی (RIA) فایل‌های خط‌مشی `crossdomain.xml` ادوبی را پذیرفته‌اند تا امکان دسترسی کنترل‌شده بین‌دامنه‌ای به داده‌ها و مصرف خدمات با استفاده از فناوری‌هایی مانند Oracle Java، Silverlight و Adobe Flash فراهم شود. بنابراین، یک دامنه می‌تواند از دامنه‌ای دیگر به خدماتش دسترسی راه دور اعطا کند. با این حال، اغلب فایل‌های خط‌مشی که محدودیت‌های دسترسی را توصیف می‌کنند به‌خوبی پیکربندی نشده‌اند. پیکربندی نادرست فایل‌های خط‌مشی، حملات جعل درخواست بین‌سایتی (CSRF) را ممکن می‌کند و ممکن است به اشخاص ثالث اجازه دهد به داده‌های حساسی که برای کاربر در نظر گرفته شده‌اند دسترسی پیدا کنند.

### فایل‌های خط‌مشی دامنه متقابل چیستند؟

فایل خط‌مشی دامنه متقابل مجوزهایی را مشخص می‌کند که یک کلاینت وب، مانند Java، Adobe Flash، Adobe Reader و غیره، برای دسترسی به داده‌ها در دامنه‌های مختلف استفاده می‌کند. برای Silverlight، مایکروسافت زیرمجموعه‌ای از `crossdomain.xml` ادوبی را پذیرفت و علاوه بر آن، فایل خط‌مشی دامنه متقابل خود را ایجاد کرد: `clientaccesspolicy.xml`.

هرگاه یک کلاینت وب تشخیص دهد که باید منبعی از دامنه‌ای دیگر درخواست شود، ابتدا در دامنه هدف به دنبال فایل خط‌مشی خواهد گشت تا مشخص کند آیا درخواست‌های بین‌دامنه‌ای، از جمله هدرها و اتصال‌های مبتنی بر سوکت، مجاز هستند یا خیر.

فایل‌های خط‌مشی اصلی در ریشه دامنه قرار دارند. ممکن است به یک کلاینت دستور داده شود فایل خط‌مشی دیگری را بارگذاری کند، اما همیشه ابتدا فایل خط‌مشی اصلی را بررسی خواهد کرد تا اطمینان حاصل کند که فایل خط‌مشی اصلی، فایل خط‌مشی درخواست‌شده را مجاز می‌داند.

#### `crossdomain.xml` در برابر `clientaccesspolicy.xml`

بیشتر برنامه‌های RIA از `crossdomain.xml` پشتیبانی می‌کنند. با این حال، در مورد Silverlight، این کار فقط زمانی انجام می‌شود که `crossdomain.xml` مشخص کند دسترسی از هر دامنه‌ای مجاز است. برای کنترل دقیق‌تر با Silverlight، باید از `clientaccesspolicy.xml` استفاده شود.

فایل‌های خط‌مشی انواع مختلفی از مجوزها را اعطا می‌کنند:

- فایل‌های خط‌مشی پذیرفته‌شده (فایل‌های خط‌مشی اصلی می‌توانند فایل‌های خط‌مشی خاص را غیرفعال یا محدود کنند)
- مجوزهای سوکت
- مجوزهای هدر
- مجوزهای دسترسی HTTP/HTTPS
- اجازه دادن به دسترسی بر اساس اعتبارنامه‌های رمزنگاری

مثالی از یک فایل خط‌مشی بیش‌ازحد مجازدهنده:

```xml
<?xml version="1.0"?>
<!DOCTYPE cross-domain-policy SYSTEM
"http://www.adobe.com/xml/dtds/cross-domain-policy.dtd">
<cross-domain-policy>
    <site-control permitted-cross-domain-policies="all"/>
    <allow-access-from domain="*" secure="false"/>
    <allow-http-request-headers-from domain="*" headers="*" secure="false"/>
</cross-domain-policy>
```

### فایل‌های خط‌مشی دامنه متقابل چگونه می‌توانند مورد سوءاستفاده قرار گیرند؟

- خط‌مشی‌های دامنه متقابل بیش‌ازحد مجازدهنده.
- تولید پاسخ‌های سروری که ممکن است به‌عنوان فایل خط‌مشی دامنه متقابل تلقی شوند.
- استفاده از قابلیت بارگذاری فایل برای بارگذاری فایل‌هایی که ممکن است به‌عنوان فایل خط‌مشی دامنه متقابل تلقی شوند.

### تأثیر سوءاستفاده از دسترسی بین‌دامنه‌ای

- بی‌اثر کردن محافظت‌های CSRF.
- خواندن داده‌هایی که توسط خط‌مشی‌های مبدأ متقابل محدود شده‌اند یا به‌نحوی دیگر از آن‌ها محافظت شده است.

## اهداف آزمایش

- فایل‌های خط‌مشی را بررسی و اعتبارسنجی کنید.

## چگونه آزمایش کنیم

### آزمایش ضعف فایل‌های خط‌مشی RIA

برای آزمایش ضعف فایل خط‌مشی RIA، آزمایش‌کننده باید تلاش کند فایل‌های خط‌مشی `crossdomain.xml` و `clientaccesspolicy.xml` را از ریشه برنامه و از هر پوشه یافت‌شده بازیابی کند.

برای مثال، اگر URL برنامه `http://www.owasp.org` باشد، آزمایش‌کننده باید تلاش کند فایل‌های `http://www.owasp.org/crossdomain.xml` و `http://www.owasp.org/clientaccesspolicy.xml` را دانلود کند.

پس از بازیابی همه فایل‌های خط‌مشی، مجوزهای مجاز باید بر اساس اصل حداقل سطح دسترسی بررسی شوند. درخواست‌ها فقط باید از دامنه‌ها، پورت‌ها یا پروتکل‌هایی بیایند که ضروری هستند. باید از خط‌مشی‌های بیش‌ازحد مجازدهنده پرهیز شود. خط‌مشی‌هایی که `*` در آن‌ها وجود دارد باید به‌دقت بررسی شوند.

#### مثال

```xml
<cross-domain-policy>
    <allow-access-from domain="*" />
</cross-domain-policy>
```

##### نتیجه مورد انتظار

- فهرستی از فایل‌های خط‌مشی یافت‌شده.
- فهرستی از تنظیمات ضعیف در خط‌مشی‌ها.

## ابزارها

- Nikto
- OWASP Zed Attack Proxy Project
- W3af

## منابع

- Adobe: ["Cross-domain policy file specification"](http://www.adobe.com/devnet/articles/crossdomain_policy_file_spec.html)
- Adobe: ["Cross-domain policy file usage recommendations for Flash Player"](http://www.adobe.com/devnet/flashplayer/articles/cross_domain_policy.html)
- Oracle: ["Cross-Domain XML Support"](http://www.oracle.com/technetwork/java/javase/plugin2-142482.html#CROSSDOMAINXML)
- MSDN: ["Making a Service Available Across Domain Boundaries"](http://msdn.microsoft.com/en-us/library/cc197955(v=vs.95).aspx)
- MSDN: ["Network Security Access Restrictions in Silverlight"](http://msdn.microsoft.com/en-us/library/cc645032(v=vs.95).aspx)
- Stefan Esser: ["Poking new holes with Flash Crossdomain Policy Files"](http://www.hardened-php.net/library/poking_new_holes_with_flash_crossdomain_policy_files.html)
- Jeremiah Grossman: ["Crossdomain.xml Invites Cross-site Mayhem"](http://jeremiahgrossman.blogspot.com/2008/05/crossdomainxml-invites-cross-site.html)
- Google Doctype: ["Introduction to Flash security"](http://code.google.com/p/doctype-mirror/wiki/ArticleFlashSecurity)
- UCSD: [Analyzing the Crossdomain Policies of Flash Applications](http://cseweb.ucsd.edu/~hovav/dist/crossdomain.pdf)
