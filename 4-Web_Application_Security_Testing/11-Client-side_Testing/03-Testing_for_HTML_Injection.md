# آزمایش تزریق HTML

*Testing for HTML Injection*

|شناسه|
|---|
|WSTG-CLNT-03|

## خلاصه

تزریق HTML نوعی آسیب‌پذیری تزریق است که وقتی رخ می‌دهد که کاربر بتواند یک نقطهٔ ورودی را کنترل کند و بتواند کد HTML دلخواه را در یک صفحهٔ وب آسیب‌پذیر تزریق کند. این آسیب‌پذیری می‌تواند پیامدهای زیادی داشته باشد، مثل افشای کوکی‌های نشست کاربر که می‌تواند برای تقلید هویت قربانی استفاده شود، یا به‌طور کلی‌تر، به مهاجم اجازه دهد محتوای صفحه‌ای را که قربانی‌ها می‌بینند تغییر دهد.

این آسیب‌پذیری وقتی رخ می‌دهد که ورودی کاربر به‌درستی پاک‌سازی نشده باشد و خروجی کدگذاری نشده باشد. تزریق به مهاجم اجازه می‌دهد یک صفحهٔ HTML مخرب را برای یک قربانی بفرستد. مرورگر هدف نمی‌تواند بخش‌های مشروع را از بخش‌های مخرب صفحه تشخیص دهد (به آن‌ها اعتماد کند) و در نتیجه کل صفحه را در بافت قربانی تجزیه و اجرا می‌کند.

طیف گسترده‌ای از روش‌ها و ویژگی‌ها وجود دارد که می‌توانند برای نمایش محتوای HTML استفاده شوند. اگر این روش‌ها ورودی غیرقابل‌اعتماد دریافت کنند، آن‌گاه ریسک بالای آسیب‌پذیری تزریق HTML وجود دارد. مثلاً، کد HTML مخرب را می‌توان از طریق روش جاوااسکریپت `innerHTML` تزریق کرد که معمولاً برای نمایش کد HTML واردشده توسط کاربر استفاده می‌شود. اگر رشته‌ها به‌درستی پاک‌سازی نشوند، این روش می‌تواند تزریق HTML را ممکن کند. یک تابع جاوااسکریپت که می‌تواند برای این منظور استفاده شود `document.write()` است.

مثال زیر قطعه‌ای از کد آسیب‌پذیر را نشان می‌دهد که اجازه می‌دهد ورودی اعتبارسنجی‌نشده برای ساخت HTML پویا در بافت صفحه استفاده شود:

```js
var userposition=location.href.indexOf("user=");
var user=location.href.substring(userposition+5);
document.getElementById("Welcome").innerHTML=" Hello, "+user;
```

مثال زیر کد آسیب‌پذیری را با استفاده از تابع `document.write()` نشان می‌دهد:

```js
var userposition=location.href.indexOf("user=");
var user=location.href.substring(userposition+5);
document.write("<h1>Hello, " + user +"</h1>");
```

در هر دو مثال، این آسیب‌پذیری را می‌توان با ورودی‌ای مثل این بهره‌برداری کرد:

```text
http://vulnerable.site/page.html?user=<img%20src='aaa'%20onerror=alert(1)>
```

این ورودی یک تگ تصویر به صفحه اضافه می‌کند که کد جاوااسکریپت دلخواهی را که کاربر مخرب در بافت HTML وارد کرده، اجرا می‌کند.

## اهداف آزمایش

- شناسایی نقاط تزریق HTML و ارزیابی شدت محتوای تزریق‌شده.

## روش انجام آزمایش

تمرین DOM XSS زیر را در نظر بگیرید <http://www.domxss.com/domxss/01_Basics/06_jquery_old_html.html>

کد HTML شامل اسکریپت زیر است:

```html
<script src="../js/jquery-1.7.1.js"></script>
<script>
function setMessage(){
    var t=location.hash.slice(1);
    $("div[id="+t+"]").text("The DOM is now loaded and can be manipulated.");
}
$(document).ready(setMessage  );
$(window).bind("hashchange",setMessage)
</script>
<body>
    <script src="../js/embed.js"></script>
    <span><a href="#message" > Show Here</a><div id="message">Showing Message1</div></span>
    <span><a href="#message1" > Show Here</a><div id="message1">Showing Message2</div>
    <span><a href="#message2" > Show Here</a><div id="message2">Showing Message3</div>
</body>
```

امکان تزریق کد HTML وجود دارد.
