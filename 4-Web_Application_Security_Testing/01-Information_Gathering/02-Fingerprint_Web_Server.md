# انگشت‌نگاری وب‌سرور

*Fingerprint Web Server*

|شناسه|
|---|
|WSTG-INFO-02|

## خلاصه

انگشت‌نگاری وب‌سرور یعنی شناسایی نوع و نسخه وب‌سروری که هدف روی آن اجرا می‌شود. این کار اغلب بخشی از قابلیت ابزارهای آزمایش خودکار است، اما پژوهشگران باید سازوکار شناسایی نرم‌افزار توسط این ابزارها و دلیل مفیدبودنش را هم بدانند.

اگر دقیقاً بدانیم برنامه روی چه نوع وب‌سروری اجرا می‌شود، آزمایش‌کنندگان امنیتی راحت‌تر می‌توانند ببینند آیا برنامه در برابر حمله آسیب‌پذیر است یا نه. به‌ویژه سرورهایی که نسخه‌های قدیمی نرم‌افزار را بدون وصله‌های امنیتی به‌روز اجرا می‌کنند، ممکن است در معرض بهره‌برداری‌های شناخته‌شده خاص هر نسخه باشند.

## اهداف آزمایش

- نوع و نسخه وب‌سرور در حال اجرا را مشخص کنید تا بتوانید آسیب‌پذیری‌های شناخته‌شده آن را بیشتر بررسی کنید.

## چگونه آزمایش کنیم

برای انگشت‌نگاری وب‌سرور از تکنیک‌هایی مثل گرفتن بنر ([banner grabbing](https://en.wikipedia.org/wiki/Banner_grabbing))، گرفتن پاسخ با درخواست‌های بدشکل و استفاده از ابزارهای خودکار برای اسکن‌های جامع‌تر با ترکیبی از چند روش استفاده می‌شود. فرض مشترک همه این تکنیک‌ها یکی است: هر کدام تلاش می‌کنند پاسخ‌هایی از وب‌سرور بگیرند، آن‌ها را با پایگاه داده‌ای از پاسخ‌ها و رفتارهای شناخته‌شده مقایسه کنند و در نتیجه آن را با یک نوع سرور شناخته‌شده منطبق بدانند.

### گرفتن بنر (Banner Grabbing)

برای گرفتن بنر، یک درخواست HTTP به وب‌سرور می‌فرستیم و [هدر پاسخ](https://developer.mozilla.org/en-US/docs/Glossary/Response_header) آن را بررسی می‌کنیم. می‌توانید از ابزارهای مختلفی استفاده کنید؛ از جمله `telnet` برای درخواست‌های HTTP یا `openssl` برای درخواست‌های SSL.

برای نمونه، پاسخ یک سرور Apache به یک درخواست:

```text
HTTP/1.1 200 OK
Date: Thu, 05 Sep 2019 17:42:39 GMT
Server: Apache/2.4.41 (Unix)
Last-Modified: Thu, 05 Sep 2019 17:40:42 GMT
ETag: "75-591d1d21b6167"
Accept-Ranges: bytes
Content-Length: 117
Connection: close
Content-Type: text/html
...
```

پاسخ بعدی از nginx است:

```text
HTTP/1.1 200 OK
Server: nginx/1.17.3
Date: Thu, 05 Sep 2019 17:50:24 GMT
Content-Type: text/html
Content-Length: 117
Last-Modified: Thu, 05 Sep 2019 17:40:42 GMT
Connection: close
ETag: "5d71489a-75"
Accept-Ranges: bytes
...
```

پاسخ lighttpd چنین است:

```text
HTTP/1.0 200 OK
Content-Type: text/html
Accept-Ranges: bytes
ETag: "4192788355"
Last-Modified: Thu, 05 Sep 2019 17:40:42 GMT
Content-Length: 117
Connection: close
Date: Thu, 05 Sep 2019 17:57:57 GMT
Server: lighttpd/1.4.54
```

در این مثال‌ها نوع و نسخه سرور کاملاً مشخص است. با این حال، برنامه‌هایی که به امنیت اهمیت می‌دهند ممکن است با تغییر هدر پاسخ، اطلاعات سرورشان را پنهان کنند. برای نمونه، گزیده‌ای از پاسخ سایتی با هدر تغییرکرده:

```text
HTTP/1.1 200 OK
Server: Website.com
Date: Thu, 05 Sep 2019 17:57:06 GMT
Content-Type: text/html; charset=utf-8
Status: 200 OK
...
```

وقتی اطلاعات سرور پنهان شده باشد، آزمایش‌کنندگان ممکن است بر اساس ترتیب فیلدهای هدر، نوع سرور را حدس بزنند. در مثال Apache بالا، فیلدها به این ترتیب آمده‌اند:

- تاریخ (Date)
- سرور (Server)
- آخرین تغییر (Last-Modified)
- `ETag`
- محدوده‌های پذیرفته‌شده (Accept-Ranges)
- طول محتوا (Content-Length)
- ارتباط (Connection)
- نوع محتوا (Content-Type)

اما در هر دو مثال nginx و سرور با اطلاعات پنهان‌شده، فیلدهای مشترک به این ترتیب آمده‌اند:

- سرور (Server)
- تاریخ (Date)
- نوع محتوا (Content-Type)

آزمایش‌کنندگان می‌توانند از این سرنخ حدس بزنند سرور پنهان‌شده nginx است. با این حال، چون چند وب‌سرور مختلف ممکن است همین ترتیب فیلدها را داشته باشند و فیلدها را هم می‌توان تغییر داد یا حذف کرد، این روش قطعی نیست.

### ارسال درخواست‌های نادرست (Sending Malformed Requests)

وب‌سرورها را می‌توان از روی پاسخ‌های خطا و، اگر سفارشی نشده باشند، از روی صفحات خطای پیش‌فرض آن‌ها شناخت. یک راه برای واداشتن سرور به نمایش این صفحات، فرستادن درخواست‌های عمداً نادرست یا بدشکل است.

برای نمونه، پاسخ سرور Apache به درخواست با متد ناموجود `SANTA CLAUS`:

```xml
GET / SANTA CLAUS/1.1


HTTP/1.1 400 Bad Request
Date: Fri, 06 Sep 2019 19:21:01 GMT
Server: Apache/2.4.41 (Unix)
Content-Length: 226
Connection: close
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>400 Bad Request</title>
</head><body>
<h1>Bad Request</h1>
<p>Your browser sent a request that this server could not understand.<br />
</p>
</body></html>
```

پاسخ nginx به همان درخواست:

```xml
GET / SANTA CLAUS/1.1


<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx/1.17.3</center>
</body>
</html>
```

پاسخ lighttpd به همان درخواست:

```xml
GET / SANTA CLAUS/1.1


HTTP/1.0 400 Bad Request
Content-Type: text/html
Content-Length: 345
Connection: close
Date: Sun, 08 Sep 2019 21:56:17 GMT
Server: lighttpd/1.4.54

<?xml version="1.0" encoding="iso-8859-1"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
         "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
 <head>
  <title>400 Bad Request</title>
 </head>
 <body>
  <h1>400 Bad Request</h1>
 </body>
</html>
```

صفحات خطای پیش‌فرض بین انواع وب‌سرورها تفاوت‌های زیادی نشان می‌دهند؛ پس بررسی آن‌ها حتی وقتی فیلدهای هدر سرور پنهان شده‌اند، روش مؤثری برای انگشت‌نگاری است.

### استفاده از ابزارهای اسکن خودکار (Using Automated Scanning Tools)

پیش‌تر گفتیم انگشت‌نگاری وب‌سرور اغلب بخشی از قابلیت ابزارهای اسکن خودکار است. این ابزارها می‌توانند درخواست‌هایی شبیه نمونه‌های بالا و کاوش‌های اختصاصی دیگری برای سرور بفرستند. آن‌ها پاسخ‌های وب‌سرورها را می‌توانند بسیار سریع‌تر از آزمایش دستی با پایگاه داده بزرگی از پاسخ‌های شناخته‌شده مقایسه کنند و سرور را شناسایی کنند. به همین دلیل معمولاً نتایجشان دقیق‌تر است.

چند ابزار اسکن رایج که قابلیت انگشت‌نگاری وب‌سرور دارند:

- نت کرفت ([Netcraft](https://toolbar.netcraft.com/site_report))، ابزار آنلاینی که سایت‌ها را برای جمع‌آوری اطلاعات، از جمله مشخصات وب‌سرور، اسکن می‌کند.
- نیکتو ([Nikto](https://github.com/sullo/nikto))، ابزار اسکن خط‌فرمان متن‌باز است.
- اِن مپ ([Nmap](https://nmap.org/))، ابزار خط‌فرمان متن‌بازی است و رابط گرافیکی [Zenmap](https://nmap.org/zenmap/) را هم دارد.

## اصلاح

اطلاعات افشاشده سرور لزوماً به‌تنهایی آسیب‌پذیری نیست، اما به مهاجم کمک می‌کند از آسیب‌پذیری‌های دیگری که شاید وجود داشته باشند بهره‌برداری کند. این اطلاعات همچنین مهاجم را به سمت آسیب‌پذیری‌های خاص نسخه سرور می‌برد؛ آسیب‌پذیری‌هایی که می‌توان برای حمله به سرورهای وصله‌نشده از آن‌ها استفاده کرد. پس بهتر است اقدامات احتیاطی انجام شود، از جمله:

- پنهان‌کردن اطلاعات وب‌سرور در هدرها؛ برای نمونه با ماژول [mod_headers](https://httpd.apache.org/docs/current/mod/mod_headers.html) آپاچی.
- استفاده از سرور پراکسی معکوس امن‌سازی‌شده ([reverse proxy server](https://en.wikipedia.org/wiki/Proxy_server#Reverse_proxies)) برای ایجاد لایه امنیتی اضافه بین وب‌سرور و اینترنت.
- به‌روز نگه‌داشتن وب‌سرورها با آخرین نرم‌افزارها و وصله‌های امنیتی.
