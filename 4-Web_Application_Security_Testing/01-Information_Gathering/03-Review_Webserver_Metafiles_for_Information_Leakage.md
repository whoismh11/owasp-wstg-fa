# بررسی متافایل‌های وب‌سرور برای نشت اطلاعات

*Review Webserver Metafiles for Information Leakage*

|شناسه|
|---|
|WSTG-INFO-03|

## خلاصه

این بخش توضیح می‌دهد چطور فایل‌های مختلف فراداده (متادیتا) را برای نشت اطلاعات درباره مسیرها یا قابلیت‌های برنامه وب آزمایش کنید. همچنین، فهرست پوشه‌هایی که عنکبوت‌ها، ربات‌ها یا خزنده‌ها باید از آن‌ها دور بمانند، می‌تواند ورودی لازم برای [ترسیم مسیرهای اجرای برنامه](07-Map_Execution_Paths_Through_Application.md) باشد. ممکن است اطلاعات دیگری هم برای شناسایی سطح حمله و جزئیات فناوری، یا برای استفاده در یک عملیات مهندسی اجتماعی جمع‌آوری شود.

## اهداف آزمایش

- شناسایی مسیرها و قابلیت‌های پنهان یا مبهم با تحلیل فایل‌های فراداده.
- استخراج و ترسیم اطلاعات دیگری که به درک بهتر سامانه‌های مورد بررسی کمک می‌کند.

## چگونه آزمایش کنیم

> همه کارهایی که در ادامه با `wget` انجام می‌دهیم، با `curl` هم می‌شود انجام داد. بسیاری از ابزارهای آزمایش امنیت پویای برنامه (DAST) مثل ZAP و Burp Suite این منابع را هم در بخش عنکبوت/خزنده خود بررسی یا تجزیه می‌کنند. این منابع را می‌توان با تکنیک‌های مختلف [Google Dorks](https://en.wikipedia.org/wiki/Google_hacking) یا با قابلیت‌های جست‌وجوی پیشرفته‌ای مثل `inurl:` هم پیدا کرد.

### ربات‌ها (Robots)

عنکبوت‌های وب، ربات‌ها یا خزنده‌ها ابتدا یک صفحه وب را می‌گیرند و بعد با دنبال‌کردن بازگشتی لینک‌ها، محتوای بیشتری از وب را واکشی می‌کنند. رفتار پذیرفته‌شده‌شان را [پروتکل حذف ربات‌ها (Robots Exclusion Protocol)](https://www.robotstxt.org) در فایل [robots.txt](https://www.robotstxt.org/) واقع در پوشه ریشه وب مشخص می‌کند.

برای نمونه، ابتدای فایل `robots.txt` سایت [Google](https://www.google.com/robots.txt) که در 5 مه 2020 نمونه‌برداری شده، در ادامه آمده است:

```text
User-agent: *
Disallow: /search
Allow: /search/about
Allow: /search/static
Allow: /search/howsearchworks
Disallow: /sdch
...
```

[User-Agent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent) مشخص می‌کند کدام عنکبوت/ربات/خزنده وب مد نظر است. برای نمونه، `User-Agent: Googlebot` به عنکبوت گوگل اشاره دارد و `User-Agent: bingbot` به خزنده مایکروسافت. مقدار `User-Agent: *` در مثال بالا برای همه [عنکبوت‌ها / ربات‌ها / خزنده‌های وب](https://support.google.com/webmasters/answer/6062608?visit_id=637173940975499736-3548411022&rd=1) اعمال می‌شود.

دستور `Disallow` مشخص می‌کند عنکبوت‌ها/ربات‌ها/خزنده‌ها نباید به کدام منابع دسترسی داشته باشند. در مثال بالا، موارد زیر ممنوع‌اند:

```text
...
Disallow: /search
...
Disallow: /sdch
...
```

عنکبوت‌ها/ربات‌ها/خزنده‌های وب می‌توانند عمداً دستورهای `Disallow` در فایل `robots.txt` را نادیده بگیرند ([intentionally ignore](https://blog.isc2.org/isc2_blog/2008/07/the-attack-of-t.html))؛ مثلاً [شبکه‌های اجتماعی](https://www.htbridge.com/news/social_networks_can_robots_violate_user_privacy.html) این کار را می‌کنند تا لینک‌های به‌اشتراک‌گذاشته‌شده همچنان معتبر بمانند. بنابراین نباید `robots.txt` را سازوکاری برای محدودکردن دسترسی، ذخیره یا بازانتشار محتوای وب توسط اشخاص ثالث دانست.

فایل `robots.txt` را از پوشه ریشه وب‌سرور می‌گیرند. برای نمونه، برای گرفتن فایل `robots.txt` از `www.google.com` با `wget` یا `curl`:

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

صاحبان سایت می‌توانند با قابلیت «Analyze robots.txt» گوگل، در چارچوب [Google Webmaster Tools](https://www.google.com/webmasters/tools)، سایت خود را تحلیل کنند. این ابزار در آزمایش هم کمک می‌کند. روش کار چنین است:

1. با حساب Google خود وارد Google Webmaster Tools شوید.
2. در داشبورد، URL سایت مورد تحلیل را وارد کنید.
3. یکی از روش‌های موجود را انتخاب کنید و دستورالعمل‌های روی صفحه را دنبال کنید.

### متاتگ‌ها (META Tags)

تگ‌های `<META>` در بخش `HEAD` هر سند HTML قرار دارند و اگر نقطه شروع ربات/عنکبوت/خزنده از سندی غیر از webroot، یعنی از یک [پیوند عمیق (deep link)](https://en.wikipedia.org/wiki/Deep_linking)، آغاز نشود، باید در سراسر یک سایت یکدست باشند. دستورهای ربات را می‌توانید با یک [متاتگ META](https://www.robotstxt.org/meta.html) خاص هم مشخص کنید.

#### متاتگ ربات‌ها (Robots META Tag)

اگر ورودی `<META NAME="ROBOTS" ...>` وجود نداشته باشد، پروتکل حذف ربات‌ها (Robots Exclusion Protocol) به‌طور پیش‌فرض `INDEX,FOLLOW` را اعمال می‌کند. دو ورودی معتبر دیگر هم که همین پروتکل تعریف کرده، با پیشوند `NO...` می‌آیند: `NOINDEX` و `NOFOLLOW`.

بر اساس دستور(های) `Disallow` فهرست‌شده در فایل `robots.txt` در webroot، در هر صفحه وب با یک عبارت منظم دنبال `<META NAME="ROBOTS"` می‌گردیم و نتیجه را با فایل `robots.txt` در webroot مقایسه می‌کنیم.

#### تگ‌های متفرقه اطلاعاتی متا (Miscellaneous META Information Tags)

سازمان‌ها اغلب متاتگ‌های اطلاعاتی (informational META tags) را در محتوای وب قرار می‌دهند تا از فناوری‌هایی مثل صفحه‌خوان‌ها، پیش‌نمایش شبکه‌های اجتماعی و ایندکس‌شدن توسط موتورهای جست‌وجو پشتیبانی کنند. این فراداده برای آزمایش‌کنندگان ارزشمند است، چون فناوری‌های به‌کاررفته و مسیرها/قابلیت‌های دیگری را که باید کاوش و آزمایش کنند نشان می‌دهد. فراداده زیر از `www.whitehouse.gov` با View Page Source در 5 مه 2020 گرفته شده است:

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

نقشه سایت (sitemap) فایلی است که توسعه‌دهنده یا سازمان در آن درباره صفحات، ویدیوها و دیگر فایل‌های سایت یا برنامه و ارتباط میان آن‌ها اطلاعات می‌دهد. موتورهای جست‌وجو با این فایل می‌توانند سایت شما را هوشمندانه‌تر کاوش کنند. آزمایش‌کنندگان هم می‌توانند از فایل‌های `sitemap.xml` برای شناخت بهتر سایت یا برنامه و کاوش کامل‌تر آن استفاده کنند.

گزیده زیر از نقشه سایت اصلی گوگل است که در 5 مه 2020 گرفته شده است.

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

آزمایش‌کننده می‌تواند از همان‌جا ادامه دهد و نقشه سایت Gmail یعنی `https://www.google.com/gmail/sitemap.xml` را بگیرد:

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

`security.txt` یک [استاندارد پیشنهادی](https://securitytxt.org/) است که به وب‌سایت‌ها اجازه می‌دهد خط‌مشی‌های امنیتی و اطلاعات تماس خود را مشخص کنند. این فایل در آزمایش به چند دلیل جالب است، از جمله:

- یافتن مسیرها یا منابع بیشتری برای کشف و تحلیل.
- جمع‌آوری اطلاعات از منابع باز (OSINT).
- یافتن اطلاعات درباره برنامه‌های Bug Bounty و موارد مشابه.
- مهندسی اجتماعی.

این فایل ممکن است در ریشه وب‌سرور یا در پوشه `/.well-known/` باشد. برای نمونه:

- `https://example.com/security.txt`
- `https://example.com/.well-known/security.txt`

یک نمونه واقعی از LinkedIn که در 5 مه 2020 گرفته شده است:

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

`humans.txt` ابتکاری است برای معرفی افرادی که پشت یک وب‌سایت هستند. این فایل متنی اطلاعاتی درباره افرادی دارد که در ساخت وب‌سایت نقش داشته‌اند. برای اطلاعات بیشتر به [humanstxt](http://humanstxt.org/) مراجعه کنید. این فایل اغلب، هرچند نه همیشه، اطلاعاتی درباره مسیرها یا سایت‌های شغلی دارد.

مثال زیر در 5 مه 2020 از Google گرفته شده است:

```bash
$ wget --no-verbose  https://www.google.com/humans.txt && cat humans.txt
2020-05-07 12:57:52 URL:https://www.google.com/humans.txt [286/286] -> "humans.txt" [1]
Google is built by a large team of engineers, designers, researchers, robots, and others in many different sites across the globe. It is updated continuously, and built with more tools and technologies than we can shake a stick at. If you'd like to help us out, see careers.google.com.
```

### سایر منابع اطلاعاتی `/.well-known/`

RFCها و پیش‌نویس‌های اینترنتی دیگری هم هست که برای فایل‌های داخل پوشه `/.well-known/` کاربردهای استاندارد پیشنهاد می‌کنند. فهرست آن‌ها را می‌توانید در [اینجا](https://en.wikipedia.org/wiki/List_of_/.well-known/_services_offered_by_webservers) یا [اینجا](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml) ببینید.

برای آزمایش‌کننده نسبتاً ساده است که RFCها یا پیش‌نویس‌ها را بررسی کند، فهرستی بسازد و آن را در اختیار یک خزنده یا fuzzer بگذارد تا وجود یا محتوای چنین فایل‌هایی را بررسی کند.

## ابزارها

- Browser (قابلیت View Source یا Dev Tools)
- curl
- wget
- Burp Suite
- ZAP
