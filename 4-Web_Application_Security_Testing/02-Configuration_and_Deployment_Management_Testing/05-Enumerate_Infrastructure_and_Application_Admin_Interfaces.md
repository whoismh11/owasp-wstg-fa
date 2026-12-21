# فهرست‌برداری از رابط‌های مدیریت زیرساخت و برنامه

*Enumerate Infrastructure and Application Admin Interfaces*

|شناسه          |
|------------|
|WSTG-CONF-05|

## خلاصه

ممکن است در برنامه یا روی سرور برنامه رابط‌های مدیریتی (Administrator interfaces) وجود داشته باشد تا بعضی کاربران بتوانند در سایت فعالیت‌های با سطح دسترسی بالا (privileged activities) انجام دهند. باید آزمایش کنید که آیا یک کاربر غیرمجاز یا عادی می‌تواند به این قابلیت دسترسی پیدا کند یا نه، و اگر بله چطور.

ممکن است برنامه به یک رابط مدیر نیاز داشته باشد تا کاربر دارای دسترسی ویژه (privileged user) بتواند به قابلیتی دسترسی پیدا کند که می‌تواند نحوه کار سایت را تغییر دهد. چنین تغییراتی می‌تواند شامل موارد زیر باشد:

- ایجاد حساب کاربری
- طراحی و چیدمان سایت
- دست‌کاری داده‌ها
- تغییرات پیکربندی

در بسیاری از موارد، چنین رابط‌هایی کنترل کافی ندارند تا از آن‌ها در برابر دسترسی غیرمجاز محافظت شود. هدف از آزمایش این است که این رابط‌های مدیر را پیدا کنید و به قابلیت‌هایی دسترسی پیدا کنید که برای کاربران دارای دسترسی ویژه در نظر گرفته شده‌اند.

## اهداف آزمایش

- رابط‌ها و قابلیت‌های پنهان مدیر را شناسایی کنید.

## چگونه آزمایش کنیم

### آزمایش جعبه‌سیاه (Black-Box Testing)

بخش زیر روش‌هایی را شرح می‌دهد که می‌توان با آن‌ها وجود رابط‌های مدیریتی را آزمایش کرد. این تکنیک‌ها را می‌توان برای آزمایش مسائل مرتبط، از جمله افزایش سطح دسترسی، هم به کار برد و شرح کامل‌ترشان در جای دیگر این راهنما آمده است؛ برای مثال [Testing for bypassing authorization schema](../05-Authorization_Testing/02-Testing_for_Bypassing_Authorization_Schema.md) و [Testing for Insecure Direct Object References](../05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References.md).

- فهرست‌برداری از دایرکتوری و فایل. ممکن است یک رابط مدیریتی وجود داشته باشد، اما برای آزمایش‌کننده به‌صورت آشکار در دسترس نباشد. حدس‌زدن مسیر رابط مدیریتی گاهی به‌سادگی درخواست‌کردن مسیرهایی مثل `/admin` یا `/administrator` و مانند آن است؛ یا در بعضی سناریوها می‌تواند ظرف چند ثانیه با [Google dorks](https://www.exploit-db.com/google-hacking-database) آشکار شود.
- ابزارهای زیادی برای مرور اجباری محتوای سرور وجود دارد؛ برای اطلاعات بیشتر به بخش ابزارها در ادامه مراجعه کنید. آزمایش‌کننده ممکن است مجبور شود نام فایل صفحه مدیریت را هم پیدا کند. مرور اجباری صفحه شناسایی‌شده ممکن است دسترسی به رابط را فراهم کند.
- کامنت‌ها و پیوندها در کد منبع. بسیاری از سایت‌ها از کد مشترکی استفاده می‌کنند که برای همه کاربران سایت بارگذاری می‌شود. با بررسی همه منابعی که برای کاربر فرستاده می‌شوند، ممکن است پیوندهایی به قابلیت مدیر پیدا کنید؛ آن‌ها را بررسی کنید.
- بررسی مستندات سرور و برنامه. اگر سرور یا برنامه با پیکربندی پیش‌فرض استقرار یافته باشد، ممکن است با اطلاعاتی که در مستندات پیکربندی یا راهنما آمده است به رابط مدیریت دسترسی پیدا کنید. اگر رابط مدیریتی پیدا کردید و به اعتبارنامه نیاز داشتید، از فهرست‌های رمز عبور پیش‌فرض استفاده کنید.
- اطلاعات در دسترس عموم. بسیاری از برنامه‌ها، مثل وردپرس، رابط‌های مدیریتی پیش‌فرض دارند.
- پورت جایگزین سرور. رابط‌های مدیریت ممکن است روی پورتی متفاوت از برنامه اصلی روی همان هاست باشند. برای مثال، رابط مدیریت آپاچی تامکت (Apache Tomcat) اغلب روی پورت 8080 دیده می‌شود.
- دست‌کاری پارامترها. ممکن است برای فعال‌کردن قابلیت مدیر به دست‌کاری یک پارامتر GET یا POST یا یک متغیر کوکی نیاز باشد. یکی از نشانه‌های این وضعیت، وجود فیلدهای مخفی‌ای مثل این است:

```html
<input type="hidden" name="admin" value="no">
```

یا در یک کوکی:

`Cookie: session_cookie; useradmin=0`

وقتی یک رابط مدیریتی پیدا شد، می‌توانید ترکیبی از تکنیک‌های بالا را برای دور زدن احراز هویت به کار ببرید. اگر موفق نشدید، آزمایش‌کننده ممکن است بخواهد حمله brute-force انجام دهد. در این حالت، باید بدانید که اگر چنین قابلیتی وجود داشته باشد، حساب مدیر ممکن است قفل شود.

### آزمایش جعبه‌خاکستری (Gray-Box Testing)

باید بررسی دقیق‌تری از سرور و اجزای برنامه انجام دهید تا از سخت‌سازی (hardening) آن مطمئن شوید — یعنی صفحه‌های مدیر با فیلتر IP یا کنترل‌های دیگر برای همه باز نباشند — و، هر جا لازم است، بررسی کنید که همه اجزا از اعتبارنامه یا پیکربندی پیش‌فرض استفاده نمی‌کنند. کد منبع را بازبینی کنید تا مطمئن شوید مدل احراز هویت و مجوزدهی به‌روشنی وظایف کاربران عادی و مدیران سایت را از هم جدا می‌کند. قابلیت‌های رابط کاربری مشترک بین کاربران عادی و مدیران را هم بازبینی کنید تا مطمئن شوید نمایش چنین اجزایی به‌روشنی جداست و از این قابلیت مشترک اطلاعات نشت نمی‌کند.

هر چارچوب وب (web framework) ممکن است صفحه‌ها یا مسیرهای پیش‌فرض مدیر خودش را داشته باشد. برای مثال:

WebSphere:

```html
/admin
/admin-authz.xml
/admin.conf
/admin.passwd
/admin/*
/admin/logon.jsp
/admin/secure/logon.jsp
```

PHP:

```html
/phpinfo
/phpmyadmin/
/phpMyAdmin/
/mysqladmin/
/MySQLadmin
/MySQLAdmin
/login.php
/logon.php
/xmlrpc.php
/dbadmin
```

FrontPage:

```html
/admin.dll
/admin.exe
/administrators.pwd
/author.dll
/author.exe
/author.log
/authors.pwd
/cgi-bin
```

WebLogic:

```html
/AdminCaptureRootCA
/AdminClients
/AdminConnections
/AdminEvents
/AdminJDBC
/AdminLicense
/AdminMain
/AdminProps
/AdminRealm
/AdminThreads
```

WordPress:

```html
wp-admin/
wp-admin/about.php
wp-admin/admin-ajax.php
wp-admin/admin-db.php
wp-admin/admin-footer.php
wp-admin/admin-functions.php
wp-admin/admin-header.php
```

## ابزارها

- [OWASP ZAP - Forced Browse](https://www.zaproxy.org/docs/desktop/addons/forced-browse/) نسخه‌ای است از پروژه قبلی DirBuster متعلق به OWASP که در حال حاضر نگهداری می‌شود.
- [THC-HYDRA](https://github.com/vanhauser-thc/thc-hydra) ابزاری است که امکان brute-force کردن بسیاری از رابط‌ها را می‌دهد؛ از جمله احراز هویت HTTP مبتنی بر فرم.
- ابزار brute-force وقتی دیکشنری خوبی داشته باشد خیلی بهتر کار می‌کند؛ برای مثال دیکشنری [netsparker](https://www.netsparker.com/blog/web-security/svn-digger-better-lists-for-forced-browsing/).

## منابع

- [Cirt: Default Password list](https://cirt.net/passwords)
- [FuzzDB can be used to do brute force browsing admin login path](https://github.com/fuzzdb-project/fuzzdb/blob/master/discovery/predictable-filepaths/login-file-locations/Logins.txt)
- [Common admin or debugging parameters](https://github.com/fuzzdb-project/fuzzdb/blob/master/attack/business-logic/CommonDebugParamNames.txt)
