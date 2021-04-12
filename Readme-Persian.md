
# اعداد زیبای فارسی  
  
|-|-|  
|--|--|  
|📺|[پیش‌نمایش](#پیش_نمایش)|  
|📱|[سازگاری](#سازگاری)|  
|💻|[استفاده](#استفاده)|  
|📩|[دانلود](#دانلود)|  
|📋|[قابلیت‌ها](#قابلیت_ها)|  
|🧾|[تغییرات](#تغییرات)|  
|🏆|[سپاس](#سپاس)|  
|👨‍💻|[همکاری](#همکاری)|  
|⚖️|[پروانه](#پروانه)|  
  
  
## پیش_نمایش
[پیش نمایش را اینجا ببینید](https://imgur.com/unZlSke)
## سازگاری

<div dir="rtl">  اندروید جیلی بین 4.1 یا SDK16 و بالاتر </div>

## استفاده
**کاتلین**

<div dir="rtl">برای استفاده کافیه یک شی از کلاس `Digits` بسازید و بعد از این کار متد `spellToFarsi` را صدا بزنید.
ورودی متد می‌تواند یکی از انواع زیر باشد:</div>


`Byte`, `Short`, `Int`, `Long` or numbers as a `String`.
```kotlin
    val word1 : String = Digits.spellToFarsi(input)
    val word2 : String = Digits.spellToFarsi(12) // دوازده
    //دوازده میلیارد و یک صد و بیست و سه میلیون و سی صد و دوازده هزار و یک صد و بیست و سه
    val word3 : String = Digits.spellToFarsi(12_123_312_123)
    //پنج میلیون و یک صد و بیست و یک هزار و سی صد و بیست و یک
    val word4 : String = Digits.spellToFarsi("5121321")
```
**جاوا**
```java
String persianNumber = new Digits().spellToFarsi("1231");
```
## دانلود
آخرین نسخه کتابخانه را از لینک زیر پیدا کنید.

[Maven Artifact](https://search.maven.org/artifact/com.github.yamin8000/PrettyPersianNumbers)
### Gradle Groovy DSL 
**Step 1.** Add the Maven repository to your build file  
Add it in your root build.gradle at the end of repositories:  
```groovy
    repositories {  
        mavenCentral()  
    }
```
**Step 2.** Add the dependency  
```groovy  
dependencies {  
    implementation 'com.github.yamin8000:PrettyPersianNumbers:1.0.1'  
}  
```  
### Maven  
 Add the dependency  
```xml
<dependency>
  <groupId>com.github.yamin8000</groupId>
  <artifactId>PrettyPersianNumbers</artifactId>
  <version>1.0.1</version>
  <type>aar</type>
</dependency>  
```  
### Gradle Kotlin DSL
```groovy  
dependencies {  
implementation("com.github.yamin8000:PrettyPersianNumbers:1.0.1")
}  
``` 
## قابلیت_ها
 - هر عددی که با استفاده از `بیگ اینتیجر` قابل نمایش باشد با استفاده از این کتابخانه امکان تبدیل آن به معادل متنی/حروفی وجود دارد
 - استاندارد نام گذاری اعداد بزرگ [short-scale standard](https://en.wikipedia.org/wiki/Long_and_short_scales)
 - پشتیبانی از اعداد منفی
 - اضافه کردن اعداد اعشاری در آینده

## تغییرات

 - **1.0.1** bug fixes, added support for big numbers
 - **1.0.0** initial version

## سپاس
  [https://github.com/yaghoob](https://github.com/yaghoob)
## همکاری
از هرگونه پیشنهاد و همکاری استقبال میشه!
## پروانه
> Pretty Persian Numbers is licensed under the **[GNU General  
> Public License v3.0](./LICENSE)**  
> Permissions of this strong copyleft license are conditioned on making  
> available complete source code of licensed works and modifications,  
> which include larger works using a licensed work, under the same  
> license. Copyright and license notices must be preserved. Contributors  
> provide an express grant of patent rights.
