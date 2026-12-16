# آزمایش تزریق فرمان

*Testing for Command Injection*

|شناسه          |
|------------|
|WSTG-INPV-12|

## خلاصه

این مقاله توضیح می‌دهد که چگونه یک برنامه را از نظر تزریق فرمان سیستم‌عامل (OS command) آزمایش کنید. آزمایش‌کننده تلاش می‌کند از طریق یک درخواست HTTP به برنامه، یک فرمان سیستم‌عامل تزریق کند.

تزریق فرمان سیستم‌عامل تکنیکی است که از طریق یک رابط وب برای اجرای فرمان‌های سیستم‌عامل روی یک وب‌سرور به کار می‌رود. کاربر فرمان‌های سیستم‌عامل را از طریق یک رابط وب وارد می‌کند تا فرمان‌های سیستم‌عامل را اجرا کند. هر رابط وبی که به‌درستی پاک‌سازی نشده باشد، در معرض این بهره‌برداری قرار دارد. با توانایی اجرای فرمان‌های سیستم‌عامل، کاربر می‌تواند برنامه‌های مخرب بارگذاری کند یا حتی گذرواژه‌ها را به دست آورد. تزریق فرمان سیستم‌عامل زمانی قابل پیشگیری است که در طراحی و توسعه برنامه‌ها بر امنیت تأکید شود.

## اهداف آزمایش

- نقاط تزریق فرمان را شناسایی و ارزیابی کنید.

## روش انجام آزمایش

هنگام مشاهده یک فایل در یک برنامه وب، نام فایل اغلب در URL نشان داده می‌شود. Perl امکان هدایت (piping) داده از یک فرایند به یک عبارت باز (open statement) را فراهم می‌کند. کاربر می‌تواند به‌سادگی نماد Pipe یعنی `|` را به انتهای نام فایل اضافه کند.

مثال URL پیش از تغییر:

`http://sensitive/cgi-bin/userData.pl?doc=user1.txt`

مثال URL تغییر‌یافته:

`http://sensitive/cgi-bin/userData.pl?doc=/bin/ls|`

این کار فرمان `/bin/ls` را اجرا می‌کند.

افزودن یک نقطه‌ویرگول به انتهای یک URL برای یک صفحه .PHP و به‌دنبال آن یک فرمان سیستم‌عامل، آن فرمان را اجرا می‌کند. `%3B` به‌صورت URL رمزگذاری شده و به نقطه‌ویرگول تبدیل می‌شود.

مثال:

`http://sensitive/something.php?dir=%3Bcat%20/etc/passwd`

### مثال

مورد برنامه‌ای را در نظر بگیرید که مجموعه‌ای از اسناد دارد و می‌توانید آن‌ها را از اینترنت مرور کنید. اگر یک پروکسی شخصی (مانند ZAP یا Burp Suite) راه بیندازید، می‌توانید یک POST HTTP مانند زیر به دست آورید (`http://www.example.com/public/doc`):

```txt
POST /public/doc HTTP/1.1
Host: www.example.com
[...]
Referer: http://127.0.0.1/WebGoat/attack?Screen=20
Cookie: JSESSIONID=295500AD2AAEEBEDC9DB86E34F24A0A5
Authorization: Basic T2Vbc1Q9Z3V2Tc3e=
Content-Type: application/x-www-form-urlencoded
Content-length: 33

Doc=Doc1.pdf
```

در این درخواست POST، متوجه می‌شویم برنامه چگونه اسناد عمومی را بازیابی می‌کند. اکنون می‌توانیم آزمایش کنیم که آیا افزودن یک فرمان سیستم‌عامل برای تزریق در POST HTTP امکان‌پذیر است یا خیر. موارد زیر را امتحان کنید (`http://www.example.com/public/doc`):

```txt
POST /public/doc HTTP/1.1
Host: www.example.com
[...]
Referer: http://127.0.0.1/WebGoat/attack?Screen=20
Cookie: JSESSIONID=295500AD2AAEEBEDC9DB86E34F24A0A5
Authorization: Basic T2Vbc1Q9Z3V2Tc3e=
Content-Type: application/x-www-form-urlencoded
Content-length: 33

Doc=Doc1.pdf+|+Dir c:\
```

اگر برنامه درخواست را اعتبارسنجی نکند، می‌توانیم نتیجه زیر را به دست آوریم:

```txt
    Exec Results for 'cmd.exe /c type "C:\httpd\public\doc\"Doc=Doc1.pdf+|+Dir c:\'
    Output...
    Il volume nell'unità C non ha etichetta.
    Numero di serie Del volume: 8E3F-4B61
    Directory of c:\
     18/10/2006 00:27 2,675 Dir_Prog.txt
     18/10/2006 00:28 3,887 Dir_ProgFile.txt
     16/11/2006 10:43
        Doc
        11/11/2006 17:25
           Documents and Settings
           25/10/2006 03:11
              I386
              14/11/2006 18:51
             h4ck3r
             30/09/2005 21:40 25,934
            OWASP1.JPG
            03/11/2006 18:29
                Prog
                18/11/2006 11:20
                    Program Files
                    16/11/2006 21:12
                        Software
                        24/10/2006 18:25
                            Setup
                            24/10/2006 23:37
                                Technologies
                                18/11/2006 11:14
                                3 File 32,496 byte
                                13 Directory 6,921,269,248 byte disponibili
                                Return code: 0
```

در این مورد، ما با موفقیت یک حمله تزریق سیستم‌عامل انجام داده‌ایم.

## نویسه‌های ویژه برای تزریق فرمان

نویسه‌های ویژه زیر را می‌توان برای تزریق فرمان به کار برد: `|` `;` `&` `$` `>` `<` `'` `!`

- `cmd1|cmd2` : استفاده از `|` باعث می‌شود فرمان ۲ اجرا شود، چه اجرای فرمان ۱ موفقیت‌آمیز باشد چه نباشد.
- `cmd1;cmd2` : استفاده از `;` باعث می‌شود فرمان ۲ اجرا شود، چه اجرای فرمان ۱ موفقیت‌آمیز باشد چه نباشد.
- `cmd1||cmd2` : فرمان ۲ فقط در صورتی اجرا می‌شود که اجرای فرمان ۱ ناموفق باشد.
- `cmd1&&cmd2` : فرمان ۲ فقط در صورتی اجرا می‌شود که اجرای فرمان ۱ موفقیت‌آمیز باشد.
- `$(cmd)` : برای مثال، `echo $(whoami)` یا `$(touch test.sh; echo 'ls' > test.sh)`
- `cmd` : برای اجرای فرمان مشخص استفاده می‌شود. برای مثال، `whoami`
- `>(cmd)`: `>(ls)`
- `<(cmd)`: `<(ls)`

## APIهای خطرناک در بازبینی کد

مراقب استفاده از APIهای زیر باشید زیرا ممکن است خطر تزریق فرمان ایجاد کنند.

### Java

- `Runtime.exec()`

### C/C++

- `system`
- `exec`
- `ShellExecute`

### Python

- `exec`
- `eval`
- `os.system`
- `os.popen`
- `subprocess.popen`
- `subprocess.call`

### PHP

- `system`
- `shell_exec`
- `exec`
- `proc_open`
- `eval`

## اصلاح

### پاک‌سازی

URL و داده‌های فرم باید از نظر نویسه‌های نامعتبر پاک‌سازی شوند. یک فهرست denial (Denylist) از نویسه‌ها یک گزینه است، اما ممکن است دشوار باشد که به همه نویسه‌هایی که باید در برابر آن‌ها اعتبارسنجی انجام شود فکر کنیم. همچنین ممکن است برخی نویسه‌ها هنوز کشف نشده باشند. باید یک فهرست مجاز (allow list) شامل فقط نویسه‌ها یا فرمان‌های مجاز ایجاد شود تا ورودی کاربر اعتبارسنجی شود. نویسه‌هایی که از قلم افتاده‌اند، به‌همراه تهدیدهای کشف‌نشده، باید با این فهرست حذف شوند.

فهرست denial عمومی که باید برای تزریق فرمان لحاظ شود می‌تواند `|` `;` `&` `$` `>` `<` `'` `\` `!` `>>` `#` باشد.

نویسه‌های ویژه برای ویندوز را escape یا پالایش کنید:   `(` `)` `<` `>` `&` `*` `‘` `|` `=` `?` `;` `[` `]` `^` `~` `!` `.` `"` `%` `@` `/` `\` `:` `+` `,`  ``` ` ```
نویسه‌های ویژه برای Linux را escape یا پالایش کنید: `{` `}` `(` `)` `>` `<` `&` `*` `‘` `|` `=` `?` `;` `[` `]` `$` `–` `#` `~` `!` `.` `"` `%`  `/` `\` `:` `+` `,` ``` ` ```

### مجوزها

برنامه وب و اجزای آن باید با مجوزهای سخت‌گیرانه‌ای اجرا شوند که اجازه اجرای فرمان سیستم‌عامل را ندهند. تلاش کنید همه این اطلاعات را از دیدگاه آزمایش جعبه‌خاکستری بررسی کنید.

## ابزارها

- OWASP [WebGoat](https://owasp.org/www-project-webgoat/)
- [Commix](https://github.com/commixproject/commix)

## منابع

- [Penetration Testing for Web Applications (Part Two)](https://www.symantec.com/connect/articles/penetration-testing-web-applications-part-two)
- [OS Commanding](http://projects.webappsec.org/w/page/13246950/OS%20Commanding)
- [CWE-78: Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection')](https://cwe.mitre.org/data/definitions/78.html)
- [ENV33-C. Do not call system()](https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=87152177)
