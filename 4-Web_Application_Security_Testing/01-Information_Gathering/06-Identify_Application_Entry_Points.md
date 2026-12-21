# شناسایی نقاط ورود برنامه

*Identify Application Entry Points*

|شناسه|
|---|
|WSTG-INFO-06|

## خلاصه

فهرست‌برداری از برنامه و سطح حمله آن، پیش‌شرط اصلی هر آزمایش کامل است. با این کار آزمایش‌کننده می‌تواند نقاط ضعف احتمالی را پیدا کند. این بخش کمک می‌کند بخش‌های داخل برنامه را که پس از پایان فهرست‌برداری و ترسیم باید بررسی شوند، شناسایی و ترسیم کنید.

## اهداف آزمایش

- نقاط ورود و تزریق احتمالی را از طریق تجزیه و تحلیل درخواست و پاسخ شناسایی کنید.

## چگونه آزمایش کنیم

پیش از شروع هر آزمایشی، آزمایش‌کننده باید همیشه برنامه و نحوه ارتباط کاربر و مرورگر با آن را خوب بشناسد. هنگام مرور برنامه، باید به همه درخواست‌های HTTP و هر پارامتر و فیلد فرمی که به برنامه فرستاده می‌شود توجه کند. به‌ویژه باید دقت کند پارامترها کِی با درخواست GET و کِی با درخواست POST فرستاده می‌شوند. همچنین باید حواسش باشد سرویس‌های RESTful کِی با روش‌های دیگر کار می‌کنند.

برای دیدن پارامترهایی که در بدنه درخواست — مثل درخواست POST — فرستاده می‌شوند، آزمایش‌کننده ممکن است بخواهد از ابزاری مثل پروکسی واسط (intercepting proxy) استفاده کند (به [ابزارها](#ابزارها) مراجعه کنید). در درخواست POST به فیلدهای فرم پنهانی که برای برنامه فرستاده می‌شوند توجه ویژه داشته باشید؛ این فیلدها معمولاً اطلاعات حساسی دارند، مثل وضعیت، تعداد اقلام و قیمت اقلام؛ اطلاعاتی که توسعه‌دهنده هرگز نمی‌خواسته کسی ببیند یا تغییرش بدهد.

تجربه نویسنده نشان می‌دهد در این مرحله، استفاده از یک پروکسی واسط و یک صفحه‌گسترده خیلی به کار می‌آید. پروکسی همه درخواست‌ها و پاسخ‌های بین آزمایش‌کننده و برنامه را هنگام گشت‌وگذار در برنامه ثبت می‌کند. معمولاً در این مرحله آزمایش‌کننده‌ها هر درخواست و پاسخ را در پروکسی متوقف می‌کنند تا دقیقاً ببینند چه هدر و پارامتری برای برنامه فرستاده شده و چه چیزی برگشته است. این کار گاهی خیلی خسته‌کننده می‌شود؛ به‌ویژه در سایت‌های تعاملی بزرگ (مثلاً یک برنامه بانکی را تصور کنید). اما با تجربه یاد می‌گیرید دنبال چه چیزی بگردید و این مرحله خیلی کوتاه‌تر می‌شود.

وقتی آزمایش‌کننده در برنامه می‌گردد، باید هر پارامتر جالب در URL، هدرهای سفارشی یا بدنه درخواست‌ها و پاسخ‌ها را یادداشت کند و در صفحه‌گسترده ذخیره کند. در صفحه‌گسترده این موارد را بیاورید: صفحه درخواست‌شده (خوب است شماره درخواست در پروکسی را هم برای مراجعه بعدی اضافه کنید)، پارامترهای جالب، نوع درخواست (GET، POST و مانند آن)، وضعیت احراز هویت (احراز هویت شده یا نشده)، اینکه از TLS استفاده می‌شود یا نه، اینکه بخشی از یک فرایند چندمرحله‌ای است یا نه، اینکه از WebSocketها استفاده می‌شود یا نه، و هر یادداشت مرتبط دیگری. پس از ترسیم همه بخش‌های برنامه، آزمایش‌کننده می‌تواند دوباره برنامه را بگردد، هر بخش شناسایی‌شده را آزمایش کند و یادداشت کند چه چیزی کار کرد و چه چیزی کار نکرد. بقیه راهنما می‌گوید هر یک از این بخش‌های مهم را چطور آزمایش کنید، اما این بخش باید پیش از شروع هر آزمایش واقعی انجام شود.

در ادامه، نکات مهمی درباره همه درخواست‌ها و پاسخ‌ها آمده است. در بخش درخواست‌ها روی GET و POST تمرکز کنید؛ چون بیشتر درخواست‌ها با همین دو روش انجام می‌شوند. البته از روش‌های دیگری مثل PUT و DELETE هم ممکن است استفاده شود. اغلب همین درخواست‌های کم‌تکرارتر، اگر مجاز باشند، می‌توانند آسیب‌پذیری‌ها را آشکار کنند. بخش ویژه‌ای در این راهنما به آزمایش همین روش‌های HTTP اختصاص دارد.

### درخواست‌ها

- محل استفاده از GET و محل استفاده از POST را مشخص کنید.
- تمام پارامترهای مورد استفاده در یک درخواست POST را شناسایی کنید (این پارامترها در بدنه درخواست هستند).
- در درخواست POST، به پارامترهای پنهان توجه ویژه داشته باشید. وقتی یک POST فرستاده می‌شود، همه فیلدهای فرم — از جمله پارامترهای پنهان — در بدنه پیام HTTP برای برنامه ارسال می‌شوند. این فیلدها معمولاً دیده نمی‌شوند، مگر اینکه از پروکسی استفاده کنید یا کد منبع HTML را ببینید. همچنین صفحه بعدی، داده‌هایش و سطح دسترسی ممکن است بسته به مقدار پارامتر(های) پنهان فرق کند.
- تمام پارامترهای مورد استفاده در یک درخواست GET (یعنی URL)، به‌ویژه رشته کوئری (معمولاً پس از علامت ?) را شناسایی کنید.
- همه پارامترهای رشته پرس‌وجو (query string) را شناسایی کنید. این پارامترها معمولاً به‌صورت جفت هستند؛ مثل `foo=bar`. توجه داشته باشید که در یک رشته پرس‌وجو می‌تواند پارامترهای زیادی باشد که با `&`، `\~`، `:` یا هر کاراکتر خاص یا رمزگذاری دیگری از هم جدا شده‌اند.
- نکته مهم درباره چند پارامتر در یک رشته یا یک درخواست POST این است که بعضی یا همه آن‌ها برای اجرای حملات لازم‌اند. آزمایش‌کننده باید همه پارامترها را شناسایی کند — حتی اگر رمزگذاری شده باشند — و مشخص کند برنامه کدام‌ها را پردازش می‌کند. بخش‌های بعدی راهنما می‌گوید این پارامترها را چطور آزمایش کنید. در این مرحله فقط مطمئن شوید همه آن‌ها شناسایی شده‌اند.
- همچنین به هر نوع هدر اضافی یا سفارشی که معمولاً دیده نمی‌شود توجه کنید (مانند `debug: false`).

### پاسخ‌ها

- مشخص کنید کوکی‌های جدید کجا با هدر `Set-Cookie` تنظیم، ویرایش یا افزوده می‌شوند.
- در پاسخ‌های معمولی (یعنی درخواست‌های بدون دست‌کاری) مشخص کنید تغییر مسیرها (کدهای وضعیت HTTP از نوع 3xx)، کد وضعیت 400، به‌ویژه 403 (Forbidden) و 500 (خطای داخلی سرور) کجا رخ می‌دهند.
- همچنین توجه کنید هدرهای جالب کجا استفاده شده‌اند. مثلاً `Server: BIG-IP` نشان می‌دهد سایت از متعادل‌سازی بار (load balancing) استفاده می‌کند. پس اگر سایت متعادل‌سازی بار داشته باشد و یک سرور آن درست پیکربندی نشده باشد، آزمایش‌کننده ممکن است بسته به نوع متعادل‌سازی بار مجبور شود چند درخواست بفرستد تا به سرور آسیب‌پذیر برسد.

### آزمایش جعبه‌سیاه (Black-Box Testing)

#### آزمایش نقاط ورود برنامه (Testing for Application Entry Points)

در ادامه دو مثال می‌بینید که چطور نقاط ورود برنامه را بررسی کنید.

#### مثال 1

این مثال درخواست GETای را نشان می‌دهد که با آن می‌توان از یک برنامه خرید آنلاین کالا خرید.

```http
GET /shoppingApp/buyme.asp?CUSTOMERID=100&ITEM=z101a&PRICE=62.50&IP=x.x.x.x HTTP/1.1
Host: x.x.x.x
Cookie: SESSIONID=Z29vZCBqb2IgcGFkYXdhIG15IHVzZXJuYW1lIGlzIGZvbyBhbmQgcGFzc3dvcmQgaXMgYmFy
```

> در اینجا آزمایش‌کننده به همهٔ پارامترهای درخواست مانند CUSTOMERID، ITEM، PRICE، IP و Cookie توجه می‌کند (که ممکن است فقط پارامترهای کدگذاری‌شده باشند یا برای وضعیت نشست استفاده شوند).

#### مثال 2

این مثال درخواست POSTای را نشان می‌دهد که با آن وارد یک برنامه می‌شوید.

```http
POST /KevinNotSoGoodApp/authenticate.asp?service=login HTTP/1.1
Host: x.x.x.x
Cookie: SESSIONID=dGhpcyBpcyBhIGJhZCBhcHAgdGhhdCBzZXRzIHByZWRpY3RhYmxlIGNvb2tpZXMgYW5kIG1pbmUgaXMgMTIzNA==;CustomCookie=00my00trusted00ip00is00x.x.x.x00

user=admin&pass=pass123&debug=true&fromtrustIP=true
```

> در این مثال آزمایش‌کننده مانند قبل به همهٔ پارامترها توجه می‌کند، اما بیشتر پارامترها در بدنهٔ درخواست ارسال می‌شوند، نه در URL. همچنین توجه کنید که یک هدر HTTP سفارشی (`CustomCookie`) در حال استفاده است.

### آزمایش جعبه‌خاکستری (Gray-Box Testing)

در آزمایش جعبه‌خاکستری نقاط ورود برنامه، علاوه بر همه موارد بالا، باید به یک نکته دیگر هم توجه کرد. وقتی برنامه از منابع خارجی داده می‌گیرد و پردازش می‌کند — مثل تله‌های SNMP، پیام‌های syslog، SMTP یا پیام‌های SOAP از سرورهای دیگر — گفت‌وگو با توسعه‌دهندگان برنامه می‌تواند مشخص کند کدام تابع‌ها ورودی کاربر را می‌پذیرند یا انتظارش را دارند و آن ورودی باید چه قالبی داشته باشد. مثلاً توسعه‌دهنده می‌تواند کمک کند یک درخواست SOAP درست را طوری بسازید که برنامه بپذیرد و محل استقرار وب‌سرویس را مشخص کند (اگر وب‌سرویس یا تابع دیگری قبلاً در آزمایش جعبه‌سیاه پیدا نشده باشد).

#### آشکارساز سطح حمله OWASP (OWASP Attack Surface Detector)

ابزار Attack Surface Detector (ASD) کد منبع را بررسی می‌کند و نقاط پایانی برنامه وب، پارامترهایی را که این نقاط پایانی می‌پذیرند و نوع داده آن پارامترها را آشکار می‌کند. این ابزار نقاط پایانی‌ای را هم پیدا می‌کند که هیچ لینکی به آن‌ها نیست و عنکبوت نمی‌تواند پیدایشان کند، و پارامترهای اختیاری‌ای را که در کد سمت کاربر اصلاً استفاده نشده‌اند. همچنین می‌تواند تغییرات سطح حمله بین دو نسخه از یک برنامه را محاسبه کند.

Attack Surface Detector هم افزونه‌ای برای ZAP و Burp Suite دارد و هم نسخه خط‌فرمان. نسخه خط‌فرمان سطح حمله را به‌صورت خروجی JSON صادر می‌کند که افزونه‌های ZAP و Burp Suite می‌توانند از آن استفاده کنند. این کار وقتی به کار می‌آید که کد منبع مستقیم در اختیار آزمایش‌کننده نفوذ نباشد. مثلاً آزمایش‌کننده نفوذ می‌تواند فایل خروجی JSON را از کارفرمایی بگیرد که نمی‌خواهد خود کد منبع را در اختیارش بگذارد.

##### نحوه استفاده (How to Use)

فایل CLI jar برای دانلود از [https://github.com/secdec/attack-surface-detector-cli/releases](https://github.com/secdec/attack-surface-detector-cli/releases) در دسترس است.

دستور زیر را با ASD اجرا کنید تا نقاط پایانی را از کد منبع برنامه وب هدف شناسایی کنید.

`java -jar attack-surface-detector-cli-1.3.5.jar <source-code-path> [flags]`

در ادامه مثالی می‌بینید از اجرای همین دستور روی [OWASP RailsGoat](https://github.com/OWASP/railsgoat).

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

همچنین می‌توانید با گزینه `-json` یک فایل خروجی JSON بسازید که افزونه‌های ZAP و Burp Suite بتوانند از آن استفاده کنند. برای جزئیات بیشتر به لینک‌های زیر مراجعه کنید.

- [صفحه اصلی پلاگین ASD برای OWASP ZAP](https://github.com/secdec/attack-surface-detector-zap/wiki)
- [صفحه اصلی پلاگین ASD برای PortSwigger Burp](https://github.com/secdec/attack-surface-detector-burp/wiki)

## ابزارها

- [OWASP Zed Attack Proxy (ZAP)](https://www.zaproxy.org/)
- [Burp Suite](https://www.portswigger.net/burp/)
- [Fiddler](https://www.telerik.com/fiddler)

## منابع

- [RFC 2616 – Hypertext Transfer Protocol – HTTP 1.1](https://tools.ietf.org/html/rfc2616)
- [OWASP Attack Surface Detector](https://owasp.org/www-project-attack-surface-detector/)
