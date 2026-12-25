<div dir="rtl">

<p align="center">
  <a href="README.md">🇺🇸 English</a> •
  <a href="README.fa.md">🇮🇷 فارسی</a>
</p>

<h1 align="center">BridgeCall</h1>

<p align="center">
  <strong>امن‌ترین پل بی‌سیم دو سیم‌کارت برای آیفون و اندروید — رمزگذاری سرتاسری AES-256-GCM، کاملاً آفلاین، بدون سرور ابری و بدون هیچ‌گونه ردیابی.</strong>
</p>

<div align="center">

  [![Release](https://img.shields.io/badge/Release-v1.0.0-007AFF?style=for-the-badge)](https://github.com/HIRBOWD/bridgecall/releases)
  [![Encryption](https://img.shields.io/badge/Security-AES--256--GCM_E2EE-brightgreen?style=for-the-badge&logo=shield&logoColor=white)](#معماری-امنیت)
  [![Privacy](https://img.shields.io/badge/Privacy-Zero_Cloud_%26_Zero_Telemetry-success?style=for-the-badge)](#معماری-امنیت)
  [![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
  [![Platform](https://img.shields.io/badge/Platform-iOS_%7C_Android-lightgrey?style=for-the-badge&logo=apple&logoColor=white)]()
  [![Connection](https://img.shields.io/badge/Link-BLE_%2B_Local_Audio-2CA5E0?style=for-the-badge&logo=bluetooth&logoColor=white)]()

</div>

---

## معماری امنیت

**BridgeCall از پایه با اولویت امنیت و حریم خصوصی طراحی شده است.** برخلاف برنامه‌های ابری که پیامک‌ها، رمزهای پویا و تماس‌های شخصی شما را از سرورهای شخص ثالث عبور می‌دهند، **در BridgeCall هیچ داده‌ای از دو دستگاه جفت‌شده شما خارج نمی‌شود.**

| لایه امنیتی | پیاده‌سازی | اهمیت |
| :--- | :--- | :--- |
| **رمزگذاری سرتاسری (E2EE)** | **AES-256-GCM** (کلید ۲۵۶ بیتی، Nonce تصادفی ۱۲ بایتی و تگ احراز اصالت ۱۶ بایتی) با `CryptoKit` نیتیو اپل و `BridgeCrypto.kt` اندروید | تمام پیام‌ها، دستورات کنترلی و فریم‌های صوتی هم رمزگذاری می‌شوند و هم در برابر دستکاری محافظت می‌شوند |
| **تبادل کلید خارج از کانال (QR)** | **جفت‌سازی با QR Code** (`bridgecall://pair?k=<کلید ۳۲ بایتی>`) | کلید اصلی ۲۵۶ بیتی مستقیماً از طریق دوربین منتقل می‌شود و هرگز به‌صورت خام روی بلوتوث پخش نمی‌شود |
| **رمزگذاری صدای تماس** | فریم‌های باینری احرازشده **L2CAP** با محتوای صوتی رمزگذاری‌شده | از استریم صوتی تماس در برابر شنود و تزریق داده محافظت می‌کند |
| **بدون سرور و بدون کلود** | **ارتباط ۱۰۰٪ محلی و مستقیم** روی بلوتوث کم‌مصرف (BLE) و شبکه محلی | بدون نیاز به ساخت اکانت، بدون سرور بک‌اند و بدون ذخیره‌سازی داده روی اینترنت |
| **بدون هیچ‌گونه تله‌متری** | بدون SDK آنالیتیکس، بدون ترکر و بدون تبلیغات | پیامک‌ها، مخاطبین و تاریخچه تماس‌ها فقط روی سخت‌افزار خودتان باقی می‌مانند |
| **بررسی اصالت فایل‌ها** | انتشار هش **SHA-256** برای هر دو فایل IPA و APK | امکان بررسی سالم و دستکاری‌نشدن فایل‌ها قبل از نصب |

> **رمزهای پویا (OTP) و پیامک‌های بانکی شما هرگز به هیچ سروری ارسال نمی‌شوند.** کلید جفت‌سازی فقط روی دستگاه‌های خودتان نگهداری می‌شود و هر زمان بخواهید قابل پاک‌سازی است.

---

## دانلود مستقیم

<div align="center">

<table style="width: 100%; border-collapse: collapse; text-align: center;">
  <thead>
    <tr style="background: rgba(255, 255, 255, 0.05); border-bottom: 2px solid rgba(255, 255, 255, 0.1);">
      <th style="padding: 16px; width: 50%; text-align: center;">آیفون (iOS)</th>
      <th style="padding: 16px; width: 50%; text-align: center;">اندروید (سرور همراه)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="padding: 20px 14px; vertical-align: top;">
        <strong>BridgeCall برای iOS</strong><br>
        <small style="opacity: 0.75;">iOS 17.0+ • فایل Release IPA (7.8 MB)</small><br><br>
        <a href="https://github.com/HIRBOWD/bridgecall/releases/latest/download/Runner.ipa">
          <img src="https://img.shields.io/badge/Download-Runner.ipa-007AFF?style=for-the-badge&logo=apple&logoColor=white" alt="Download iOS">
        </a><br><br>
        <small style="opacity: 0.85;">قابل نصب با AltStore، Sideloadly یا TrollStore</small>
      </td>
      <td style="padding: 20px 14px; vertical-align: top;">
        <strong>BridgeCall برای Android</strong><br>
        <small style="opacity: 0.75;">Android • فایل Release APK (137 MB)</small><br><br>
        <a href="https://github.com/HIRBOWD/bridgecall/releases/latest/download/app-release.apk">
          <img src="https://img.shields.io/badge/Download-app--release.apk-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Download Android">
        </a><br><br>
        <small style="opacity: 0.85;">اجرای BLE GATT Server رمزگذاری‌شده و سرویس پس‌زمینه</small>
      </td>
    </tr>
  </tbody>
</table>

</div>

---

## ویژگی‌های اصلی

- **رابط کاربری پیامک مشابه iMessage:** صفحه چت تمیز و روان با حباب‌های منحنی، کنترل‌های Liquid Glass، نوار تب قابل کشیدن بین بخش‌ها و مدیریت روان کیبورد.
- **پشتیبانی از دو سیم‌کارت:** مشاهده سیم‌کارت دریافت‌کننده هر پیامک و انتخاب سیم‌کارت اندروید برای ارسال پاسخ و برقراری تماس خروجی.
- **تشخیص هوشمند کدهای تایید (OTP):** استخراج خودکار کدهای فارسی و انگلیسی (`123-456`، `G-123456` و رمزهای پویا بانکی) با کپی با یک لمس، همراه با نادیده گرفتن مبالغ، تاریخ‌ها و کدهای پیگیری.
- **لینک‌های قابل کلیک در پیامک:** شناسایی خودکار آدرس‌های اینترنتی در پیام‌های دریافتی و ارسالی و باز کردن مستقیم در Safari.
- **تماس‌ها و یکپارچگی با CallKit:** اعلان تماس‌های ورودی و خروجی روی iOS، حذف شماره‌های تکراری در تاریخچه تماس، شماره‌گیر روان و نمایش تاریخچه تماس و پیام هر مخاطب.
- **طراحی امن و کاملاً آفلاین:** جفت‌سازی مستقیم با QR Code و ارتباط رمزگذاری‌شده روی بلوتوث بدون نیاز به اینترنت یا سرور واسطه.

---

## آموزش کامل نصب و راه‌اندازی

### ۱. راه‌اندازی روی اندروید (فرستنده / سرور پل)
1. فایل **`app-release.apk`** را دانلود و روی گوشی اندروید نصب کنید (در صورت نیاز گزینه *نصب از منابع ناشناس* را فعال کنید).
2. اپلیکیشن **BridgeCall** را باز کنید و دسترسی‌های زیر را تایید نمایید:
   - **SMS** (دریافت و خواندن پیامک‌ها)
   - **Phone & Call Log** (تشخیص تماس‌های ورودی/خروجی و شماره تماس‌گیرنده)
   - **Bluetooth / Nearby Devices** (اتصال به آیفون)
   - **Notifications** (فعال ماندن سرویس پس‌زمینه)
3. *(پیشنهادی)* در تنظیمات باتری گوشی، بهینه‌سازی باتری را برای BridgeCall روی **Unrestricted / بدون محدودیت** بگذارید تا سیستم آن را در پس‌زمینه نبندد.
4. دکمه **Start Service** را بزنید تا یک **QR Code** حاوی کلید رمزگذاری ۲۵۶ بیتی روی صفحه نمایش داده شود.

### ۲. نصب روی آیفون (گیرنده iOS)
چون فایل `Runner.ipa` بدون امضای App Store است، با یکی از این ابزارها نصبش کنید:
- **Sideloadly** (ویندوز / مک): آیفون را وصل کنید ← فایل `Runner.ipa` را داخل برنامه بکشید ← Apple ID را وارد کنید ← روی **Start** بزنید.
- **AltStore** (ویندوز / مک): داخل AltStore در آیفون روی **+** بزنید و فایل `Runner.ipa` را انتخاب کنید.
- **TrollStore** (نسخه‌های پشتیبانی‌شده): فایل `Runner.ipa` را مستقیماً به TrollStore بفرستید تا دائمی نصب شود.

> بعد از نصب با اکانت رایگان اپل (Sideloadly / AltStore)، در آیفون به این مسیر بروید:  
> **Settings → General → VPN & Device Management →** روی Apple ID خود بزنید ← **Trust**.  
> روی iOS 16 و بالاتر هم **Settings → Privacy & Security → Developer Mode** را روشن کنید.

### ۳. جفت‌سازی امن دو گوشی (QR Code)
1. اپلیکیشن **BridgeCall** را روی آیفون باز کنید و دسترسی‌های **Bluetooth**، **Notifications** و **Camera** را تایید کنید.
2. وارد تب **Connection** شوید.
3. **QR Code** نمایش‌داده‌شده روی گوشی اندروید را اسکن کنید.
4. چند ثانیه صبر کنید تا وضعیت به **Connected** تغییر کند. از این لحظه پیامک‌ها، مخاطبین و تماس‌ها به صورت رمزگذاری‌شده همگام‌سازی می‌شوند.

### ۴. نکات استفاده روزمره
- **تغییر سیم‌کارت:** اگر دو سیم‌کارت روی اندروید فعال باشد، دکمه انتخاب **SIM 1 / SIM 2** بالای باکس تایپ و شماره‌گیر ظاهر می‌شود.
- **کپی کد تایید (OTP):** زیر پیامک‌های دارای کد تایید، دکمه کپی با یک لمس نمایش داده می‌شود.
- **باز کردن لینک‌ها:** روی هر لینک آبی و خط‌دار داخل پیامک بزنید تا مستقیم در Safari باز شود.
- **تاریخچه مخاطب:** با زدن روی عکس یا اسم مخاطب در بالای صفحه چت، لیست تماس‌ها و پیام‌های همان مخاطب باز می‌شود.

### عیب‌یابی سریع
- **متصل نمی‌شود؟** مطمئن شوید بلوتوث هر دو گوشی روشن است، سرویس اندروید **Active** است و دو گوشی نزدیک هم هستند.
- **اکانت رایگان اپل؟** اپ‌های نصب‌شده با Apple ID رایگان هر ۷ روز نیاز به تمدید (Refresh) در AltStore یا نصب مجدد با Sideloadly دارند.
- **تاخیر در دریافت پیام/تماس؟** بهینه‌سازی باتری (Battery Optimization) را برای BridgeCall در اندروید خاموش کنید.

---

## بررسی سلامت فایل‌ها (SHA-256)

<div dir="ltr">

```text
Runner.ipa      : bb4a2800ed9d45671a3720e1a462c5f10445d8231c4cdcc5386509dc101e39a2
app-release.apk : 5a1abaaba318e81ed26d78cae098ee426e325554c69ea42279b11a11968c94a6
```

</div>

</div>
