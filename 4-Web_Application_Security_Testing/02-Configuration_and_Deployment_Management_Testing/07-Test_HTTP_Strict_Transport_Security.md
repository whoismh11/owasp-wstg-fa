# آزمایش امنیت انتقال سخت‌گیرانه HTTP

*Test HTTP Strict Transport Security*

|شناسه          |
|------------|
|WSTG-CONF-07|

## خلاصه

ویژگی HTTP Strict Transport Security (HSTS) به برنامه وب اجازه می‌دهد با فرستادن یک هدر پاسخ ویژه به مرورگر بگوید هرگز نباید با HTTP رمزنگاری‌نشده به سرورهای دامنه مشخص‌شده وصل شود. در عوض، باید همه درخواست‌های اتصال برای دسترسی به سایت را خودکار از طریق HTTPS برقرار کند. این ویژگی همچنین جلوی نادیده‌گرفتن خطاهای گواهی توسط کاربران را می‌گیرد.

چون این تدبیر امنیتی مهم است، باید بررسی کنید که سایت از این هدر HTTP استفاده می‌کند یا نه تا مطمئن شوید همه داده‌ها بین مرورگر و سرور به‌صورت رمزنگاری‌شده جابه‌جا می‌شوند.

هدر امنیت انتقال سخت‌گیرانه HTTP از دو دستورالعمل استفاده می‌کند:

- `max-age`: مدت‌زمان (برحسب ثانیه) را مشخص می‌کند که مرورگر باید در آن مدت همه درخواست‌های HTTP را خودکار به HTTPS تبدیل کند.
- `includeSubDomains`: مشخص می‌کند همه زیردامنه‌های مرتبط باید از HTTPS استفاده کنند.
- `preload` (غیررسمی): مشخص می‌کند دامنه در فهرست(های) preload قرار دارد و مرورگرها هرگز نباید بدون HTTPS به آن وصل شوند.
  - همه مرورگرهای اصلی از آن پشتیبانی می‌کنند، اما هنوز بخش رسمی مشخصات نیست. (برای اطلاعات بیشتر به [hstspreload.org](https://hstspreload.org/) مراجعه کنید.)

در ادامه نمونه‌ای از پیاده‌سازی هدر HSTS آمده است:

`Strict-Transport-Security: max-age=31536000; includeSubDomains`

بررسی کنید برنامه‌های وب از این هدر استفاده می‌کنند یا نه، تا مشخص شود آیا مشکلات امنیتی زیر ممکن است رخ دهد یا نه:

- مهاجمان ترافیک شبکه را شنود (sniffing) می‌کنند و به اطلاعات منتقل‌شده از کانال رمزنگاری‌نشده دست پیدا می‌کنند.
- مهاجمان با بهره‌گیری از حمله مرد میانی، از پذیرفته‌شدن گواهی‌هایی که مورد اعتماد نیستند سوءاستفاده می‌کنند.
- کاربری که اشتباهی در مرورگر آدرسی را با HTTP به‌جای HTTPS وارد می‌کند، یا کاربری که روی پیوندی در برنامه وب کلیک می‌کند که اشتباهی پروتکل HTTP را نشان می‌دهد.

## اهداف آزمایش

- هدر HSTS را بررسی کنید و از اعتبار آن مطمئن شوید.

## چگونه آزمایش کنیم

می‌توانید وجود هدر HSTS را با بررسی پاسخ سرور از طریق یک پروکسی واسط (intercepting proxy) یا با curl تأیید کنید؛ مثلاً این‌طور:

```bash
$ curl -s -D- https://owasp.org | grep -i strict
Strict-Transport-Security: max-age=31536000
```

## منابع

- [OWASP HTTP Strict Transport Security](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html)
- [OWASP Appsec Tutorial Series - Episode 4: Strict Transport Security](https://www.youtube.com/watch?v=zEV3HOuM_Vw)
- [HSTS Specification](https://tools.ietf.org/html/rfc6797)
- [Enable HTTP Strict Transport Security In Apache](https://https.cio.gov/hsts/)
- [Enable HTTP Strict Transport Security In Nginx](https://www.nginx.com/blog/http-strict-transport-security-hsts-and-nginx/)
