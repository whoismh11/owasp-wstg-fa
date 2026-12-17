# آزمایش فضای ذخیره‌سازی ابری

*Test Cloud Storage*

|شناسه          |
|------------|
|WSTG-CONF-11|

## خلاصه

سرویس‌های ذخیره‌سازی ابری به برنامه‌ها و سرویس‌های وب کمک می‌کنند اشیا را در سرویس ذخیره‌سازی نگه دارند و به آن‌ها دسترسی داشته باشند. اما اگر کنترل دسترسی درست پیکربندی نشود، ممکن است اطلاعات حساس لو برود، داده‌ها دست‌کاری شوند یا دسترسی غیرمجاز پیش بیاید.

نمونه شناخته‌شده، سطل S3 آمازون است که بد پیکربندی شده باشد؛ هرچند سرویس‌های ذخیره‌سازی ابری دیگر هم ممکن است در معرض خطرهای مشابه باشند. به‌صورت پیش‌فرض همه سطل‌های S3 خصوصی‌اند و فقط کاربرانی که صراحتاً به آن‌ها دسترسی داده شده می‌توانند به آن‌ها دسترسی داشته باشند. کاربران می‌توانند هم به خود سطل و هم به هر شیء جداگانه‌ای که داخل آن ذخیره شده دسترسی عمومی بدهند. در این صورت ممکن است یک کاربر غیرمجاز فایل تازه‌ای آپلود کند یا فایل‌های ذخیره‌شده را بخواند و تغییر دهد.

## اهداف آزمایش

- بررسی کنید کنترل دسترسی سرویس‌های ذخیره‌سازی درست پیکربندی شده باشد.

## چگونه آزمایش کنیم

اول URL دسترسی به داده‌ها در سرویس ذخیره‌سازی را پیدا کنید، بعد آزمایش‌های زیر را انجام دهید:

- خواندن داده‌های غیرمجاز را آزمایش کنید
- آپلود یک فایل دلخواه جدید را آزمایش کنید

برای آزمایش می‌توانید از `curl` و دستورهای زیر استفاده کنید تا ببینید کار غیرمجاز شدنی است یا نه.

برای آزمایش توانایی خواندن یک شی:

```bash
curl -X GET https://<cloud-storage-service>/<object>
```

برای آزمایش توانایی آپلود فایل:

```bash
curl -X PUT -d 'test' 'https://<cloud-storage-service>/test.txt'
```

### آزمایش پیکربندی نادرست سطل S3 آمازون (Testing for Amazon S3 Bucket Misconfiguration)

URLهای سطل S3 آمازون یکی از دو قالب را دارند: سبک میزبان مجازی (virtual host style) یا سبک مسیر (path-style).

- دسترسی با سبک میزبان مجازی

```text
https://bucket-name.s3.Region.amazonaws.com/key-name
```

در مثال زیر `my-bucket` نام سطل، `us-west-2` منطقه و `puppy.png` نام کلید است:

```text
https://my-bucket.s3.us-west-2.amazonaws.com/puppy.png
```

- دسترسی با سبک مسیر

```text
https://s3.Region.amazonaws.com/bucket-name/key-name
```

مثل مثال بالا، در مثال زیر هم `my-bucket` نام سطل، `us-west-2` منطقه و `puppy.png` نام کلید است:

```text
https://s3.us-west-2.amazonaws.com/my-bucket/puppy.jpg
```

در بعضی منطقه‌ها می‌توانید از نقطه پایانی سراسری قدیمی استفاده کنید که نقطه پایانی خاص یک منطقه را مشخص نمی‌کند. قالب این نقطه پایانی هم یا سبک میزبان مجازی است یا سبک مسیر.

- دسترسی با سبک میزبان مجازی

```text
https://bucket-name.s3.amazonaws.com
```

- دسترسی با سبک مسیر

```text
https://s3.amazonaws.com/bucket-name
```

#### <div dir="rtl" align="right">URL سطل را شناسایی کنید (Identify Bucket URL)</div>

در آزمایش جعبه‌سیاه، URLهای S3 را می‌توانید در پیام‌های HTTP پیدا کنید. در مثال زیر، URL یک سطل داخل تگ `img` در یک پاسخ HTTP آمده است.

```html
...
<img src="https://my-bucket.s3.us-west-2.amazonaws.com/puppy.png">
...
```

در آزمایش جعبه‌خاکستری، URLهای سطل را می‌توانید از رابط وب آمازون، مستندات، کد منبع یا هر منبع در دسترس دیگری بگیرید.

#### آزمایش با AWS-CLI (Testing with AWS-CLI)

علاوه بر `curl`، می‌توانید با ابزار خط فرمان AWS هم آزمایش کنید. در این حالت از پروتکل `s3://` استفاده می‌شود.

##### فهرست (List)

دستور زیر وقتی سطل عمومی پیکربندی شده باشد، همه اشیای آن را فهرست می‌کند.

```bash
aws s3 ls s3://<bucket-name>
```

##### بارگذاری (Upload)

دستور زیر برای آپلود یک فایل است:

```bash
aws s3 cp arbitrary-file s3://bucket-name/path-to-save
```

این مثال نتیجه آپلود موفق را نشان می‌دهد.

```bash
$ aws s3 cp test.txt s3://bucket-name/test.txt
upload: ./test.txt to s3://bucket-name/test.txt
```

این مثال نتیجه آپلود ناموفق را نشان می‌دهد.

```bash
$ aws s3 cp test.txt s3://bucket-name/test.txt
upload failed: ./test2.txt to s3://bucket-name/test2.txt An error occurred (AccessDenied) when calling the PutObject operation: Access Denied
```

##### برداشتن (حذف کردن) (Remove)

دستور زیر برای حذف یک شی است:

```bash
aws s3 rm s3://bucket-name/object-to-remove
```

## ابزارها

- [AWS CLI](https://aws.amazon.com/cli/)

## منابع

- [Working with Amazon S3 Buckets](https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingBucket.html)
- [flAWS 2](http://flaws2.cloud)
