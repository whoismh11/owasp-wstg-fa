# آزمایش تزریق قالب سمت سرور (SSTI)

*Testing for Server-side Template Injection*

|شناسه          |
|------------|
|WSTG-INPV-18|

## خلاصه

برنامه‌های وب معمولاً از فناوری‌های قالب‌بندی سمت سرور (Jinja2، Twig، FreeMaker و غیره) برای تولید پاسخ‌های HTML پویا استفاده می‌کنند. آسیب‌پذیری تزریق قالب سمت سرور (SSTI) وقتی رخ می‌دهد که ورودی کاربر به شیوه‌ای ناایمن داخل قالب جاسازی شود و به اجرای کد از راه دور روی سرور منجر شود. هر قابلیتی که از نشانه‌گذاری پیشرفته ارائه‌شده توسط کاربر پشتیبانی کند ممکن است در معرض SSTI باشد؛ از جمله صفحه‌های ویکی، نقدها، برنامه‌های بازاریابی، سامانه‌های CMS و غیره. بعضی موتورهای قالب سازوکارهای مختلفی (مثل sandbox و فهرست مجاز) برای محافظت در برابر SSTI به کار می‌برند.

### مثال - Twig

مثال زیر بخشی از پروژه [Extreme Vulnerable Web Application](https://github.com/s4n7h0/xvwa) است.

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

در تابع getFilter، عبارت `call_user_func($callback, $name)` در برابر SSTI آسیب‌پذیر است: پارامتر `name` از درخواست HTTP GET گرفته می‌شود و سرور آن را اجرا می‌کند:

![SSTI XVWA Example](images/SSTI_XVWA.jpeg)\
*شکل 4.7.18-1: SSTI XVWA Example*

### مثال - Flask/Jinja2

مثال زیر از Flask و موتور قالب‌بندی Jinja2 استفاده می‌کند. تابع `page` پارامتری به نام 'name' را از درخواست HTTP GET می‌پذیرد و پاسخ HTMLای با محتوای متغیر `name` رندر می‌کند:

```python
@app.route("/page")
def page():
    name = request.values.get('name')
    output = Jinja2.from_string('Hello ' + name + '!').render()
    return output
```

این قطعه‌کد در برابر XSS آسیب‌پذیر است و در برابر SSTI هم آسیب‌پذیر است. اگر payload زیر را در پارامتر `name` بفرستید:

```bash
$ curl -g 'http://www.target.com/page?name={{7*7}}'
Hello 49!
```

## اهداف آزمایش

- نقاط آسیب‌پذیری تزریق قالب را شناسایی کنید.
- موتور قالب‌بندی را شناسایی کنید.
- بهره‌برداری (exploit) را بسازید.

## روش انجام آزمایش

آسیب‌پذیری‌های SSTI یا در بافت متنی رخ می‌دهند یا در بافت کدی. در بافت متن ساده، کاربران مجازند از «متن» آزاد همراه با کد HTML مستقیم استفاده کنند. در بافت کد، ورودی کاربر ممکن است حتی داخل یک عبارت قالب قرار بگیرد (مثلاً در نام یک متغیر).

### شناسایی آسیب‌پذیری تزریق قالب

نخستین گام در آزمایش SSTI در بافت متن ساده این است که عبارت‌های قالب رایج موتورهای مختلف را به‌عنوان payload بسازید و پاسخ‌های سرور را پایش کنید تا بفهمید کدام عبارت قالب توسط سرور اجرا شده است.

مثال‌هایی از عبارت‌های قالب رایج:

```text
a{{bar}}b
a{{7*7}}
{var} ${var} {{var}} <%var%> [% var %]
```

در این گام، یک [فهرست گسترده رشته‌ها/بار داده‌های (payload) آزمایش عبارت قالب](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Server%20Side%20Template%20Injection) توصیه می‌شود.

آزمایش SSTI در بافت کد کمی متفاوت است. نخست آزمایش‌کننده درخواستی می‌سازد که پاسخ سرور خالی یا خطا بدهد. در مثال زیر پارامتر HTTP GET داخل متغیر `personal_greeting` در یک عبارت قالب قرار گرفته است:

```text
personal_greeting=username
Hello user01
```

با payload زیر، پاسخ سرور خالی می‌شود، یعنی «Hello»:

```text
personal_greeting=username<tag>
Hello
```

در گام بعدی باید از عبارت قالب بیرون بیایید و بعد از آن تگ HTML تزریق کنید؛ با payload زیر:

```text
personal_greeting=username}}<tag>
Hello user01 <tag>
```

### شناسایی موتور قالب‌بندی

حالا با اطلاعات گام قبلی، آزمایش‌کننده باید با دادن عبارت‌های قالب مختلف مشخص کند کدام موتور قالب به کار رفته است. او بر اساس پاسخ‌های سرور موتور قالب استفاده‌شده را نتیجه می‌گیرد. این رویکرد دستی با جزئیات بیشتر در [این](https://portswigger.net/blog/server-side-template-injection?#Identify) مقاله PortSwigger توضیح داده شده است. برای خودکار کردن شناسایی آسیب‌پذیری SSTI و موتور قالب‌بندی، ابزارهای مختلفی در دسترس‌اند؛ از جمله [Tplmap](https://github.com/epinna/tplmap) یا [پسوند Burp Suite با نام Backslash Powered Scanner](https://github.com/PortSwigger/backslash-powered-scanner).

### ساخت بهره‌برداری RCE

هدف اصلی این گام این است که با مطالعه مستندات قالب و تحقیق، راه به دست آوردن کنترل بیشتر روی سرور با یک بهره‌برداری RCE را پیدا کنید. حوزه‌های کلیدی موردنظر عبارت‌اند از:

- بخش‌های **برای نویسندگان قالب** که نحو پایه را پوشش می‌دهند.
- بخش‌های **ملاحظات امنیتی**.
- فهرست روش‌های تعبیه‌شده، توابع، فیلترها و متغیرها.
- فهرست پسوندها/افزونه‌ها.

آزمایش‌کننده می‌تواند همچنین روی شیء `self` تمرکز کند تا ببیند چه اشیا، روش‌ها و ویژگی‌های دیگری در معرض قرار می‌گیرند. اگر شیء `self` در دسترس نباشد و مستندات هم جزئیات فنی را آشکار نکند، حدس زدن نام متغیر با brute force توصیه می‌شود. وقتی شیء شناسایی شد، گام بعدی پیمایش آن است تا همه روش‌ها، ویژگی‌ها و صفات قابل‌دسترسی از طریق موتور قالب مشخص شود. این کار می‌تواند به یافته‌های امنیتی دیگری منجر شود؛ از جمله افزایش سطح دسترسی و افشای اطلاعات درباره گذرواژه‌های برنامه، کلیدهای API، پیکربندی‌ها و متغیرهای محیطی و غیره.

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
