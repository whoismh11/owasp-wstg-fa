# آزمایش انتقال اعتبارنامه‌ها از کانال رمزنگاری‌شده

*Testing for Credentials Transported over an Encrypted Channel*

|شناسه          |
|------------|
|WSTG-ATHN-01|

## خلاصه

آزمایش انتقال اعتبارنامه بررسی می‌کند که برنامه‌های وب از داده‌های احراز هویت در حین انتقال رمزنگاری می‌کنند یا خیر. این رمزنگاری مانع از آن می‌شود که مهاجمان با [شنود ترافیک شبکه](https://owasp.org/www-community/attacks/Man-in-the-middle_attack) حساب‌ها را تصاحب کنند. برنامه‌های وب از [HTTPS](https://tools.ietf.org/html/rfc2818) برای رمزنگاری اطلاعات در مسیر ارتباط کاربر به سرور و سرور به کاربر استفاده می‌کنند. کاربر می‌تواند در تعامل‌های زیر داده‌های احراز هویت را ارسال یا دریافت کند:

- کاربر برای درخواست ورود، یک اعتبارنامه ارسال می‌کند.
- سرور در پاسخ به ورود موفق، یک [توکن نشست](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#session-id-properties) ارسال می‌کند.
- کاربر احراز هویت‌شده برای درخواست اطلاعات حساس از وب‌سایت، یک توکن نشست ارسال می‌کند.
- اگر کاربر [رمز عبور خود را فراموش کرده باشد](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)، یک توکن به وب‌سایت ارسال می‌کند.

رمزنگاری نکردن هر یک از این اعتبارنامه‌ها در حین انتقال می‌تواند به مهاجمان دارای ابزارهای شنود شبکه اجازه دهد اعتبارنامه‌ها را ببینند و احتمالاً از آن‌ها برای سرقت حساب کاربر استفاده کنند. مهاجم می‌تواند ترافیک را مستقیماً با [Wireshark](https://www.wireshark.org) یا ابزارهای مشابه شنود کند، یا می‌تواند یک پروکسی راه‌اندازی کند تا درخواست‌های HTTP را ضبط کند. برای جلوگیری از این کار، داده‌های حساس باید در حین انتقال رمزنگاری شوند.

این واقعیت که ترافیک رمزنگاری‌شده است لزوماً به معنای کاملاً ایمن بودن آن نیست. امنیت همچنین به الگوریتم رمزنگاری مورد استفاده و استحکام کلیدهایی که برنامه به کار می‌برد بستگی دارد. برای بررسی کافی بودن الگوریتم رمزنگاری، به [آزمایش امنیت ضعیف لایه انتقال](../09-Testing_for_Weak_Cryptography/01-Testing_for_Weak_Transport_Layer_Security.md) مراجعه کنید.

## اهداف آزمایش

- ارزیابی کنید که آیا هیچ مورد استفاده‌ای از وب‌سایت یا برنامه باعث می‌شود سرور یا کاربر اعتبارنامه‌ها را بدون رمزنگاری مبادله کنند یا خیر.

## روش انجام آزمایش

برای آزمایش انتقال اعتبارنامه، ترافیک بین کاربر و سرور برنامه وب که به اعتبارنامه نیاز دارد را ضبط کنید. اعتبارنامه‌های منتقل‌شده در حین ورود و هنگام استفاده از برنامه با یک نشست معتبر را بررسی کنید. برای آماده‌سازی آزمایش:

1. ابزاری را برای ضبط ترافیک راه‌اندازی و اجرا کنید، مانند یکی از موارد زیر:
   - [ابزارهای توسعه‌دهنده](https://developer.mozilla.org/en-US/docs/Tools) مرورگر وب
   - یک پروکسی، از جمله [OWASP ZAP](https://owasp.org/www-project-zap/)
2. هر ویژگی یا افزونه‌ای را که باعث می‌شود مرورگر وب HTTPS را ترجیح دهد غیرفعال کنید. برخی مرورگرها یا افزونه‌ها، مانند [HTTPS Everywhere](https://www.eff.org/https-everywhere)، با تغییر مسیر درخواست‌های HTTP به HTTPS با [مرور اجباری](https://owasp.org/www-community/attacks/Forced_browsing) مبارزه می‌کنند.

در ترافیک ضبط‌شده، به دنبال داده‌های حساسی از جمله موارد زیر بگردید:

- عبارت‌های عبور یا رمزهای عبور، معمولاً داخل یک [بدنه پیام](https://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html)
- توکن‌ها، معمولاً داخل [کوکی‌ها](https://tools.ietf.org/html/rfc6265#section-4.2)
- کدهای بازنشانی حساب یا رمز عبور

برای هر پیامی که حاوی این داده‌های حساس است، بررسی کنید که مبادله با استفاده از HTTPS (و نه HTTP) انجام شده باشد. مثال‌های زیر داده‌های ضبط‌شده‌ای را نشان می‌دهند که قبولی یا مردودی آزمایش را مشخص می‌کنند؛ برنامه وب روی سروری به نام `www.example.org` قرار دارد.

### ورود

نشانی صفحه ورود را پیدا کنید و تلاش کنید پروتکل را به HTTP تغییر دهید. برای مثال، نشانی اینترنتی (URL) مرور اجباری می‌تواند به شکل زیر باشد: `http://www.example.org/login`.

اگر صفحه ورود معمولاً با HTTPS باز می‌شود، تلاش کنید حرف «S» را حذف کنید تا ببینید آیا صفحه ورود با HTTP بارگذاری می‌شود یا خیر.

با استفاده از یک حساب معتبر و در تلاش برای اجبار به استفاده از HTTP رمزنگاری‌نشده وارد شوید. در یک آزمایش قبول، درخواست ورود باید HTTPS باشد:

```http
Request URL: https://www.example.org/j_acegi_security_check
Request method: POST
...
Response headers:
HTTP/1.1 302 Found
Server: nginx/1.19.2
Date: Tue, 29 Sep 2020 00:59:04 GMT
Transfer-Encoding: chunked
Connection: keep-alive
X-Content-Type-Options: nosniff
Expires: Thu, 01 Jan 1970 00:00:00 GMT
Set-Cookie: JSESSIONID.a7731d09=node01ai3by8hip0g71kh3ced41pmqf4.node0; Path=/; Secure; HttpOnly
ACEGI_SECURITY_HASHED_REMEMBER_ME_COOKIE=dXNlcmFiYzoxNjAyNTUwNzQ0NDU3OjFmNDlmYTZhOGI1YTZkYTYxNDIwYWVmNmM0OTI1OGFhODA3Y2ZmMjg4MDM3YjcwODdmN2I2NjMwOWIyMDU3NTc=; Path=/; Expires=Tue, 13-Oct-2020 00:59:04 GMT; Max-Age=1209600; Secure; HttpOnly
Location: https://www.example.org/
...
POST data:
j_username=userabc
j_password=My-Protected-Password-452
from=/
Submit=Sign in
```

- در این ورود، اعتبارنامه‌ها به‌دلیل نشانی اینترنتی درخواست HTTPS رمزنگاری‌شده‌اند.
- اگر سرور اطلاعات کوکی یک توکن نشست را برگرداند، کوکی باید ویژگی [`Secure`](https://owasp.org/www-community/controls/SecureFlag) را نیز داشته باشد تا کاربر بعداً کوکی را از کانال‌های رمزنگاری‌نشده در معرض خطر قرار ندهد. به دنبال کلمه کلیدی `Secure` در هدر پاسخ بگردید.

آزمایش مردود می‌شود اگر هر ورودی، اعتبارنامه‌ای را از طریق HTTP منتقل کند؛ مشابه مثال زیر:

```http
Request URL: http://www.example.org/j_acegi_security_check
Request method: POST
...
POST data:
j_username=userabc
j_password=My-Protected-Password-452
from=/
Submit=Sign in
```

در این مثال آزمایش مردود:

- نشانی دریافت `http://` است و مقادیر متن ساده (plaintext) یعنی `j_username` و `j_password` را از طریق داده‌های POST در معرض خطر قرار می‌دهد.
- در این مورد، چون آزمایش از قبل نشان می‌دهد داده‌های POST همه اعتبارنامه‌ها را در معرض خطر قرار داده‌اند، بررسی هدرهای پاسخ (که احتمالاً یک توکن نشست یا کوکی را نیز در معرض خطر قرار می‌دهند) فایده‌ای ندارد.

### ایجاد حساب

برای آزمایش ایجاد حساب بدون رمزنگاری، تلاش کنید با مرور اجباری به نسخه HTTP صفحه ایجاد حساب بروید و یک حساب بسازید؛ برای مثال: `http://www.example.org/securityRealm/createAccount`

آزمایش قبول می‌شود اگر حتی پس از مرور اجباری، کاربر همچنان درخواست حساب جدید را از طریق HTTPS ارسال کند:

```http
Request URL: https://www.example.org/securityRealm/createAccount
Request method: POST
...
Response headers:
HTTP/1.1 200 OK
Server: nginx/1.19.2
Date: Tue, 29 Sep 2020 01:11:50 GMT
Content-Type: text/html;charset=utf-8
Content-Length: 3139
Connection: keep-alive
X-Content-Type-Options: nosniff
Set-Cookie: JSESSIONID.a7731d09=node011yew1ltrsh1x1k3m6g6b44tip8.node0; Path=/; Secure; HttpOnly
Expires: 0
Cache-Control: no-cache,no-store,must-revalidate
X-Hudson-Theme: default
Referrer-Policy: same-origin
Cross-Origin-Opener-Policy: same-origin
X-Hudson: 1.395
X-Jenkins: 2.257
X-Jenkins-Session: 4551da08
X-Hudson-CLI-Port: 50000
X-Jenkins-CLI-Port: 50000
X-Jenkins-CLI2-Port: 50000
X-Frame-Options: sameorigin
Content-Encoding: gzip
X-Instance-Identity: MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA3344ru7RK0jgdpKs3cfrBy2tteYI1laGpbP4fr5zOx2b/1OEvbVioU5UbtfIUHruD9N7jBG+KG4pcWfUiXdLp2skrBYsXBfiwUDA8Wam3wSbJWTmPfSRiIu4dsfIedj0bYX5zJSa6QPLxYolaKtBP4vEnP6lBFqW2vMuzaN6QGReAxM4NKWTijFtpxjchyLQ2o+K5mSEJQIWDIqhv1sKxdM9zkb6pW/rI1deJJMSih66les5kXgbH2fnO7Fz6di88jT1tAHoaXWkPM9X0EbklkHPT9b7RVXziOURXVIPUTU5u+LYGkNavEb+bdPmsD94elD/cf5ZqdGNoOAE5AYS0QIDAQAB
...
POST data:
username=user456
fullname=User 456
password1=My-Protected-Password-808
password2=My-Protected-Password-808
Submit=Create account
Jenkins-Crumb=58e6f084fd29ea4fe570c31f1d89436a0578ef4d282c1bbe03ffac0e8ad8efd6
```

- مشابه ورود، بیشتر برنامه‌های وب هنگام ایجاد موفق حساب به‌طور خودکار یک توکن نشست ارائه می‌دهند. اگر `Set-Cookie:` وجود دارد، بررسی کنید که ویژگی `Secure;` نیز داشته باشد.

آزمایش مردود می‌شود اگر کاربر درخواست حساب جدید را با HTTP رمزنگاری‌نشده ارسال کند:

```http
Request URL: http://www.example.org/securityRealm/createAccount
Request method: POST
...
POST data:
username=user456
fullname=User 456
password1=My-Protected-Password-808
password2=My-Protected-Password-808
Submit=Create account
Jenkins-Crumb=8c96276321420cdbe032c6de141ef556cab03d91b25ba60be8fd3d034549cdd3
```

- این فرم ساخت کاربر Jenkins همه جزئیات کاربر جدید (نام، نام کامل و رمز عبور) را در داده‌های POST به صفحه ایجاد حساب HTTP در معرض خطر قرار داد.

### بازنشانی رمز عبور، تغییر رمز عبور یا سایر دست‌کاری‌های حساب

مشابه ورود و ایجاد حساب، اگر برنامه وب ویژگی‌هایی داشته باشد که به کاربر اجازه دهد حسابی را تغییر دهد یا سرویس دیگری را با اعتبارنامه‌ها فراخوانی کند، بررسی کنید که همه آن تعامل‌ها HTTPS باشند. تعامل‌هایی که باید آزمایش شوند عبارت‌اند از:

- فرم‌هایی که به کاربران اجازه می‌دهند رمز عبور فراموش‌شده یا اعتبارنامه دیگری را مدیریت کنند.
- فرم‌هایی که به کاربران اجازه می‌دهند اعتبارنامه‌ها را ویرایش کنند.
- فرم‌هایی که کاربر را ملزم می‌کنند با یک ارائه‌دهنده دیگر احراز هویت کند (برای مثال پردازش پرداخت).

### دسترسی به منابع در حالت ورود

پس از ورود، به همه ویژگی‌های برنامه دسترسی پیدا کنید، از جمله ویژگی‌های عمومی که لزوماً برای دسترسی به ورود نیاز ندارند. برای اینکه ببینید آیا کاربر اعتبارنامه‌ها را نشت می‌دهد یا خیر، به نسخه HTTP وب‌سایت مرور اجباری کنید.

آزمایش قبول می‌شود اگر همه تعامل‌ها توکن نشست را از طریق HTTPS ارسال کنند؛ مشابه مثال زیر:

```http
Request URL:http://www.example.org/
Request method:GET
...
Request headers:
GET / HTTP/1.1
Host: www.example.org
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:78.0) Gecko/20100101 Firefox/78.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
DNT: 1
Connection: keep-alive
Cookie: JSESSIONID.a7731d09=node01ai3by8hip0g71kh3ced41pmqf4.node0; ACEGI_SECURITY_HASHED_REMEMBER_ME_COOKIE=dXNlcmFiYzoxNjAyNTUwNzQ0NDU3OjFmNDlmYTZhOGI1YTZkYTYxNDIwYWVmNmM0OTI1OGFhODA3Y2ZmMjg4MDM3YjcwODdmN2I2NjMwOWIyMDU3NTc=; screenResolution=1920x1200
Upgrade-Insecure-Requests: 1
```

- توکن نشست موجود در کوکی رمزنگاری‌شده است، چون نشانی اینترنتی درخواست HTTPS است.

آزمایش مردود می‌شود اگر مرورگر در هر بخشی از وب‌سایت، توکن نشست را از طریق HTTP ارسال کند، حتی اگر برای فعال‌کردن این حالت به مرور اجباری نیاز باشد:

```http
Request URL:http://www.example.org/
Request method:GET
...
Request headers:
GET / HTTP/1.1
Host: www.example.org
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:68.0) Gecko/20100101 Firefox/68.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Connection: keep-alive
Cookie: language=en; welcomebanner_status=dismiss; cookieconsent_status=dismiss; screenResolution=1920x1200; JSESSIONID.c1e7b45b=node01warjbpki6icgxkn0arjbivo84.node0
Upgrade-Insecure-Requests: 1
```

- درخواست GET توکن نشست `JSESSIONID` (از مرورگر به سرور) را در نشانی اینترنتی درخواست `http://www.example.org/` در معرض خطر قرار داد.

## اصلاح

برای کل وب‌سایت از HTTPS استفاده کنید. [HSTS](https://tools.ietf.org/html/rfc6797) را پیاده‌سازی کنید و هر HTTP را به HTTPS تغییر مسیر دهید. وب‌سایت با استفاده از HTTPS برای همه ویژگی‌هایش از مزایای زیر بهره‌مند می‌شود:

- از تغییر تعامل‌ها با وب‌سرور توسط مهاجمان جلوگیری می‌کند (از جمله قرار دادن بدافزار JavaScript از طریق یک [روتر به خطر افتاده](https://www.trendmicro.com/vinfo/us/security/news/cybercrime-and-digital-threats/over-200-000-mikrotik-routers-compromised-in-cryptojacking-campaign)).
- از دست دادن مشتریان به‌دلیل هشدارهای ناامن بودن سایت جلوگیری می‌کند. مرورگرهای جدید [وب‌سایت‌های مبتنی بر HTTP را ناامن نشان می‌دهند](https://www.blog.google/products/chrome/milestone-chrome-security-marking-http-not-secure/).
- نوشتن برخی برنامه‌ها را آسان‌تر می‌کند. برای مثال، APIهای Android برای اتصال به هر چیزی از طریق HTTP به [override](https://developer.android.com/training/articles/security-config#CleartextTrafficPermitted) نیاز دارند.

اگر تغییر به HTTPS دشوار است، در اولویت نخست HTTPS را برای عملیات حساس به کار ببرید. در میان‌مدت، برنامه‌ریزی کنید که کل برنامه را به HTTPS تبدیل کنید تا مشتریان به‌دلیل به خطر افتادن یا هشدارهای ناامن بودن HTTP از دست نروند. اگر سازمان از قبل برای HTTPS گواهی‌نامه خریداری نمی‌کند، به [Let's Encrypt](https://letsencrypt.org) یا سایر مراجع گواهی رایگان روی سرور فکر کنید.
