# راهنمای آزمایش امنیت وب OWASP

*OWASP Web Security Testing Guide (WSTG)*

> این پروژه ترجمه رسمی فارسی OWASP-WSTG است و در فهرست [ترجمه‌های پروژه منبع](https://github.com/OWASP/wstg#translations) قرار دارد.

## معرفی

راهنمای آزمایش امنیت وب OWASP (WSTG) یک راهنمای جامع برای آزمایش امنیت برنامه‌ها و سرویس‌های وب است. این راهنما چارچوبی از بهترین شیوه‌های مورد استفاده آزمایش‌کنندگان نفوذ و سازمان‌ها در سراسر جهان ارائه می‌دهد و روش انجام آزمایش‌های امنیتی برنامه‌های وب، از جمع‌آوری اطلاعات تا آزمایش سمت کاربر و API، را به‌صورت ساخت‌یافته و قابل تکرار شرح می‌دهد.

## نسخه منبع

ترجمه این مخزن بر مبنای نسخه پایدار **4.2** پروژه منبع انجام می‌شود تا ترجمه با یک نسخه ثابت و مشخص همگام بماند:

- [نسخه v4.2 پروژه OWASP/WSTG در گیت‌هاب](https://github.com/OWASP/wstg/tree/v4.2)
- [وب‌سایت پروژه](https://owasp.org/www-project-web-security-testing-guide/)
- [نسخه آنلاین راهنما (آخرین نسخه — برای استناد، نسخه 4.2 ملاک این ترجمه است)](https://wstg.owasp.org/)

ساختار پوشه‌ها و نام فایل‌های این پروژه، آینه پوشه `document` در نسخه v4.2 است. قواعد ترجمه، قالب عنوان‌ها و واژه‌نامه ثابت در [TRANSLATION_GUIDE.md](TRANSLATION_GUIDE.md) آمده و وضعیت ترجمه هر فایل در [TRANSLATION_STATUS.md](TRANSLATION_STATUS.md) پیگیری می‌شود.

## نکته درباره کپی متن

در متن‌های راست‌چین، اگر عبارت انگلیسی در کنار متن فارسی بیاید، هنگام کپی‌کردن ممکن است جای علائمی مانند `/` یا `.` در ابتدا یا انتهای آن جابه‌جا دیده شود. نمایش متن در خود صفحه درست است؛ پس از کپی، عبارت‌های انگلیسی را بازبینی کنید. عبارت‌های فنی در این ترجمه تا حد امکان داخل بک‌تیک (`` `...` ``) قرار گرفته‌اند تا درست نمایش داده و کپی شوند.

## فهرست مطالب

## 0. [پیشگفتار](0-Foreword/README.md)

## 1. [برگ آغازین](1-Frontispiece/README.md)

## 2. [مقدمه](2-Introduction/README.md)

## 3. [چارچوب آزمایش OWASP](3-The_OWASP_Testing_Framework/README.md)

### 3.1 [چارچوب آزمایش امنیت وب](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md)

### 3.2 [روش‌شناسی‌های آزمایش نفوذ](3-The_OWASP_Testing_Framework/1-Penetration_Testing_Methodologies.md)

## 4. [آزمایش امنیت برنامه وب](4-Web_Application_Security_Testing/README.md)

### 4.0 [مقدمه و اهداف](4-Web_Application_Security_Testing/00-Introduction_and_Objectives/README.md)

### 4.1 [جمع‌آوری اطلاعات](4-Web_Application_Security_Testing/01-Information_Gathering/README.md)

#### 4.1.1 [شناسایی موتورهای جست‌وجو برای کشف نشت اطلاعات](4-Web_Application_Security_Testing/01-Information_Gathering/01-Conduct_Search_Engine_Discovery_Reconnaissance_for_Information_Leakage.md)

#### 4.1.2 [انگشت‌نگاری وب‌سرور](4-Web_Application_Security_Testing/01-Information_Gathering/02-Fingerprint_Web_Server.md)

#### 4.1.3 [بررسی متافایل‌های وب‌سرور برای نشت اطلاعات](4-Web_Application_Security_Testing/01-Information_Gathering/03-Review_Webserver_Metafiles_for_Information_Leakage.md)

#### 4.1.4 [فهرست‌برداری از برنامه‌های روی وب‌سرور](4-Web_Application_Security_Testing/01-Information_Gathering/04-Enumerate_Applications_on_Webserver.md)

#### 4.1.5 [بررسی محتوای صفحه وب برای نشت اطلاعات](4-Web_Application_Security_Testing/01-Information_Gathering/05-Review_Webpage_Content_for_Information_Leakage.md)

#### 4.1.6 [شناسایی نقاط ورود برنامه](4-Web_Application_Security_Testing/01-Information_Gathering/06-Identify_Application_Entry_Points.md)

#### 4.1.7 [ترسیم مسیرهای اجرای برنامه](4-Web_Application_Security_Testing/01-Information_Gathering/07-Map_Execution_Paths_Through_Application.md)

#### 4.1.8 [انگشت‌نگاری چارچوب برنامه وب](4-Web_Application_Security_Testing/01-Information_Gathering/08-Fingerprint_Web_Application_Framework.md)

#### 4.1.9 [انگشت‌نگاری برنامه وب](4-Web_Application_Security_Testing/01-Information_Gathering/09-Fingerprint_Web_Application.md)

#### 4.1.10 [ترسیم معماری برنامه](4-Web_Application_Security_Testing/01-Information_Gathering/10-Map_Application_Architecture.md)

### 4.2 [آزمایش مدیریت پیکربندی و استقرار](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/README.md)

#### 4.2.1 [آزمایش پیکربندی زیرساخت شبکه](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/01-Test_Network_Infrastructure_Configuration.md)

#### 4.2.2 [آزمایش پیکربندی پلتفرم برنامه](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/02-Test_Application_Platform_Configuration.md)

#### 4.2.3 [آزمایش مدیریت پسوند فایل‌ها برای اطلاعات حساس](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/03-Test_File_Extensions_Handling_for_Sensitive_Information.md)

#### 4.2.4 [بررسی فایل‌های پشتیبان قدیمی و بلااستفاده برای اطلاعات حساس](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information.md)

#### 4.2.5 [فهرست‌برداری از رابط‌های مدیریت زیرساخت و برنامه](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/05-Enumerate_Infrastructure_and_Application_Admin_Interfaces.md)

#### 4.2.6 [آزمایش روش‌های HTTP](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/06-Test_HTTP_Methods.md)

#### 4.2.7 [آزمایش امنیت انتقال سخت‌گیرانه HTTP](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/07-Test_HTTP_Strict_Transport_Security.md)

#### 4.2.8 [آزمایش خط‌مشی دامنه متقابل RIA](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/08-Test_RIA_Cross_Domain_Policy.md)

#### 4.2.9 [آزمایش مجوز فایل‌ها](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/09-Test_File_Permission.md)

#### 4.2.10 [آزمایش تصاحب زیردامنه](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/10-Test_for_Subdomain_Takeover.md)

#### 4.2.11 [آزمایش فضای ذخیره‌سازی ابری](4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/11-Test_Cloud_Storage.md)

### 4.3 [آزمایش مدیریت هویت](4-Web_Application_Security_Testing/03-Identity_Management_Testing/README.md)

#### 4.3.1 [آزمایش تعریف نقش‌ها](4-Web_Application_Security_Testing/03-Identity_Management_Testing/01-Test_Role_Definitions.md)

#### 4.3.2 [آزمایش فرایند ثبت‌نام کاربر](4-Web_Application_Security_Testing/03-Identity_Management_Testing/02-Test_User_Registration_Process.md)

#### 4.3.3 [آزمایش فرایند ایجاد و تخصیص حساب](4-Web_Application_Security_Testing/03-Identity_Management_Testing/03-Test_Account_Provisioning_Process.md)

#### 4.3.4 [آزمایش شمارش حساب و حدس‌پذیری نام کاربری](4-Web_Application_Security_Testing/03-Identity_Management_Testing/04-Testing_for_Account_Enumeration_and_Guessable_User_Account.md)

#### 4.3.5 [آزمایش خط‌مشی ضعیف یا اعمال‌نشده نام کاربری](4-Web_Application_Security_Testing/03-Identity_Management_Testing/05-Testing_for_Weak_or_Unenforced_Username_Policy.md)

### 4.4 [آزمایش احراز هویت](4-Web_Application_Security_Testing/04-Authentication_Testing/README.md)

#### 4.4.1 [آزمایش انتقال اعتبارنامه‌ها از کانال رمزنگاری‌شده](4-Web_Application_Security_Testing/04-Authentication_Testing/01-Testing_for_Credentials_Transported_over_an_Encrypted_Channel.md)

#### 4.4.2 [آزمایش اعتبارنامه‌های پیش‌فرض](4-Web_Application_Security_Testing/04-Authentication_Testing/02-Testing_for_Default_Credentials.md)

#### 4.4.3 [آزمایش سازوکار قفل‌کردن ضعیف حساب](4-Web_Application_Security_Testing/04-Authentication_Testing/03-Testing_for_Weak_Lock_Out_Mechanism.md)

#### 4.4.4 [آزمایش دور زدن طرح احراز هویت](4-Web_Application_Security_Testing/04-Authentication_Testing/04-Testing_for_Bypassing_Authentication_Schema.md)

#### 4.4.5 [آزمایش آسیب‌پذیری عملکرد به‌خاطر سپردن رمز عبور](4-Web_Application_Security_Testing/04-Authentication_Testing/05-Testing_for_Vulnerable_Remember_Password.md)

#### 4.4.6 [آزمایش ضعف‌های حافظه نهان مرورگر](4-Web_Application_Security_Testing/04-Authentication_Testing/06-Testing_for_Browser_Cache_Weaknesses.md)

#### 4.4.7 [آزمایش خط‌مشی ضعیف رمز عبور](4-Web_Application_Security_Testing/04-Authentication_Testing/07-Testing_for_Weak_Password_Policy.md)

#### 4.4.8 [آزمایش پرسش و پاسخ امنیتی ضعیف](4-Web_Application_Security_Testing/04-Authentication_Testing/08-Testing_for_Weak_Security_Question_Answer.md)

#### 4.4.9 [آزمایش عملکرد ضعیف تغییر یا بازنشانی رمز عبور](4-Web_Application_Security_Testing/04-Authentication_Testing/09-Testing_for_Weak_Password_Change_or_Reset_Functionalities.md)

#### 4.4.10 [آزمایش احراز هویت ضعیف‌تر در کانال جایگزین](4-Web_Application_Security_Testing/04-Authentication_Testing/10-Testing_for_Weaker_Authentication_in_Alternative_Channel.md)

بخش‌های 4.5 تا 4.12، فصل 5 (گزارش‌نویسی) و پیوست‌ها در فازهای بعدی تکمیل می‌شوند؛ فهرست کامل فایل‌ها و وضعیت پیشرفت در [TRANSLATION_STATUS.md](TRANSLATION_STATUS.md) آمده است.

## مجوز

محتوای این پروژه تحت مجوز [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE) منتشر می‌شود، همگام با پروژه منبع.
