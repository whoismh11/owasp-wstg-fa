# آزمایش ذخیره‌سازی مرورگر

*Testing Browser Storage*

|شناسه|
|---|
|WSTG-CLNT-12|

## خلاصه

مرورگرها سازوکارهای ذخیره‌سازی سمت کاربر زیر را برای توسعه‌دهندگان فراهم می‌کنند تا داده ذخیره و بازیابی کنند:

- ذخیره‌سازی محلی (Local Storage)
- ذخیره‌سازی نشست (Session Storage)
- IndexedDB
- Web SQL (منسوخ شده)
- کوکی‌ها

این سازوکارهای ذخیره‌سازی را می‌توان با ابزارهای توسعهٔ مرورگر مشاهده و ویرایش کرد؛ مثل [Google Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/storage/localstorage) یا [Storage Inspector فایرفاکس](https://developer.mozilla.org/en-US/docs/Tools/Storage_Inspector).

توجه: گرچه کش هم نوعی ذخیره‌سازی است، در [بخش جداگانه‌ای](../04-Authentication_Testing/06-Testing_for_Browser_Cache_Weaknesses.md) پوشش داده شده است که خاصیت‌ها و دغدغه‌های خودش را دارد.

## اهداف آزمایش

- مشخص کردن این‌که آیا وب‌سایت دادهٔ حساس را در ذخیره‌سازی سمت کاربر ذخیره می‌کند یا نه.
- کد مدیریت اشیای ذخیره‌سازی باید برای امکان‌های حملهٔ تزریق بررسی شود؛ مثل استفاده از ورودی اعتبارسنجی‌نشده یا کتابخانه‌های آسیب‌پذیر.

## روش انجام آزمایش

### ذخیره‌سازی محلی

`window.localStorage` یک ویژگی سراسری است که [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) را پیاده می‌کند و ذخیره‌سازی کلید-مقدار **ماندگار** در مرورگر را فراهم می‌کند.

هم کلیدها و هم مقادیر فقط می‌توانند رشته باشند، پس هر مقدار غیررشته‌ای باید نخست به رشته تبدیل شود تا ذخیره شود، که معمولاً با [JSON.stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) انجام می‌شود.

ورودی‌های `localStorage` حتی وقتی پنجرهٔ مرورگر بسته می‌شود پابرجا می‌مانند، به‌جز پنجره‌هایی که در حالت Private/Incognito هستند.

حداکثر ظرفیت ذخیره‌سازی `localStorage` بین مرورگرها متفاوت است.

#### فهرست همهٔ ورودی‌های کلید-مقدار

```javascript
for (let i = 0; i < localStorage.length; i++) {
  const key = localStorage.key(i);
  const value = localStorage.getItem(key);
  console.log(`${key}: ${value}`);
}
```

### ذخیره‌سازی نشست

`window.sessionStorage` یک ویژگی سراسری است که [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) را پیاده می‌کند و ذخیره‌سازی کلید-مقدار **گذرا** در مرورگر را فراهم می‌کند.

هم کلیدها و هم مقادیر فقط می‌توانند رشته باشند، پس هر مقدار غیررشته‌ای باید نخست به رشته تبدیل شود تا ذخیره شود، که معمولاً با [JSON.stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify) انجام می‌شود.

ورودی‌های `sessionStorage` گذرا هستند، چون وقتی تب/پنجرهٔ مرورگر بسته می‌شود پاک می‌شوند.

حداکثر ظرفیت ذخیره‌سازی `sessionStorage` بین مرورگرها متفاوت است.

#### فهرست همهٔ ورودی‌های کلید-مقدار

```javascript
for (let i = 0; i < sessionStorage.length; i++) {
  const key = sessionStorage.key(i);
  const value = sessionStorage.getItem(key);
  console.log(`${key}: ${value}`);
}
```

### IndexedDB

IndexedDB یک پایگاه دادهٔ تراکنشی و شیءگرا است که برای داده‌های ساخت‌یافته در نظر گرفته شده است. یک پایگاه دادهٔ IndexedDB می‌تواند چند فروشگاه شیء داشته باشد و هر فروشگاه شیء می‌تواند چند شیء داشته باشد.

بر خلاف Local Storage و Session Storage، IndexedDB می‌تواند چیزی بیش از رشته‌ها را ذخیره کند. هر شیئی که توسط [الگوریتم کلون ساخت‌یافته](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) پشتیبانی می‌شود، می‌تواند در IndexedDB ذخیره شود.

مثالی از یک شیء پیچیدهٔ جاوااسکریپتی که می‌تواند در IndexedDB ذخیره شود اما در Local/Session Storage نمی‌شود، [CryptoKeys](https://developer.mozilla.org/en-US/docs/Web/API/CryptoKey) هستند.

توصیهٔ W3C دربارهٔ [Web Crypto API](https://www.w3.org/TR/WebCryptoAPI/) [توصیه می‌کند](https://www.w3.org/TR/WebCryptoAPI/#concepts-key-storage) که CryptoKeysهایی که نیاز دارند در مرورگر ماندگار شوند، در IndexedDB ذخیره شوند. هنگام آزمایش یک صفحهٔ وب، به‌دنبال هر CryptoKeys در IndexedDB بگردید و بررسی کنید آیا روی `extractable: true` تنظیم شده‌اند، در حالی که باید روی `extractable: false` تنظیم می‌شدند (یعنی مطمئن شوید مادهٔ کلید خصوصی زیربنایی هرگز هنگام عملیات رمزنگاری در معرض قرار نمی‌گیرد.)

#### چاپ همهٔ محتوای IndexedDB

```javascript
const dumpIndexedDB = dbName => {
  const DB_VERSION = 1;
  const req = indexedDB.open(dbName, DB_VERSION);
  req.onsuccess = function() {
    const db = req.result;
    const objectStoreNames = db.objectStoreNames || [];

    console.log(`[*] Database: ${dbName}`);

    Array.from(objectStoreNames).forEach(storeName => {
      const txn = db.transaction(storeName, 'readonly');
      const objectStore = txn.objectStore(storeName);

      console.log(`\t[+] ObjectStore: ${storeName}`);

      // Print all entries in objectStore with name `storeName`
      objectStore.getAll().onsuccess = event => {
        const items = event.target.result || [];
        items.forEach(item => console.log(`\t\t[-] `, item));
      };
    });
  };
};

indexedDB.databases().then(dbs => dbs.forEach(db => dumpIndexedDB(db.name)));
```

### Web SQL

Web SQL از 18 نوامبر 2010 منسوخ شده و توصیه می‌شود توسعه‌دهندگان وب از آن استفاده نکنند.

### کوکی‌ها

کوکی‌ها یک سازوکار ذخیره‌سازی کلید-مقدار هستند که در درجه اول برای مدیریت نشست استفاده می‌شوند، اما توسعه‌دهندگان وب همچنان می‌توانند از آن برای ذخیرهٔ دادهٔ رشته‌ای دلخواه استفاده کنند.

کوکی‌ها به‌طور گسترده در سناریوی [آزمایش ویژگی‌های کوکی](../06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.md) پوشش داده شده‌اند.

#### فهرست همهٔ کوکی‌ها

```javascript
console.log(window.document.cookie);
```

### شیء سراسری Window

گاهی توسعه‌دهندگان وب وضعیت سراسری‌ای را مقداردهی و نگه می‌دارند که فقط در طول عمر زمان اجرای صفحه در دسترس است، با نسبت دادن ویژگی‌های سفارشی به شیء سراسری `window`. مثلاً:

```javascript
window.MY_STATE = {
  counter: 0,
  flag: false,
};
```

هر داده‌ای که روی شیء `window` وصل شود وقتی صفحه تازه‌سازی یا بسته می‌شود از دست می‌رود.

#### فهرست همهٔ ورودی‌های شیء Window

```javascript
(() => {
  // create an iframe and append to body to load a clean window object
  const iframe = document.createElement('iframe');
  iframe.style.display = 'none';
  document.body.appendChild(iframe);

  // get the current list of properties on window
  const currentWindow = Object.getOwnPropertyNames(window);

  // filter the list against the properties that exist in the clean window
  const results = currentWindow.filter(
    prop => !iframe.contentWindow.hasOwnProperty(prop)
  );

  // remove iframe
  document.body.removeChild(iframe);

  // log key-value entries that are different
  results.forEach(key => console.log(`${key}: ${window[key]}`));
})();
```

_(نسخهٔ تغییریافتهٔ این [قطعه](https://stackoverflow.com/a/17246535/3099132))_

### زنجیرهٔ حمله

پس از شناسایی هر یک از بردارهای حملهٔ بالا، یک زنجیرهٔ حمله با انواع مختلف حملات سمت کاربر، مثل حملات [XSS مبتنی بر DOM](01-Testing_for_DOM-based_Cross_Site_Scripting.md)، می‌تواند شکل بگیرد.

## اصلاح

برنامه‌ها باید دادهٔ حساس را سمت سرور ذخیره کنند، نه سمت کاربر، به‌شیوه‌ای امن و طبق بهترین شیوه‌ها.

## منابع

- [ذخیره‌سازی محلی](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [ذخیره‌سازی نشست](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage)
- [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
- [Web Crypto API: Key Storage](https://www.w3.org/TR/WebCryptoAPI/#concepts-key-storage)
- [Web SQL](https://www.w3.org/TR/webdatabase/)
- [کوکی‌ها](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

برای منابع بیشتر OWASP دربارهٔ Web Storage API در HTML5، به [برگه تقلب مدیریت نشست](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#html5-web-storage-api) مراجعه کنید.
