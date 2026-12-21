# آزمایش خط‌مشی دامنه متقابل RIA

*Test RIA Cross Domain Policy*

|شناسه|
|---|
|WSTG-CONF-08|

## خلاصه

برنامه‌های وب غنی (RIA) فایل خط‌مشی `crossdomain.xml` ادوبی را به کار گرفته‌اند تا در فناوری‌هایی مثل Oracle Java، Silverlight و Adobe Flash، دسترسی بین‌دامنه‌ای به داده‌ها و استفاده از خدمات به‌صورت کنترل‌شده ممکن شود. به این ترتیب، یک دامنه می‌تواند از دامنه‌ای دیگر به خدماتش دسترسی راه دور بدهد. با این حال، اغلب فایل‌های خط‌مشی‌ای که محدودیت‌های دسترسی را مشخص می‌کنند، درست پیکربندی نشده‌اند. پیکربندی بد این فایل‌ها حملات جعل درخواست بین‌سایتی (CSRF) را ممکن می‌کند و ممکن است به اشخاص ثالث اجازه دهد به داده‌های حساسی دسترسی پیدا کنند که قرار بوده فقط کاربر به آن‌ها دسترسی داشته باشد.

### فایل‌های خط‌مشی دامنه متقابل چیستند؟

فایل خط‌مشی دامنه متقابل مشخص می‌کند یک کلاینت وب — مثل Java، Adobe Flash یا Adobe Reader — چه مجوزهایی برای دسترسی به داده‌ها در دامنه‌های دیگر دارد. برای Silverlight، مایکروسافت زیرمجموعه‌ای از `crossdomain.xml` ادوبی را پذیرفت و فایل خط‌مشی دامنه متقابل خودش را هم ساخت: `clientaccesspolicy.xml`.

هر بار که کلاینت وب بخواهد منبعی را از دامنه‌ای دیگر دریافت کند، اول در دامنه مقصد دنبال فایل خط‌مشی می‌گردد تا ببیند آیا درخواست‌های بین‌دامنه‌ای — از جمله هدرها و اتصال‌های مبتنی بر سوکت — مجاز هستند یا نه.

فایل خط‌مشی اصلی در ریشه دامنه قرار دارد. گاهی به کلاینت گفته می‌شود فایل خط‌مشی دیگری را بارگذاری کند، اما کلاینت همیشه اول فایل اصلی را بررسی می‌کند تا مطمئن شود فایل اصلی، بارگذاری فایل درخواستی را مجاز می‌داند.

#### `crossdomain.xml` در برابر `clientaccesspolicy.xml`

بیشتر برنامه‌های RIA از `crossdomain.xml` پشتیبانی می‌کنند. اما در Silverlight این پشتیبانی فقط وقتی کار می‌کند که `crossdomain.xml` دسترسی از هر دامنه‌ای را مجاز بداند. برای کنترل دقیق‌تر در Silverlight باید از `clientaccesspolicy.xml` استفاده کرد.

فایل‌های خط‌مشی انواع مختلفی از مجوزها را اعطا می‌کنند:

- فایل‌های خط‌مشی پذیرفته‌شده؛ فایل اصلی می‌تواند فایل‌های خاصی را غیرفعال یا محدود کند
- مجوزهای سوکت
- مجوزهای هدر
- مجوزهای دسترسی HTTP/HTTPS
- دسترسی بر اساس اعتبارنامه‌های رمزنگاری

نمونه‌ای از فایل خط‌مشی‌ای که بیش از حد اجازه می‌دهد:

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

- تعریف خط‌مشی‌های دامنه متقابلِ بیش‌ازحد باز.
- ساختن پاسخ‌هایی از سمت سرور که ممکن است به‌عنوان فایل خط‌مشی دامنه متقابل شناخته شوند.
- استفاده از امکان آپلود فایل برای بارگذاری فایل‌هایی که ممکن است به‌عنوان فایل خط‌مشی دامنه متقابل شناخته شوند.

### تأثیر سوءاستفاده از دسترسی بین‌دامنه‌ای

- دور زدن محافظت‌های CSRF.
- خواندن داده‌هایی که خط‌مشی مبدأ متقابل محدودشان کرده یا به روش دیگری از آن‌ها محافظت می‌شود.

## اهداف آزمایش

- فایل‌های خط‌مشی را بررسی و اعتبارسنجی کنید.

## چگونه آزمایش کنیم

### آزمایش ضعف فایل‌های خط‌مشی RIA

برای آزمایش اینکه فایل خط‌مشی RIA ضعیف است یا نه، آزمایش‌کننده باید فایل‌های `crossdomain.xml` و `clientaccesspolicy.xml` را از ریشه برنامه و از هر پوشه‌ای که پیدا می‌کند، بازیابی کند.

برای مثال، اگر URL برنامه `http://www.owasp.org` باشد، باید فایل‌های `http://www.owasp.org/crossdomain.xml` و `http://www.owasp.org/clientaccesspolicy.xml` را دانلود کنید.

بعد از اینکه همه فایل‌های خط‌مشی را بازیابی کردید، مجوزهای مجاز را بر اساس اصل حداقل سطح دسترسی بررسی کنید. درخواست‌ها باید فقط از دامنه‌ها، پورت‌ها یا پروتکل‌های ضروری بیایند. از خط‌مشی‌های بیش‌ازحد باز پرهیز کنید و خط‌مشی‌هایی را که در آن‌ها `*` هست، با دقت بررسی کنید.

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
