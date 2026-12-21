<div align="center">

# Salvia AI
### اپلیکیشن چت هوش مصنوعی و استودیوی تصویر برای Android و iOS

**یک کلاینت چندارائه‌دهنده برای گفت‌وگوی استریم‌شده و تولید تصویر، با معماری Clean و مدیریت محلی تنظیمات.**

![Flutter](https://img.shields.io/badge/Flutter-3.24-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Clean%20MVVM-6C63FF)
![Status](https://img.shields.io/badge/Status-MVP-orange)

</div>

---

## معرفی

**Salvia AI** یک اپلیکیشن Flutter برای دسترسی به سرویس‌های هوش مصنوعی از طریق تنظیمات Provider و کلید API شخصی کاربر است. برنامه دو تجربه اصلی را در یک محیط ارائه می‌کند: گفت‌وگوی متنی با دریافت استریم پاسخ و استودیوی تصویر برای تولید و مشاهده خروجی‌های تصویری.

این پروژه در وضعیت **MVP** مستند شده است؛ بنابراین نباید آن را محصولی با تضمین کیفیت، پوشش آزمون یا انتشار نهایی در همه پلتفرم‌ها معرفی کرد.

## قابلیت‌های فعلی

- چت هوش مصنوعی با دریافت تدریجی پاسخ‌ها.
- استودیوی تصویر برای تولید، نمایش و مرور تصاویر.
- پیکربندی Provider و کلید API توسط کاربر (BYOK).
- نگهداری کلیدها با flutter_secure_storage.
- تنظیمات برنامه و ذخیره‌سازی محلی ترجیحات.
- رابط کاربری با اجزای بصری، انیمیشن و تم قابل توسعه.
- ساختار Feature-first برای توسعه جداگانه قابلیت‌ها.

## معماری

| بخش | فناوری / مسئولیت |
|---|---|
| پلتفرم | Flutter برای Android و iOS |
| معماری | Clean MVVM و Riverpod |
| ساختار | Feature-first با لایه‌های Data، Domain و Presentation |
| مدیریت خطا | Either-style result handling با fpdart |
| ذخیره‌سازی | Hive برای Cache، SharedPreferences برای تنظیمات ساده |
| اعتبارنامه | flutter_secure_storage برای کلید API |
| شبکه | Dio |
| تولید کد | riverpod_annotation و build_runner |

ساختار اصلی برنامه در مسیر lib/features و ماژول‌های core قرار دارد؛ بخش‌های چت، استودیوی تصویر، تنظیمات و راه‌اندازی از یکدیگر جدا شده‌اند.

## راه‌اندازی و ساخت

پیش‌نیازها: Flutter نسخه سازگار با پروژه، Dart، Android SDK و Java موردنیاز Gradle.

~~~bash
git clone https://github.com/SaliSalvia/Salvia-AI.git
cd Salvia-AI
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
~~~

ساخت APK برای معماری‌های جداگانه:

~~~bash
flutter build apk --release --split-per-abi
~~~

## آزمون و کنترل کیفیت

برای بررسی محلی:

~~~bash
flutter analyze
flutter test
~~~

مخزن برای ساخت APK و اجرای آزمون‌های تعریف‌شده از GitHub Actions استفاده می‌کند. آزمون‌های موجود بخش‌هایی از منطق دامنه، ابزارهای کمکی و Widgetها را پوشش می‌دهند؛ این پوشش به معنی آزمون کامل همه Providerها یا همه دستگاه‌ها نیست.

## امنیت و حریم خصوصی

- کلید API متعلق به کاربر است و باید فقط از مسیر امن برنامه وارد شود.
- کلیدها را در سورس، Screenshot، Log یا فایل Commitشده قرار ندهید.
- درخواست‌های چت و تولید تصویر برای پردازش به Provider انتخابی ارسال می‌شوند؛ بنابراین این برنامه آفلاین نیست.
- سیاست نگهداری داده و هزینه مصرف تابع سرویس‌دهنده است.
- پیش از استفاده از تصویرهای تولیدشده، حقوق محتوا و محدودیت‌های Provider را بررسی کنید.

## وضعیت توسعه و نقشه راه

README و Product Readiness Scorecard مخزن، شکاف‌های فعلی از جمله آزمون دستگاه واقعی، بومی‌سازی، تکمیل خط انتشار و تمایز محصول را مشخص می‌کنند. پیش از معرفی به‌عنوان محصول نهایی، این موارد را به‌صورت قابل راستی‌آزمایی ببندید.

## مستندات

- [ارزیابی آمادگی محصول](docs/PRODUCT_READINESS_SCORECARD.md)
- [سیاست حریم خصوصی](PRIVACY.md)
- [سیاست امنیت](SECURITY.md)
- [راهنمای مشارکت](CONTRIBUTING.md)

## مجوز

مجوز کد و وابستگی‌ها در فایل‌های مجوز مخزن قرار دارند.

---

<div align="center">

**Salvia AI — گفت‌وگو و آفرینش تصویر در یک فضای کاری چندارائه‌دهنده.**

[مشاهده مخزن](https://github.com/SaliSalvia/Salvia-AI)

</div>