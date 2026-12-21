# منبع ابزارهای آزمایش

*Testing Tools Resource*

## آزمایش عمومی وب

- [OWASP ZAP](https://www.zaproxy.org)
  - Zed Attack Proxy (ZAP) یک ابزار آزمایش نفوذ یکپارچه و آسان برای پیدا کردن آسیب‌پذیری در برنامه‌های وب است. طوری طراحی شده که توسط افرادی با طیف گسترده‌ای از تجربه امنیتی استفاده شود و به همین دلیل برای توسعه‌دهندگانی که در آزمایش نفوذ تازه‌کارند و آزمایش‌کنندگان کارکردی ایده‌آل است.
  - ZAP اسکنرهای خودکار و همچنین مجموعه‌ای از ابزارها را ارائه می‌دهد که اجازه می‌دهند آسیب‌پذیری‌های امنیتی را به‌صورت دستی پیدا کنید.
- [Burp Proxy](https://www.portswigger.net/Burp/)
  - Burp Proxy یک سرور پروکسی واسط برای آزمایش امنیتی برنامه‌های وب است؛ اجازه می‌دهد همهٔ ترافیک HTTP(S) را که در هر دو جهت عبور می‌کند رهگیری و تغییر دهید، می‌تواند با گواهی‌های سفارشی SSL و کلاینت‌هایی که از پروکسی پشتیبانی نمی‌کنند کار کند.
- [Firefox HTTP Header Live](https://addons.mozilla.org/en-US/firefox/addon/http-header-live)
  - مشاهدهٔ هدرهای HTTP یک صفحه و هنگام مرور وب.
- [Firefox Tamper Data](https://addons.mozilla.org/en-US/firefox/addon/tamper-data-for-ff-quantum/)
  - با استفاده از Tamper Data هدرهای HTTP/HTTPS و پارامترهای POST را ببینید و تغییر دهید.
- [Firefox Web Developer](https://addons.mozilla.org/en-US/firefox/addon/web-developer/)
  - افزونهٔ Web Developer ابزارهای مختلف توسعه وب را به مرورگر اضافه می‌کند.
- [w3af](https://w3af.org)
  - w3af یک چارچوب حمله و ممیزی برنامه وب است. هدف پروژه پیدا کردن و بهره‌برداری از آسیب‌پذیری‌های برنامه وب است.
- [Chrome Web Developer](https://chrome.google.com/webstore/detail/bfbameneiokkgbdmiekhjnmfkcnldhhm)
  - افزونهٔ Web Developer یک دکمهٔ نوار ابزار با ابزارهای مختلف توسعه وب به مرورگر اضافه می‌کند. این نسخهٔ رسمی منتقل‌شدهٔ (port) افزونهٔ Web Developer برای کروم است.
- [HTTP Request Maker](https://chrome.google.com/webstore/detail/kajfghlhfkcocafkcjlajldicbikpgnp?hl=en-US)
  - Request Maker ابزاری برای آزمایش نفوذ است. با آن به‌راحتی می‌توانید درخواست‌هایی را که صفحات وب می‌فرستند ضبط کنید، در URL، هدرها و دادهٔ POST دست‌کاری کنید و البته درخواست‌های جدید بسازید.
- [Cookie Editor](https://chrome.google.com/webstore/detail/fngmhnnpilhplaeedifhccceomclgfbg?hl=en-US)
  - Edit This Cookie یک مدیر کوکی است. می‌توانید کوکی‌ها را اضافه، حذف، ویرایش، جست‌وجو، محافظت و مسدود کنید.
- [Session Manager](https://chrome.google.com/webstore/detail/session-manager/mghenlmbmjcpehccoangkdpagbcbkdpc)
  - با Session Manager می‌توانید سریع وضعیت کنونی مرورگرتان را ذخیره کنید و هر وقت لازم بود آن را بارگذاری کنید. می‌توانید چند نشست را مدیریت کنید، آن‌ها را در کتابخانهٔ نشست تغییر نام دهید یا حذف کنید. هر نشست وضعیت مرورگر را در زمان ساخت آن به یاد می‌آورد؛ یعنی تب‌ها و پنجره‌های باز.

### آزمایش آسیب‌پذیری‌های خاص

#### آزمایش امنیت جاوااسکریپت، DOM XSS

- [BlueClosure BC Detect](https://www.blueclosure.com)

#### آزمایش تزریق SQL

- [Bernardo Damele A. G.: sqlmap, automatic SQL injection tool](http://sqlmap.org/)

#### آزمایش Oracle

- [Toad for Oracle](https://www.quest.com/toad)

#### آزمایش SSL

- [O-Saft](https://github.com/OWASP/O-Saft)
- [sslyze](https://github.com/iSECPartners/sslyze)
- [TestSSLServer](https://www.bolet.org/TestSSLServer/)
- [SSLScan](https://sourceforge.net/projects/sslscan/)
- [SSLScan windows](https://github.com/rbsec/sslscan/releases)
- [SSLLabs](https://www.ssllabs.com/ssltest/)

#### آزمایش حملات نیروی بی‌رحم

##### کرکرهای رمز عبور

- [John the Ripper](https://www.openwall.com/john/)
- [HashCat](https://hashcat.net/hashcat/)

##### نیروی بی‌رحم راه‌دور

- [Patator](https://github.com/lanjelot/patator)
- [THC Hydra](https://github.com/vanhauser-thc/thc-hydra)

#### آزمایش سرریز بافر

- [OllyDbg](http://www.ollydbg.de)
  - «یک دیباگر مبتنی بر ویندوز که برای تحلیل آسیب‌پذیری‌های سرریز بافر استفاده می‌شود»
- [Spike](https://www.immunitysec.com/downloads/SPIKE2.9.tgz)
  - یک چارچوب فازر که می‌تواند برای کشف آسیب‌پذیری‌ها و انجام آزمایش طول ورودی به کار رود.
- [Brute Force Binary Tester (BFB)](https://sourceforge.net/projects/bfbtester/)
  - یک ابزار بررسی پیش‌دستانهٔ فایل‌های باینری.
- [Metasploit](https://www.metasploit.com/)
  - یک چارچوب توسعهٔ سریع بهره‌برداری (exploit) و آزمایش.

#### فازر

- [Wfuzz](https://github.com/xmendez/wfuzz)

#### گوگلینگ

- [Bishop Fox's Google Hacking Diggity Project](https://resources.bishopfox.com/resources/tools/google-hacking-diggity/)
- [Google Hacking database](https://www.exploit-db.com/google-hacking-database/)

#### HTTP کند

- [Slowloris](https://github.com/gkbrk/slowloris)
- [slowhttptest](https://github.com/shekyan/slowhttptest)

## ابزارهای تجاری آزمایش جعبه‌سیاه

- [NGS Typhon](https://www.nccgroup.trust/uk/our-services/cyber-security/technology-solutions/)
- [HCL AppScan](https://www.hcltechsw.com/products/appscan)
- [Burp Intruder](https://portswigger.net/burp)
- [Acunetix Web Vulnerability Scanner](https://www.acunetix.com)
- [MaxPatrol Security Scanner](https://www.ptsecurity.com/ww-en/products/maxpatrol/)
- [Parasoft SOAtest (more QA-type tool)](https://www.parasoft.com/products/soatest)
- [N-Stalker Web Application Security Scanner](https://www.nstalker.com)
- [SoapUI (Web Service security testing)](https://www.soapui.org/security-testing/getting-started.html)
- [Netsparker](https://www.netsparker.com/web-vulnerability-scanner/)
- [SAINT](https://www.carson-saint.com/)
- [QualysGuard WAS](https://www.qualys.com/apps/web-app-scanning/)
- [IndusFace WAS](https://www.indusface.com/web-application-scanning.php)
- [Fortify WebInspect](https://www.microfocus.com/en-us/solutions/application-security)

### توزیع‌های لینوکس

- [Kali](https://www.kali.org/)
- [Parrot](https://www.parrotsec.org/)
- [Samurai](https://github.com/SamuraiWTF/samuraiwtf)
- [Santoku](https://sourceforge.net/projects/santoku/)
- [BlackArch](https://blackarch.org/downloads.html)
- [PenToo](https://www.pentoo.ch/)

## تحلیل‌گرهای کد منبع

### متن‌باز / رایگان

- [Spotbugs](https://spotbugs.github.io/)
- [Find Security Bugs](https://find-sec-bugs.github.io/)
- [FlawFinder](https://dwheeler.com/flawfinder/)
- [phpcs-security-audit](https://github.com/squizlabs/PHP_CodeSniffer)
- [PMD](https://pmd.github.io/)
- [Microsoft’s FxCop](https://docs.microsoft.com/en-us/visualstudio/code-quality/install-fxcop-analyzers?view=vs-2019)
- [SonarQube](https://www.sonarqube.org/)
- [W3af](https://w3af.org/)

### تجاری

- [Checkmarx CxSuite](https://www.checkmarx.com/)
- [GrammaTech](https://www.grammatech.com/)
- [ITS4](https://testarmy.com/en/)
- [ParaSoft](https://www.parasoft.com/)
- [Virtual Forge CodeProfiler for ABAP](https://www.virtualforge.com/de/codeprofiler-for-abap)
- [Veracode](https://www.veracode.com/)
- [Peach Fuzzer](https://www.peach.tech/)
- [Burp Suite](https://portswigger.net/burp/)
- [Fortify SCA](https://www.microfocus.com/en-us/solutions/application-security)

## ابزارهای آزمایش پذیرش

ابزارهای آزمایش پذیرش برای تأیید عملکرد برنامه‌های وب استفاده می‌شوند. برخی رویکرد اسکریپتی را دنبال می‌کنند و معمولاً از یک چارچوب آزمایش واحد برای ساخت مجموعه‌ها و موارد آزمایش استفاده می‌کنند. بیشتر، اگر نگوییم همه، می‌توانند برای انجام آزمایش‌های خاص امنیتی علاوه بر آزمایش‌های عملکردی سازگار شوند.

- [BDD Security](https://github.com/continuumsecurity/bdd-security)

### ابزارهای متن‌باز

- [HtmlUnit](http://htmlunit.sourceforge.net)
  - یک چارچوب مبتنی بر جاوا و JUnit که از Apache HttpClient به‌عنوان لایهٔ انتقال استفاده می‌کند.
  - بسیار قدرتمند و پیکربندی‌پذیر است و به‌عنوان موتور برای تعدادی از ابزارهای آزمایش دیگر استفاده می‌شود.
- [Selenium](https://www.seleniumhq.org/)
  - یک چارچوب آزمایش چندسکویی مبتنی بر جاوااسکریپت است و رابط گرافیکی (GUI) برای ساخت آزمایش‌ها ارائه می‌دهد.

## ابزارهای دیگر

### تحلیل باینری

- [Veracode](https://www.veracode.com)

### آینه‌سازی سایت

- [wget](https://www.gnu.org/software/wget/)
- [Wget for windows](http://gnuwin32.sourceforge.net/packages/wget.htm)
- [curl](https://curl.haxx.se/)
