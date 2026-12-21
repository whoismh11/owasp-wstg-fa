# آزمایش تزریق رشته قالب

*Testing for Format String Injection*

|شناسه          |
|------------|
|WSTG-INPV-13|

## خلاصه

رشته قالب دنباله‌ای از نویسه‌هاست که با null تمام می‌شود و مشخص‌کننده‌های تبدیل (conversion specifier) هم دارد که در زمان اجرا تفسیر یا تبدیل می‌شوند. اگر کد سمت سرور [ورودی کاربر را به یک رشته قالب بچسباند (concatenate)](https://www.netsparker.com/blog/web-security/string-concatenation-format-string-vulnerabilities/)، مهاجم می‌تواند مشخص‌کننده‌های تبدیل اضافی اضافه کند تا خطای زمان اجرا، افشای اطلاعات یا سرریز بافر رخ دهد.

بدترین حالت آسیب‌پذیری‌های رشته قالب در زبان‌هایی رخ می‌دهد که آرگومان‌ها را بررسی نمی‌کنند و مشخص‌کننده `%n` دارند که در حافظه می‌نویسد. این توابع، اگر مهاجم رشته قالب را تغییر دهد و از آن‌ها بهره‌برداری کند، می‌توانند باعث [افشای اطلاعات و اجرای کد](https://www.veracode.com/security/format-string) شوند:

- C و C++ ‏[printf](https://en.cppreference.com/w/c/io/fprintf) و روش‌های مشابه fprintf، ‏sprintf، ‏snprintf
- Perl ‏[printf](https://perldoc.perl.org/functions/printf.html) و sprintf

این توابع رشته قالب نمی‌توانند در حافظه بنویسند، اما مهاجم باز هم می‌تواند با تغییر رشته‌های قالب باعث نمایش مقادیری شود که توسعه‌دهندگان قصد ارسالشان را نداشتند و به این ترتیب اطلاعات افشا شود:

- Python 2.6 و 2.7 ‏[str.format](https://docs.python.org/2/library/string.html) و Python 3 ‏unicode ‏[str.format](https://docs.python.org/3/library/stdtypes.html#str.format) را می‌توان با تزریق رشته‌هایی تغییر داد که می‌توانند به [متغیرهای دیگر](https://lucumr.pocoo.org/2016/12/29/careful-with-str-format/) در حافظه اشاره کنند.

توابع رشته قالب زیر، اگر مهاجم مشخص‌کننده‌های تبدیل اضافه کند، می‌توانند خطای زمان اجرا ایجاد کنند:

- Java ‏[String.format](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/String.html#format%28java.util.Locale%2Cjava.lang.String%2Cjava.lang.Object...%29) و [PrintStream.format](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/io/PrintStream.html#format%2528java.util.Locale%252Cjava.lang.String%252Cjava.lang.Object...%2529)
- PHP ‏[printf](https://www.php.net/manual/es/function.printf.php)

الگوی کدی که آسیب‌پذیری رشته قالب ایجاد می‌کند، فراخوانی یک تابع قالب‌بندی رشته است که ورودی کاربرِ پاک‌سازی‌نشده داخل آن قرار دارد. مثال زیر نشان می‌دهد تابع `printf` مربوط به اشکال‌زدایی چطور می‌تواند برنامه را آسیب‌پذیر کند:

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

در این مثال خاص، اگر مهاجم مقدار `userName` خود را طوری تنظیم کند که یک یا چند مشخص‌کننده تبدیل داشته باشد، رفتار نامطلوبی رخ می‌دهد. مثال C، اگر `userName` شامل `%p%p%p%p%p` باشد، [محتوای حافظه را چاپ می‌کند](https://www.defcon.org/images/defcon-18/dc-18-presentations/Haas/DEFCON-18-Haas-Adv-Format-String-Attacks.pdf) و اگر `%n` در رشته باشد، می‌تواند محتوای حافظه را خراب کند. در مثال Java، اگر `username` شامل هر مشخص‌کننده‌ای باشد که ورودی لازم دارد (از جمله `%x` یا `%s`)، برنامه با `IllegalFormatException` کرش می‌کند. اگرچه این مثال‌ها هنوز مشکلات دیگری دارند، می‌توان آسیب‌پذیری را با قالب‌بندی درست آرگومان `printf` برطرف کرد: `printf("DEBUG Current user: %s", userName)`.

## اهداف آزمایش

- ارزیابی کنید که آیا تزریق مشخص‌کننده‌های تبدیل رشته قالب به فیلدهای تحت کنترل کاربر باعث رفتار نامطلوب برنامه می‌شود یا خیر.

## روش انجام آزمایش

آزمایش‌ها شامل تحلیل کد و تزریق مشخص‌کننده‌های تبدیل به‌عنوان ورودی کاربر به برنامه در حال آزمایش است.

### تحلیل ایستا

ابزارهای تحلیل ایستا می‌توانند آسیب‌پذیری‌های رشته قالب را در کد یا باینری‌ها پیدا کنند. چند نمونه از این ابزارها:

- C و C++: ‏[Flawfinder](https://dwheeler.com/flawfinder/)
- Java: قاعده FindSecurityBugs با نام [FORMAT_STRING_MANIPULATION](https://find-sec-bugs.github.io/bugs.htm#FORMAT_STRING_MANIPULATION)
- PHP: تحلیل‌گر قالب‌بندی رشته در [phpsa](https://github.com/ovr/phpsa/blob/master/docs/05_Analyzers.md#function_string_formater)

### بازرسی دستی کد

تحلیل ایستا ممکن است موارد ظریف‌تری را از دست بدهد؛ از جمله رشته‌های قالبی را که کد پیچیده تولید می‌کند. برای جست‌وجوی دستی آسیب‌پذیری‌ها در یک پایگاه کد، آزمایش‌کننده می‌تواند همه فراخوانی‌هایی را پیدا کند که یک رشته قالب می‌پذیرند و مسیر داده را به عقب دنبال کند (trace back) تا مطمئن شود ورودی غیرقابل‌اعتماد نمی‌تواند رشته قالب را تغییر دهد.

### تزریق مشخص‌کننده تبدیل

آزمایش‌کنندگان می‌توانند در سطح آزمایش واحد یا آزمایش کامل سیستم، با فرستادن مشخص‌کننده‌های تبدیل در هر ورودی رشته‌ای، برنامه را بررسی کنند. برنامه را با همه مشخص‌کننده‌های تبدیل مربوط به همه زبان‌هایی که سیستم در حال آزمایش استفاده می‌کند [فاز (Fuzz)](https://owasp.org/www-community/Fuzzing) کنید. برای ورودی‌های ممکن، صفحه [حمله رشته قالب OWASP](https://owasp.org/www-community/attacks/Format_string_attack) را ببینید. اگر برنامه در آزمایش شکست بخورد (یعنی آسیب‌پذیر باشد)، کرش می‌کند یا خروجی غیرمنتظره نمایش می‌دهد. اگر در آزمایش قبول شود، تلاش برای ارسال مشخص‌کننده تبدیل باید مسدود شود یا رشته باید بدون مشکل، مثل هر ورودی معتبر دیگر، از سیستم عبور کند.

مثال‌های بخش‌های زیر URLای به این شکل دارند:

`https://vulnerable_host/userinfo?username=x`

- مقدار تحت کنترل کاربر، `x` است (برای پارامتر `username`).

#### تزریق دستی

آزمایش‌کنندگان می‌توانند با یک مرورگر وب یا ابزارهای دیگر اشکال‌زدایی API وب، آزمونی دستی انجام دهند. به برنامه وب یا سایت بروید، طوری که پرس‌وجو (query) مشخص‌کننده‌های تبدیل داشته باشد. توجه داشته باشید بیشتر مشخص‌کننده‌های تبدیل، اگر داخل URL فرستاده شوند، نیازمند [کدگذاری (encoding)](https://tools.ietf.org/html/rfc3986#section-2.1) هستند، چون نویسه‌های ویژه‌ای مثل `%` و `{` را دربر می‌گیرند. این آزمایش می‌تواند با مرور URL زیر، رشته‌ای شامل مشخص‌کننده‌های `%s%s%s%n` را وارد کند:

`https://vulnerable_host/userinfo?username=%25s%25s%25s%25n`

اگر وب‌سایت آسیب‌پذیر باشد، مرورگر یا ابزار باید خطا بگیرد؛ خطایی که ممکن است شامل وقفه زمانی (timeout) یا کد برگشتی 500 از HTTP باشد.

کد Java خطای زیر را برمی‌گرداند:

`java.util.MissingFormatArgumentException: Format specifier '%s'`

بسته به پیاده‌سازی C، فرایند ممکن است کاملاً با `Segmentation Fault` کرش کند.

#### فازینگ با کمک ابزار

ابزارهای فازینگ، از جمله [wfuzz](https://github.com/xmendez/wfuzz)، می‌توانند آزمایش‌های تزریق را خودکار کنند. برای wfuzz، با یک فایل متنی شروع کنید (در این مثال fuzz.txt) که در هر خط یک ورودی دارد:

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
- یک مشخص‌کننده تبدیل Python برای تلاش در خواندن متغیرهای سراسری

برای فرستادن فایل ورودی فازینگ به برنامه وب در حال آزمایش، از فرمان زیر استفاده کنید:

`wfuzz -c -z file,fuzz.txt,urlencode https://vulnerable_host/userinfo?username=FUZZ`

در فراخوانی بالا، آرگومان `urlencode` گریز (escape) مناسب رشته‌ها را فعال می‌کند و `FUZZ` (با حروف بزرگ) به ابزار می‌گوید ورودی‌ها را کجا بگذارد.

یک خروجی نمونه چنین است:

```text
ID           Response   Lines    Word     Chars       Payload
===================================================================

000000002:   500        0 L      5 W      142 Ch      "%25s%25s%25s%25n"
000000003:   500        0 L      5 W      137 Ch      "%25p%25p%25p%25p%25p"
000000004:   200        0 L      1 W      48 Ch       "%7Bevent.__init__.__globals__%5BCONFIG%5D%5BSECRET_KEY%5D%7D"
000000001:   200        0 L      1 W      5 Ch        "alice"
```

نتیجه بالا ضعف برنامه در برابر تزریق مشخص‌کننده‌های تبدیل شبیه C، یعنی `%s` و `%p`، را ثابت می‌کند.
