# مقدمه‌ای بر منطق کسب‌وکار

*Introduction to Business Logic*

آزمایش نقص‌های منطق کسب‌وکار در یک برنامه وب پویا و چندکاره، نیازمند روش‌هایی غیرمعمول و خلاقانه است. فرض کنید سازوکار احراز هویت یک برنامه طوری طراحی شده که کاربر برای احراز هویت باید مراحل 1، 2 و 3 را دقیقاً به همین ترتیب طی کند. حالا اگر کاربر از مرحلهٔ 1 مستقیم به مرحلهٔ 3 برود چه اتفاقی می‌افتد؟ در این مثال ساده، آیا برنامه دسترسی را باز می‌کند (Fail Open)، دسترسی را رد می‌کند، یا فقط با پیام خطای 500 از کار می‌افتد؟

مثال‌های زیادی می‌توان آورد، اما درس ثابت همهٔ آن‌ها این است: «خارج از چارچوب‌های معمول فکر کنید.» اسکنر آسیب‌پذیری نمی‌تواند این نوع آسیب‌پذیری را تشخیص دهد و کشف آن به مهارت و خلاقیت آزمایش‌کننده نفوذ وابسته است. به‌علاوه، این نوع آسیب‌پذیری معمولاً یکی از سخت‌ترین موارد برای شناسایی است و اغلب مختص همان برنامه است، اما در عین حال در صورت بهره‌برداری، معمولاً یکی از مخرب‌ترین آسیب‌پذیری‌ها نیز به شمار می‌رود.

طبقه‌بندی نقص‌های منطق کسب‌وکار کمتر مطالعه شده است؛ هرچند بهره‌برداری از این نقص‌ها در سیستم‌های واقعی بسیار رخ می‌دهد و پژوهشگران زیادی در حوزه آسیب‌پذیری‌های کاربردی آن‌ها را بررسی می‌کنند. بیشترین تمرکز بر برنامه‌های وب است. در جامعهٔ امنیتی بحث وجود دارد که آیا این مشکلات واقعاً مفاهیم جدیدی هستند یا صرفاً گونه‌هایی از اصول شناخته‌شده به شمار می‌روند.

آزمایش نقص‌های منطق کسب‌وکار شبیه آزمایش‌هایی است که آزمایش‌کنندگان عملکردی انجام می‌دهند و روی آزمایش منطقی یا ماشین حالت محدود تمرکز دارند. این نوع آزمایش از متخصصان امنیت می‌طلبد کمی متفاوت فکر کنند، سناریوهای سوءاستفاده طراحی کنند و از بسیاری از تکنیک‌های رایج آزمایش‌کنندگان عملکردی بهره بگیرند. خودکارسازی سناریوهای سوءاستفاده از منطق کسب‌وکار ممکن نیست و همچنان یک هنر دستی است که به مهارت آزمایش‌کننده و شناخت کامل او از فرایند کسب‌وکار و قواعد آن وابسته است.

## محدودیت‌ها و قواعد کسب‌وکار

قواعد کارکرد کسب‌وکاری را که برنامه ارائه می‌دهد در نظر بگیرید. آیا محدودیت یا قاعده‌ای برای رفتار کاربران وجود دارد؟ سپس بررسی کنید که آیا برنامه این قواعد را اعمال می‌کند یا نه. اگر با کسب‌وکار آشنا باشید، شناسایی موارد آزمایش و تحلیل برای تأیید رفتار برنامه معمولاً نسبتاً ساده است. اما اگر آزمایش‌کنندهٔ شخص ثالث هستید، باید از عقل سلیم خود کمک بگیرید و از تیم کسب‌وکار بپرسید آیا برنامه باید اجازهٔ انجام عملیات مختلف را بدهد یا نه.

گاهی در برنامه‌های بسیار پیچیده، آزمایش‌کننده در ابتدا درک کاملی از همهٔ جنبه‌های برنامه ندارد. در چنین شرایطی، بهتر است از مشتری بخواهید برنامه را برایتان تشریح کند تا پیش از شروع آزمایش واقعی، درک بهتری از محدودیت‌ها و عملکرد موردنظر آن پیدا کنید. به‌علاوه، اگر امکان دارد در طول آزمایش کانال ارتباطی مستقیمی با توسعه‌دهندگان داشته باشید؛ این کار در صورت بروز سؤال دربارهٔ عملکرد برنامه بسیار کمک‌کننده است.

## چالش‌های آزمایش منطق

ابزارهای خودکار در درک «بافت» مشکل دارند؛ بنابراین انجام این نوع آزمایش‌ها بر عهدهٔ انسان است. مثال‌های زیر نشان می‌دهند که درک عملکرد برنامه، قصد توسعه‌دهنده و کمی تفکر خلاقانهٔ خارج از چارچوب‌های معمول چگونه می‌تواند منطق برنامه را بشکند. مثال اول با یک دست‌کاری سادهٔ پارامتر شروع می‌شود و مثال دوم نمونه‌ای واقعی از یک فرایند چندمرحله‌ای است که برنامه را به‌طور کامل دور می‌زند.

**مثال 1**:

فرض کنید یک سایت تجارت الکترونیک به کاربران اجازه می‌دهد کالا برای خرید انتخاب کنند، صفحهٔ خلاصه را ببینند و بعد پرداخت را انجام دهند. اگر مهاجم بتواند با همان نشست معتبر خود به صفحهٔ خلاصه برگردد، هزینهٔ یک کالا را کمتر تزریق کند، معامله را تمام کند و بعد تسویه کند، چه اتفاقی می‌افتد؟

**مثال 2**:

نگه داشتن یا قفل کردن منابع و جلوگیری از خرید دیگران به‌صورت آنلاین ممکن است باعث شود مهاجمان کالاها را با قیمت پایین‌تری بخرند. راهکار مقابله با این مشکل، پیاده‌سازی timeout و سازوکارهایی است که مطمئن شوند فقط قیمت درست از مشتری دریافت می‌شود.

**مثال 3**:

اگر کاربر بتواند معامله‌ای مرتبط با حساب باشگاه/وفاداری خود را شروع کند و بعد از این‌که امتیازها به حسابش اضافه شدند از معامله خارج شود، چه اتفاقی می‌افتد؟ آیا امتیازها/اعتبارها همچنان در حساب او اعمال می‌شوند؟

## ابزارها

ابزارهایی برای آزمایش و تأیید این‌که فرایندهای کسب‌وکار در موقعیت‌های معتبر درست کار می‌کنند وجود دارد، اما این ابزارها قادر به تشخیص آسیب‌پذیری‌های منطقی نیستند. مثلاً ابزارها راهی ندارند که تشخیص دهند آیا کاربر می‌تواند جریان فرایند کسب‌وکار را با ویرایش پارامترها، حدس زدن نام منابع یا افزایش سطح دسترسی برای دسترسی به منابع محدودشده دور بزند یا نه، و سازوکاری هم ندارند که به آزمایش‌کنندگان انسانی کمک کند به چنین وضعیتی مشکوک شوند.

انواع رایج ابزارهایی که می‌توانند در شناسایی مشکلات منطق کسب‌وکار مفید باشند، در ادامه آمده است.

هنگام نصب افزونه‌ها، همیشه به مجوزهایی که درخواست می‌کنند و عادت‌های خود در استفاده از مرورگر دقت کنید.

### پروکسی واسط

برای مشاهدهٔ بلوک‌های درخواست و پاسخ ترافیک HTTP

- [OWASP Zed Attack Proxy](https://www.zaproxy.org)
- [Burp Proxy](https://portswigger.net/burp)

### افزونه‌های مرورگر وب

برای مشاهده و تغییر هدرهای HTTP/HTTPS، پارامترهای POST و مشاهدهٔ DOM مرورگر

- [Tamper Data for FF Quantum](https://addons.mozilla.org/en-US/firefox/addon/tamper-data-for-ff-quantum)
- [Tamper Chrome (for Google Chrome)](https://chrome.google.com/webstore/detail/tamper-chrome-extension/hifhgpdkfodlpnlmlnmhchnkepplebkb)

## ابزارهای آزمایشی متفرقه

- [Web Developer toolbar](https://chrome.google.com/webstore/detail/bfbameneiokkgbdmiekhjnmfkcnldhhm)
  - افزونهٔ Web Developer یک دکمه به نوار ابزار مرورگر اضافه می‌کند که شامل ابزارهای متنوع توسعه وب است. این نسخه، پورت رسمی افزونهٔ Web Developer فایرفاکس است.
- [HTTP Request Maker for Chrome](https://chrome.google.com/webstore/detail/kajfghlhfkcocafkcjlajldicbikpgnp)
- [HTTP Request Maker for Firefox](https://addons.mozilla.org/en-US/firefox/addon/http-request-maker)
  - Request Maker ابزاری برای تست نفوذ است. با آن به‌راحتی می‌توانید درخواست‌هایی را که صفحات وب می‌فرستند ضبط کنید، در URL، هدرها و دادهٔ POST دست‌کاری کنید و البته درخواست‌های جدید بسازید.
- [Cookie Editor for Chrome](https://chrome.google.com/webstore/detail/fngmhnnpilhplaeedifhccceomclgfbg)
- [Cookie Editor for Firefox](https://addons.mozilla.org/en-US/firefox/addon/cookie-editor)
  - Cookie Editor یک مدیر کوکی است. می‌توانید کوکی‌ها را اضافه، حذف، ویرایش، جست‌وجو، محافظت و مسدود کنید.

## منابع

### مقالات سفید (Whitepapers)

- [The Common Misuse Scoring System (CMSS): Metrics for Software Feature Misuse Vulnerabilities - NISTIR 7864](https://csrc.nist.gov/publications/detail/nistir/7864/final)
- [Finite State testing of Graphical User Interfaces, Fevzi Belli](https://pdfs.semanticscholar.org/b57c/6c8022abfd2cb17ec785d3622027b3edfaaf.pdf)
- [Principles and Methods of Testing Finite State Machines - A Survey, David Lee, Mihalis Yannakakis](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.380.3405&rep=rep1&type=pdf)
- [Security Issues in Online Games, Jianxin Jeff Yan and Hyun-Jin Choi](https://www.researchgate.net/publication/220677013_Security_issues_in_online_games)
- [Securing Virtual Worlds Against Real Attack, Dr. Igor Muttik, McAfee](https://www.info-point-security.com/open_downloads/2008/McAfee_wp_online_gaming_0808.pdf)
- [Seven Business Logic Flaws That Put Your Website At Risk – Jeremiah Grossman Founder and CTO, WhiteHat Security](https://www.slideshare.net/jeremiahgrossman/seven-business-logic-flaws-that-put-your-website-at-risk-harvard-07062008)
- [Toward Automated Detection of Logic Vulnerabilities in Web Applications - Viktoria Felmetsger Ludovico Cavedon Christopher Kruegel Giovanni Vigna](https://www.usenix.org/legacy/event/sec10/tech/full_papers/Felmetsger.pdf)

### مرتبط با OWASP

- [How to Prevent Business Flaws Vulnerabilities in Web Applications, Marco Morana](http://www.slideshare.net/marco_morana/issa-louisville-2010morana)

### سایت‌های مفید

- [Abuse of Functionality](http://projects.webappsec.org/w/page/13246913/Abuse-of-Functionality)
- [Business logic](https://en.wikipedia.org/wiki/Business_logic)
- [Business Logic Flaws and Yahoo Games](http://jeremiahgrossman.blogspot.com/2006/12/business-logic-flaws.html)
- [CWE-840: Business Logic Errors](https://cwe.mitre.org/data/definitions/840.html)
- [Defying Logic: Theory, Design, and Implementation of Complex Systems for Testing Application Logic](https://pdfs.semanticscholar.org/d14a/18f08f6488f903f2f691a1d159e95d8ee04f.pdf)
- [Software Testing Lifecycle](http://softwaretestingfundamentals.com/software-testing-life-cycle/)

### کتاب‌ها

- [The Decision Model: A Business Logic Framework Linking Business and Technology, By Barbara Von Halle, Larry Goldberg, Published by CRC Press, ISBN1420082817 (2010)](https://isbnsearch.org/isbn/1420082817)
