# بررسی متافایل‌های وب‌سرور برای نشت اطلاعات

*Review Webserver Metafiles for Information Leakage*

|شناسه|
|---|
|WSTG-INFO-03|

## خلاصه

این بخش نحوه آزمایش فایل‌های متادیتا مختلف را برای نشت اطلاعات مسیر(ها) یا عملکرد برنامه وب توضیح می‌دهد. علاوه بر این، فهرست دایرکتوری‌هایی که باید توسط عنکبوت‌ها، ربات‌ها یا خزنده‌ها اجتناب شود، می‌تواند به‌عنوان یک وابستگی برای [ترسیم مسیرهای اجرای برنامه](07-Map_Execution_Paths_Through_Application.md) ایجاد شود. اطلاعات دیگری نیز ممکن است برای شناسایی سطح حمله، جزئیات فناوری، یا برای استفاده در تعامل مهندسی اجتماعی جمع‌آوری شود.

## اهداف آزمایش

- شناسایی مسیرها و عملکردهای مخفی یا مبهم از طریق تجزیه و تحلیل فایل‌های متادیتا.
- استخراج و ترسیم اطلاعات دیگری که می‌تواند منجر به درک بهتر سیستم‌های موجود شود.

## چگونه آزمایش کنیم

> هر یک از اقدامات انجام شده در زیر با `wget` و با `curl` نیز می‌تواند انجام شود. بسیاری از ابزارهای `Dynamic Application Security Testing (DAST)` (آزمایش امنیت برنامه‌های پویا) مانند ZAP و Burp Suite شامل بررسی یا تجزیه این منابع به‌عنوان بخشی از عملکرد عنکبوت/خزنده خود هستند. آنها همچنین می‌توانند با استفاده از [Google Dorks](https://en.wikipedia.org/wiki/Google_hacking) مختلف یا استفاده از ویژگی‌های جستجوی پیشرفته مانند `inurl:` باشند.

### ربات‌ها (Robots)

عنکبوت‌های وب، ربات‌ها یا خزنده‌ها یک صفحه وب را بازیابی می‌کنند و سپس به‌صورت بازگشتی از لینک‌ها عبور می‌کنند تا محتوای وب بیشتری را بازیابی کنند. رفتار پذیرفته شده آنها توسط پروتکل حذف ربات‌ها ([Robots Exclusion Protocol](https://www.robotstxt.org)) فایل [robots.txt](https://www.robotstxt.org/) در فهرست اصلی وب مشخص شده است.

به‌عنوان مثال، ابتدای فایل `robots.txt` از [Google](https://www.google.com/robots.txt) نمونه برداری شده در 5 مه 2020 در زیر نقل شده است:

```text
User-agent: *
Disallow: /search
Allow: /search/about
Allow: /search/static
Allow: /search/howsearchworks
Disallow: /sdch
...
```

دستورالعمل عامل کاربر ([User-Agent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent)) به عنکبوت/ربات/خزنده وب خاص اشاره دارد. به‌عنوان مثال، `User-Agent: Googlebot` به عنکبوت از گوگل اشاره دارد در حالی که `User-Agent: bingbot` به خزنده ای از مایکروسافت اشاره دارد. `* :User-Agent` در مثال بالا برای همه [عنکبوت‌ها / ربات‌ها / خزنده‌های وب](https://support.google.com/webmasters/answer/6062608?visit_id=637173940975499736-3548411022&rd=1) اعمال می‌شود.

این دستورالعمل `Disallow` مشخص می‌کند که کدام منابع توسط عنکبوت‌ها / ربات‌ها / خزنده‌ها ممنوع است. در مثال بالا موارد زیر ممنوع است:

```text
...
Disallow: /search
...
Disallow: /sdch
...
```

عنکبوت‌ها/ربات‌ها/خزنده‌های وب می‌توانند عمدا دستورالعمل‌های `Disallow` مشخص شده در یک فایل `robots.txt` را نادیده بگیرند ([intentionally ignore](https://blog.isc2.org/isc2_blog/2008/07/the-attack-of-t.html))، مانند دستورالعمل‌های [شبکه‌های اجتماعی](https://www.htbridge.com/news/social_networks_can_robots_violate_user_privacy.html) تا اطمینان حاصل کنند که لینک‌های به‌اشتراک‌گذاشته‌شده همچنان معتبر هستند. از این رو، `robots.txt` نباید به‌عنوان مکانیزمی برای اعمال محدودیت در نحوه دسترسی، ذخیره یا انتشار مجدد محتوای وب توسط اشخاص ثالث در نظر گرفته شود.

فایل `robots.txt` از دایرکتوری ریشه وب‌سرور وب بازیابی می‌شود. به‌عنوان مثال، بازیابی `robots.txt` از `www.google.com` با استفاده از `wget` یا `curl`:

```bash
$ curl -O -Ss http://www.google.com/robots.txt && head -n5 robots.txt
User-agent: *
Disallow: /search
Allow: /search/about
Allow: /search/static
Allow: /search/howsearchworks
...
```

#### تجزیه و تحلیل `robots.txt` با استفاده از Google Webmaster Tools

صاحبان سایت می‌توانند از قابلیت «Analyze robots.txt» گوگل برای تحلیل سایت به‌عنوان بخشی از [Google Webmaster Tools](https://www.google.com/webmasters/tools) استفاده کنند. این ابزار می‌تواند به آزمایش کمک کند و روش آن به شرح زیر است:

1. با یک حساب Google وارد Google Webmaster Tools شوید.
2. در داشبورد، URL سایت مورد تحلیل را وارد کنید.
3. از بین روش‌های موجود یکی را انتخاب کنید و دستورالعمل روی صفحه را دنبال کنید.

### متاتگ‌ها (META Tags)

تگ‌های `<META>` در بخش `HEAD` هر سند HTML قرار دارند و در صورتی که نقطه شروع ربات/عنکبوت/خزنده از پیوند سندی غیر از webroot یعنی پیوند عمیق ([deep link](https://en.wikipedia.org/wiki/Deep_linking)) شروع نشود، باید در سراسر یک سایت سازگار باشند. دستورالعمل ربات‌ها را می‌توان با استفاده از یک متاتگ ([META tag](https://www.robotstxt.org/meta.html)) خاص نیز مشخص کرد.

#### متاتگ ربات‌ها (Robots META Tag)

اگر ورودی `<META NAME="ROBOTS" ...>` وجود نداشته باشد، "پروتکل حذف روبات‌ها (Robots Exclusion Protocol)" به ترتیب به‌صورت پیش فرض `INDEX,FOLLOW` در نظر گرفته می‌شود. بنابراین، دو ورودی معتبر دیگر که توسط "پروتکل حذف روبات ها" تعریف شده اند با پیشوند `...NO` یعنی `NOINDEX` و `NOFOLLOW` هستند.

بر اساس دستور(های) Disallow فهرست شده در فایل `robots.txt` در webroot، جستجوی عبارات منظم برای `"META NAME="ROBOTS>` در هر صفحه وب انجام می‌شود. سپس نتیجه با فایل `robots.txt` در webroot مقایسه می‌شود.

#### تگ‌های متفرقه اطلاعاتی متا (Miscellaneous META Information Tags)

سازمان‌ها اغلب متاتگ‌های اطلاعاتی (informational META tags) را در محتوای وب تعبیه می‌کنند تا از فناوری‌های مختلفی مانند صفحه خوان‌ها، پیش نمایش شبکه‌های اجتماعی، فهرست سازی موتورهای جست‌وجو و غیره پشتیبانی کنند. چنین فرااطلاعاتی می‌تواند برای آزمایش‌کنندگان در شناسایی فناوری‌های مورد استفاده، و مسیرها/کارکردهای اضافی برای کاوش و آزمایش ارزشمند باشد. متا اطلاعات (meta information) زیر از `www.whitehouse.gov` طریق View Page Source در 5 مه 2020 بازیابی شده است:

```html
...
<meta property="og:locale" content="en_US" />
<meta property="og:type" content="website" />
<meta property="og:title" content="The White House" />
<meta property="og:description" content="We, the citizens of America, are now joined in a great national effort to rebuild our country and to restore its promise for all. – President Donald Trump." />
<meta property="og:url" content="https://www.whitehouse.gov/" />
<meta property="og:site_name" content="The White House" />
<meta property="fb:app_id" content="1790466490985150" />
<meta property="og:image" content="https://www.whitehouse.gov/wp-content/uploads/2017/12/wh.gov-share-img_03-1024x538.png" />
<meta property="og:image:secure_url" content="https://www.whitehouse.gov/wp-content/uploads/2017/12/wh.gov-share-img_03-1024x538.png" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:description" content="We, the citizens of America, are now joined in a great national effort to rebuild our country and to restore its promise for all. – President Donald Trump." />
<meta name="twitter:title" content="The White House" />
<meta name="twitter:site" content="@whitehouse" />
<meta name="twitter:image" content="https://www.whitehouse.gov/wp-content/uploads/2017/12/wh.gov-share-img_03-1024x538.png" />
<meta name="twitter:creator" content="@whitehouse" />
...
<meta name="apple-mobile-web-app-title" content="The White House">
<meta name="application-name" content="The White House">
<meta name="msapplication-TileColor" content="#0c2644">
<meta name="theme-color" content="#f5f5f5">
...
```

### نقشه‌های سایت (Sitemaps)

نقشه سایت (sitemap) فایلی است که در آن یک توسعه‌دهنده یا سازمان می‌تواند اطلاعاتی در مورد صفحات، ویدیوها و سایر فایل‌های ارائه شده توسط سایت یا برنامه و ارتباط بین آنها ارائه دهد. موتورهای جست‌وجو می‌توانند از این فایل برای پیمایش موثرتر سایت شما استفاده کنند. به همین ترتیب، آزمایش‌کنندگان می‌توانند از فایل‌های `sitemap.xml` برای به دست آوردن بینش عمیق تر در مورد سایت یا برنامه تحت بررسی استفاده کنند.

گزیده زیر از نقشه سایت اصلی گوگل است که در 5 مه 2020 بازیابی شده است.

```xml
$ wget --no-verbose https://www.google.com/sitemap.xml && head -n8 sitemap.xml
2020-05-05 12:23:30 URL:https://www.google.com/sitemap.xml [2049] -> "sitemap.xml" [1]

<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.google.com/schemas/sitemap/0.84">
  <sitemap>
    <loc>https://www.google.com/gmail/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/forms/sitemaps.xml</loc>
  </sitemap>
...
```

با کاوش از آنجا، آزمایش‌کننده ممکن است بخواهد نقشهٔ سایت Gmail یعنی `https://www.google.com/gmail/sitemap.xml` را بازیابی کند:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
  <url>
    <loc>https://www.google.com/intl/am/gmail/about/</loc>
    <xhtml:link href="https://www.google.com/gmail/about/" hreflang="x-default" rel="alternate"/>
    <xhtml:link href="https://www.google.com/intl/el/gmail/about/" hreflang="el" rel="alternate"/>
    <xhtml:link href="https://www.google.com/intl/it/gmail/about/" hreflang="it" rel="alternate"/>
    <xhtml:link href="https://www.google.com/intl/ar/gmail/about/" hreflang="ar" rel="alternate"/>
...
```

### TXT امنیتی (Security TXT)

`security.txt` یک [استاندارد پیشنهادی](https://securitytxt.org/) است که به وب‌سایت‌ها اجازه می‌دهد خط‌مشی‌های امنیتی و جزئیات تماس را تعریف کنند. دلایل متعددی وجود دارد که چرا این موضوع ممکن است در سناریوهای آزمایش جالب باشد، از جمله اما نه محدود به:

- شناسایی مسیرها یا منابع بیشتر برای گنجاندن در کشف/تحلیل.
- جمع‌آوری اطلاعات منبع باز.
- یافتن اطلاعات در مورد Bug Bounties و غیره.
- مهندسی اجتماعی.

فایل ممکن است در ریشهٔ وب‌سرور یا در دایرکتوری `/.well-known/` وجود داشته باشد. برای مثال:

- `https://example.com/security.txt`
- `https://example.com/.well-known/security.txt`

در اینجا یک نمونه دنیای واقعی است که از LinkedIn در 5 مه 2020 بازیابی شده است:

```bash
$ wget --no-verbose https://www.linkedin.com/.well-known/security.txt && cat security.txt
2020-05-07 12:56:51 URL:https://www.linkedin.com/.well-known/security.txt [333/333] -> "security.txt" [1]
# Conforms to IETF `draft-foudil-securitytxt-07`
Contact: mailto:security@linkedin.com
Contact: https://www.linkedin.com/help/linkedin/answer/62924
Encryption: https://www.linkedin.com/help/linkedin/answer/79676
Canonical: https://www.linkedin.com/.well-known/security.txt
Policy: https://www.linkedin.com/help/linkedin/answer/62924
```

### TXT انسان‌ها (Humans TXT)

`humans.txt` ابتکاری برای شناختن افراد پشت یک وب‌سایت است. این فایل یک فایل متنی است که اطلاعاتی دربارهٔ افراد گوناگونی دارد که در ساخت وب‌سایت مشارکت داشته‌اند. برای اطلاعات بیشتر به [humanstxt](http://humanstxt.org/) مراجعه کنید. این فایل اغلب (اما نه همیشه) حاوی اطلاعاتی دربارهٔ مسیرهای شغلی یا سایت‌های شغلی است.

مثال زیر در 5 مه 2020 از Google بازیابی شده است:

```bash
$ wget --no-verbose  https://www.google.com/humans.txt && cat humans.txt
2020-05-07 12:57:52 URL:https://www.google.com/humans.txt [286/286] -> "humans.txt" [1]
Google is built by a large team of engineers, designers, researchers, robots, and others in many different sites across the globe. It is updated continuously, and built with more tools and technologies than we can shake a stick at. If you'd like to help us out, see careers.google.com.
```

### سایر منابع اطلاعاتی `/.well-known/`

RFCها و پیش‌نویس‌های اینترنتی دیگری نیز وجود دارند که استفادهٔ استانداردشده از فایل‌ها را در دایرکتوری `/.well-known/` پیشنهاد می‌کنند. لیست آنها را می‌توانید در [اینجا](https://en.wikipedia.org/wiki/List_of_/.well-known/_services_offered_by_webservers) یا [اینجا](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml) پیدا کنید.

بررسی RFCها یا پیش‌نویس‌ها و ایجاد فهرستی برای ارائه به یک خزنده یا fuzzer برای آزمایش‌کننده نسبتاً ساده است تا وجود یا محتوای چنین فایل‌هایی را تأیید کند.

## ابزارها

- Browser (View Source or Dev Tools functionality)
- curl
- wget
- Burp Suite
- ZAP
