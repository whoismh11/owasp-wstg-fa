# شناسایی نقاط ورود برنامه

*Identify Application Entry Points*

|شناسه|
|---|
|WSTG-INFO-06|

## خلاصه

برشمردن برنامه و سطح حمله آن یک پیش‌شرط کلیدی قبل از انجام هر گونه آزمایش کامل است، زیرا به آزمایش‌کننده اجازه می‌دهد نقاط ضعف احتمالی را شناسایی کند. هدف این بخش کمک به شناسایی و ترسیم مناطق درون برنامه است که باید پس از تکمیل فهرست‌برداری و ترسیم بررسی شوند.

## اهداف آزمایش

- نقاط ورود و تزریق احتمالی را از طریق تجزیه و تحلیل درخواست و پاسخ شناسایی کنید.

## چگونه آزمایش کنیم

قبل از شروع هر آزمایشی، آزمایش‌کننده باید همیشه درک خوبی از برنامه و نحوه ارتباط کاربر و مرورگر با آن داشته باشد. هنگامی‌که آزمایش‌کننده در برنامه قدم می‌زند، باید به تمام درخواست‌های HTTP و همچنین هر پارامتر و فیلد فرمی که به برنامه ارسال می‌شود توجه کند. باید توجه ویژه ای به زمان استفاده از درخواست‌های GET و زمان استفاده از درخواست‌های POST برای ارسال پارامترها به برنامه داشته باشد. علاوه بر این، همچنین باید به زمان استفاده از روش‌های دیگر برای خدمات RESTful توجه کنند.

توجه داشته باشید که برای دیدن پارامترهای ارسال شده در بدنه درخواست‌ها مانند درخواست POST، آزمایش‌کننده ممکن است بخواهد از ابزاری مانند یک پروکسی رهگیری (intercepting proxy) استفاده کند (به [ابزارها](#ابزارها) مراجعه کنید). در درخواست POST، آزمایش‌کننده باید به هر فیلد فرم پنهانی که به برنامه ارسال می‌شود توجه ویژه‌ای داشته باشد، زیرا این فیلدها معمولاً حاوی اطلاعات حساسی هستند، مانند اطلاعات وضعیت، تعداد اقلام و قیمت اقلام؛ اطلاعاتی که توسعه‌دهنده هرگز قصد نداشته است کسی آن‌ها را ببیند یا تغییر دهد.

در تجربه نویسنده، استفاده از یک پروکسی رهگیری و یک صفحه‌گسترده برای این مرحله از آزمایش بسیار مفید بوده است. پروکسی هر درخواست و پاسخی را که بین آزمایش‌کننده و برنامه بررسی می‌کند، پیگیری می‌کند. علاوه بر این، در این مرحله، آزمایش‌کننده‌ها معمولاً هر درخواست و پاسخی را به دام می‌اندازند تا بتوانند دقیقاً هر هدر، پارامتر و غیره ای را که به برنامه ارسال می‌شود و آنچه برگردانده می‌شود، ببینند. این ممکن است گاهی اوقات بسیار خسته کننده باشد، به خصوص در سایت‌های تعاملی بزرگ (به یک برنامه بانکی فکر کنید). با این حال، تجربه نشان خواهد داد که به دنبال چه چیزی باشید و این مرحله می‌تواند به میزان قابل توجهی کاهش یابد.

وقتی آزمایش‌کننده در برنامه قدم می‌زند، باید هر پارامتر جالب در URL، سرصفحه‌های سفارشی یا بدنهٔ درخواست‌ها/پاسخ‌ها را یادداشت کند و آنها را در صفحه‌گسترده ذخیره کند. صفحه‌گسترده باید شامل صفحه درخواست شده باشد (ممکن است خوب باشد که شماره درخواست از پروکسی را نیز برای مراجعات بعدی اضافه کنید)، پارامترهای جالب، نوع درخواست (GET، POST و غیره)، اگر دسترسی احراز هویت یا احراز هویت نشده باشد، اگر از TLS استفاده می‌شود، اگر بخشی از یک فرایند چند مرحله ای است، اگر از WebSockets استفاده می‌شود، و هر یادداشت مرتبط دیگری. هنگامی‌که آنها هر منطقه از برنامه را ترسیم کردند، سپس می‌توانند برنامه را مرور کنند و هر یک از مناطقی را که شناسایی کرده اند آزمایش کنند و یادداشت برداری کنند که چه چیزی کار می‌کند و چه چیزی کار نکرده است. بقیهٔ این راهنما نحوهٔ آزمایش هر یک از این زمینه‌های مورد علاقه را مشخص می‌کند، اما این بخش باید پیش از آغاز هرگونه آزمایش واقعی انجام شود.

در زیر برخی از نکات مورد علاقه برای همه درخواست‌ها و پاسخ‌ها آمده است. در بخش درخواست‌ها، روی روش‌های GET و POST تمرکز کنید، زیرا این روش‌ها اکثر درخواست‌ها را نشان می‌دهند. توجه داشته باشید که از روش‌های دیگری مانند PUT و DELETE نیز می‌توان استفاده کرد. اغلب، این درخواست‌های نادرتر، اگر مجاز باشند، می‌توانند آسیب‌پذیری‌ها را آشکار کنند. بخش ویژه ای در این راهنما برای آزمایش این روش‌های HTTP اختصاص داده شده است.

### درخواست‌ها

- محل استفاده از GET و محل استفاده از POST را مشخص کنید.
- تمام پارامترهای مورد استفاده در یک درخواست POST را شناسایی کنید (این پارامترها در بدنه درخواست هستند).
- در درخواست POST، به پارامترهای پنهان توجه ویژه ای داشته باشید. هنگامی‌که یک POST ارسال می‌شود، تمام فیلدهای فرم (از جمله پارامترهای پنهان) در متن پیام HTTP به برنامه ارسال می‌شود. اینها معمولاً دیده نمی‌شوند مگر اینکه از یک پروکسی یا مشاهده کد منبع HTML استفاده شود. علاوه بر این، صفحه بعدی نشان داده شده، داده‌های آن و سطح دسترسی بسته به مقدار پارامتر(های) پنهان می‌تواند متفاوت باشد.
- تمام پارامترهای مورد استفاده در یک درخواست GET (یعنی URL)، به ویژه رشته کوئری (معمولاً پس از علامت ?) را شناسایی کنید.
- تمام پارامترهای رشته پرس‌وجو را شناسایی کنید. اینها معمولاً در قالب جفت هستند، مانند `foo=bar`. همچنین توجه داشته باشید که بسیاری از پارامترها می‌توانند در یک رشته پرس‌وجو باشند، مثلاً با یک `&`, `\~`, `:` یا هر کاراکتر خاص یا رمزگذاری دیگری از هم جدا شوند.
- یک نکته خاص در مورد شناسایی چند پارامتر در یک رشته یا در یک درخواست POST این است که برخی یا همه پارامترها برای اجرای حملات مورد نیاز خواهند بود. آزمایش‌کننده باید تمام پارامترها را شناسایی کند (حتی اگر رمزگذاری شده باشد) و شناسایی کند که کدام یک توسط برنامه پردازش می‌شوند. بخش‌های بعدی راهنما نحوه آزمایش این پارامترها را مشخص می‌کند. در این مرحله، فقط مطمئن شوید که هر یک از آنها شناسایی شده است.
- همچنین به هر نوع هدر اضافی یا سفارشی که معمولاً دیده نمی‌شود توجه کنید (مانند `debug: false`).

### پاسخ‌ها

- محل تنظیم کوکی‌های جدید (`Set-Cookie` سرصفحه (هدر))، اصلاح یا اضافه شدن به آن را مشخص کنید.
- در طول پاسخ‌های معمولی (یعنی درخواست‌های اصلاح نشده) مکان‌هایی را که تغییر مسیرها وجود دارد (کد وضعیت HTTP 3xx)، کد وضعیت 400، به ویژه 403 ممنوعه (Forbidden)، و 500 خطای داخلی سرور (internal server errors) وجود دارد.
- همچنین توجه داشته باشید که در کجا از هدرهای جالب استفاده می‌شود. به‌عنوان مثال، `Server: BIG-IP` نشان می‌دهد که سایت دارای بار متعادل است. بنابراین، اگر یک سایت دارای بار متعادل باشد و یک سرور به درستی پیکربندی نشده باشد، ممکن است آزمایش‌کننده مجبور باشد بسته به نوع متعادل سازی بار مورد استفاده، چندین درخواست برای دسترسی به سرور آسیب‌پذیر ارائه دهد.

### آزمایش جعبه‌سیاه (Black-Box Testing)

#### آزمایش نقاط ورود برنامه (Testing for Application Entry Points)

در زیر دو مثال در مورد نحوه بررسی نقاط ورود برنامه آورده شده است.

#### مثال 1

این مثال یک درخواست GET را نشان می‌دهد که می‌تواند یک کالا را از یک برنامه خرید آنلاین خریداری کند.

```text
GET /shoppingApp/buyme.asp?CUSTOMERID=100&ITEM=z101a&PRICE=62.50&IP=x.x.x.x HTTP/1.1
Host: x.x.x.x
Cookie: SESSIONID=Z29vZCBqb2IgcGFkYXdhIG15IHVzZXJuYW1lIGlzIGZvbyBhbmQgcGFzc3dvcmQgaXMgYmFy
```

> در اینجا آزمایش‌کننده به همهٔ پارامترهای درخواست مانند CUSTOMERID، ITEM، PRICE، IP و Cookie توجه می‌کند (که ممکن است فقط پارامترهای کدگذاری‌شده باشند یا برای وضعیت نشست استفاده شوند).

#### مثال 2

این مثال یک درخواست POST را نشان می‌دهد که شما را به یک برنامه وارد می‌کند.

```text
POST /KevinNotSoGoodApp/authenticate.asp?service=login HTTP/1.1
Host: x.x.x.x
Cookie: SESSIONID=dGhpcyBpcyBhIGJhZCBhcHAgdGhhdCBzZXRzIHByZWRpY3RhYmxlIGNvb2tpZXMgYW5kIG1pbmUgaXMgMTIzNA==;CustomCookie=00my00trusted00ip00is00x.x.x.x00

user=admin&pass=pass123&debug=true&fromtrustIP=true
```

> در این مثال آزمایش‌کننده مانند قبل به همهٔ پارامترها توجه می‌کند، اما بیشتر پارامترها در بدنهٔ درخواست ارسال می‌شوند، نه در URL. همچنین توجه کنید که یک هدر HTTP سفارشی (`CustomCookie`) در حال استفاده است.

### آزمایش جعبه‌خاکستری (Gray-Box Testing)

آزمایش نقاط ورود برنامه با روش جعبه‌خاکستری شامل همهٔ موارد شناسایی‌شدهٔ بالا به‌علاوهٔ یک مورد است. در مواردی که منابع خارجی وجود دارند که برنامه از آن‌ها داده دریافت و پردازش می‌کند (مانند تله‌های SNMP، پیام‌های syslog، SMTP یا پیام‌های SOAP از سرورهای دیگر)، جلسه با توسعه‌دهندگان برنامه می‌تواند توابعی را که ورودی کاربر را می‌پذیرند یا انتظار آن را دارند و نحوهٔ قالب‌بندی آن ورودی را مشخص کند. برای مثال، توسعه‌دهنده می‌تواند در درک نحوهٔ فرمول‌بندی یک درخواست SOAP صحیح که برنامه آن را بپذیرد و محل استقرار وب‌سرویس کمک کند (اگر وب‌سرویس یا تابع دیگری قبلاً در آزمایش جعبه‌سیاه شناسایی نشده باشد).

#### آشکارساز سطح حمله OWASP (OWASP Attack Surface Detector)

ابزار Attack Surface Detector (ASD) کد منبع را بررسی می‌کند و نقاط پایانی یک برنامه وب، پارامترهایی که این نقاط پایانی می‌پذیرند و نوع داده آن پارامترها را آشکار می‌کند. این شامل نقاط پایانی بدون پیوندی است که عنکبوت قادر به یافتن آن نخواهد بود یا پارامترهای اختیاری که کاملاً در کد سمت کاربر استفاده نشده‌اند. همچنین این قابلیت را دارد که تغییرات سطح حمله را بین دو نسخه از یک برنامه محاسبه کند.

آشکارساز سطح حمله به‌عنوان یک پلاگین (افزونه) برای ZAP و Burp Suite در دسترس است و یک ابزار خط‌فرمان نیز در دسترس است. ابزار خط‌فرمان سطح حمله را به‌عنوان یک خروجی JSON صادر می‌کند، که سپس می‌تواند توسط افزونه ZAP و Burp Suite استفاده شود. این برای مواردی مفید است که کد منبع مستقیماً در اختیار آزمایش‌کننده نفوذ قرار نمی‌گیرد. برای مثال، آزمایش‌کننده نفوذ می‌تواند فایل خروجی json را از کارفرما دریافت کند که نمی‌خواهد خود کد منبع را ارائه کند.

##### نحوه استفاده (How to Use)

فایل CLI jar برای دانلود از [https://github.com/secdec/attack-surface-detector-cli/releases](https://github.com/secdec/attack-surface-detector-cli/releases) در دسترس است.

می‌توانید دستور زیر را برای ASD اجرا کنید تا نقاط پایانی را از کد منبع برنامه وب مورد نظر شناسایی کنید.

`java -jar attack-surface-detector-cli-1.3.5.jar <source-code-path> [flags]`

در اینجا مثالی از اجرای دستور در برابر [OWASP RailsGoat](https://github.com/OWASP/railsgoat) آورده شده است.

```text
$ java -jar attack-surface-detector-cli-1.3.5.jar railsgoat/
Beginning endpoint detection for '<...>/railsgoat' with 1 framework types
Using framework=RAILS
[0] GET: /login (0 variants): PARAMETERS={url=name=url, paramType=QUERY_STRING, dataType=STRING}; FILE=/app/controllers/sessions_contro
ller.rb (lines '6'-'9')
[1] GET: /logout (0 variants): PARAMETERS={}; FILE=/app/controllers/sessions_controller.rb (lines '33'-'37')
[2] POST: /forgot_password (0 variants): PARAMETERS={email=name=email, paramType=QUERY_STRING, dataType=STRING}; FILE=/app/controllers/
password_resets_controller.rb (lines '29'-'38')
[3] GET: /password_resets (0 variants): PARAMETERS={token=name=token, paramType=QUERY_STRING, dataType=STRING}; FILE=/app/controllers/p
assword_resets_controller.rb (lines '19'-'27')
[4] POST: /password_resets (0 variants): PARAMETERS={password=name=password, paramType=QUERY_STRING, dataType=STRING, user=name=user, paramType=QUERY_STRING, dataType=STRING, confirm_password=name=confirm_password, paramType=QUERY_STRING, dataType=STRING}; FILE=/app/controllers/password_resets_controller.rb (lines '5'-'17')
[5] GET: /sessions/new (0 variants): PARAMETERS={url=name=url, paramType=QUERY_STRING, dataType=STRING}; FILE=/app/controllers/sessions_controller.rb (lines '6'-'9')
[6] POST: /sessions (0 variants): PARAMETERS={password=name=password, paramType=QUERY_STRING, dataType=STRING, user_id=name=user_id, paramType=SESSION, dataType=STRING, remember_me=name=remember_me, paramType=QUERY_STRING, dataType=STRING, url=name=url, paramType=QUERY_STRING, dataType=STRING, email=name=email, paramType=QUERY_STRING, dataType=STRING}; FILE=/app/controllers/sessions_controller.rb (lines '11'-'31')
[7] DELETE: /sessions/{id} (0 variants): PARAMETERS={}; FILE=/app/controllers/sessions_controller.rb (lines '33'-'37')
[8] GET: /users (0 variants): PARAMETERS={}; FILE=/app/controllers/api/v1/users_controller.rb (lines '9'-'11')
[9] GET: /users/{id} (0 variants): PARAMETERS={}; FILE=/app/controllers/api/v1/users_controller.rb (lines '13'-'15')
... snipped ...
[38] GET: /api/v1/mobile/{id} (0 variants): PARAMETERS={id=name=id, paramType=QUERY_STRING, dataType=STRING, class=name=class, paramType=QUERY_STRING, dataType=STRING}; FILE=/app/controllers/api/v1/mobile_controller.rb (lines '8'-'13')
[39] GET: / (0 variants): PARAMETERS={url=name=url, paramType=QUERY_STRING, dataType=STRING}; FILE=/app/controllers/sessions_controller.rb (lines '6'-'9')
Generated 40 distinct endpoints with 0 variants for a total of 40 endpoints
Successfully validated serialization for these endpoints
0 endpoints were missing code start line
0 endpoints were missing code end line
0 endpoints had the same code start and end line
Generated 36 distinct parameters
Generated 36 total parameters
- 36/36 have their data type
- 0/36 have a list of accepted values
- 36/36 have their parameter type
--- QUERY_STRING: 35
--- SESSION: 1
Finished endpoint detection for '<...>/railsgoat'
----------
-- DONE --
0 projects had duplicate endpoints
Generated 40 distinct endpoints
Generated 40 total endpoints
Generated 36 distinct parameters
Generated 36 total parameters
1/1 projects had endpoints generated
To enable logging include the -debug argument
```

همچنین می‌توانید یک فایل خروجی JSON با استفاده از پرچم (flag) `-json` ایجاد کنید، که می‌تواند توسط افزونه برای ZAP و Burp Suite استفاده شود. برای جزئیات بیشتر به لینک‌های زیر مراجعه کنید.

- [صفحه اصلی پلاگین ASD برای OWASP ZAP](https://github.com/secdec/attack-surface-detector-zap/wiki)
- [صفحه اصلی پلاگین ASD برای PortSwigger Burp](https://github.com/secdec/attack-surface-detector-burp/wiki)

## ابزارها

- [OWASP Zed Attack Proxy (ZAP)](https://www.zaproxy.org/)
- [Burp Suite](https://www.portswigger.net/burp/)
- [Fiddler](https://www.telerik.com/fiddler)

## منابع

- [RFC 2616 – Hypertext Transfer Protocol – HTTP 1.1](https://tools.ietf.org/html/rfc2616)
- [OWASP Attack Surface Detector](https://owasp.org/www-project-attack-surface-detector/)
