# آزمایش ارسال اطلاعات حساس از مسیرهای بدون رمزنگاری

*Testing for Sensitive Information Sent via Unencrypted Channels*

|شناسه|
|---|
|WSTG-CRYP-03|

## خلاصه

وقتی داده‌ای حساس از شبکه عبور می‌کند، باید در مسیر انتقال هم از آن محافظت شود. اگر داده با HTTPS یا روش دیگری رمزنگاری شود، سازوکار محافظت نباید محدودیت یا ضعف امنیتی داشته باشد؛ این موضوع در مقاله [آزمایش امنیت ضعیف لایه انتقال](01-Testing_for_Weak_Transport_Layer_Security.md) و دیگر مستندات OWASP توضیح داده شده است:

- [OWASP Top 10 2017 A3-Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure).
- [OWASP ASVS - Verification V9](https://github.com/OWASP/ASVS/blob/master/4.0/en/0x17-V9-Communications.md).
- [Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html).

یک قاعدهٔ ساده این است: هر داده‌ای که هنگام ذخیره‌سازی باید محافظت شود، هنگام انتقال هم باید محافظت شود. چند نمونه از داده‌های حساس:

- اطلاعاتی که برای احراز هویت استفاده می‌شوند؛ مثل اعتبارنامه‌ها، کدهای PIN، شناسه‌های نشست، توکن‌ها و کوکی‌ها.
- اطلاعاتی که قانون، مقررات یا سیاست سازمان از آن‌ها محافظت می‌کند؛ مثل شماره کارت بانکی و اطلاعات مشتریان.

اگر برنامه اطلاعات حساس را از مسیر بدون رمزنگاری — مثلاً با HTTP — ارسال کند، این کار یک ریسک امنیتی به حساب می‌آید. نمونه‌هایش عبارت‌اند از: احراز هویت Basic که اعتبارنامه را به‌صورت متن ساده روی HTTP می‌فرستد، فرم ورود که نام کاربری و رمز عبور را با HTTP ارسال می‌کند، یا ارسال متن سادهٔ هر اطلاعات دیگری که طبق قانون، مقررات، سیاست سازمان یا منطق برنامه حساس محسوب می‌شود.

نمونه‌هایی از اطلاعات شناسایی‌کنندهٔ شخصی (PII):

- شماره تأمین اجتماعی
- شماره حساب بانکی
- اطلاعات گذرنامه
- اطلاعات مرتبط با سلامت
- اطلاعات بیمهٔ درمانی
- اطلاعات دانشجویی
- شماره کارت‌های اعتباری و بدهی
- اطلاعات گواهینامهٔ رانندگی و کارت شناسایی ایالتی

## اهداف آزمایش

- مشخص کردن این‌که چه اطلاعات حساسی از مسیرهای مختلف منتقل می‌شوند.
- بررسی حریم خصوصی و امنیت مسیرهایی که برای انتقال استفاده می‌شوند.

## روش انجام آزمایش

برنامه ممکن است انواع مختلفی از اطلاعات محافظت‌شده را به‌صورت متن ساده ارسال کند. بررسی کنید که این اطلاعات روی HTTP ارسال می‌شوند یا HTTPS، و آیا از الگوریتم‌های رمزنگاری ضعیف استفاده شده است یا نه. دربارهٔ ارسال ناامن اعتبارنامه‌ها به [OWASP Top 10 2017 A3-Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure) و [Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) مراجعه کنید.

### مثال 1: احراز هویت Basic روی HTTP

یک مثال معمول، استفاده از احراز هویت Basic روی HTTP است. در این روش، اعتبارنامهٔ کاربر فقط کدگذاری (Encode) می‌شود، نه رمزنگاری، و به‌صورت هدر HTTP ارسال می‌شود. در مثال زیر، آزمایش‌کننده با [curl](https://curl.haxx.se/) این مشکل را بررسی می‌کند. توجه کنید که برنامه از احراز هویت Basic استفاده می‌کند و به‌جای HTTPS، از HTTP بهره می‌برد:

```bash
$ curl -kis http://example.com/restricted/
HTTP/1.1 401 Authorization Required
Date: Fri, 01 Aug 2013 00:00:00 GMT
WWW-Authenticate: Basic realm="Restricted Area"
Accept-Ranges: bytes Vary:
Accept-Encoding Content-Length: 162
Content-Type: text/html

<html><head><title>401 Authorization Required</title></head>
<body bgcolor=white> <h1>401 Authorization Required</h1>  Invalid login credentials!  </body></html>
```

### مثال 2: احراز هویت فرمی روی HTTP

مثال معمول دیگر، فرم‌های ورود هستند که اعتبارنامهٔ کاربر را روی HTTP می‌فرستند. در مثال زیر، استفاده از HTTP را در ویژگی `action` فرم می‌بینید. این مشکل را همچنین می‌توانید با بررسی ترافیک HTTP به کمک یک پروکسی واسط (Intercepting Proxy) ببینید.

```html
<form action="http://example.com/login">
    <label for="username">User:</label> <input type="text" id="username" name="username" value=""/><br />
    <label for="password">Password:</label> <input type="password" id="password" name="password" value=""/>
    <input type="submit" value="Login"/>
</form>
```

### مثال 3: ارسال کوکی دارای شناسهٔ نشست روی HTTP

کوکی حاوی شناسهٔ نشست (`Session ID`) باید از مسیر محافظت‌شده ارسال شود. اگر روی کوکی، [پرچم Secure](../06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.md) تنظیم نشده باشد، برنامه اجازه دارد آن را بدون رمزنگاری بفرستد. در نمونهٔ زیر، کوکی بدون پرچم Secure تنظیم شده و کل فرایند ورود روی HTTP انجام می‌شود، نه HTTPS.

```http
https://secure.example.com/login

POST /login HTTP/1.1
Host: secure.example.com
[...]
Referer: https://secure.example.com/
Content-Type: application/x-www-form-urlencoded
Content-Length: 188

HTTP/1.1 302 Found
Date: Tue, 03 Dec 2013 21:18:55 GMT
Server: Apache
Set-Cookie: JSESSIONID=BD99F321233AF69593EDF52B123B5BDA; expires=Fri, 01-Jan-2014 00:00:00 GMT; path=/; domain=example.com; httponly
Location: private/
Content-Length: 0
Content-Type: text/html
```

```http
http://example.com/private

GET /private HTTP/1.1
Host: example.com
[...]
Referer: https://secure.example.com/login
Cookie: JSESSIONID=BD99F321233AF69593EDF52B123B5BDA;

HTTP/1.1 200 OK
Content-Type: text/html;charset=UTF-8
Content-Length: 730
Date: Tue, 25 Dec 2013 00:00:00 GMT
```

### مثال 4: جست‌وجوی اطلاعات حساس مثل رمز عبور در کد منبع یا لاگ‌ها

برای جست‌وجوی اطلاعات حساس از یکی از روش‌های زیر استفاده کنید.

بررسی کنید آیا رمز عبور یا کلید رمزنگاری به‌صورت ثابت در کد منبع یا فایل‌های پیکربندی نوشته شده است یا نه.

`grep -r –E "Pass | password | pwd |user | guest| admin | encry | key | decrypt | sharekey " ./PathToSearch/`

بررسی کنید آیا لاگ‌ها یا کد منبع شامل شماره تلفن، نشانی ایمیل، شناسه یا هر نوع دیگری از PII هستند یا نه. بسته به قالب PII، عبارت منظم را تغییر دهید.

`grep -r " {2\}[0-9]\{6\} "  ./PathToSearch/`

## ابزارها

- [curl](https://curl.haxx.se/)
- [grep](http://man7.org/linux/man-pages/man1/egrep.1.html)
- [Identity Finder](https://download.cnet.com/Identity-Finder-Free-Edition/3000-2144_4-10906766.html)
- [Wireshark](https://www.wireshark.org/)
- [TCPDUMP](https://www.tcpdump.org/)
