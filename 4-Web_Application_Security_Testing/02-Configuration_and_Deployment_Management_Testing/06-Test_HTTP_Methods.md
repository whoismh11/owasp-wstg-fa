# آزمایش روش‌های HTTP

*Test HTTP Methods*

|شناسه          |
|------------|
|WSTG-CONF-06|

## خلاصه

HTTP چند روش دارد که می‌توان با آن‌ها روی وب‌سرور عملی انجام داد. استاندارد HTTP 1.1 به آن‌ها `methods` می‌گوید، اما معمولاً با نام `verbs` هم شناخته می‌شوند. GET و POST با اختلاف رایج‌ترین روش‌ها برای دسترسی به اطلاعات وب‌سرورند، اما HTTP چند روش دیگر، و تا حدی کمتر شناخته‌شده، هم دارد. بعضی از این روش‌ها اگر وب‌سرور بد پیکربندی شده باشد، ممکن است برای کارهای مخرب به کار روند.

[RFC 7231 –  Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content](https://tools.ietf.org/html/rfc7231) روش‌های مجاز درخواست HTTP (افعال) زیر را تعریف می‌کند:

- [`GET`](https://tools.ietf.org/html/rfc7231#section-4.3.1)
- [`HEAD`](https://tools.ietf.org/html/rfc7231#section-4.3.2)
- [`POST`](https://tools.ietf.org/html/rfc7231#section-4.3.3)
- [`PUT`](https://tools.ietf.org/html/rfc7231#section-4.3.4)
- [`DELETE`](https://tools.ietf.org/html/rfc7231#section-4.3.5)
- [`CONNECT`](https://tools.ietf.org/html/rfc7231#section-4.3.6)
- [`OPTIONS`](https://tools.ietf.org/html/rfc7231#section-4.3.7)
- [`TRACE`](https://tools.ietf.org/html/rfc7231#section-4.3.8)

بااین‌حال، بیشتر برنامه‌های وب فقط باید به درخواست‌های GET و POST پاسخ بدهند و داده‌های کاربر را به‌ترتیب در رشته پرس‌وجوی URL یا چسبیده به درخواست بگیرند. پیوندهای استاندارد به سبک `<a href=""></a>` و فرم‌هایی که بدون روش تعریف شده باشند، درخواست GET می‌فرستند. داده‌های فرم هم اگر با `<form method='POST'></form>` ارسال شوند، درخواست POST می‌فرستند. فراخوانی‌های JavaScript و AJAX ممکن است روش‌هایی غیر از GET و POST بفرستند، اما معمولاً نباید نیازی به این کار داشته باشند. چون روش‌های دیگر به‌ندرت استفاده می‌شوند، بسیاری از توسعه‌دهندگان نمی‌دانند — یا در نظر نمی‌گیرند — که پیاده‌سازی این روش‌ها توسط وب‌سرور یا چارچوب برنامه چه اثری بر امنیت برنامه می‌گذارد.

## اهداف آزمایش

- روش‌های HTTP پشتیبانی‌شده را فهرست‌برداری کنید.
- دور زدن کنترل دسترسی را آزمایش کنید.
- آسیب‌پذیری‌های XST را آزمایش کنید.
- تکنیک‌های جایگزینی روش HTTP را آزمایش کنید.

## چگونه آزمایش کنیم

### کشف روش‌های پشتیبانی‌شده (Discover the Supported Methods)

برای انجام این آزمایش، آزمایش‌کننده باید راهی داشته باشد تا بفهمد وب‌سرورِ تحت بررسی از کدام روش‌های HTTP پشتیبانی می‌کند. روش `OPTIONS` راه مستقیمش است، اما پاسخ سرور را هم با فرستادن درخواست‌هایی با روش‌های مختلف راستی‌آزمایی کنید. این کار را می‌توانید دستی آزمایش کنید یا با ابزاری مثل اسکریپت [`http-methods`](https://nmap.org/nsedoc/scripts/http-methods.html) در Nmap.

برای آزمودن نقطه پایانی `/index.php` روی سرور `localhost` با HTTPS، با اسکریپت `http-methods` در Nmap این دستور را اجرا کنید:

```bash
nmap -p 443 --script http-methods --script-args http-methods.url-path='/index.php' localhost
```

اگر برنامه‌ای باید روش‌های دیگری را هم بپذیرد — مثل یک سرویس وب RESTful — آن را کامل آزمایش کنید و مطمئن شوید هر نقطه پایانی فقط روش‌هایی را می‌پذیرد که لازم دارد.

#### آزمایش روش PUT (Testing the PUT Method)

1. درخواست پایه هدف را با یک پروکسی وب ضبط کنید.
2. روش درخواست را به `PUT` تغییر دهید، محتوای فایل `test.html` را اضافه کنید و درخواست را برای سرور برنامه بفرستید.

   ```html
   PUT /test.html HTTP/1.1
   Host: testing-website

   <html>
   HTTP PUT Method is Enabled
   </html>
   ```

3. اگر پاسخ سرور کد موفقیت 2XX یا ریدایرکت 3XX بود، آن را با یک درخواست `GET` برای فایل `test.html` تأیید کنید. برنامه آسیب‌پذیر است.

اگر روش `PUT` روی URL پایه یا درخواست اصلی مجاز نبود، مسیرهای دیگری را در سیستم امتحان کنید.

> توجه: اگر موفق شدید یک وب‌شل بارگذاری کنید، آن را بازنویسی کنید یا مطمئن شوید تیم امنیتی هدف از موضوع خبر دارد و مؤلفه را بلافاصله بعد از اثبات مفهوم شما حذف می‌کند.

مهاجم با سوءاستفاده از روش `PUT` می‌تواند محتوای دلخواه و بالقوه مخربی را در سیستم قرار دهد. این کار ممکن است به اجرای کد از راه دور، تغییر چهره سایت یا انکار سرویس منجر شود.

### آزمایش دور زدن کنترل دسترسی (Testing for Access Control Bypass)

صفحه‌ای را پیدا کنید که قید امنیتی‌اش طوری است که یک درخواست GET معمولی آن را با ریدایرکت 302 به صفحه ورود می‌فرستد یا مستقیم کاربر را مجبور به ورود می‌کند. بعد با روش‌های مختلف، مثل HEAD و POST و PUT و مانند آن، درخواست بفرستید؛ روش‌های ساختگی دلخواهی مثل BILBAO و FOOBAR و CATS و مانند آن را هم امتحان کنید. اگر برنامه به‌جای صفحه ورود با `HTTP/1.1 200 OK` پاسخ داد، ممکن است بتوان احراز هویت یا مجوزدهی را دور زد. مثال زیر از [`ncat`](https://nmap.org/ncat/) در Nmap استفاده می‌کند.

```bash
$ ncat www.example.com 80
HEAD /admin HTTP/1.1
Host: www.example.com

HTTP/1.1 200 OK
Date: Mon, 18 Aug 2008 22:44:11 GMT
Server: Apache
Set-Cookie: PHPSESSID=pKi...; path=/; HttpOnly
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Cache-Control: no-store, no-cache, must-revalidate, post-check=0, pre-check=0
Pragma: no-cache
Set-Cookie: adminOnlyCookie1=...; expires=Tue, 18-Aug-2009 22:44:31 GMT; domain=www.example.com
Set-Cookie: adminOnlyCookie2=...; expires=Mon, 18-Aug-2008 22:54:31 GMT; domain=www.example.com
Set-Cookie: adminOnlyCookie3=...; expires=Sun, 19-Aug-2007 22:44:30 GMT; domain=www.example.com
Content-Language: EN
Connection: close
Content-Type: text/html; charset=ISO-8859-1
```

اگر سیستم آسیب‌پذیر به نظر می‌رسد، برای بهره‌برداری کامل‌تر از مشکل، این حمله‌های شبیه CSRF را اجرا کنید:

- `HEAD /admin/createUser.php?member=myAdmin`
- `PUT /admin/changePw.php?member=myAdmin&passwd=foo123&confirm=foo123`
- `CATS /admin/groupEdit.php?group=Admins&member=myAdmin&action=add`

با همین سه دستور — که باید با برنامه تحت آزمایش و نیاز آزمایش هماهنگشان کنید — یک کاربر جدید ساخته می‌شود، برایش رمز عبور تعیین می‌شود و مدیر می‌شود؛ همه‌اش با ارسال کور درخواست‌ها.

### آزمایش امکان ردیابی بین‌سایتی (Testing for Cross-Site Tracing Potential)

توجه: برای درک منطق و هدف یک حمله ردیابی بین‌سایتی (XST)، باید با [حملات اسکریپت‌نویسی بین‌سایتی](https://owasp.org/www-community/attacks/xss/) آشنا باشید.

روش `TRACE` برای آزمایش و اشکال‌زدایی طراحی شده است و به وب‌سرور می‌گوید پیام دریافتی را برای کاربر بازتاب دهد. این روش، هرچند در ظاهر بی‌خطر است، در بعضی سناریوها می‌تواند با موفقیت برای سرقت اعتبارنامه‌های کاربران قانونی به کار رود. این تکنیک حمله را Jeremiah Grossman در سال 2003 کشف کرد؛ تلاشی بود برای دور زدن ویژگی [HttpOnly](https://owasp.org/www-community/HttpOnly) که قرار است جلوی دسترسی JavaScript به کوکی‌ها را بگیرد. بااین‌حال، روش TRACE می‌تواند این حفاظت را دور بزند و حتی وقتی این ویژگی تنظیم شده باشد به کوکی دسترسی پیدا کند.

برای آزمودن امکان ردیابی بین‌سایتی، درخواستی مثل زیر بفرستید:

```bash
$ ncat www.victim.com 80
TRACE / HTTP/1.1
Host: www.victim.com
Random: Header

HTTP/1.1 200 OK
Random: Header
...
```

وب‌سرور با کد 200 پاسخ داد و هدر تصادفی‌ای را که فرستاده بودید بازتاب داد. برای بهره‌برداری بیشتر از این مشکل:

```bash
$ ncat www.victim.com 80
TRACE / HTTP/1.1
Host: www.victim.com
Attack: <script>prompt()</script>
```

مثال بالا وقتی کار می‌کند که پاسخ در بستر HTML بازتاب داده شود.

در مرورگرهای قدیمی‌تر، این حمله با فناوری [XHR](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) انجام می‌شد. وقتی سرور هدرها را بازتاب می‌داد — مثل کوکی‌ها و توکن‌های مجوزدهی و مانند آن — این هدرها نشت می‌کردند و تدابیر امنیتی‌ای مثل ویژگی [HttpOnly](../06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.md#%D9%88%DB%8C%DA%98%DA%AF%DB%8C-httponly) دور زده می‌شد. در مرورگرهای جدید این حمله فقط وقتی ممکن است که برنامه با فناوری‌هایی مشابه Flash یکپارچه شده باشد.

### آزمایش تکنیک‌های جایگزینی روش HTTP (Testing for HTTP Method Overriding)

بعضی چارچوب‌های وب اجازه می‌دهند روش واقعی HTTP در درخواست را جایگزین کنید. آن‌ها افعال HTTP پشتیبانی‌نشده را با فرستادن یک هدر سفارشی در درخواست شبیه‌سازی می‌کنند. هدف اصلی دور زدن محدودیت بعضی میان‌افزارها — مثل پروکسی یا فایروال — است؛ چون روش‌های مجاز در آن‌ها معمولاً شامل افعالی مثل `PUT` یا `DELETE` نمی‌شود. برای تونل‌زدن این افعال می‌توان از هدرهای جایگزین زیر استفاده کرد:

- `X-HTTP-Method`
- `X-HTTP-Method-Override`
- `X-Method-Override`

برای آزمایش این موضوع، در سناریویی که افعال محدودشده — مثل PUT یا DELETE — پاسخ «405 Method not allowed» می‌گیرند، همان درخواست را این بار با افزودن هدرهای جایگزینِ جایگزینی روش HTTP دوباره بفرستید و ببینید سیستم چه پاسخی می‌دهد. اگر جایگزینی روش پشتیبانی شود، برنامه باید با کد وضعیت متفاوتی — مثلاً 200 — پاسخ دهد.

در مثال زیر وب‌سرور روش `DELETE` را مجاز نمی‌کند و جلوی آن را می‌گیرد:

```bash
$ ncat www.example.com 80
DELETE /resource.html HTTP/1.1
Host: www.example.com

HTTP/1.1 405 Method Not Allowed
Date: Sat, 04 Apr 2020 18:26:53 GMT
Server: Apache
Allow: GET,HEAD,POST,OPTIONS
Content-Length: 320
Content-Type: text/html; charset=iso-8859-1
Vary: Accept-Encoding
```

بعد از افزودن `X-HTTP-Header`، سرور به درخواست با کد 200 پاسخ می‌دهد:

```bash
$ ncat www.example.com 80
DELETE /resource.html HTTP/1.1
Host: www.example.com
X-HTTP-Method: DELETE

HTTP/1.1 200 OK
Date: Sat, 04 Apr 2020 19:26:01 GMT
Server: Apache
```

## اصلاح

- مطمئن شوید فقط هدرهای لازم مجاز هستند و هدرهای مجاز به‌درستی پیکربندی شده‌اند.
- مطمئن شوید هیچ راه دور زدنی برای خنثی‌کردن تدابیر امنیتی‌ای که عامل‌های کاربر، چارچوب‌ها یا وب‌سرورها پیاده‌سازی کرده‌اند وجود ندارد.

## ابزارها

- [Ncat](https://nmap.org/ncat/)
- [cURL](https://curl.haxx.se/)
- [nmap http-methods NSE script](https://nmap.org/nsedoc/scripts/http-methods.html)
- [w3af plugin htaccess_methods](http://w3af.org/plugins/audit/htaccess_methods)

## منابع

- [RFC 2109](https://tools.ietf.org/html/rfc2109) and [RFC 2965](https://tools.ietf.org/html/rfc2965): "HTTP State Management Mechanism"
- [HTACCESS: BILBAO Method Exposed](https://web.archive.org/web/20160616172703/http://www.kernelpanik.org/docs/kernelpanik/bme.eng.pdf)
- [Amit Klein: "XS(T) attack variants which can, in some cases, eliminate the need for TRACE"](https://www.securityfocus.com/archive/107/308433)
- [Fortify - Misused HTTP Method Override](https://vulncat.fortify.com/en/detail?id=desc.dynamic.xtended_preview.often_misused_http_method_override)
- [CAPEC-107: Cross Site Tracing](https://capec.mitre.org/data/definitions/107.html)
