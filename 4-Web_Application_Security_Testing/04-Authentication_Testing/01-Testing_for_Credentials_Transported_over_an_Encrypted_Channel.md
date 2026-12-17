# آزمایش انتقال اعتبارنامه‌ها از کانال رمزنگاری‌شده

*Testing for Credentials Transported over an Encrypted Channel*

|شناسه          |
|------------|
|WSTG-ATHN-01|

## خلاصه

آزمایش انتقال اعتبارنامه بررسی می‌کند که آیا برنامه وب داده‌های احراز هویت را هنگام انتقال رمزنگاری می‌کند یا نه. این رمزنگاری مانع می‌شود مهاجمان با [شنود ترافیک شبکه](https://owasp.org/www-community/attacks/Man-in-the-middle_attack) حساب‌ها را تصاحب کنند. برنامه‌های وب برای رمزنگاری اطلاعات در مسیر ارتباط — چه از کاربر به سرور و چه از سرور به کاربر — از [HTTPS](https://tools.ietf.org/html/rfc2818) استفاده می‌کنند. کاربر ممکن است در تعامل‌های زیر داده‌های احراز هویت را بفرستد یا دریافت کند:

- کاربر برای ورود، یک اعتبارنامه می‌فرستد.
- سرور در پاسخ به ورود موفق، یک [توکن نشست](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#session-id-properties) ارسال می‌کند.
- کاربر احراز هویت‌شده برای درخواست اطلاعات حساس از سایت، یک توکن نشست می‌فرستد.
- اگر کاربر [رمز عبور خود را فراموش کرده باشد](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)، توکنی برای سایت می‌فرستد.

اگر هر یک از این اعتبارنامه‌ها هنگام انتقال رمزنگاری نشوند، مهاجمِ مجهز به ابزار شنود شبکه می‌تواند آن‌ها را ببیند و احتمالاً برای سرقت حساب کاربر به کار ببرد. مهاجم می‌تواند ترافیک را مستقیماً با [Wireshark](https://www.wireshark.org) یا ابزار مشابه شنود کند، یا پروکسی‌ای راه بیندازد تا درخواست‌های HTTP را ضبط کند. برای جلوگیری از این کار، داده حساس باید هنگام انتقال رمزنگاری شود.

اما رمزنگاری‌شده بودن ترافیک لزوماً به معنای ایمن بودن کامل آن نیست؛ امنیت به الگوریتم رمزنگاری مورد استفاده و استحکام کلیدهایی هم بستگی دارد که برنامه به کار می‌برد. برای بررسی کافی بودن الگوریتم رمزنگاری، به [آزمایش امنیت ضعیف لایه انتقال](../09-Testing_for_Weak_Cryptography/01-Testing_for_Weak_Transport_Layer_Security.md) مراجعه کنید.

## اهداف آزمایش

- آزمایش کنید آیا جایی در سایت هست که کاربر یا سرور مجبور شوند اعتبارنامه را بدون رمزنگاری ردوبدل کنند.

## روش انجام آزمایش

برای آزمایش انتقال اعتبارنامه، ترافیک میان کاربر و سرور برنامه‌ای را که به اعتبارنامه نیاز دارد ضبط کنید و اعتبارنامه‌هایی را بررسی کنید که هنگام ورود و هنگام استفاده از برنامه با نشست معتبر منتقل می‌شوند. برای آماده‌سازی آزمایش:

1. ابزاری را برای ضبط ترافیک راه‌اندازی و اجرا کنید، مانند یکی از موارد زیر:
   - [ابزارهای توسعه‌دهنده](https://developer.mozilla.org/en-US/docs/Tools) مرورگر وب
   - یک پروکسی، از جمله [OWASP ZAP](https://owasp.org/www-project-zap/)
2. هر ویژگی یا افزونه‌ای را که باعث می‌شود مرورگر HTTPS را ترجیح دهد غیرفعال کنید. برخی مرورگرها یا افزونه‌ها، مانند [HTTPS Everywhere](https://www.eff.org/https-everywhere)، با تغییر مسیر درخواست‌های HTTP به HTTPS، [مرور اجباری](https://owasp.org/www-community/attacks/Forced_browsing) را خنثی می‌کنند.

در ترافیک ضبط‌شده، به دنبال داده‌های حساسی از جمله موارد زیر بگردید:

- عبارت‌های عبور یا رمزهای عبور، معمولاً داخل یک [بدنه پیام](https://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html)
- توکن‌ها، معمولاً داخل [کوکی‌ها](https://tools.ietf.org/html/rfc6265#section-4.2)
- کدهای بازنشانی حساب یا رمز عبور

برای هر پیام حاوی این داده‌های حساس، بررسی کنید ردوبدل‌شدن آن با HTTPS انجام شده باشد، نه HTTP. نمونه‌های زیر ترافیک ضبط‌شده‌ای را نشان می‌دهند که قبولی یا مردودی آزمایش را مشخص می‌کند؛ برنامه وب روی سروری به نام `www.example.org` قرار دارد.

### ورود

نشانی صفحه ورود را پیدا کنید و سعی کنید پروتکل آن را به HTTP تغییر دهید؛ برای مثال، نشانی‌ای که برای مرور اجباری استفاده می‌کنید می‌تواند چنین باشد: `http://www.example.org/login`.

اگر صفحه ورود معمولاً با HTTPS باز می‌شود، حرف «S» را حذف کنید و ببینید آیا صفحه با HTTP هم بارگذاری می‌شود یا نه.

با یک حساب معتبر وارد شوید و هم‌زمان سعی کنید برنامه را مجبور کنید از HTTP رمزنگاری‌نشده استفاده کند. اگر آزمایش قبول باشد، درخواست ورود باید با HTTPS انجام شده باشد:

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

- در این ورود، چون نشانی درخواست HTTPS است، اعتبارنامه‌ها رمزنگاری شده‌اند.
- اگر سرور کوکی حاوی توکن نشست را برگرداند، آن کوکی باید ویژگی [`Secure`](https://owasp.org/www-community/controls/SecureFlag) را هم داشته باشد تا کاربر بعداً مجبور نشود کوکی را از کانال رمزنگاری‌نشده بفرستد. دنبال کلمه کلیدی `Secure` در هدر پاسخ بگردید.

آزمایش مردود است اگر هنگام ورود، اعتبارنامه‌ای از طریق HTTP منتقل شود؛ مانند مثال زیر:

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

- نشانی درخواست `http://` است و `j_username` و `j_password` را به‌صورت متن ساده (plaintext) در داده‌های POST در معرض خطر قرار می‌دهد.
- در اینجا آزمایش از قبل نشان می‌دهد که داده‌های POST همه اعتبارنامه‌ها را در معرض خطر قرار داده‌اند؛ پس بررسی هدرهای پاسخ — که احتمالاً توکن نشست یا کوکی را هم در معرض خطر قرار می‌دهند — فایده‌ای ندارد.

### ایجاد حساب

برای آزمایش اینکه ایجاد حساب بدون رمزنگاری انجام می‌شود یا نه، با مرور اجباری صفحه ایجاد حساب را با HTTP باز کنید و یک حساب بسازید؛ برای مثال: `http://www.example.org/securityRealm/createAccount`

اگر حتی پس از مرور اجباری هم درخواست ساخت حساب جدید با HTTPS ارسال شود، آزمایش قبول است:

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

- همان‌طور که در ورود هم دیدیم، بیشتر برنامه‌های وب پس از ایجاد موفق حساب، خودکار یک توکن نشست می‌دهند. اگر هدر `Set-Cookie:` وجود دارد، بررسی کنید ویژگی `Secure;` را هم داشته باشد.

اگر درخواست ساخت حساب جدید با HTTP رمزنگاری‌نشده ارسال شود، آزمایش مردود است:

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

- این فرم ساخت کاربر Jenkins همه جزئیات کاربر جدید — نام، نام کامل و رمز عبور — را در داده‌های POST به صفحه ایجاد حسابِ HTTP فرستاد و در معرض خطر قرار داد.

### بازنشانی رمز عبور، تغییر رمز عبور یا سایر دست‌کاری‌های حساب

همانند ورود و ایجاد حساب، اگر برنامه قابلیتی دارد که کاربر با آن حسابی را تغییر دهد یا با اعتبارنامه‌ها سرویس دیگری را فراخوانی کند، بررسی کنید همه تعامل‌ها با HTTPS انجام شوند. این تعامل‌ها عبارت‌اند از:

- فرم‌هایی برای مدیریت رمز عبور فراموش‌شده یا اعتبارنامه‌ای دیگر.
- فرم‌هایی برای ویرایش اعتبارنامه‌ها.
- فرم‌هایی که کاربر را ملزم می‌کنند نزد ارائه‌دهنده دیگری احراز هویت کند؛ برای مثال هنگام پردازش پرداخت.

### دسترسی به منابع در حالت ورود

پس از ورود، همه قابلیت‌های برنامه را آزمایش کنید؛ حتی قابلیت‌های عمومی را که لزوماً برای استفاده از آن‌ها نیازی به ورود نیست. سپس نسخه HTTP سایت را با مرور اجباری باز کنید و ببینید آیا کاربر اعتبارنامه‌ای را ناخواسته فاش می‌کند یا نه.

اگر همه تعامل‌ها توکن نشست را با HTTPS بفرستند، آزمایش قبول است؛ مانند نمونه زیر:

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

- توکن نشست داخل کوکی رمزنگاری شده است، چون نشانی درخواست HTTPS است.

اگر مرورگر در هر بخش سایت توکن نشست را با HTTP بفرستد — حتی اگر برای آشکار شدن این مشکل به مرور اجباری نیاز باشد — آزمایش مردود است:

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

- درخواست GET توکن نشست `JSESSIONID` را — از مرورگر به سرور — در نشانی `http://www.example.org/` در معرض خطر قرار داد.

## اصلاح

برای کل سایت از HTTPS استفاده کنید، [HSTS](https://tools.ietf.org/html/rfc6797) را پیاده‌سازی کنید و هر درخواست HTTP را به HTTPS تغییر مسیر دهید. وقتی همه قابلیت‌های سایت با HTTPS کار کنند، این مزایا را به دست می‌آورید:

- مهاجم نمی‌تواند تعامل‌ها با وب‌سرور را تغییر دهد؛ از جمله نمی‌تواند از طریق [روتر به خطر افتاده](https://www.trendmicro.com/vinfo/us/security/news/cybercrime-and-digital-threats/over-200-000-mikrotik-routers-compromised-in-cryptojacking-campaign) بدافزار JavaScript قرار دهد.
- به‌دلیل هشدار ناامن بودن سایت، مشتریان را از دست نمی‌دهید. مرورگرهای جدید [سایت‌های HTTP را ناامن نشان می‌دهند](https://www.blog.google/products/chrome/milestone-chrome-security-marking-http-not-secure/).
- استفاده از HTTPS نوشتن بعضی برنامه‌ها را آسان‌تر می‌کند. برای مثال، APIهای Android برای اتصال به هر چیزی از طریق HTTP به [override](https://developer.android.com/training/articles/security-config#CleartextTrafficPermitted) نیاز دارند.

اگر تغییر کل سایت به HTTPS دشوار است، اول HTTPS را برای عملیات حساس به کار ببرید. در میان‌مدت، برای تبدیل کل برنامه به HTTPS برنامه‌ریزی کنید تا به‌دلیل به خطر افتادن یا هشدارهای ناامن بودن HTTP مشتری از دست ندهید. اگر سازمان از قبل برای HTTPS گواهی نخریده است، [Let's Encrypt](https://letsencrypt.org) یا مراجع صدور گواهی رایگان دیگری را روی سرور در نظر بگیرید.
