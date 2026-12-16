# آزمایش تزریق قالب سمت سرور (SSTI)

*Testing for Server-side Template Injection*

|شناسه          |
|------------|
|WSTG-INPV-18|

## خلاصه

برنامه‌های وب معمولاً از فناوری‌های قالب‌بندی سمت سرور (Jinja2، Twig، FreeMaker و غیره) برای تولید پاسخ‌های HTML پویا استفاده می‌کنند. آسیب‌پذیری‌های تزریق قالب سمت سرور (SSTI) هنگامی رخ می‌دهند که ورودی کاربر به شیوه‌ای ناایمن در یک قالب جاسازی شود و منجر به اجرای کد از راه دور روی سرور شود. هر ویژگی‌ای که از نشانه‌گذاری پیشرفته ارائه‌شده توسط کاربر پشتیبانی کند ممکن است در معرض SSTI باشد، از جمله صفحه‌های ویکی، نقدها، برنامه‌های بازاریابی، سیستم‌های CMS و غیره. برخی موتورهای قالب سازوکارهای مختلفی (برای مثال sandbox، فهرست مجاز و غیره) برای محافظت در برابر SSTI به کار می‌برند.

### مثال - Twig

مثال زیر گزیده‌ای از پروژه [Extreme Vulnerable Web Application](https://github.com/s4n7h0/xvwa) است.

```php
public function getFilter($name)
{
        [snip]
        foreach ($this->filterCallbacks as $callback) {
        if (false !== $filter = call_user_func($callback, $name)) {
            return $filter;
        }
    }
    return false;
}
```

در تابع getFilter، عبارت `call_user_func($callback, $name)` در معرض SSTI است: پارامتر `name` از درخواست HTTP GET دریافت و توسط سرور اجرا می‌شود:

![SSTI XVWA Example](images/SSTI_XVWA.jpeg)\
*شکل 4.7.18-1: SSTI XVWA Example*

### مثال - Flask/Jinja2

مثال زیر از Flask و موتور قالب‌بندی Jinja2 استفاده می‌کند. تابع `page` یک پارامتر 'name' را از یک درخواست HTTP GET می‌پذیرد و پاسخ HTMLای را با محتوای متغیر `name` رندر می‌کند:

```python
@app.route("/page")
def page():
    name = request.values.get('name')
    output = Jinja2.from_string('Hello ' + name + '!').render()
    return output
```

این قطعه‌کد در معرض XSS است اما همچنین در معرض SSTI قرار دارد. با استفاده از موارد زیر به‌عنوان payload در پارامتر `name`:

```bash
$ curl -g 'http://www.target.com/page?name={{7*7}}'
Hello 49!
```

## اهداف آزمایش

- نقاط آسیب‌پذیری تزریق قالب را شناسایی کنید.
- موتور قالب‌بندی را شناسایی کنید.
- بهره‌برداری (exploit) را بسازید.

## روش انجام آزمایش

آسیب‌پذیری‌های SSTI یا در بافت متنی وجود دارند یا در بافت کدی. در بافت متن ساده کاربران مجازند از «متن» آزاد با کد HTML مستقیم استفاده کنند. در بافت کد، ورودی کاربر ممکن است همچنین داخل یک عبارت قالب قرار گیرد (برای مثال در نام یک متغیر).

### شناسایی آسیب‌پذیری تزریق قالب

گام نخست در آزمایش SSTI در بافت متن ساده، ساختن عبارت‌های قالب رایج مورد استفاده موتورهای قالب مختلف به‌عنوان payload و پایش پاسخ‌های سرور برای شناسایی این‌که کدام عبارت قالب توسط سرور اجرا شده است.

مثال‌هایی از عبارت‌های قالب رایج:

```text
a{{bar}}b
a{{7*7}}
{var} ${var} {{var}} <%var%> [% var %]
```

در این گام، یک [فهرست گسترده رشته‌ها/بار داده‌های (payload) آزمایش عبارت قالب](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Server%20Side%20Template%20Injection) توصیه می‌شود.

آزمایش SSTI در بافت کد کمی متفاوت است. نخست، آزمایش‌کننده درخواستی را می‌سازد که منجر به پاسخ‌های سرور خالی یا خطا شود. در مثال زیر پارامتر HTTP GET داخل متغیر `personal_greeting` در یک عبارت قالب درج شده است:

```text
personal_greeting=username
Hello user01
```

با استفاده از payload زیر - پاسخ سرور خالی یعنی "Hello" است:

```text
personal_greeting=username<tag>
Hello
```

در گام بعدی باید از عبارت قالب خارج شد و پس از آن HTML tag تزریق کرد، با استفاده از payload زیر:

```text
personal_greeting=username}}<tag>
Hello user01 <tag>
```

### شناسایی موتور قالب‌بندی

بر اساس اطلاعات گام قبلی اکنون آزمایش‌کننده باید با ارائه عبارت‌های قالب مختلف شناسایی کند کدام موتور قالب استفاده شده است. بر اساس پاسخ‌های سرور آزمایش‌کننده موتور قالب به‌کاررفته را استنتاج می‌کند. این رویکرد دستی با جزئیات بیشتر در [این](https://portswigger.net/blog/server-side-template-injection?#Identify) مقاله PortSwigger بحث شده است. برای خودکار کردن شناسایی آسیب‌پذیری SSTI و موتور قالب‌بندی ابزارهای مختلفی در دسترس هستند از جمله [Tplmap](https://github.com/epinna/tplmap) یا [پسوند Burp Suite با نام Backslash Powered Scanner](https://github.com/PortSwigger/backslash-powered-scanner).

### ساخت بهره‌برداری RCE

هدف اصلی در این گام شناسایی نحوه به دست آوردن کنترل بیشتر روی سرور با یک بهره‌برداری RCE از طریق مطالعه مستندات قالب و تحقیق است. حوزه‌های کلیدی موردعلاقه عبارت‌اند از:

- بخش‌های **برای نویسندگان قالب** که نحو پایه را پوشش می‌دهند.
- بخش‌های **ملاحظات امنیتی**.
- فهرست روش‌های تعبیه‌شده، توابع، فیلترها و متغیرها.
- فهرست پسوندها/افزونه‌ها.

آزمایش‌کننده همچنین می‌تواند با تمرکز بر شیء `self` شناسایی کند چه اشیاء، روش‌ها و ویژگی‌های دیگری می‌توانند در معرض قرار گیرند. اگر شیء `self` در دسترس نباشد و مستندات جزئیات فنی را آشکار نکند، جست‌وجوی نام متغیر با حدس‌زدن (brute force) توصیه می‌شود. هنگامی که شیء شناسایی شد، گام بعدی پیمایش شیء برای شناسایی همه روش‌ها، ویژگی‌ها و صفات قابل‌دسترسی از طریق موتور قالب است. این می‌تواند به دیگر یافته‌های امنیتی از جمله افزایش سطح دسترسی، افشای اطلاعات درباره گذرواژه‌های برنامه، کلیدهای API، پیکربندی‌ها و متغیرهای محیطی و غیره منجر شود.

## ابزارها

- [Tplmap](https://github.com/epinna/tplmap)
- [Backslash Powered Scanner Burp Suite extension](https://github.com/PortSwigger/backslash-powered-scanner)
- [Template expression test strings/payloads list](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Server%20Side%20Template%20Injection)

## منابع

- [James Kettle: Server-Side Template Injection:RCE for the modern webapp (whitepaper)](https://portswigger.net/kb/papers/serversidetemplateinjection.pdf)
- [Server-Side Template Injection](https://portswigger.net/blog/server-side-template-injection)
- [Exploring SSTI in Flask/Jinja2](https://www.lanmaster53.com/2016/03/exploring-ssti-flask-jinja2/)
- [Server Side Template Injection: from detection to Remote shell](https://www.okiok.com/server-side-template-injection-from-detection-to-remote-shell/)
- [Extreme Vulnerable Web Application](https://github.com/s4n7h0/xvwa)
- [Divine Selorm Tsa: Exploiting server side template injection with tplmap](https://owasp.org/www-pdf-archive/Owasp_SSTI_final.pdf)
- [Exploiting SSTI in Thymeleaf](https://www.acunetix.com/blog/web-security-zone/exploiting-ssti-in-thymeleaf/)
