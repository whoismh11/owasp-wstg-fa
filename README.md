# راهنمای آزمایش امنیت وب OWASP

*OWASP Web Security Testing Guide (WSTG)*

> این پروژه تنها ترجمه رسمی OWASP-WSTG به زبان فارسی است و در [فهرست ترجمه‌های پروژه منبع](https://github.com/OWASP/wstg#translations) قرار دارد.

**نویسنده و مترجم**

این ترجمه به‌طور کامل توسط [محمد حدادپور](https://github.com/whoismh11) (Mohammad Hadadpour) بر مبنای نسخه پایدار 4.2 راهنمای OWASP WSTG انجام و منتشر شده است.

**معرفی**

راهنمای آزمایش امنیت وب OWASP (WSTG) یک راهنمای جامع برای آزمایش امنیت برنامه‌ها و سرویس‌های وب است. این راهنما چارچوبی از بهترین شیوه‌های مورد استفاده آزمایش‌کنندگان نفوذ و سازمان‌ها در سراسر جهان ارائه می‌دهد و روش انجام آزمایش‌های امنیتی برنامه‌های وب را به‌صورت ساخت‌یافته و قابل تکرار شرح می‌دهد.

**نکته**

به دلیل فارسی (راست‌چین) بودن متن پروژه در گیت‌هاب، ممکن است هنگام کپی کردن متنی از پروژه، بعضی از کلمات انگلیسی که ابتدا یا انتهای آن‌ها کاراکترهای متفرقه (مانند `/`، `.`، `~` و غیره) باشد، به‌صورت وارونه کپی شوند. این اتفاق فقط وقتی می‌افتد که متن انگلیسی همراه با متن فارسی در یک پاراگراف باشد. لطفاً بعد از کپی کردن، به صحیح بودن متن‌های انگلیسی دقت کنید (تمام متن‌ها در پروژه به‌صورت صحیح نمایش داده شده‌اند، فقط هنگام کپی کردن ممکن است این اتفاق بیفتد). عبارت‌های فنی در این ترجمه تا حد امکان داخل بک‌تیک (`` `...` ``) قرار گرفته‌اند تا درست نمایش داده و کپی شوند.

در صورت ایجاد تغییرات یا انتشار به‌روزرسانی‌های جدید در پروژه منبع، این پروژه نیز در سریع‌ترین زمان ممکن بر مبنای نسخه پایدار 4.2 به‌روزرسانی خواهد شد.

**نسخه منبع**

ترجمه این مخزن بر مبنای نسخه پایدار **4.2** پروژه منبع انجام می‌شود تا ترجمه با یک نسخه ثابت و مشخص همگام بماند:

- [نسخه v4.2 پروژه OWASP/WSTG در گیت‌هاب](https://github.com/OWASP/wstg/tree/v4.2)
- [وب‌سایت پروژه](https://owasp.org/www-project-web-security-testing-guide/)
- [نسخه آنلاین راهنما (آخرین نسخه — برای استناد، نسخه 4.2 ملاک این ترجمه است)](https://wstg.owasp.org/)

ساختار پوشه‌ها و نام فایل‌های این پروژه، آینه پوشه `document` در نسخه v4.2 است. قواعد ترجمه، قالب عنوان‌ها و واژه‌نامه ثابت در [TRANSLATION_GUIDE.md](TRANSLATION_GUIDE.md) آمده و وضعیت ترجمه هر فایل در [TRANSLATION_STATUS.md](TRANSLATION_STATUS.md) پیگیری می‌شود.

**فهرست مطالب**

## 0. [پیشگفتار](0-Foreword/README.md)

## 1. [برگ آغازین](1-Frontispiece/)

## 2. [مقدمه](2-Introduction/)

### 2.1 [پروژه آزمایش OWASP](2-Introduction/README.md#%D9%BE%D8%B1%D9%88%DA%98%D9%87-%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4-owasp)

### 2.2 [اصول آزمایش](2-Introduction/README.md#%D8%A7%D8%B5%D9%88%D9%84-%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4)

### 2.3 [تکنیک‌های آزمایش شرح داده شده‌اند](2-Introduction/README.md#%D8%AA%DA%A9%D9%86%DB%8C%DA%A9%E2%80%8C%D9%87%D8%A7%DB%8C-%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4-%D8%B4%D8%B1%D8%AD-%D8%AF%D8%A7%D8%AF%D9%87-%D8%B4%D8%AF%D9%87%E2%80%8C%D8%A7%D9%86%D8%AF)

### 2.4 [بازرسی‌ها و مرورهای دستی](2-Introduction/README.md#%D8%A8%D8%A7%D8%B2%D8%B1%D8%B3%DB%8C%E2%80%8C%D9%87%D8%A7-%D9%88-%D9%85%D8%B1%D9%88%D8%B1%D9%87%D8%A7%DB%8C-%D8%AF%D8%B3%D8%AA%DB%8C)

### 2.5 [مدل‌سازی تهدید](2-Introduction/README.md#%D9%85%D8%AF%D9%84%E2%80%8C%D8%B3%D8%A7%D8%B2%DB%8C-%D8%AA%D9%87%D8%AF%DB%8C%D8%AF)

### 2.6 [مرور کد منبع](2-Introduction/README.md#%D9%85%D8%B1%D9%88%D8%B1-%DA%A9%D8%AF-%D9%85%D9%86%D8%A8%D8%B9)

### 2.7 [آزمایش نفوذ](2-Introduction/README.md#%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4-%D9%86%D9%81%D9%88%D8%B0)

### 2.8 [نیاز به رویکردی متعادل](2-Introduction/README.md#%D9%86%DB%8C%D8%A7%D8%B2-%D8%A8%D9%87-%D8%B1%D9%88%DB%8C%DA%A9%D8%B1%D8%AF%DB%8C-%D9%85%D8%AA%D8%B9%D8%A7%D8%AF%D9%84)

### 2.9 [استخراج الزامات آزمایش امنیت](2-Introduction/README.md#%D8%A7%D8%B3%D8%AA%D8%AE%D8%B1%D8%A7%D8%AC-%D8%A7%D9%84%D8%B2%D8%A7%D9%85%D8%A7%D8%AA-%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4-%D8%A7%D9%85%D9%86%DB%8C%D8%AA)

### 2.10 [آزمایش‌های امنیتی یکپارچه در گردش‌کارهای توسعه و آزمایش](2-Introduction/README.md#%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4%E2%80%8C%D9%87%D8%A7%DB%8C-%D8%A7%D9%85%D9%86%DB%8C%D8%AA%DB%8C-%DB%8C%DA%A9%D9%BE%D8%A7%D8%B1%DA%86%D9%87-%D8%AF%D8%B1-%DA%AF%D8%B1%D8%AF%D8%B4%E2%80%8C%DA%A9%D8%A7%D8%B1%D9%87%D8%A7%DB%8C-%D8%AA%D9%88%D8%B3%D8%B9%D9%87-%D9%88-%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4)

### 2.11 [تحلیل و گزارش‌دهی داده‌های آزمایش امنیت](2-Introduction/README.md#%D8%AA%D8%AD%D9%84%DB%8C%D9%84-%D9%88-%DA%AF%D8%B2%D8%A7%D8%B1%D8%B4%E2%80%8C%D8%AF%D9%87%DB%8C-%D8%AF%D8%A7%D8%AF%D9%87%E2%80%8C%D9%87%D8%A7%DB%8C-%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4-%D8%A7%D9%85%D9%86%DB%8C%D8%AA)

## 3. [چارچوب آزمایش OWASP](3-The_OWASP_Testing_Framework/)

### 3.1 [چارچوب آزمایش امنیت وب](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md)

### 3.2 [فاز 1 پیش از آغاز توسعه](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md#%D9%81%D8%A7%D8%B2-1-%D9%BE%DB%8C%D8%B4-%D8%A7%D8%B2-%D8%A2%D8%BA%D8%A7%D8%B2-%D8%AA%D9%88%D8%B3%D8%B9%D9%87)

### 3.3 [فاز 2 در طول تعریف و طراحی](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md#%D9%81%D8%A7%D8%B2-2-%D8%AF%D8%B1-%D8%B7%D9%88%D9%84-%D8%AA%D8%B9%D8%B1%DB%8C%D9%81-%D9%88-%D8%B7%D8%B1%D8%A7%D8%AD%DB%8C)

### 3.4 [فاز 3 در طول توسعه](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md#%D9%81%D8%A7%D8%B2-3-%D8%AF%D8%B1-%D8%B7%D9%88%D9%84-%D8%AA%D9%88%D8%B3%D8%B9%D9%87)

### 3.5 [فاز 4 در طول استقرار](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md#%D9%81%D8%A7%D8%B2-4-%D8%AF%D8%B1-%D8%B7%D9%88%D9%84-%D8%A7%D8%B3%D8%AA%D9%82%D8%B1%D8%A7%D8%B1)

### 3.6 [فاز 5 در طول نگهداری و عملیات](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md#%D9%81%D8%A7%D8%B2-5-%D8%AF%D8%B1-%D8%B7%D9%88%D9%84-%D9%86%DA%AF%D9%87%D8%AF%D8%A7%D8%B1%DB%8C-%D9%88-%D8%B9%D9%85%D9%84%DB%8C%D8%A7%D8%AA)

### 3.7 [یک گردش‌کار معمول آزمایش SDLC](3-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework.md#%DB%8C%DA%A9-%DA%AF%D8%B1%D8%AF%D8%B4%E2%80%8C%DA%A9%D8%A7%D8%B1-%D9%85%D8%B9%D9%85%D9%88%D9%84-%D8%A2%D8%B2%D9%85%D8%A7%DB%8C%D8%B4-sdlc)

### 3.8 [روش‌شناسی‌های آزمایش نفوذ](3-The_OWASP_Testing_Framework/1-Penetration_Testing_Methodologies.md)

## 4. [آزمایش امنیت برنامه وب](4-Web_Application_Security_Testing/)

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

### 4.5 [آزمایش مجوزدهی](4-Web_Application_Security_Testing/05-Authorization_Testing/README.md)

#### 4.5.1 [آزمایش پیمایش دایرکتوری و گنجاندن فایل](4-Web_Application_Security_Testing/05-Authorization_Testing/01-Testing_Directory_Traversal_File_Include.md)

#### 4.5.2 [آزمایش دور زدن طرح مجوزدهی](4-Web_Application_Security_Testing/05-Authorization_Testing/02-Testing_for_Bypassing_Authorization_Schema.md)

#### 4.5.3 [آزمایش افزایش سطح دسترسی](4-Web_Application_Security_Testing/05-Authorization_Testing/03-Testing_for_Privilege_Escalation.md)

#### 4.5.4 [آزمایش ارجاعات مستقیم ناامن به شیء (IDOR)](4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References.md)

### 4.6 [آزمایش مدیریت نشست](4-Web_Application_Security_Testing/06-Session_Management_Testing/README.md)

#### 4.6.1 [آزمایش طرح مدیریت نشست](4-Web_Application_Security_Testing/06-Session_Management_Testing/01-Testing_for_Session_Management_Schema.md)

#### 4.6.2 [آزمایش ویژگی‌های کوکی](4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.md)

#### 4.6.3 [آزمایش تثبیت نشست](4-Web_Application_Security_Testing/06-Session_Management_Testing/03-Testing_for_Session_Fixation.md)

#### 4.6.4 [آزمایش متغیرهای نشست در معرض خطر](4-Web_Application_Security_Testing/06-Session_Management_Testing/04-Testing_for_Exposed_Session_Variables.md)

#### 4.6.5 [آزمایش جعل درخواست بین‌سایتی (CSRF)](4-Web_Application_Security_Testing/06-Session_Management_Testing/05-Testing_for_Cross_Site_Request_Forgery.md)

#### 4.6.6 [آزمایش عملکرد خروج از سیستم](4-Web_Application_Security_Testing/06-Session_Management_Testing/06-Testing_for_Logout_Functionality.md)

#### 4.6.7 [آزمایش انقضای نشست](4-Web_Application_Security_Testing/06-Session_Management_Testing/07-Testing_Session_Timeout.md)

#### 4.6.8 [آزمایش پازل نشست (Session Puzzling)](4-Web_Application_Security_Testing/06-Session_Management_Testing/08-Testing_for_Session_Puzzling.md)

#### 4.6.9 [آزمایش ربودن نشست](4-Web_Application_Security_Testing/06-Session_Management_Testing/09-Testing_for_Session_Hijacking.md)

### 4.7 [آزمایش اعتبارسنجی ورودی](4-Web_Application_Security_Testing/07-Input_Validation_Testing/README.md)

#### 4.7.1 [آزمایش اسکریپت‌نویسی بین‌سایتی بازتابی (XSS)](4-Web_Application_Security_Testing/07-Input_Validation_Testing/01-Testing_for_Reflected_Cross_Site_Scripting.md)

#### 4.7.2 [آزمایش اسکریپت‌نویسی بین‌سایتی ذخیره‌شده (XSS)](4-Web_Application_Security_Testing/07-Input_Validation_Testing/02-Testing_for_Stored_Cross_Site_Scripting.md)

#### 4.7.3 [آزمایش دست‌کاری فعل HTTP](4-Web_Application_Security_Testing/07-Input_Validation_Testing/03-Testing_for_HTTP_Verb_Tampering.md)

#### 4.7.4 [آزمایش آلودگی پارامتر HTTP](4-Web_Application_Security_Testing/07-Input_Validation_Testing/04-Testing_for_HTTP_Parameter_Pollution.md)

#### 4.7.5 [آزمایش تزریق SQL](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection.md)

##### 4.7.5.1 [آزمایش تزریق SQL در Oracle](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.1-Testing_for_Oracle.md)

##### 4.7.5.2 [آزمایش تزریق SQL در MySQL](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.2-Testing_for_MySQL.md)

##### 4.7.5.3 [آزمایش تزریق SQL در SQL Server](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.3-Testing_for_SQL_Server.md)

##### 4.7.5.4 [آزمایش تزریق SQL در PostgreSQL](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.4-Testing_PostgreSQL.md)

##### 4.7.5.5 [آزمایش تزریق SQL در MS Access](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.5-Testing_for_MS_Access.md)

##### 4.7.5.6 [آزمایش تزریق NoSQL](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.6-Testing_for_NoSQL_Injection.md)

##### 4.7.5.7 [آزمایش تزریق ORM](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.7-Testing_for_ORM_Injection.md)

##### 4.7.5.8 [آزمایش تزریق SQL سمت کاربر](4-Web_Application_Security_Testing/07-Input_Validation_Testing/05.8-Testing_for_Client-side.md)

#### 4.7.6 [آزمایش تزریق LDAP](4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_LDAP_Injection.md)

#### 4.7.7 [آزمایش تزریق XML](4-Web_Application_Security_Testing/07-Input_Validation_Testing/07-Testing_for_XML_Injection.md)

#### 4.7.8 [آزمایش تزریق SSI](4-Web_Application_Security_Testing/07-Input_Validation_Testing/08-Testing_for_SSI_Injection.md)

#### 4.7.9 [آزمایش تزریق XPath](4-Web_Application_Security_Testing/07-Input_Validation_Testing/09-Testing_for_XPath_Injection.md)

#### 4.7.10 [آزمایش تزریق IMAP/SMTP](4-Web_Application_Security_Testing/07-Input_Validation_Testing/10-Testing_for_IMAP_SMTP_Injection.md)

#### 4.7.11 [آزمایش تزریق کد](4-Web_Application_Security_Testing/07-Input_Validation_Testing/11-Testing_for_Code_Injection.md)

##### 4.7.11.1 [آزمایش گنجاندن فایل محلی (LFI)](4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.1-Testing_for_Local_File_Inclusion.md)

##### 4.7.11.2 [آزمایش گنجاندن فایل راه دور (RFI)](4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.2-Testing_for_Remote_File_Inclusion.md)

#### 4.7.12 [آزمایش تزریق فرمان](4-Web_Application_Security_Testing/07-Input_Validation_Testing/12-Testing_for_Command_Injection.md)

#### 4.7.13 [آزمایش تزریق رشته قالب](4-Web_Application_Security_Testing/07-Input_Validation_Testing/13-Testing_for_Format_String_Injection.md)

#### 4.7.14 [آزمایش آسیب‌پذیری نهفته (Incubated)](4-Web_Application_Security_Testing/07-Input_Validation_Testing/14-Testing_for_Incubated_Vulnerability.md)

#### 4.7.15 [آزمایش شکافت و قاچاق HTTP](4-Web_Application_Security_Testing/07-Input_Validation_Testing/15-Testing_for_HTTP_Splitting_Smuggling.md)

#### 4.7.16 [آزمایش درخواست‌های ورودی HTTP](4-Web_Application_Security_Testing/07-Input_Validation_Testing/16-Testing_for_HTTP_Incoming_Requests.md)

#### 4.7.17 [آزمایش تزریق هدر میزبان](4-Web_Application_Security_Testing/07-Input_Validation_Testing/17-Testing_for_Host_Header_Injection.md)

#### 4.7.18 [آزمایش تزریق قالب سمت سرور (SSTI)](4-Web_Application_Security_Testing/07-Input_Validation_Testing/18-Testing_for_Server-side_Template_Injection.md)

#### 4.7.19 [آزمایش جعل درخواست سمت سرور (SSRF)](4-Web_Application_Security_Testing/07-Input_Validation_Testing/19-Testing_for_Server-Side_Request_Forgery.md)

### 4.8 [آزمایش مدیریت خطا](4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/README.md)

#### 4.8.1 [آزمایش مدیریت نادرست خطا](4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/01-Testing_For_Improper_Error_Handling.md)

#### 4.8.2 [آزمایش ردّهای پشته](4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/02-Testing_for_Stack_Traces.md)

### 4.9 [آزمایش رمزنگاری ضعیف](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/README.md)

#### 4.9.1 [آزمایش امنیت ضعیف لایه انتقال](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/01-Testing_for_Weak_Transport_Layer_Security.md)

#### 4.9.2 [آزمایش اوراکل پدینگ](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/02-Testing_for_Padding_Oracle.md)

#### 4.9.3 [آزمایش ارسال اطلاعات حساس از مسیرهای بدون رمزنگاری](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/03-Testing_for_Sensitive_Information_Sent_via_Unencrypted_Channels.md)

#### 4.9.4 [آزمایش رمزنگاری ضعیف](4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/04-Testing_for_Weak_Encryption.md)

### 4.10 [آزمایش منطق کسب‌وکار](4-Web_Application_Security_Testing/10-Business_Logic_Testing/README.md)

#### 4.10.0 [مقدمه‌ای بر منطق کسب‌وکار](4-Web_Application_Security_Testing/10-Business_Logic_Testing/00-Introduction_to_Business_Logic.md)

#### 4.10.1 [آزمایش اعتبارسنجی داده در منطق کسب‌وکار](4-Web_Application_Security_Testing/10-Business_Logic_Testing/01-Test_Business_Logic_Data_Validation.md)

#### 4.10.2 [آزمایش توانایی جعل درخواست‌ها](4-Web_Application_Security_Testing/10-Business_Logic_Testing/02-Test_Ability_to_Forge_Requests.md)

#### 4.10.3 [آزمایش بررسی‌های یکپارچگی](4-Web_Application_Security_Testing/10-Business_Logic_Testing/03-Test_Integrity_Checks.md)

#### 4.10.4 [آزمایش زمان‌بندی فرایند](4-Web_Application_Security_Testing/10-Business_Logic_Testing/04-Test_for_Process_Timing.md)

#### 4.10.5 [آزمایش محدودیت تعداد دفعات استفاده از یک تابع](4-Web_Application_Security_Testing/10-Business_Logic_Testing/05-Test_Number_of_Times_a_Function_Can_Be_Used_Limits.md)

#### 4.10.6 [آزمایش دور زدن گردش کارها](4-Web_Application_Security_Testing/10-Business_Logic_Testing/06-Testing_for_the_Circumvention_of_Work_Flows.md)

#### 4.10.7 [آزمایش دفاع در برابر سوءاستفاده از برنامه](4-Web_Application_Security_Testing/10-Business_Logic_Testing/07-Test_Defenses_Against_Application_Misuse.md)

#### 4.10.8 [آزمایش بارگذاری انواع فایل غیرمنتظره](4-Web_Application_Security_Testing/10-Business_Logic_Testing/08-Test_Upload_of_Unexpected_File_Types.md)

#### 4.10.9 [آزمایش بارگذاری فایل‌های مخرب](4-Web_Application_Security_Testing/10-Business_Logic_Testing/09-Test_Upload_of_Malicious_Files.md)

### 4.11 [آزمایش سمت کاربر](4-Web_Application_Security_Testing/11-Client-side_Testing/README.md)

#### 4.11.1 [آزمایش اسکریپت‌نویسی بین‌سایتی مبتنی بر DOM](4-Web_Application_Security_Testing/11-Client-side_Testing/01-Testing_for_DOM-based_Cross_Site_Scripting.md)

#### 4.11.2 [آزمایش اجرای جاوااسکریپت](4-Web_Application_Security_Testing/11-Client-side_Testing/02-Testing_for_JavaScript_Execution.md)

#### 4.11.3 [آزمایش تزریق HTML](4-Web_Application_Security_Testing/11-Client-side_Testing/03-Testing_for_HTML_Injection.md)

#### 4.11.4 [آزمایش تغییر مسیر URL سمت کاربر](4-Web_Application_Security_Testing/11-Client-side_Testing/04-Testing_for_Client-side_URL_Redirect.md)

#### 4.11.5 [آزمایش تزریق CSS](4-Web_Application_Security_Testing/11-Client-side_Testing/05-Testing_for_CSS_Injection.md)

#### 4.11.6 [آزمایش دست‌کاری منابع سمت کاربر](4-Web_Application_Security_Testing/11-Client-side_Testing/06-Testing_for_Client-side_Resource_Manipulation.md)

#### 4.11.7 [آزمایش اشتراک‌گذاری منابع بین‌مبدأ](4-Web_Application_Security_Testing/11-Client-side_Testing/07-Testing_Cross_Origin_Resource_Sharing.md)

#### 4.11.8 [آزمایش Cross-Site Flashing](4-Web_Application_Security_Testing/11-Client-side_Testing/08-Testing_for_Cross_Site_Flashing.md)

#### 4.11.9 [آزمایش Clickjacking](4-Web_Application_Security_Testing/11-Client-side_Testing/09-Testing_for_Clickjacking.md)

#### 4.11.10 [آزمایش WebSockets](4-Web_Application_Security_Testing/11-Client-side_Testing/10-Testing_WebSockets.md)

#### 4.11.11 [آزمایش Web Messaging](4-Web_Application_Security_Testing/11-Client-side_Testing/11-Testing_Web_Messaging.md)

#### 4.11.12 [آزمایش ذخیره‌سازی مرورگر](4-Web_Application_Security_Testing/11-Client-side_Testing/12-Testing_Browser_Storage.md)

#### 4.11.13 [آزمایش گنجاندن اسکریپت بین‌سایتی](4-Web_Application_Security_Testing/11-Client-side_Testing/13-Testing_for_Cross_Site_Script_Inclusion.md)

### 4.12 [آزمایش API](4-Web_Application_Security_Testing/12-API_Testing/README.md)

#### 4.12.1 [آزمایش GraphQL](4-Web_Application_Security_Testing/12-API_Testing/01-Testing_GraphQL.md)

## 5. [گزارش‌نویسی](5-Reporting/README.md)

## Appendix A. [منبع ابزارهای آزمایش](6-Appendix/A-Testing_Tools_Resource.md)

## Appendix B. [خواندنی‌های پیشنهادی](6-Appendix/B-Suggested_Reading.md)

## Appendix C. [بردارهای فازینگ](6-Appendix/C-Fuzz_Vectors.md)

## Appendix D. [تزریق کدگذاری‌شده](6-Appendix/D-Encoded_Injection.md)

## Appendix E. [تاریخچه](6-Appendix/E-History.md)

## Appendix F. [بهره‌گیری از ابزارهای توسعه](6-Appendix/F-Leveraging_Dev_Tools.md)

**مجوز**

محتوای این پروژه تحت مجوز [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE) منتشر می‌شود، همگام با پروژه منبع.
