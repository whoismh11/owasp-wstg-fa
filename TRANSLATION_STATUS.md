# وضعیت ترجمه فارسی — OWASP WSTG v4.2

- **منبع قطعی:** نسخه پایدار [v4.2](https://github.com/OWASP/wstg/tree/v4.2) پروژه OWASP/WSTG (پوشه `document`)
- **قواعد ترجمه:** [TRANSLATION_GUIDE.md](TRANSLATION_GUIDE.md)
- **هدف:** آینه کامل ۱۳۸ فایل Markdown نسخه v4.2، فایل‌به‌فایل و هم‌نام با منبع.
- **انتشار فعلی:** Release ‏`v4.2-fa.1` روی گیت‌هاب — https://github.com/whoismh11/owasp-wstg-fa/releases/tag/v4.2-fa.1

## نتیجه ممیزی اولیه (پیش از بازنویسی بر مبنای v4.2)

| مورد | وضعیت پیش از اصلاح |
|---|---|
| فایل‌های Markdown موجود فارسی | ۳۷ فایل از ۱۳۸ فایل v4.2 (۱۰۵ فایل غایب، حدود ۱۱۵ هزار کلمه انگلیسی) |
| پوشش | فقط فصل ۴ تا 4.4.1؛ فصل‌های 0، 1، 2، 3، 5 و پیوست‌ها غایب بودند |
| فایل‌های خارج از v4.2 | `4.2.12` (CSP)، `4.2.13` (Path Confusion) و `OWASP_Top10` مربوط به نسخه‌های بعد از 4.2 بودند و حذف شدند |
| نام فایل ناهماهنگ | `05-Review_Web_Page_...` به نام v4.2 یعنی `05-Review_Webpage_...` تغییر نام داده شد |
| Stubهای نسخه‌های بعد از 4.2 | فایل‌های `4.2.8` (RIA) و `4.4.1` که در نسخه‌های جدید حذف/ادغام شده‌اند، در v4.2 کامل‌اند و باید کامل ترجمه شوند |
| انحراف از v4.2 | محتوای `4.1.10` با v4.2 کاملاً متفاوت و طولانی‌تر بود (از نسخه دیگری آمده بود) و از نو ترجمه می‌شود |
| تصویرهای غایب نسبت به v4.2 | ۴۸ تصویر کپی شد |
| لینک نسبی شکسته | ۵ مورد (عمدتاً به فایل‌های غایب فصل‌های بعدی) |
| قالب عنوان قدیمی | `# English (fa-IR)` + خط فارسی در هر ۳۷ فایل؛ با قالب جدید راهنما جایگزین می‌شود |
| نویسه جهت دستی | ۴۷ مورد `&#x202b;` در متن که باید حذف شوند |
| خطاهای معنایی نمونه | «نژاد» به‌جای Race Condition، «لکه‌دار» به‌جای Taint، «سمت مشتری» به‌جای Client-side، «جلسه» به‌جای Session، «مسیرهای اجرای نقشه» به‌جای Map Execution Paths |

## فازبندی تکمیل

- **فاز ۱ (تکمیل‌شده):** فصل‌های 0، 1، 2، 3 و بخش‌های 4.0 تا 4.4.
- **فاز ۲ (تکمیل‌شده):** بخش‌های 4.5 تا 4.8.
- **فاز ۳ (تکمیل‌شده):** بخش‌های 4.9 تا 4.12.
- **فاز ۴ (تکمیل‌شده):** فصل 5 (گزارش‌نویسی) و پیوست‌های A تا F.

**وضعیت فعلی:** هر ۱۳۸ فایل نسخه v4.2 ترجمه، کنترل و با سبک «ترجمه روان و مفهومی» بازبینی شده‌اند (۰ فایل گمشده، ۰ ناهماهنگی heading/شناسه، ۰ لینک و لنگر شکسته).

ستون «وضعیت» برای هر فایل:
`تکمیل‌شده` یعنی ترجمه کامل فایل v4.2 با قالب راهنما، headingها و شناسه‌های هم‌سطح با منبع، لینک‌ها و لنگرهای سالم و نثر بازبینی‌شده موجود است.

## سوابق اصلاحات کلیدی پس از تکمیل

| مورد | اصلاح |
|---|---|
| زیرنویس شکل‌ها | یکدست‌سازی قالب `شکل بخش-شماره:` در همه فایل‌ها؛ اصلاح شمارهٔ شکل 4.1.8-1 که در منبع تکراری چاپ شده بود |
| لنگرهای درون‌فایلی | نگاشت همهٔ لنگرها به اسلاگ فارسی headingها (۰ لنگر شکسته با قاعدهٔ گیت‌هاب) |
| بلوک‌های کد | تطبیق بایت‌به‌بایت با v4.2 (از جمله املای `secretAcccessKey` منبع) |
| اصطلاحات | حذف «مشتری» به‌جای Client، «جلسه» به‌جای Session، «تست نفوذگر» و «حافظه نهان»؛ معیار در راهنما ثبت شد |
| موارد اضافه نسبت به v4.2 | حذف فایل‌های نسخه‌های بعد از 4.2 و مدخل‌های اضافهٔ منابع (HSTS و تصاحب زیردامنه) برای آینه دقیق |

## چک‌لیست فایل‌ها



### 0-Foreword

| فایل | وضعیت |
|---|---|
| [0-Foreword\README.md](0-Foreword/README.md) | تکمیل‌شده |

### 1-Frontispiece

| فایل | وضعیت |
|---|---|
| [1-Frontispiece\README.md](1-Frontispiece/README.md) | تکمیل‌شده |

### 2-Introduction

| فایل | وضعیت |
|---|---|
| [2-Introduction\README.md](2-Introduction/README.md) | تکمیل‌شده |

### 3-The_OWASP_Testing_Framework

| فایل | وضعیت |
|---|---|
| [3-The_OWASP_Testing_Framework\0-The_Web_Security_Testing_Framework.md](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md) | تکمیل‌شده |
| [3-The_OWASP_Testing_Framework\1-Penetration_Testing_Methodologies.md](3-The_OWASP_Testing_Framework/1-Penetration_Testing_Methodologies.md) | تکمیل‌شده |
| [3-The_OWASP_Testing_Framework\README.md](3-The_OWASP_Testing_Framework/README.md) | تکمیل‌شده |

### 4-Web_Application_Security_Testing

| فایل | وضعیت |
|---|---|
| [4-Web_Application_Security_Testing\00-Introduction_and_Objectives\README.md](4-Web_Application_Security_Testing/00-Introduction_and_Objectives/README.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\01-Conduct_Search_Engine_Discovery_Reconnaissance_for_Information_Leakage.md](4-Web_Application_Security_Testing/01-Information_Gathering/01-Conduct_Search_Engine_Discovery_Reconnaissance_for_Information_Leakage.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\02-Fingerprint_Web_Server.md](4-Web_Application_Security_Testing/01-Information_Gathering/02-Fingerprint_Web_Server.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\03-Review_Webserver_Metafiles_for_Information_Leakage.md](4-Web_Application_Security_Testing/01-Information_Gathering/03-Review_Webserver_Metafiles_for_Information_Leakage.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\04-Enumerate_Applications_on_Webserver.md](4-Web_Application_Security_Testing/01-Information_Gathering/04-Enumerate_Applications_on_Webserver.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\05-Review_Webpage_Content_for_Information_Leakage.md](4-Web_Application_Security_Testing/01-Information_Gathering/05-Review_Webpage_Content_for_Information_Leakage.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\06-Identify_Application_Entry_Points.md](4-Web_Application_Security_Testing/01-Information_Gathering/06-Identify_Application_Entry_Points.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\07-Map_Execution_Paths_Through_Application.md](4-Web_Application_Security_Testing/01-Information_Gathering/07-Map_Execution_Paths_Through_Application.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\08-Fingerprint_Web_Application_Framework.md](4-Web_Application_Security_Testing/01-Information_Gathering/08-Fingerprint_Web_Application_Framework.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\09-Fingerprint_Web_Application.md](4-Web_Application_Security_Testing/01-Information_Gathering/09-Fingerprint_Web_Application.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\10-Map_Application_Architecture.md](4-Web_Application_Security_Testing/01-Information_Gathering/10-Map_Application_Architecture.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\01-Information_Gathering\README.md](4-Web_Application_Security_Testing/01-Information_Gathering/README.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\01-Test_Network_Infrastructure_Configuration.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/01-Test_Network_Infrastructure_Configuration.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\02-Test_Application_Platform_Configuration.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/02-Test_Application_Platform_Configuration.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\03-Test_File_Extensions_Handling_for_Sensitive_Information.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/03-Test_File_Extensions_Handling_for_Sensitive_Information.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\05-Enumerate_Infrastructure_and_Application_Admin_Interfaces.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/05-Enumerate_Infrastructure_and_Application_Admin_Interfaces.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\06-Test_HTTP_Methods.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/06-Test_HTTP_Methods.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\07-Test_HTTP_Strict_Transport_Security.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/07-Test_HTTP_Strict_Transport_Security.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\08-Test_RIA_Cross_Domain_Policy.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/08-Test_RIA_Cross_Domain_Policy.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\09-Test_File_Permission.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/09-Test_File_Permission.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\10-Test_for_Subdomain_Takeover.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/10-Test_for_Subdomain_Takeover.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\11-Test_Cloud_Storage.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/11-Test_Cloud_Storage.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\02-Configuration_and_Deployment_Management_Testing\README.md](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/README.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\03-Identity_Management_Testing\01-Test_Role_Definitions.md](4-Web_Application_Security_Testing/03-Identity_Management_Testing/01-Test_Role_Definitions.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\03-Identity_Management_Testing\02-Test_User_Registration_Process.md](4-Web_Application_Security_Testing/03-Identity_Management_Testing/02-Test_User_Registration_Process.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\03-Identity_Management_Testing\03-Test_Account_Provisioning_Process.md](4-Web_Application_Security_Testing/03-Identity_Management_Testing/03-Test_Account_Provisioning_Process.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\03-Identity_Management_Testing\04-Testing_for_Account_Enumeration_and_Guessable_User_Account.md](4-Web_Application_Security_Testing/03-Identity_Management_Testing/04-Testing_for_Account_Enumeration_and_Guessable_User_Account.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\03-Identity_Management_Testing\05-Testing_for_Weak_or_Unenforced_Username_Policy.md](4-Web_Application_Security_Testing/03-Identity_Management_Testing/05-Testing_for_Weak_or_Unenforced_Username_Policy.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\03-Identity_Management_Testing\README.md](4-Web_Application_Security_Testing/03-Identity_Management_Testing/README.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\01-Testing_for_Credentials_Transported_over_an_Encrypted_Channel.md](4-Web_Application_Security_Testing/04-Authentication_Testing/01-Testing_for_Credentials_Transported_over_an_Encrypted_Channel.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\02-Testing_for_Default_Credentials.md](4-Web_Application_Security_Testing/04-Authentication_Testing/02-Testing_for_Default_Credentials.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\03-Testing_for_Weak_Lock_Out_Mechanism.md](4-Web_Application_Security_Testing/04-Authentication_Testing/03-Testing_for_Weak_Lock_Out_Mechanism.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\04-Testing_for_Bypassing_Authentication_Schema.md](4-Web_Application_Security_Testing/04-Authentication_Testing/04-Testing_for_Bypassing_Authentication_Schema.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\05-Testing_for_Vulnerable_Remember_Password.md](4-Web_Application_Security_Testing/04-Authentication_Testing/05-Testing_for_Vulnerable_Remember_Password.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\06-Testing_for_Browser_Cache_Weaknesses.md](4-Web_Application_Security_Testing/04-Authentication_Testing/06-Testing_for_Browser_Cache_Weaknesses.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\07-Testing_for_Weak_Password_Policy.md](4-Web_Application_Security_Testing/04-Authentication_Testing/07-Testing_for_Weak_Password_Policy.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\08-Testing_for_Weak_Security_Question_Answer.md](4-Web_Application_Security_Testing/04-Authentication_Testing/08-Testing_for_Weak_Security_Question_Answer.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\09-Testing_for_Weak_Password_Change_or_Reset_Functionalities.md](4-Web_Application_Security_Testing/04-Authentication_Testing/09-Testing_for_Weak_Password_Change_or_Reset_Functionalities.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\10-Testing_for_Weaker_Authentication_in_Alternative_Channel.md](4-Web_Application_Security_Testing/04-Authentication_Testing/10-Testing_for_Weaker_Authentication_in_Alternative_Channel.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\04-Authentication_Testing\README.md](4-Web_Application_Security_Testing/04-Authentication_Testing/README.md) | تکمیل‌شده |
| [4-Web_Application_Security_Testing\05-Authorization_Testing\01-Testing_Directory_Traversal_File_Include.md](4-Web_Application_Security_Testing/05-Authorization_Testing/01-Testing_Directory_Traversal_File_Include.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\05-Authorization_Testing\02-Testing_for_Bypassing_Authorization_Schema.md](4-Web_Application_Security_Testing/05-Authorization_Testing/02-Testing_for_Bypassing_Authorization_Schema.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\05-Authorization_Testing\03-Testing_for_Privilege_Escalation.md](4-Web_Application_Security_Testing/05-Authorization_Testing/03-Testing_for_Privilege_Escalation.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\05-Authorization_Testing\04-Testing_for_Insecure_Direct_Object_References.md](4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\05-Authorization_Testing\README.md](4-Web_Application_Security_Testing/05-Authorization_Testing/README.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\01-Testing_for_Session_Management_Schema.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/01-Testing_for_Session_Management_Schema.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\02-Testing_for_Cookies_Attributes.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\03-Testing_for_Session_Fixation.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/03-Testing_for_Session_Fixation.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\04-Testing_for_Exposed_Session_Variables.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/04-Testing_for_Exposed_Session_Variables.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\05-Testing_for_Cross_Site_Request_Forgery.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/05-Testing_for_Cross_Site_Request_Forgery.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\06-Testing_for_Logout_Functionality.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/06-Testing_for_Logout_Functionality.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\07-Testing_Session_Timeout.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/07-Testing_Session_Timeout.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\08-Testing_for_Session_Puzzling.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/08-Testing_for_Session_Puzzling.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\09-Testing_for_Session_Hijacking.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/09-Testing_for_Session_Hijacking.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\06-Session_Management_Testing\README.md](4-Web_Application_Security_Testing/06-Session_Management_Testing/README.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\01-Testing_for_Reflected_Cross_Site_Scripting.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/01-Testing_for_Reflected_Cross_Site_Scripting.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\02-Testing_for_Stored_Cross_Site_Scripting.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/02-Testing_for_Stored_Cross_Site_Scripting.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\03-Testing_for_HTTP_Verb_Tampering.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/03-Testing_for_HTTP_Verb_Tampering.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\04-Testing_for_HTTP_Parameter_Pollution.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/04-Testing_for_HTTP_Parameter_Pollution.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05-Testing_for_SQL_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05.1-Testing_for_Oracle.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.1-Testing_for_Oracle.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05.2-Testing_for_MySQL.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.2-Testing_for_MySQL.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05.3-Testing_for_SQL_Server.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.3-Testing_for_SQL_Server.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05.4-Testing_PostgreSQL.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.4-Testing_PostgreSQL.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05.5-Testing_for_MS_Access.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.5-Testing_for_MS_Access.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05.6-Testing_for_NoSQL_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.6-Testing_for_NoSQL_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05.7-Testing_for_ORM_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.7-Testing_for_ORM_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\05.8-Testing_for_Client-side.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.8-Testing_for_Client-side.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\06-Testing_for_LDAP_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_LDAP_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\07-Testing_for_XML_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/07-Testing_for_XML_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\08-Testing_for_SSI_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/08-Testing_for_SSI_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\09-Testing_for_XPath_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/09-Testing_for_XPath_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\10-Testing_for_IMAP_SMTP_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/10-Testing_for_IMAP_SMTP_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\11-Testing_for_Code_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/11-Testing_for_Code_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\11.1-Testing_for_Local_File_Inclusion.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.1-Testing_for_Local_File_Inclusion.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\11.2-Testing_for_Remote_File_Inclusion.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.2-Testing_for_Remote_File_Inclusion.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\12-Testing_for_Command_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/12-Testing_for_Command_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\13-Testing_for_Buffer_Overflow.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/13-Testing_for_Buffer_Overflow.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\13-Testing_for_Format_String_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/13-Testing_for_Format_String_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\14-Testing_for_Incubated_Vulnerability.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/14-Testing_for_Incubated_Vulnerability.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\15-Testing_for_HTTP_Splitting_Smuggling.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/15-Testing_for_HTTP_Splitting_Smuggling.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\16-Testing_for_HTTP_Incoming_Requests.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/16-Testing_for_HTTP_Incoming_Requests.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\17-Testing_for_Host_Header_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/17-Testing_for_Host_Header_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\18-Testing_for_Server-side_Template_Injection.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/18-Testing_for_Server-side_Template_Injection.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\19-Testing_for_Server-Side_Request_Forgery.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/19-Testing_for_Server-Side_Request_Forgery.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\07-Input_Validation_Testing\README.md](4-Web_Application_Security_Testing/07-Input_Validation_Testing/README.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\08-Testing_for_Error_Handling\01-Testing_For_Improper_Error_Handling.md](4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/01-Testing_For_Improper_Error_Handling.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\08-Testing_for_Error_Handling\02-Testing_for_Stack_Traces.md](4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/02-Testing_for_Stack_Traces.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\08-Testing_for_Error_Handling\README.md](4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/README.md) | آغاز نشده (فاز 2) |
| [4-Web_Application_Security_Testing\09-Testing_for_Weak_Cryptography\01-Testing_for_Weak_Transport_Layer_Security.md](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/01-Testing_for_Weak_Transport_Layer_Security.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\09-Testing_for_Weak_Cryptography\02-Testing_for_Padding_Oracle.md](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/02-Testing_for_Padding_Oracle.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\09-Testing_for_Weak_Cryptography\03-Testing_for_Sensitive_Information_Sent_via_Unencrypted_Channels.md](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/03-Testing_for_Sensitive_Information_Sent_via_Unencrypted_Channels.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\09-Testing_for_Weak_Cryptography\04-Testing_for_Weak_Encryption.md](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/04-Testing_for_Weak_Encryption.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\09-Testing_for_Weak_Cryptography\README.md](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/README.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\00-Introduction_to_Business_Logic.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/00-Introduction_to_Business_Logic.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\01-Test_Business_Logic_Data_Validation.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/01-Test_Business_Logic_Data_Validation.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\02-Test_Ability_to_Forge_Requests.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/02-Test_Ability_to_Forge_Requests.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\03-Test_Integrity_Checks.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/03-Test_Integrity_Checks.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\04-Test_for_Process_Timing.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/04-Test_for_Process_Timing.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\05-Test_Number_of_Times_a_Function_Can_Be_Used_Limits.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/05-Test_Number_of_Times_a_Function_Can_Be_Used_Limits.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\06-Testing_for_the_Circumvention_of_Work_Flows.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/06-Testing_for_the_Circumvention_of_Work_Flows.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\07-Test_Defenses_Against_Application_Misuse.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/07-Test_Defenses_Against_Application_Misuse.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\08-Test_Upload_of_Unexpected_File_Types.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/08-Test_Upload_of_Unexpected_File_Types.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\09-Test_Upload_of_Malicious_Files.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/09-Test_Upload_of_Malicious_Files.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\10-Business_Logic_Testing\README.md](4-Web_Application_Security_Testing/10-Business_Logic_Testing/README.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\01-Testing_for_DOM-based_Cross_Site_Scripting.md](4-Web_Application_Security_Testing/11-Client-side_Testing/01-Testing_for_DOM-based_Cross_Site_Scripting.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\02-Testing_for_JavaScript_Execution.md](4-Web_Application_Security_Testing/11-Client-side_Testing/02-Testing_for_JavaScript_Execution.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\03-Testing_for_HTML_Injection.md](4-Web_Application_Security_Testing/11-Client-side_Testing/03-Testing_for_HTML_Injection.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\04-Testing_for_Client-side_URL_Redirect.md](4-Web_Application_Security_Testing/11-Client-side_Testing/04-Testing_for_Client-side_URL_Redirect.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\05-Testing_for_CSS_Injection.md](4-Web_Application_Security_Testing/11-Client-side_Testing/05-Testing_for_CSS_Injection.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\06-Testing_for_Client-side_Resource_Manipulation.md](4-Web_Application_Security_Testing/11-Client-side_Testing/06-Testing_for_Client-side_Resource_Manipulation.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\07-Testing_Cross_Origin_Resource_Sharing.md](4-Web_Application_Security_Testing/11-Client-side_Testing/07-Testing_Cross_Origin_Resource_Sharing.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\08-Testing_for_Cross_Site_Flashing.md](4-Web_Application_Security_Testing/11-Client-side_Testing/08-Testing_for_Cross_Site_Flashing.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\09-Testing_for_Clickjacking.md](4-Web_Application_Security_Testing/11-Client-side_Testing/09-Testing_for_Clickjacking.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\10-Testing_WebSockets.md](4-Web_Application_Security_Testing/11-Client-side_Testing/10-Testing_WebSockets.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\11-Testing_Web_Messaging.md](4-Web_Application_Security_Testing/11-Client-side_Testing/11-Testing_Web_Messaging.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\12-Testing_Browser_Storage.md](4-Web_Application_Security_Testing/11-Client-side_Testing/12-Testing_Browser_Storage.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\13-Testing_for_Cross_Site_Script_Inclusion.md](4-Web_Application_Security_Testing/11-Client-side_Testing/13-Testing_for_Cross_Site_Script_Inclusion.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\11-Client-side_Testing\README.md](4-Web_Application_Security_Testing/11-Client-side_Testing/README.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\12-API_Testing\01-Testing_GraphQL.md](4-Web_Application_Security_Testing/12-API_Testing/01-Testing_GraphQL.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\12-API_Testing\README.md](4-Web_Application_Security_Testing/12-API_Testing/README.md) | آغاز نشده (فاز 3) |
| [4-Web_Application_Security_Testing\README.md](4-Web_Application_Security_Testing/README.md) | تکمیل‌شده |

### 5-Reporting

| فایل | وضعیت |
|---|---|
| [5-Reporting\README.md](5-Reporting/README.md) | آغاز نشده (فاز 4) |

### 6-Appendix

| فایل | وضعیت |
|---|---|
| [6-Appendix\A-Testing_Tools_Resource.md](6-Appendix/A-Testing_Tools_Resource.md) | آغاز نشده (فاز 4) |
| [6-Appendix\B-Suggested_Reading.md](6-Appendix/B-Suggested_Reading.md) | آغاز نشده (فاز 4) |
| [6-Appendix\C-Fuzz_Vectors.md](6-Appendix/C-Fuzz_Vectors.md) | آغاز نشده (فاز 4) |
| [6-Appendix\D-Encoded_Injection.md](6-Appendix/D-Encoded_Injection.md) | آغاز نشده (فاز 4) |
| [6-Appendix\E-History.md](6-Appendix/E-History.md) | آغاز نشده (فاز 4) |
| [6-Appendix\F-Leveraging_Dev_Tools.md](6-Appendix/F-Leveraging_Dev_Tools.md) | آغاز نشده (فاز 4) |
| [6-Appendix\README.md](6-Appendix/README.md) | آغاز نشده (فاز 4) |

### README.md

| فایل | وضعیت |
|---|---|
| [README.md](README.md) | آغاز نشده (فاز 4) |

## یادداشت

وضعیت هر ردیف پس از کنترل نهایی فاز ۱ بازبینی می‌شود؛ ملاک «تکمیل‌شده» وجود هم‌زمان
ترجمه کامل، هم‌عددی headingها با منبع v4.2، نبود بقایای قالب قدیمی و سلامت لینک‌ها و تصویرهاست.
