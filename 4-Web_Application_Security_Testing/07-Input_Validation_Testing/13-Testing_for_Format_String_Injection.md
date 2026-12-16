# آزمایش تزریق رشته قالب

*Testing for Format String Injection*

|شناسه          |
|------------|
|WSTG-INPV-13|

## خلاصه

رشته قالب، یک توالی نویسه‌ای است که با null پایان می‌یابد و شامل مشخص‌کننده‌های تبدیل (conversion specifier) نیز هست که در زمان اجرا تفسیر یا تبدیل می‌شوند. اگر کد سمت سرور [ورودی کاربر را با یک رشته قالب الحاق کند (concatenate)](https://www.netsparker.com/blog/web-security/string-concatenation-format-string-vulnerabilities/)، مهاجم می‌تواند مشخص‌کننده‌های تبدیل اضافی را اضافه کند تا باعث خطای زمان اجرا، افشای اطلاعات یا سرریز بافر شود.

بدترین حالت برای آسیب‌پذیری‌های رشته قالب در زبان‌هایی رخ می‌دهد که آرگومان‌ها را بررسی نمی‌کنند و همچنین شامل یک مشخص‌کننده `%n` هستند که در حافظه می‌نویسد. این توابع، اگر توسط مهاجمِ تغییردهنده یک رشته قالب بهره‌برداری شوند، می‌توانند باعث [افشای اطلاعات و اجرای کد](https://www.veracode.com/security/format-string) شوند:

- C و C++ ‏[printf](https://en.cppreference.com/w/c/io/fprintf) و روش‌های مشابه fprintf، ‏sprintf، ‏snprintf
- Perl ‏[printf](https://perldoc.perl.org/functions/printf.html) و sprintf

این توابع رشته قالب نمی‌توانند در حافظه بنویسند، اما مهاجمان همچنان می‌توانند با تغییر رشته‌های قالب برای خروجی دادن مقادیری که توسعه‌دهندگان قصد ارسال آن‌ها را نداشتند، باعث افشای اطلاعات شوند:

- Python 2.6 و 2.7 ‏[str.format](https://docs.python.org/2/library/string.html) و Python 3 ‏unicode ‏[str.format](https://docs.python.org/3/library/stdtypes.html#str.format) را می‌توان با تزریق رشته‌هایی تغییر داد که می‌توانند به [متغیرهای دیگر](https://lucumr.pocoo.org/2016/12/29/careful-with-str-format/) در حافظه اشاره کنند.

توابع رشته قالب زیر اگر مهاجم مشخص‌کننده‌های تبدیل اضافه کند می‌توانند باعث خطاهای زمان اجرا شوند:

- Java ‏[String.format](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html#format%28java.util.Locale%2Cjava.lang.String%2Cjava.lang.Object...%29) و [PrintStream.format](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/io/PrintStream.html#format%2528java.util.Locale%252Cjava.lang.String%252Cjava.lang.Object...%2529)
- PHP ‏[printf](https://www.php.net/manual/es/function.printf.php)

الگوی کدی که باعث آسیب‌پذیری رشته قالب می‌شود، فراخوانی یک تابع قالب‌بندی رشته است که شامل ورودی کاربرِ پاک‌سازی‌نشده است. مثال زیر نشان می‌دهد که چگونه یک `printf` مربوط به اشکال‌زدایی می‌تواند یک برنامه را آسیب‌پذیر کند:

مثال به زبان C:

```c
char *userName = /* input from user controlled field */;

printf("DEBUG Current user: ");
// Vulnerable debugging code
printf(userName);
```

مثال به زبان Java:

```java
final String userName = /* input from user controlled field */;

System.out.printf("DEBUG Current user: ");
// Vulnerable code:
System.out.printf(userName);
```

در این مثال خاص، اگر مهاجم `userName` خود را طوری تنظیم کند که یک یا چند مشخص‌کننده تبدیل داشته باشد، رفتار نامطلوبی رخ خواهد داد. مثال C در صورتی که `userName` شامل `%p%p%p%p%p` باشد، [محتوای حافظه را چاپ می‌کند](https://www.defcon.org/images/defcon-18/dc-18-presentations/Haas/DEFCON-18-Haas-Adv-Format-String-Attacks.pdf) و اگر یک `%n` در رشته باشد، می‌تواند محتوای حافظه را خراب کند. در مثال Java، یک `username` که شامل هر مشخص‌کننده‌ای نیازمند ورودی باشد (از جمله `%x` یا `%s`) باعث کرش برنامه با `IllegalFormatException` می‌شود. اگرچه مثال‌ها همچنان در معرض مشکلات دیگری هستند، آسیب‌پذیری را می‌توان با آرگومان‌های printf به شکل `printf("DEBUG Current user: %s", userName)` برطرف کرد.

## اهداف آزمایش

- ارزیابی کنید که آیا تزریق مشخص‌کننده‌های تبدیل رشته قالب به فیلدهای تحت کنترل کاربر باعث رفتار نامطلوب برنامه می‌شود یا خیر.

## روش انجام آزمایش

آزمایش‌ها شامل تحلیل کد و تزریق مشخص‌کننده‌های تبدیل به‌عنوان ورودی کاربر به برنامه تحت آزمایش است.

### تحلیل ایستا

ابزارهای تحلیل ایستا می‌توانند آسیب‌پذیری‌های رشته قالب را در کد یا در باینری‌ها بیابند. مثال‌هایی از ابزارها:

- C و C++: ‏[Flawfinder](https://dwheeler.com/flawfinder/)
- Java: قاعده FindSecurityBugs با نام [FORMAT_STRING_MANIPULATION](https://find-sec-bugs.github.io/bugs.htm#FORMAT_STRING_MANIPULATION)
- PHP: تحلیل‌گر قالب‌بندی رشته در [phpsa](https://github.com/ovr/phpsa/blob/master/docs/05_Analyzers.md#function_string_formater)

### بازرسی دستی کد

تحلیل ایستا ممکن است موارد ظریف‌تری از جمله رشته‌های قالبی را که توسط کد پیچیده تولید می‌شوند از دست بدهد. برای جست‌وجوی دستی آسیب‌پذیری‌ها در یک پایگاه کد، آزمایش‌کننده می‌تواند همه فراخوانی‌هایی را در پایگاه کد بیابد که یک رشته قالب را می‌پذیرند و به عقب ردیابی کند تا مطمئن شود ورودی غیرقابل‌اعتماد نمی‌تواند رشته قالب را تغییر دهد.

### تزریق مشخص‌کننده تبدیل

آزمایش‌کنندگان می‌توانند در سطح آزمایش واحد یا آزمایش کامل سیستم، با ارسال مشخص‌کننده‌های تبدیل در هر ورودی رشته‌ای بررسی کنند. برنامه را با استفاده از همه مشخص‌کننده‌های تبدیل برای همه زبان‌هایی که سیستم تحت آزمایش استفاده می‌کند، [فاز (Fuzz)](https://owasp.org/www-community/Fuzzing) کنید. برای ورودی‌های ممکن، صفحه [حمله رشته قالب OWASP](https://owasp.org/www-community/attacks/Format_string_attack) را ببینید. اگر آزمایش ناموفق باشد، برنامه کرش می‌کند یا خروجی غیرمنتظره‌ای نمایش می‌دهد. اگر آزمایش موفق باشد، تلاش برای ارسال یک مشخص‌کننده تبدیل باید مسدود شود، یا رشته باید بدون مشکل، مانند هر ورودی معتبر دیگر، از سیستم عبور کند.

مثال‌های بخش‌های زیر URLای به این شکل دارند:

`https://vulnerable_host/userinfo?username=x`

- مقدار تحت کنترل کاربر، `x` است (برای پارامتر `username`).

#### تزریق دستی

آزمایش‌کنندگان می‌توانند با استفاده از یک مرورگر وب یا سایر ابزارهای اشکال‌زدایی API وب، یک آزمایش دستی انجام دهند. به برنامه وب یا سایت مرور کنید به‌گونه‌ای که پرس‌وجو (query) دارای مشخص‌کننده‌های تبدیل باشد. توجه داشته باشید که بیشتر مشخص‌کننده‌های تبدیل در صورت ارسال داخل یک URL نیازمند [رمزگذاری (encoding)](https://tools.ietf.org/html/rfc3986#section-2.1) هستند، زیرا نویسه‌های ویژه‌ای از جمله `%` و `{` را دربر می‌گیرند. این آزمایش می‌تواند با مرور URL زیر، رشته‌ای از مشخص‌کننده‌های `%s%s%s%n` را وارد کند:

`https://vulnerable_host/userinfo?username=%25s%25s%25s%25n`

اگر وب‌سایت آسیب‌پذیر باشد، مرورگر یا ابزار باید یک خطا دریافت کند که ممکن است شامل یک وقفه زمانی (timeout) یا کد بازگشتی 500 از HTTP باشد.

کد Java خطای زیر را برمی‌گرداند:

`java.util.MissingFormatArgumentException: Format specifier '%s'`

بسته به پیاده‌سازی C، فرایند ممکن است به‌طور کامل با `Segmentation Fault` کرش کند.

#### فازینگ با کمک ابزار

ابزارهای فازینگ از جمله [wfuzz](https://github.com/xmendez/wfuzz) می‌توانند آزمایش‌های تزریق را خودکار کنند. برای wfuzz، با یک فایل متنی (در این مثال fuzz.txt) که در هر خط یک ورودی دارد شروع کنید:

fuzz.txt:

```text
alice
%s%s%s%n
%p%p%p%p%p
{event.__init__.__globals__[CONFIG][SECRET_KEY]}
```

فایل `fuzz.txt` شامل موارد زیر است:

- یک ورودی معتبر `alice` برای بررسی اینکه برنامه می‌تواند یک ورودی عادی را پردازش کند
- دو رشته با مشخص‌کننده‌های تبدیل شبیه C
- یک مشخص‌کننده تبدیل Python برای تلاش برای خواندن متغیرهای سراسری

برای ارسال فایل ورودی فازینگ به برنامه وب تحت آزمایش، از فرمان زیر استفاده کنید:

`wfuzz -c -z file,fuzz.txt,urlencode https://vulnerable_host/userinfo?username=FUZZ`

در فراخوانی بالا، آرگومان `urlencode` escape مناسب برای رشته‌ها را فعال می‌کند و `FUZZ` (با حروف بزرگ) به ابزار می‌گوید ورودی‌ها را کجا وارد کند.

یک خروجی نمونه به شرح زیر است:

```text
ID           Response   Lines    Word     Chars       Payload
===================================================================

000000002:   500        0 L      5 W      142 Ch      "%25s%25s%25s%25n"
000000003:   500        0 L      5 W      137 Ch      "%25p%25p%25p%25p%25p"
000000004:   200        0 L      1 W      48 Ch       "%7Bevent.__init__.__globals__%5BCONFIG%5D%5BSECRET_KEY%5D%7D"
000000001:   200        0 L      1 W      5 Ch        "alice"
```

نتیجه بالا ضعف برنامه در برابر تزریق مشخص‌کننده‌های تبدیل شبیه C یعنی `%s` و `%p` را اعتبارسنجی می‌کند.
