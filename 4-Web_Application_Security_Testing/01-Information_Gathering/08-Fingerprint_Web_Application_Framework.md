# انگشت‌نگاری چارچوب برنامه وب

*Fingerprint Web Application Framework*

|شناسه|
|---|
|WSTG-INFO-08|

## خلاصه

چیز تازه‌ای زیر آفتاب نیست؛ تقریباً هر برنامه وبی را که به آن فکر کنید، قبلاً کسی ساخته است. با این‌همه پروژه نرم‌افزار آزاد و متن‌باز که در سراسر جهان فعالانه توسعه و مستقر می‌شوند، خیلی محتمل است هدف یک آزمایش امنیت برنامه کاملاً یا تا حدی به یکی از همین برنامه‌ها یا چارچوب‌های شناخته‌شده — مثل WordPress، phpBB و MediaWiki — وابسته باشد. اگر بدانید برنامه وبِ در حال آزمایش از چه اجزایی ساخته شده است، فرایند آزمایش خیلی جلو می‌افتد و تلاش لازم در طول آزمایش هم به‌شدت کم می‌شود. این برنامه‌های وب شناخته‌شده هدرهای HTML، کوکی‌ها و ساختارهای دایرکتوری شناخته‌شده‌ای دارند که می‌توانید آن‌ها را فهرست‌برداری کنید تا برنامه را شناسایی کنید. بیشتر چارچوب‌های وب در همین جاها چند نشانگر (marker) دارند که به مهاجم یا آزمایش‌کننده کمک می‌کند آن‌ها را تشخیص بدهد. ابزارهای خودکار اساساً همین کار را می‌کنند: دنبال یک نشانگر در یک جای از پیش تعریف‌شده می‌گردند و آن را با پایگاه‌داده امضاهای شناخته‌شده مقایسه می‌کنند. برای دقت بیشتر معمولاً از چند نشانگر با هم استفاده می‌شود.

## اهداف آزمایش

- اجزایی را انگشت‌نگاری کنید که برنامه‌های وب استفاده می‌کنند.

## چگونه آزمایش کنیم

### آزمایش جعبه‌سیاه (Black-Box Testing)

چند جای رایج هست که برای شناسایی چارچوب‌ها یا مؤلفه‌ها باید در نظر بگیرید:

- هدرهای HTTP
- کوکی‌ها
- کد منبع (سورس کد) HTML
- فایل‌ها و پوشه‌های خاص
- پسوند فایل
- پیغام خطا

#### هدرهای HTTP (HTTP Headers)

ساده‌ترین راه شناسایی یک چارچوب وب، نگاه کردن به فیلد `X-Powered-By` در هدر پاسخ HTTP است. ابزارهای زیادی برای انگشت‌نگاری یک هدف می‌توان به کار برد؛ ساده‌ترینشان netcat است.

تعامل درخواست-پاسخ HTTP زیر را ببینید:

```text
$ nc 127.0.0.1 80
HEAD / HTTP/1.0

HTTP/1.1 200 OK
Server: nginx/1.0.14
[...]
X-Powered-By: Mono
```

از روی فیلد `X-Powered-By` می‌فهمیم چارچوب برنامه وب احتمالاً `Mono` است. بااین‌حال، هرچند این روش ساده و سریع است، در 100٪ موارد جواب نمی‌دهد. می‌توانید هدر `X-Powered-By` را به‌راحتی با یک پیکربندی مناسب غیرفعال کنید. تکنیک‌های دیگری هم هست که با آن‌ها می‌توان هدرهای HTTP را مبهم کرد (یک مثال در بخش [اصلاح](#اصلاح) ببینید). در مثال بالا همچنین می‌توان دید برای ارائه محتوا از نسخه خاصی از `nginx` استفاده شده است.

پس در همین مثال، آزمایش‌کننده ممکن است هدر `X-Powered-By` را نبیند یا پاسخی مثل زیر دریافت کند:

```text
HTTP/1.1 200 OK
Server: nginx/1.0.14
Date: Sat, 07 Sep 2013 08:19:15 GMT
Content-Type: text/html;charset=ISO-8859-1
Connection: close
Vary: Accept-Encoding
X-Powered-By: Blood, sweat and tears
```

گاهی هدرهای HTTP دیگری هم هست که به یک چارچوب خاص اشاره می‌کنند. در مثال زیر، از اطلاعات درخواست HTTP می‌توان دید هدر `X-Powered-By` نسخه PHP را دارد. بااین‌حال، هدر `X-Generator` نشان می‌دهد چارچوبی که واقعاً استفاده شده `Swiftlet` است؛ چیزی که به آزمایش‌کننده نفوذ کمک می‌کند دامنه حملاتش را گسترش دهد. هنگام انگشت‌نگاری، هر هدر HTTP را از نظر چنین نشت‌هایی با دقت بررسی کنید.

```text
HTTP/1.1 200 OK
Server: nginx/1.4.1
Date: Sat, 07 Sep 2013 09:22:52 GMT
Content-Type: text/html
Connection: keep-alive
Vary: Accept-Encoding
X-Powered-By: PHP/5.4.16-1~dotdeb.1
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Pragma: no-cache
X-Generator: Swiftlet
```

#### کوکی‌ها (Cookies)

روش مشابه دیگری که تا حدودی مطمئن‌تر است، استفاده از کوکی‌های مخصوص چارچوب (framework-specific cookies) برای تعیین چارچوبی است که وب‌سایت با آن کار می‌کند.

درخواست HTTP زیر را ببینید:

![Cakephp HTTP Request](images/Cakephp_cookie.png)\
*شکل 4.1.8-1: درخواست HTTP در CakePHP*

کوکی `CAKEPHP` به‌صورت خودکار تنظیم شده است و اطلاعاتی درباره چارچوب مورداستفاده به دست می‌دهد. فهرستی از نام‌های رایج کوکی‌ها در بخش [کوکی‌ها](#%DA%A9%D9%88%DA%A9%DB%8C%E2%80%8C%D9%87%D8%A7-cookies) آمده است. اما تکیه بر این سازوکار شناسایی محدودیت‌هایی هم دارد؛ مثلاً می‌شود نام کوکی‌ها را عوض کرد. برای چارچوب `CakePHP`، این کار با پیکربندی زیر انجام می‌شود (گزیده‌ای از `core.php`):

```php
/**
* The name of CakePHP's session cookie.
*
* Note the guidelines for Session names states: "The session name references
* the session id in cookies and URLs. It should contain only alphanumeric
* characters."
* @link http://php.net/session_name
*/
Configure::write('Session.cookie', 'CAKEPHP');
```

اما احتمال این تغییرها از تغییر هدر `X-Powered-By` کمتر است؛ پس این روش شناسایی را می‌توان مطمئن‌تر دانست.

#### کد منبع HTML (HTML Source Code)

این تکنیک یعنی در کد منبع صفحه HTML دنبال الگوهای خاص بگردید. اغلب اطلاعات زیادی پیدا می‌شود که به آزمایش‌کننده کمک می‌کند یک جزء خاص را تشخیص دهد. یکی از نشانگرهای رایج، کامنت‌های HTML است؛ این کامنت‌ها مستقیماً چارچوب را لو می‌دهند. اغلب مسیرهای مخصوص چارچوب را هم می‌توان پیدا کرد؛ مثلاً لینک‌هایی به پوشه‌های CSS یا JS مخصوص همان چارچوب. در نهایت، متغیرهای خاص اسکریپت نیز ممکن است به چارچوب خاصی اشاره کنند.

از اسکرین‌شات زیر می‌توان چارچوب مورداستفاده و نسخه‌اش را به‌راحتی از روی همین نشانگرها تشخیص داد. کامنت‌ها، مسیرهای خاص و متغیرهای اسکریپت همگی به مهاجم کمک می‌کنند سریع یک نمونه از چارچوب ZK را مشخص کند.

![ZK Framework Sample](images/Zk_html_source.png)\
*شکل 4.1.8-2: نمونه کد منبع HTML چارچوب ZK*

چنین اطلاعاتی اغلب در بخش `<head>` پاسخ‌های HTTP، در تگ‌های `<meta>` یا در انتهای صفحه قرار می‌گیرد. بااین‌حال، کل پاسخ را باید تحلیل کنید؛ چون ممکن است برای کارهای دیگری هم مفید باشد، مثل بررسی کامنت‌های مفید دیگر و فیلدهای پنهان. گاهی توسعه‌دهندگان وب چندان اهمیت نمی‌دهند که اطلاعات مربوط به چارچوب‌ها یا اجزای مورداستفاده را پنهان کنند. پس هنوز هم ممکن است پایین صفحه به چیزی شبیه این برخورد کنید:

![Banshee Bottom Page](images/Banshee_bottom_page.png)\
*شکل 4.1.8-3: پایین صفحه در Banshee*

### فایل‌ها و پوشه‌های خاص (Specific Files and Folders)

رویکرد دیگری هم هست که به مهاجم یا آزمایش‌کننده کمک می‌کند برنامه‌ها یا اجزای سازنده را با دقت بالا شناسایی کند. هر جزء وب ساختار فایل و پوشه خاص خودش را روی سرور دارد. ممکن است مسیر خاصی را از کد منبع صفحه HTML ببینید، اما گاهی این مسیرها آنجا صریح نیامده‌اند و بااین‌حال روی سرور وجود دارند.

برای پیدا کردنشان از تکنیکی به نام مرور اجباری (forced browsing) یا «dirbusting» استفاده می‌شود. Dirbusting یعنی هدف را با نام‌های شناخته‌شده پوشه‌ها و فایل‌ها به‌صورت سیستماتیک امتحان کنید و پاسخ‌های HTTP را زیر نظر بگیرید تا محتوای سرور فهرست‌برداری شود. از این اطلاعات می‌توان هم برای پیدا کردن فایل‌های پیش‌فرض و حمله به آن‌ها و هم برای انگشت‌نگاری برنامه وب استفاده کرد. Dirbusting را به روش‌های مختلفی می‌توان انجام داد؛ مثال زیر یک dirbusting موفق علیه هدفی مبتنی بر وردپرس را نشان می‌دهد که با فهرست از پیش تعریف‌شده و قابلیت Intruder در Burp Suite انجام شده است.

![Dirbusting with Burp](images/Wordpress_dirbusting.png)\
*شکل 4.1.8-4: Dirbusting با Burp*

می‌بینیم برای بعضی پوشه‌های مخصوص وردپرس (مثل `/wp-includes/`، `/wp-admin/` و `/wp-content/`) پاسخ‌های HTTP به‌ترتیب 403 (Forbidden)، 302 (Found، با هدایت به `wp-login.php`) و 200 (OK) هستند. این نشانه خوبی است که هدف روی وردپرس اجرا می‌شود. به همین ترتیب می‌توان با dirbusting پوشه‌های پلاگین برنامه‌های مختلف و نسخه آن‌ها را هم بررسی کرد. در تصویر زیر یک فایل CHANGELOG معمولی از یک پلاگین Drupal را می‌بینید که اطلاعات برنامه مورداستفاده را می‌دهد و نسخه آسیب‌پذیر پلاگین را هم لو می‌دهد.

![Drupal Botcha Disclosure](images/Drupal_botcha_disclosure.png)\
*شکل 4.1.8-5: افشای Drupal Botcha*

نکته: پیش از شروع dirbusting، اول فایل `robots.txt` را بررسی کنید. گاهی پوشه‌های مخصوص برنامه و اطلاعات حساس دیگر را هم می‌توان همان‌جا پیدا کرد. نمونه چنین فایل `robots.txt` در تصویر زیر آمده است.

![Robots Info Disclosure](images/Robots-info-disclosure.png)\
*شکل 4.1.8-6: افشای اطلاعات ربات‌ها*

فایل‌ها و پوشه‌های خاص برای هر برنامه فرق می‌کند. اگر برنامه یا مؤلفه شناسایی‌شده متن‌باز باشد، ارزش دارد در طول آزمایش نفوذ یک نصب موقت از آن راه بیندازید تا بهتر بفهمید چه زیرساخت یا قابلیتی ارائه می‌کند و چه فایل‌هایی ممکن است روی سرور مانده باشند. البته چند فهرست فایل خوب هم از قبل وجود دارد؛ یک نمونه خوبش [فهرست‌های FuzzDB برای فایل‌ها/پوشه‌های قابل پیش‌بینی](https://github.com/fuzzdb-project/fuzzdb) است.

#### پسوندهای فایل (File Extensions)

URLها ممکن است پسوند فایل داشته باشند؛ این پسوندها هم می‌توانند به شناسایی پلتفرم یا فناوری وب کمک کنند.

مثلاً ویکی OWASP از PHP استفاده می‌کرد:

```text
https://wiki.owasp.org/index.php?title=Fingerprint_Web_Application_Framework&action=edit&section=4
```

در اینجا برخی از پسوندهای رایج فایل‌های وب و فناوری‌های مرتبط آورده شده است:

- `.php` -- PHP
- `.aspx` -- Microsoft ASP.NET
- `.jsp` -- Java Server Pages

#### پیغام خطا(Error Messages)

همان‌طور که در تصویر زیر می‌بینید، مسیر فایل‌سیستمی که در خطا آمده به استفاده از وردپرس (`wp-content`) اشاره می‌کند. آزمایش‌کننده‌ها همچنین باید بدانند وردپرس بر پایه PHP است (`functions.php`).

![WordPress Parse error](images/wp-syntaxerror.png)\
*شکل 4.1.8-7: خطای تجزیهٔ وردپرس*

## شناسه‌های مشترک (Common Identifiers)

### کوکی‌ها (Cookies)

| چارچوب    | نام کوکی                       |
|--------------|-----------------------------------|
| Zope         | zope3                             |
| CakePHP      | cakephp                           |
| Kohana       | kohanasession                     |
| Laravel      | laravel_session                   |
| phpBB        | phpbb3_                           |
| WordPress    | wp-settings                       |
| 1C-Bitrix    | BITRIX_                           |
| AMPcms       | AMP                               |
| Django CMS   | django                            |
| DotNetNuke   | DotNetNukeAnonymous               |
| e107         | e107_tz                           |
| EPiServer    | EPiTrace, EPiServer               |
| Graffiti CMS | graffitibot                       |
| Hotaru CMS   | hotaru_mobile                     |
| ImpressCMS   | ICMSession                        |
| Indico       | MAKACSESSION                      |
| InstantCMS   | InstantCMS[logdate]               |
| Kentico CMS  | CMSPreferredCulture               |
| MODx         | SN4[12symb]                       |
| TYPO3        | fe_typo_user                      |
| Dynamicweb   | Dynamicweb                        |
| LEPTON       | lep[some_numeric_value]+sessionid |
| Wix          | Domain=.wix.com                   |
| VIVVO        | VivvoSessionId                    |

### کد منبع HTML (HTML Source Code)

| برنامه | کلمه کلیدی                                                                        |
|-------------|--------------------------------------------------------------------------------|
| WordPress   | `<meta name="generator" content="WordPress 3.9.2" />`                          |
| phpBB       | `<body id="phpbb"`                                                             |
| Mediawiki   | `<meta name="generator" content="MediaWiki 1.21.9" />`                         |
| Joomla      | `<meta name="generator" content="Joomla! - Open Source Content Management" />` |
| Drupal      | `<meta name="Generator" content="Drupal 7 (http://drupal.org)" />`             |
| DotNetNuke  | `DNN Platform - [http://www.dnnsoftware.com](http://www.dnnsoftware.com)`      |

#### نشانگرهای عمومی (General Markers)

- `%framework_name%`
- `powered by`
- `built upon`
- `running`

#### نشانگرهای خاص (Specific Markers)

| چارچوب         | کلمه کلیدی                        |
|-------------------|--------------------------------|
| Adobe ColdFusion  | `<!-- START headerTags.cfm`    |
| Microsoft ASP.NET | `__VIEWSTATE`                  |
| ZK                | `<!-- ZK`                      |
| Business Catalyst | `<!-- BC_OBNW -->`             |
| Indexhibit        | `ndxz-studio`                  |

## اصلاح

بعضی‌ها تلاش می‌کنند نام کوکی‌ها را عوض کنند (با تغییر پیکربندی)، مسیرهای فایل/دایرکتوری را پنهان یا تغییر دهند (با بازنویسی یا تغییر کد منبع)، هدرهای شناخته‌شده را حذف کنند و مانند آن. اما چنین تلاش‌هایی در عمل فقط «امنیت از طریق ابهام (security through obscurity)» هستند. صاحبان و مدیران سیستم باید بدانند این تلاش‌ها فقط ابتدایی‌ترین مهاجمان را کند می‌کنند. بهتر است آن وقت و تلاش را صرف آگاهی‌بخشی به ذی‌نفعان و نگهداری راه‌حل کنید.

## ابزارها

در ادامه فهرستی از ابزارهای عمومی و شناخته‌شده آمده است. ابزارهای کاربردی دیگری هم هست و همچنین ابزارهای انگشت‌نگاری مخصوص چارچوب‌ها.

### WhatWeb

وب‌سایت: [https://github.com/urbanadventurer/WhatWeb](https://github.com/urbanadventurer/WhatWeb)

در حال حاضر یکی از بهترین ابزارهای انگشت‌نگاری موجود است. در نسخه پیش‌فرض کالی لینوکس ([Kali Linux](https://www.kali.org/)) گنجانده شده است. زبانش Ruby است. الگوهای تطبیق برای انگشت‌نگاری با این موارد ساخته می‌شوند:

- رشته‌های متنی (حساس به بزرگی و کوچکی حروف)
- عبارات منظم
- کوئری‌های پایگاه‌داده Google Hack (مجموعه محدودی از کلیدواژه‌ها)
- هش‌های MD5
- تشخیص URL
- الگوهای تگ HTML
- کد سفارشی Ruby برای عملیات غیرفعال و تهاجمی

نمونه خروجی در تصویر زیر آمده است:

![Whatweb Output sample](images/Whatweb-sample.png)\
*شکل 4.1.8-8: نمونه خروجی Whatweb*

### Wappalyzer

وب‌سایت: [https://www.wappalyzer.com/](https://www.wappalyzer.com/)

Wappalyzer چند مدل استفاده دارد؛ محبوب‌ترینشان احتمالاً افزونه‌های Firefox و Chrome هستند. این افزونه‌ها فقط با تطبیق عبارت منظم کار می‌کنند و به هیچ‌چیز دیگری جز بارگذاری صفحه در مرورگر نیاز ندارند. کاملاً در سطح مرورگر کار می‌کنند و نتایج را به‌شکل آیکون می‌دهند. گاهی مثبت کاذب هم می‌دهند، اما خیلی به کار می‌آید که بدانید وب‌سایت هدف با چه فناوری‌هایی ساخته شده است؛ آن هم بلافاصله بعد از بازدید از یک صفحه.

نمونه خروجی یک افزونه در تصویر زیر آمده است.

![Wappalyzer Output for OWASP Website](images/Owasp-wappalyzer.png)\
*شکل 4.1.8-9: خروجی Wappalyzer برای وب‌سایت OWASP*

## منابع

### کاغذهای سفید (Whitepapers)

- [Saumil Shah: "An Introduction to HTTP fingerprinting"](https://web.archive.org/web/20190526182734/https://net-square.com/httprint_paper.html)
- [Anant Shrivastava : "Web Application Finger Printing"](https://anantshri.info/articles/web_app_finger_printing.html)
