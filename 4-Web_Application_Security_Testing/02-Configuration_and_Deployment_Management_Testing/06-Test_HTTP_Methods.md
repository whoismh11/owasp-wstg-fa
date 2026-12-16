# آزمایش روش‌های HTTP

*Test HTTP Methods*

|شناسه          |
|------------|
|WSTG-CONF-06|

## خلاصه

HTTP چندین روش ارائه می‌دهد که می‌توان از آنها برای انجام اقداماتی روی وب‌سرور استفاده کرد (استاندارد HTTP 1.1 از آنها با عنوان `methods` یاد می‌کند، اما معمولاً با عنوان `verbs` نیز توصیف می‌شوند). در حالی که GET و POST با اختلاف رایج‌ترین روش‌هایی هستند که برای دسترسی به اطلاعات ارائه‌شده توسط وب‌سرور استفاده می‌شوند، HTTP چندین روش دیگر و تا حدی کمتر شناخته‌شده را نیز مجاز می‌داند. برخی از این روش‌ها در صورت پیکربندی نادرست وب‌سرور می‌توانند برای مقاصد مخرب مورد سوءاستفاده قرار گیرند.

[RFC 7231 –  Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content](https://tools.ietf.org/html/rfc7231) روش‌های معتبر درخواست HTTP، یا افعال، زیر را تعریف می‌کند:

- [`GET`](https://tools.ietf.org/html/rfc7231#section-4.3.1)
- [`HEAD`](https://tools.ietf.org/html/rfc7231#section-4.3.2)
- [`POST`](https://tools.ietf.org/html/rfc7231#section-4.3.3)
- [`PUT`](https://tools.ietf.org/html/rfc7231#section-4.3.4)
- [`DELETE`](https://tools.ietf.org/html/rfc7231#section-4.3.5)
- [`CONNECT`](https://tools.ietf.org/html/rfc7231#section-4.3.6)
- [`OPTIONS`](https://tools.ietf.org/html/rfc7231#section-4.3.7)
- [`TRACE`](https://tools.ietf.org/html/rfc7231#section-4.3.8)

با این حال، بیشتر برنامه‌های وب فقط باید به درخواست‌های GET و POST پاسخ دهند و داده‌های کاربر را به‌ترتیب در رشته پرس‌وجوی URL یا به‌صورت پیوست‌شده به درخواست دریافت کنند. لینک‌های استاندارد به سبک `<a href=""></a>` و همچنین فرم‌هایی که بدون روش تعریف‌شده باشند، درخواست GET را فعال می‌کنند؛ داده‌های فرمی که از طریق `<form method='POST'></form>` ارسال شوند، درخواست‌های POST را فعال می‌کنند. فراخوانی‌های JavaScript و AJAX ممکن است روش‌هایی غیر از GET و POST ارسال کنند، اما معمولاً نباید نیازی به انجام این کار داشته باشند. از آنجا که روش‌های دیگر به‌ندرت مورد استفاده قرار می‌گیرند، بسیاری از توسعه‌دهندگان نمی‌دانند، یا در نظر نمی‌گیرند که پیاده‌سازی این روش‌ها توسط وب‌سرور یا چارچوب برنامه چه تأثیری بر ویژگی‌های امنیتی برنامه دارد.

## اهداف آزمایش

- روش‌های HTTP پشتیبانی‌شده را فهرست‌برداری کنید.
- دور زدن کنترل دسترسی را آزمایش کنید.
- آسیب‌پذیری‌های XST را آزمایش کنید.
- تکنیک‌های جایگزینی روش HTTP را آزمایش کنید.

## چگونه آزمایش کنیم

### کشف روش‌های پشتیبانی‌شده (Discover the Supported Methods)

برای انجام این آزمایش، آزمایش‌کننده به روشی نیاز دارد تا تشخیص دهد کدام روش‌های HTTP توسط وب‌سروری که در حال بررسی است پشتیبانی می‌شوند. در حالی که روش HTTP به نام `OPTIONS` راهی مستقیم برای انجام این کار فراهم می‌کند، پاسخ سرور را با صدور درخواست‌هایی با استفاده از روش‌های مختلف تأیید کنید. این کار را می‌توان با آزمایش دستی یا چیزی شبیه اسکریپت [`http-methods`](https://nmap.org/nsedoc/scripts/http-methods.html) مربوط به Nmap انجام داد.

برای استفاده از اسکریپت `http-methods` در Nmap به‌منظور آزمایش نقطه پایانی `/index.php` روی سرور `localhost` با استفاده از HTTPS، دستور زیر را صادر کنید:

```bash
nmap -p 443 --script http-methods --script-args http-methods.url-path='/index.php' localhost
```

هنگام آزمایش برنامه‌ای که باید روش‌های دیگری را بپذیرد، برای مثال یک سرویس وب RESTful، آن را به‌طور کامل آزمایش کنید تا مطمئن شوید همه نقاط پایانی فقط روش‌هایی را می‌پذیرند که به آنها نیاز دارند.

#### آزمایش روش PUT (Testing the PUT Method)

1. درخواست پایه هدف را با یک پروکسی وب ضبط کنید.
2. روش درخواست را به `PUT` تغییر دهید و فایل `test.html` را اضافه کنید و درخواست را به سرور برنامه ارسال کنید.

   ```html
   PUT /test.html HTTP/1.1
   Host: testing-website

   <html>
   HTTP PUT Method is Enabled
   </html>
   ```

3. اگر سرور با کدهای موفقیت 2XX یا ریدایرکت‌های 3XX پاسخ داد، سپس با یک درخواست `GET` برای فایل `test.html` تأیید کنید. برنامه آسیب‌پذیر است.

اگر روش HTTP به نام `PUT` روی URL پایه یا درخواست مجاز نبود، مسیرهای دیگری را در سیستم امتحان کنید.

> توجه: اگر در آپلود یک وب‌شل موفق شدید، باید آن را بازنویسی کنید یا اطمینان حاصل کنید که تیم امنیتی هدف از آن آگاه است و مؤلفه را بلافاصله پس از اثبات مفهومی شما حذف می‌کند.

با بهره‌گیری از روش `PUT`، یک مهاجم ممکن است بتواند محتوای دلخواه و به‌طور بالقوه مخرب را در سیستم قرار دهد که ممکن است به اجرای کد از راه دور، تغییر شکل سایت یا انکار سرویس منجر شود.

### آزمایش دور زدن کنترل دسترسی (Testing for Access Control Bypass)

صفحه‌ای را برای بازدید پیدا کنید که قید امنیتی آن به‌گونه‌ای است که یک درخواست GET معمولاً آن را به یک ریدایرکت 302 به صفحه ورود مجبور می‌کند یا مستقیماً ورود را تحمیل می‌کند. درخواست‌هایی را با استفاده از روش‌های مختلفی مانند HEAD، POST، PUT و غیره صادر کنید و همچنین روش‌های دلخواه ساخته‌شده‌ای مانند BILBAO، FOOBAR، CATS و غیره. اگر برنامه وب با یک `HTTP/1.1 200 OK` که صفحه ورود نیست پاسخ دهد، ممکن است بتوان احراز هویت یا مجوزدهی را دور زد. مثال زیر از [`ncat`](https://nmap.org/ncat/) مربوط به Nmap استفاده می‌کند.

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

اگر سیستم آسیب‌پذیر به نظر می‌رسد، برای بهره‌برداری کامل‌تر از مشکل، حملات شبه CSRF مانند موارد زیر را صادر کنید:

- `HEAD /admin/createUser.php?member=myAdmin`
- `PUT /admin/changePw.php?member=myAdmin&passwd=foo123&confirm=foo123`
- `CATS /admin/groupEdit.php?group=Admins&member=myAdmin&action=add`

با استفاده از سه دستور بالا، که برای تناسب با برنامه تحت آزمایش و نیازهای آزمایش تغییر داده شده‌اند، یک کاربر جدید ایجاد می‌شود، یک رمز عبور اختصاص داده می‌شود و کاربر مدیر می‌شود، همه با ارسال کور درخواست‌ها.

### آزمایش امکان ردیابی بین‌سایتی (Testing for Cross-Site Tracing Potential)

توجه: برای درک منطق و اهداف یک حمله ردیابی بین‌سایتی (XST)، باید با [حملات اسکریپت‌نویسی بین‌سایتی](https://owasp.org/www-community/attacks/xss/) آشنا باشید.

روش `TRACE` که برای آزمایش و اشکال‌زدایی در نظر گرفته‌شده است، به وب‌سرور دستور می‌دهد پیام دریافتی را به کاربر بازتاب دهد. این روش، در حالی که ظاهراً بی‌خطر است، می‌تواند در برخی سناریوها با موفقیت برای سرقت اعتبارنامه‌های کاربران قانونی مورد بهره‌برداری قرار گیرد. این تکنیک حمله در سال 2003 توسط Jeremiah Grossman، در تلاشی برای دور زدن ویژگی [HttpOnly](https://owasp.org/www-community/HttpOnly) که قصد دارد از کوکی‌ها در برابر دسترسی JavaScript محافظت کند، کشف شد. با این حال، روش TRACE می‌تواند این محافظت را دور بزند و حتی زمانی که این ویژگی تنظیم‌شده باشد به کوکی دسترسی پیدا کند.

امکان ردیابی بین‌سایتی را با صدور درخواستی مانند مورد زیر آزمایش کنید:

```bash
$ ncat www.victim.com 80
TRACE / HTTP/1.1
Host: www.victim.com
Random: Header

HTTP/1.1 200 OK
Random: Header
...
```

وب‌سرور یک 200 برگرداند و هدر تصادفی تنظیم‌شده را بازتاب داد. برای بهره‌برداری بیشتر از این مشکل:

```bash
$ ncat www.victim.com 80
TRACE / HTTP/1.1
Host: www.victim.com
Attack: <script>prompt()</script>
```

مثال بالا زمانی کار می‌کند که پاسخ در زمینه HTML بازتاب داده شود.

در مرورگرهای قدیمی‌تر، حملات با استفاده از فناوری [XHR](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) انجام می‌شدند که وقتی سرور آنها را بازتاب می‌داد، هدرها (برای مثال کوکی‌ها، توکن‌های مجوزدهی و غیره) را نشت می‌داد و تدابیر امنیتی مانند ویژگی [HttpOnly](../06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.md#%D9%88%DB%8C%DA%98%DA%AF%DB%8C-httponly) را دور می‌زد. این حمله در مرورگرهای جدید فقط زمانی قابل انجام است که برنامه با فناوری‌هایی مشابه Flash یکپارچه‌شده باشد.

### آزمایش تکنیک‌های جایگزینی روش HTTP (Testing for HTTP Method Overriding)

برخی از چارچوب‌های وب راهی برای جایگزین کردن روش واقعی HTTP در درخواست فراهم می‌کنند که افعال HTTP گمشده را با ارسال یک هدر سفارشی در درخواست‌ها شبیه‌سازی می‌کند. هدف اصلی از این کار دور زدن محدودیت برخی میان‌افزارها (برای مثال پروکسی، فایروال) است که روش‌های مجاز معمولاً افعالی مانند `PUT` یا `DELETE` را دربرنمی‌گیرند. هدرهای جایگزین زیر را می‌توان برای تونل‌سازی افعال مورد استفاده قرار داد:

- `X-HTTP-Method`
- `X-HTTP-Method-Override`
- `X-Method-Override`

برای آزمایش این موضوع، در سناریوهایی که افعال محدودشده‌ای مانند PUT یا DELETE یک "405 Method not allowed" برمی‌گردانند، همان درخواست را با افزودن هدرهای جایگزین برای جایگزینی روش HTTP دوباره پخش کنید و مشاهده کنید سیستم چگونه پاسخ می‌دهد. برنامه باید در مواردی که جایگزینی روش پشتیبانی می‌شود با یک کد وضعیت متفاوت (برای مثال 200) پاسخ دهد.

وب‌سرور در مثال زیر روش `DELETE` را مجاز نمی‌داند و آن را مسدود می‌کند:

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

پس از افزودن `X-HTTP-Header`، سرور با یک 200 به درخواست پاسخ می‌دهد:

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

- اطمینان حاصل کنید که فقط هدرهای موردنیاز مجاز هستند و هدرهای مجاز به‌درستی پیکربندی شده‌اند.
- اطمینان حاصل کنید که هیچ راه‌حلی برای دور زدن تدابیر امنیتی پیاده‌سازی‌شده توسط عامل‌های کاربر، چارچوب‌ها یا وب‌سرورها پیاده‌سازی نشده است.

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
