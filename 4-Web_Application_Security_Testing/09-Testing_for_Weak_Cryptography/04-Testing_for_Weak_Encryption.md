# آزمایش رمزنگاری ضعیف

*Testing for Weak Encryption*

|شناسه|
|---|
|WSTG-CRYP-04|

## خلاصه

استفادهٔ نادرست از الگوریتم‌های رمزنگاری ممکن است به افشای داده‌های حساس، نشت کلید، خرابی احراز هویت، نشست ناامن و حملات جعل هویت منجر شود. برخی الگوریتم‌های رمزنگاری یا هش شناخته‌شده‌اند که ضعیف‌اند و توصیه نمی‌شود از آن‌ها استفاده شود؛ مثل MD5 و RC4.

علاوه بر انتخاب درست الگوریتم‌های امن رمزنگاری یا هش، نحوهٔ استفاده از پارامترها هم برای سطح امنیت اهمیت دارد. مثلاً استفاده از حالت ECB (Electronic Code Book) در رمزنگاری نامتقارن توصیه نمی‌شود.

## اهداف آزمایش

- ارائهٔ راهنما برای شناسایی موارد استفاده و پیاده‌سازی‌های ضعیف رمزنگاری یا هش.

## روش انجام آزمایش

### چک‌لیست پایه امنیت

- هنگام استفاده از AES128 یا AES256، مقدار IV (Initialization Vector) باید تصادفی و غیرقابل‌پیش‌بینی باشد. به [FIPS 140-2, Security Requirements for Cryptographic Modules](https://csrc.nist.gov/publications/detail/fips/140/2/final)، بخش 4.9.1 (آزمون‌های مولد شماره تصادفی) مراجعه کنید. مثلاً در جاوا، `java.util.Random` یک مولد شماره تصادفی ضعیف محسوب می‌شود و به‌جای آن باید از `java.security.SecureRandom` استفاده شود.
- برای رمزنگاری نامتقارن، از رمزنگاری منحنی بیضوی (ECC) با یک منحنی امن مثل `Curve25519` استفاده کنید که ترجیح داده می‌شود.
  - اگر ECC قابل استفاده نیست، از رمزنگاری RSA با کلید حداقل ۲۰۴۸ بیتی استفاده کنید.
- وقتی از RSA برای امضا استفاده می‌شود، پدینگ PSS توصیه می‌شود.
- الگوریتم‌های ضعیف هش/رمزنگاری نباید استفاده شوند؛ مثل MD5، RC4، DES، Blowfish و SHA1. همچنین RSA یا DSA ‏۱۰۲۴ بیتی، ECDSA ‏۱۶۰ بیتی (منحنی‌های بیضوی) و 2TDEA ‏۸۰/۱۱۲ بیتی (DES سه‌گانه دوکلیدی) نباید به کار روند.
- حداقل طول کلید مورد نیاز:

```text
Key exchange: Diffie–Hellman key exchange with minimum 2048 bits
Message Integrity: HMAC-SHA2
Message Hash: SHA2 256 bits
Asymmetric encryption: RSA 2048 bits
Symmetric-key algorithm: AES 128 bits
Password Hashing: PBKDF2, Scrypt, Bcrypt
ECDH, ECDSA: 256 bits
```

- استفاده از SSH با حالت CBC نباید به کار رود.
- وقتی از الگوریتم رمزنگاری متقارن استفاده می‌شود، نباید از حالت ECB (Electronic Code Book) استفاده شود.
- وقتی برای هش کردن رمز عبور از PBKDF2 استفاده می‌شود، توصیه می‌شود پارامتر تکرار بیش از ۱۰۰۰۰ باشد. [NIST](https://pages.nist.gov/800-63-3/sp800-63b.html#sec5) نیز دست‌کم ۱۰٬۰۰۰ تکرار از تابع هش را پیشنهاد می‌کند. بعلاوه، تابع هش MD5 با PBKDF2 ممنوع است؛ مثل PBKDF2WithHmacMD5.

### بازبینی کد منبع

- برای شناسایی استفاده از الگوریتم‌های ضعیف، این کلیدواژه‌ها را جست‌وجو کنید: `MD4, MD5, RC4, RC2, DES, Blowfish, SHA-1, ECB`

- برای پیاده‌سازی‌های جاوا، APIهای زیر مربوط به رمزنگاری‌اند. پارامترهای پیاده‌سازی رمزنگاری را بازبینی کنید. مثلاً:

```java
SecretKeyFactory(SecretKeyFactorySpi keyFacSpi, Provider provider, String algorithm)
SecretKeySpec(byte[] key, int offset, int len, String algorithm)
Cipher c = Cipher.getInstance("DES/CBC/PKCS5Padding");
```

- برای رمزنگاری RSA، حالت‌های پدینگ زیر پیشنهاد می‌شوند.

```text
RSA/ECB/OAEPWithSHA-1AndMGF1Padding (2048)
RSA/ECB/OAEPWithSHA-256AndMGF1Padding (2048)
```

- `ECB` را جست‌وجو کنید؛ استفاده از آن در پدینگ مجاز نیست.
- بررسی کنید آیا از IV (بردار مقداردهی اولیه) متفاوت استفاده می‌شود یا نه.

```java
// Use a different IV value for every encryption
byte[] newIv = ...;
s = new GCMParameterSpec(s.getTLen(), newIv);
cipher.init(..., s);
...
```

- `IvParameterSpec` را جست‌وجو کنید و بررسی کنید آیا مقدار IV به‌صورت متفاوت و تصادفی تولید می‌شود یا نه.

```java
 IvParameterSpec iv = new IvParameterSpec(randBytes);
 SecretKeySpec skey = new SecretKeySpec(key.getBytes(), "AES");
 Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
 cipher.init(Cipher.ENCRYPT_MODE, skey, iv);
```

- در جاوا، `MessageDigest` را جست‌وجو کنید تا بررسی کنید آیا از الگوریتم هش ضعیف (MD5 یا CRC) استفاده شده است یا نه. مثلاً:

`MessageDigest md5 = MessageDigest.getInstance("MD5");`

- برای امضا، نباید از SHA1 و MD5 استفاده شود. مثلاً:

`Signature sig = Signature.getInstance("SHA1withRSA");`

- `PBKDF2` را جست‌وجو کنید. برای تولید مقدار هش رمز عبور، استفاده از `PBKDF2` پیشنهاد می‌شود. پارامترهای تولید مقدار هش `PBKDF2` را بازبینی کنید.

تعداد تکرارها باید بیش از **۱۰۰۰۰** باشد، و مقدار **salt** باید به‌صورت **تصادفی** تولید شود.

```java
private static byte[] pbkdf2(char[] password, byte[] salt, int iterations, int bytes)
    throws NoSuchAlgorithmException, InvalidKeySpecException
  {
       PBEKeySpec spec = new PBEKeySpec(password, salt, iterations, bytes * 8);
       SecretKeyFactory skf = SecretKeyFactory.getInstance(PBKDF2_ALGORITHM);
       return skf.generateSecret(spec).getEncoded();
   }
```

- اطلاعات حساس هاردکد شده:

```text
User related keywords: name, root, su, sudo, admin, superuser, login, username, uid
Key related keywords: public key, AK, SK, secret key, private key, passwd, password, pwd, share key, shared key, cryto, base64
Other common sensitive keywords: sysadmin, root, privilege, pass, key, code, master, admin, uname, session, token, Oauth, privatekey, shared secret
```

## ابزارها

- اسکنرهای آسیب‌پذیری مثل Nessus، NMAP (اسکریپت‌ها) یا OpenVAS می‌توانند استفاده یا پذیرش رمزنگاری ضعیف را در برابر پروتکل‌هایی مثل SNMP، TLS، SSH و SMTP اسکن کنند.
- برای بازبینی کد از ابزارهای تحلیل استاتیک مثل klocwork، Fortify، Coverity و CheckMark برای موارد زیر استفاده کنید.

```text
CWE-261: Weak Cryptography for Passwords
CWE-323: Reusing a Nonce, Key Pair in Encryption
CWE-326: Inadequate Encryption Strength
CWE-327: Use of a Broken or Risky Cryptographic Algorithm
CWE-328: Reversible One-Way Hash
CWE-329: Not Using a Random IV with CBC Mode
CWE-330: Use of Insufficiently Random Values
CWE-347: Improper Verification of Cryptographic Signature
CWE-354: Improper Validation of Integrity Check Value
CWE-547: Use of Hard-coded, Security-relevant Constants
CWE-780 Use of RSA Algorithm without OAEP
```

## منابع

- [NIST FIPS Standards](https://csrc.nist.gov/publications/fips)
- [Wikipedia: Initialization Vector](https://en.wikipedia.org/wiki/Initialization_vector)
- [Secure Coding - Generating Strong Random Numbers](https://www.securecoding.cert.org/confluence/display/java/MSC02-J.+Generate+strong+random+numbers)
- [Optimal Asymmetric Encryption Padding](https://en.wikipedia.org/wiki/Optimal_asymmetric_encryption_padding)
- [Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [Secure Coding - Do not use insecure or weak cryptographic algorithms](https://www.securecoding.cert.org/confluence/display/java/MSC61-J.+Do+not+use+insecure+or+weak+cryptographic+algorithms)
- [Insecure Randomness](https://owasp.org/www-community/vulnerabilities/Insecure_Randomness)
- [Insufficient Entropy](https://owasp.org/www-community/vulnerabilities/Insufficient_Entropy)
- [Insufficient Session-ID Length](https://owasp.org/www-community/vulnerabilities/Insufficient_Session-ID_Length)
- [Using a broken or risky cryptographic algorithm](https://owasp.org/www-community/vulnerabilities/Using_a_broken_or_risky_cryptographic_algorithm)
- [Javax.crypto.cipher API](https://docs.oracle.com/javase/8/docs/api/javax/crypto/Cipher.html)
- ISO 18033-1:2015 – Encryption Algorithms
- ISO 18033-2:2015 – Asymmetric Ciphers
- ISO 18033-3:2015 – Block Ciphers
