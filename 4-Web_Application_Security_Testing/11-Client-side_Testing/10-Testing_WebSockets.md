# آزمایش WebSockets

*Testing WebSockets*

|شناسه|
|---|
|WSTG-CLNT-10|

## خلاصه

به‌صورت سنتی، پروتکل HTTP فقط اجازه می‌دهد در هر اتصال TCP یک درخواست/پاسخ وجود داشته باشد. جاوااسکریپت و XML ناهمگام (AJAX) به کلاینت‌ها اجازه می‌دهد داده را به‌صورت ناهمگام (در پس‌زمینه و بدون تازه‌سازی صفحه) به سرور بفرستند و دریافت کنند، اما AJAX نیازمند این است که کلاینت درخواست‌ها را آغاز کند و منتظر پاسخ‌های سرور بماند (نیمه‌دوطرفه).

[WebSockets](https://html.spec.whatwg.org/multipage/web-sockets.html#network) به کلاینت یا سرور اجازه می‌دهند یک کانال ارتباطی «تمام‌دوطرفه» (دوطرفه) بسازند که کلاینت و سرور واقعاً به‌صورت ناهمگام ارتباط برقرار کنند. WebSockets دست‌دهی ارتقای اولیهٔ خود را روی HTTP انجام می‌دهند و از آن پس همهٔ ارتباطات روی کانال‌های TCP و با استفاده از فریم‌ها انجام می‌شود. برای اطلاعات بیشتر، به [پروتکل WebSocket](https://tools.ietf.org/html/rfc6455) مراجعه کنید.

### مبدأ (Origin)

مسئولیت سرور است که [`Origin` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Origin) را در دست‌دهی اولیه HTTP وب‌سوکت تأیید کند. اگر سرور هدر مبدأ را در دست‌دهی اولیهٔ WebSocket تأیید نکند، سرور WebSocket ممکن است اتصال‌ها از هر مبدأیی را بپذیرد. این می‌تواند به مهاجمان اجازه دهد به‌صورت بین‌دامنه‌ای با سرور WebSocket ارتباط برقرار کنند و مشکلات شبیه CSRF ایجاد کنند. همچنین به [Top 10-2017 A5-Broken Access Control](https://owasp.org/www-project-top-ten/2017/A5_2017-Broken_Access_Control) مراجعه کنید.

### محرمانگی و یکپارچگی

WebSockets را می‌توان روی TCP رمزنگاری‌نشده یا روی TLS رمزنگاری‌شده به کار برد. برای استفاده از WebSockets رمزنگاری‌نشده از طرح URI به‌صورت `ws://` استفاده می‌شود (پورت پیش‌فرض ۸۰)، و برای استفاده از WebSockets رمزنگاری‌شده (TLS) از طرح URI به‌صورت `wss://` استفاده می‌شود (پورت پیش‌فرض ۴۴۳). همچنین به [Top 10-2017 A3-Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure) مراجعه کنید.

### پاک‌سازی ورودی

مثل هر داده‌ای که از منابع غیرقابل‌اعتماد می‌آید، داده باید به‌درستی پاک‌سازی و کدگذاری شود. همچنین به [Top 10-2017 A1-Injection](https://owasp.org/www-project-top-ten/2017/A1_2017-Injection) و [Top 10-2017 A7-Cross-Site Scripting (XSS)](https://owasp.org/www-project-top-ten/2017/A7_2017-Cross-Site_Scripting_(XSS)) مراجعه کنید.

## اهداف آزمایش

- شناسایی استفاده از WebSockets.
- ارزیابی پیاده‌سازی آن با استفاده از همان آزمایش‌ها روی کانال‌های معمول HTTP.

## روش انجام آزمایش

### آزمایش جعبه‌سیاه

1. شناسایی کنید که برنامه از WebSockets استفاده می‌کند.
   - کد منبع سمت کاربر را برای طرح URI به‌صورت `ws://` یا `wss://` بازرسی کنید.
   - از ابزارهای توسعهٔ گوگل کروم برای مشاهدهٔ ارتباط WebSocket در تب Network استفاده کنید.
   - از تب WebSocket در [ZAP](https://www.zaproxy.org) استفاده کنید.
2. مبدأ.
   - با یک کلاینت WebSocket (یکی را می‌توانید در بخش [ابزارها](#%D8%A7%D8%A8%D8%B2%D8%A7%D8%B1%D9%87%D8%A7) در زیر پیدا کنید) تلاش کنید به سرور WebSocket راه‌دور وصل شوید. اگر اتصالی برقرار شد، ممکن است سرور هدر مبدأ دست‌دهی WebSocket را بررسی نکند.
3. محرمانگی و یکپارچگی.
   - بررسی کنید اتصال WebSocket برای انتقال اطلاعات حساس از SSL استفاده می‌کند (`wss://`).
   - پیاده‌سازی SSL را برای مشکلات امنیتی بررسی کنید (گواهی معتبر، BEAST، CRIME، RC4 و غیره). به بخش [آزمایش امنیت ضعیف لایه انتقال](../09-Testing_for_Weak_Cryptography/01-Testing_for_Weak_Transport_Layer_Security.md) این راهنما مراجعه کنید.
4. احراز هویت.
   - WebSockets احراز هویت را مدیریت نمی‌کنند، آزمایش‌های معمول احراز هویت جعبه‌سیاه باید انجام شوند. به بخش‌های [آزمایش احراز هویت](../04-Authentication_Testing/README.md) این راهنما مراجعه کنید.
5. مجوزدهی.
   - WebSockets مجوزدهی را مدیریت نمی‌کنند، آزمایش‌های معمول مجوزدهی جعبه‌سیاه باید انجام شوند. به بخش‌های [آزمایش مجوزدهی](../05-Authorization_Testing/README.md) این راهنما مراجعه کنید.
6. پاک‌سازی ورودی.
   - از تب WebSocket در [ZAP](https://www.zaproxy.org) برای بازپخش و فاز کردن درخواست‌ها و پاسخ‌های WebSocket استفاده کنید. به بخش‌های [آزمایش اعتبارسنجی داده](../07-Input_Validation_Testing/README.md) این راهنما مراجعه کنید.

#### مثال ۱

وقتی شناسایی کردیم برنامه از WebSockets استفاده می‌کند (همان‌طور که در بالا شرح داده شد) می‌توانیم از [OWASP Zed Attack Proxy (ZAP)](https://www.zaproxy.org) برای رهگیری درخواست و پاسخ‌های WebSocket استفاده کنیم. بعد می‌توان از ZAP برای بازپخش و فاز کردن درخواست‌ها/پاسخ‌های WebSocket استفاده کرد.

![ZAP WebSockets](images/OWASP_ZAP_WebSockets.png)\
*شکل 4.11.10-1: ZAP WebSockets*

#### مثال ۲

با یک کلاینت WebSocket (یکی را می‌توانید در بخش [ابزارها](#%D8%A7%D8%A8%D8%B2%D8%A7%D8%B1%D9%87%D8%A7) در زیر پیدا کنید) تلاش کنید به سرور WebSocket راه‌دور وصل شوید. اگر اتصال مجاز بود، ممکن است سرور WebSocket هدر مبدأ دست‌دهی WebSocket را بررسی نکند. تلاش کنید درخواست‌های قبلاً رهگیری‌شده را بازپخش کنید تا تأیید شوید ارتباط WebSocket بین‌دامنه‌ای ممکن است.

![کلاینت WebSocket](images/WebSocket_Client.png)\
*شکل 4.11.10-2: کلاینت WebSocket*

### آزمایش جعبه‌خاکستری

آزمایش جعبه‌خاکستری مشابه آزمایش جعبه‌سیاه است. در آزمایش جعبه‌خاکستری، آزمایش‌کننده نفوذ دانش جزئی از برنامه دارد. تنها تفاوت اینجاست که ممکن است مستندات API برای برنامهٔ مورد آزمایش داشته باشید که شامل درخواست‌ها و پاسخ‌های مورد انتظار WebSocket باشد.

## ابزارها

- [OWASP Zed Attack Proxy (ZAP)](https://www.zaproxy.org)
- [WebSocket Client](https://github.com/ethicalhack3r/scripts/blob/master/WebSockets.html)
- [Google Chrome Simple WebSocket Client](https://chrome.google.com/webstore/detail/simple-websocket-client/pfdhoblngboilpfeibdedpjgfnlcodoo?hl=en)

## منابع

- [HTML5 Rocks - Introducing WebSockets: Bringing Sockets to the Web](https://www.html5rocks.com/en/tutorials/websockets/basics/)
- [W3C - The WebSocket API](https://html.spec.whatwg.org/multipage/web-sockets.html#network)
- [IETF - The WebSocket Protocol](https://tools.ietf.org/html/rfc6455)
- [Christian Schneider - Cross-Site WebSocket Hijacking (CSWSH)](http://www.christian-schneider.net/CrossSiteWebSocketHijacking.html)
- [Jussi-Pekka Erkkilä - WebSocket Security Analysis (PDF)](http://juerkkil.iki.fi/files/writings/websocket2012.pdf)
- [Robert Koch- On WebSockets in Penetration Testing](http://www.ub.tuwien.ac.at/dipl/2013/AC07815487.pdf)
- [DigiNinja - OWASP ZAP and Web Sockets](http://www.digininja.org/blog/zap_web_sockets.php)
