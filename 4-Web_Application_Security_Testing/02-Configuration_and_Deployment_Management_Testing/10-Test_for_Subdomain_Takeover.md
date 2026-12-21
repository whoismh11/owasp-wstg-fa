# آزمایش تصاحب زیردامنه

*Test for Subdomain Takeover*

|شناسه          |
|------------|
|WSTG-CONF-10|

## خلاصه

اگر این آسیب‌پذیری با موفقیت بهره‌برداری شود، مهاجم می‌تواند زیردامنه قربانی را تصاحب کند و کنترل آن را به دست بگیرد. این حمله به دو شرط متکی است:

1. رکورد زیردامنه قربانی روی سرور DNS خارجی طوری پیکربندی شده باشد که به یک منبع، سرویس خارجی یا نقطه پایانی اشاره کند که وجود ندارد یا فعال نیست. گسترش محصولات XaaS (هر چیزی به‌عنوان سرویس) و سرویس‌های ابری عمومی، اهداف بالقوه زیادی پیش روی مهاجم می‌گذارد.
2. ارائه‌دهنده سرویسی که آن منبع، سرویس خارجی یا نقطه پایانی را میزبانی می‌کند، مالکیت زیردامنه را درست بررسی نمی‌کند.

اگر تصاحب زیردامنه موفق باشد، مهاجم می‌تواند کارهای زیادی انجام دهد: محتوای مخرب منتشر کند، فیشینگ کند، کوکی‌های نشست کاربر و اعتبارنامه‌ها را بدزدد و غیره. این آسیب‌پذیری را می‌توان روی انواع رکوردهای منبع DNS به کار برد؛ از جمله `A`، `CNAME`، `MX`، `NS` و `TXT`. از نظر شدت، تصاحب زیردامنه از نوع `NS` — که البته کمتر محتمل است — بیشترین اثر را دارد، چون حمله موفق می‌تواند کنترل کامل کل ناحیه DNS و دامنه قربانی را به دست مهاجم بدهد.

### گیت هاب (GitHub)

1. قربانی (victim.com) از GitHub برای توسعه استفاده می‌کند و برای دسترسی به آن، یک رکورد DNS (`coderepo.victim.com`) تنظیم کرده است.
2. قربانی تصمیم می‌گیرد مخزن کدش را از GitHub به یک پلتفرم تجاری منتقل کند، اما رکورد `coderepo.victim.com` را از سرور DNS خود پاک نمی‌کند.
3. مهاجم متوجه می‌شود `coderepo.victim.com` روی GitHub میزبانی می‌شود و با حساب GitHub خودش، از طریق GitHub Pages آن زیردامنه را به نام خود می‌کند.

### دامنه منقضی‌شده (Expired Domain)

1. قربانی (victim.com) مالک دامنه دیگری (victimotherdomain.com) هم هست و با یک رکورد CNAME به نام www، آن را به دامنه دیگر ارجاع می‌دهد (`www.victim.com` --> `victimotherdomain.com`).
2. بعد از مدتی، victimotherdomain.com منقضی می‌شود و هر کسی می‌تواند آن را ثبت کند. چون رکورد CNAME از ناحیه DNS دامنه victim.com حذف نشده است، هر کسی که `victimotherdomain.com` را ثبت کند، تا وقتی رکورد DNS وجود دارد کنترل کاملی روی `www.victim.com` خواهد داشت.

## اهداف آزمایش

- همه دامنه‌های ممکن (قبلی و فعلی) را فهرست‌برداری کنید.
- دامنه‌های فراموش‌شده یا بدپیکربندی‌شده را پیدا کنید.

## چگونه آزمایش کنیم

### آزمایش جعبه‌سیاه (Black-Box Testing)

قدم اول این است که سرورهای DNS قربانی و رکوردهای منبع آن را فهرست‌برداری کنید. راه‌های زیادی برای این کار هست؛ مثلاً فهرست‌کردن زیردامنه‌ها با یک واژه‌نامه از زیردامنه‌های رایج، brute force روی DNS، یا استفاده از موتورهای جست‌وجوی وب و دیگر منابع اطلاعاتی OSINT.

آزمایش‌کننده با دستور `dig` به دنبال پیام‌های پاسخ زیر از سرور DNS می‌گردد؛ هر کدام از این پیام‌ها یعنی باید موضوع را بیشتر بررسی کرد:

- `NXDOMAIN`
- `SERVFAIL`
- `REFUSED`
- `no servers could be reached.`

#### آزمایش DNS A، تصاحب زیردامنه رکورد CNAME (Testing DNS A, CNAME Record Subdomain Takeover)

اول یک فهرست‌برداری اولیه از DNS دامنه قربانی (`victim.com`) با `dnsrecon` انجام دهید:

```bash
$ ./dnsrecon.py -d victim.com
[*] Performing General Enumeration of Domain: victim.com
...
[-] DNSSEC is not configured for victim.com
[*]      A subdomain.victim.com 192.30.252.153
[*]      CNAME subdomain1.victim.com fictioussubdomain.victim.com
...
```

مشخص کنید کدام رکوردهای منبع DNS مرده‌اند و به سرویس‌های غیرفعال یا استفاده‌نشده اشاره می‌کنند. برای رکورد `CNAME` با دستور `dig` بررسی کنید:

```bash
$ dig CNAME fictioussubdomain.victim.com
; <<>> DiG 9.10.3-P4-Ubuntu <<>> ns victim.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 42950
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
```

پاسخ DNS زیر نشان می‌دهد باید موضوع را بیشتر بررسی کنید: `NXDOMAIN`.

برای آزمایش رکورد `A`، در پایگاه داده whois جست‌وجو کنید تا ببینید ارائه‌دهنده سرویس GitHub است:

```bash
$ whois 192.30.252.153 | grep "OrgName"
OrgName: GitHub, Inc.
```

بعد `subdomain.victim.com` را باز کنید یا یک درخواست HTTP GET بفرستید؛ اگر پاسخ «404 - File not found» برگشت، نشانه روشنی از آسیب‌پذیری است.

![پاسخ «404 - File not found» از GitHub](images/subdomain_takeover_ex1.jpeg)\
*شکل 4.2.10-1: پاسخ «404 - File not found» از GitHub*

آزمایش‌کننده با GitHub Pages دامنه را به نام خود می‌کند:

![تصاحب دامنه در GitHub](images/subdomain_takeover_ex2.jpeg)\
*شکل 4.2.10-2: تصاحب دامنه در GitHub*

#### آزمایش تصاحب زیردامنه رکورد NS (Testing NS Record Subdomain Takeover)

همه nameserverهای دامنه مورد آزمایش را پیدا کنید:

```bash
$ dig ns victim.com +short
ns1.victim.com
nameserver.expireddomain.com
```

در این مثال ساختگی، با استعلام از ثبت‌کننده دامنه بررسی کنید آیا `expireddomain.com` فعال است یا نه. اگر دامنه برای خرید آزاد باشد، زیردامنه آسیب‌پذیر است.

پاسخ‌های DNS زیر نشان می‌دهند باید موضوع را بیشتر بررسی کنید: `SERVFAIL` یا `REFUSED`.

### آزمایش جعبه‌خاکستری (Gray-Box Testing)

در این حالت فایل ناحیه DNS در دسترس آزمایش‌کننده است، پس نیازی به فهرست‌برداری DNS نیست. روش آزمایش همان است.

## اصلاح

برای کم‌کردن خطر تصاحب زیردامنه، رکورد(های) منبع DNS آسیب‌پذیر را از ناحیه DNS پاک کنید. نظارت مستمر و بررسی دوره‌ای هم به‌عنوان بهترین روش توصیه می‌شود.

## ابزارها

- [dig - man page](https://linux.die.net/man/1/dig)
- [recon-ng - Web Reconnaissance framework](https://github.com/lanmaster53/recon-ng)
- [theHarvester - OSINT intelligence gathering tool](https://github.com/laramies/theHarvester)
- [Sublist3r - OSINT subdomain enumeration tool](https://github.com/aboul3la/Sublist3r)
- [dnsrecon - DNS Enumeration Script](https://github.com/darkoperator/dnsrecon)
- [OWASP Amass DNS enumeration](https://github.com/OWASP/Amass)

## منابع

- [HackerOne - A Guide To Subdomain Takeovers](https://www.hackerone.com/blog/Guide-Subdomain-Takeovers)
- [Subdomain Takeover: Basics](https://0xpatrik.com/subdomain-takeover-basics/)
- [Subdomain Takeover: Going beyond CNAME](https://0xpatrik.com/subdomain-takeover-ns/)
- [OWASP AppSec Europe 2017 - Frans Rosén: DNS hijacking using cloud providers – no verification needed](https://2017.appsec.eu/presos/Developer/DNS%20hijacking%20using%20cloud%20providers%20%E2%80%93%20no%20verification%20needed%20-%20Frans%20Rosen%20-%20OWASP_AppSec-Eu_2017.pdf)
