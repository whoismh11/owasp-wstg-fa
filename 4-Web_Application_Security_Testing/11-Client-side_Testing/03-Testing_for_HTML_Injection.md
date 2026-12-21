# آزمایش تزریق HTML

*Testing for HTML Injection*

|شناسه|
|---|
|WSTG-CLNT-03|

## خلاصه

تزریق HTML نوعی آسیب‌پذیری تزریق است که زمانی رخ می‌دهد که کاربر بتواند یک نقطهٔ ورودی را کنترل کرده و کد HTML دلخواه را در یک صفحهٔ وب آسیب‌پذیر تزریق کند. این آسیب‌پذیری می‌تواند پیامدهای زیادی داشته باشد؛ مثل افشای کوکی‌های نشست کاربر برای جعل هویت قربانی، یا به‌طور کلی‌تر، تغییر محتوای صفحه‌ای که قربانی می‌بیند.

این آسیب‌پذیری زمانی رخ می‌دهد که ورودی کاربر به‌درستی پاک‌سازی نشده و خروجی کدگذاری نشده باشد. تزریق به مهاجم امکان می‌دهد صفحهٔ HTML مخربی برای قربانی ارسال کند. مرورگر هدف نمی‌تواند بخش‌های مشروع را از بخش‌های مخرب صفحه تشخیص دهد و در نتیجه کل صفحه را در بافت قربانی تجزیه و اجرا می‌کند.

طیف گسترده‌ای از روش‌ها و ویژگی‌ها برای نمایش محتوای HTML وجود دارد. اگر این روش‌ها ورودی غیرقابل‌اعتماد دریافت کنند، ریسک تزریق HTML بالا خواهد بود. مثلاً می‌توان کد HTML مخرب را از طریق ویژگی جاوااسکریپت `innerHTML` تزریق کرد که معمولاً برای نمایش HTML واردشده توسط کاربر استفاده می‌شود. اگر رشته‌ها به‌درستی پاک‌سازی نشوند، این روش زمینهٔ تزریق HTML را فراهم می‌کند. تابع `document.write()` در جاوااسکریپت نیز می‌تواند به همین شکل مورد استفاده قرار گیرد.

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

این ورودی یک تگ تصویر به صفحه اضافه می‌کند و باعث اجرای کد جاوااسکریپت دلخواه مهاجم در بافت HTML می‌شود.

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
