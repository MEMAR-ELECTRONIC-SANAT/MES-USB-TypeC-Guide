<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Divider">
</p>

<div dir="rtl" align="right">

# MES-USB-TypeC-Guide
## راهنمای جامع USB Type-C و USB Power Delivery

<p align="center">
  <img src="Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="معمار الکترونیک صنعت - MES">
</p>

**MES-USB-TypeC-Guide** یک مرجع آموزشی و فنی برای آشنایی با رابط **USB Type-C**، ساختار کانکتور، سیگنال‌دهی و سازوکار مدیریت توان **USB Power Delivery (USB PD)** است. هدف این پروژه، ارائه یک مسیر قابل‌فهم و کاربردی برای مطالعه فناوری USB-C و استفاده صحیح از آن در طراحی و توسعه تجهیزات الکترونیکی است.

این مخزن شامل نسخه فارسی راهنما، سند مرجع انگلیسی و تصاویر گرافیکی مرتبط است. نسخه فارسی با حفظ اصطلاحات تخصصی انگلیسی تهیه شده تا مطالعه مفاهیم استاندارد و تطبیق آن‌ها با دیتاشیت‌ها و مستندات سازندگان آسان‌تر باشد.

<p align="center">
  <img src="USB-C.png" width="72%" alt="USB Type-C connector">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES Engineering Resources">
</p>

## فهرست مطالب
- [معرفی USB Type-C](#معرفی-usb-type-c)
- [آشنایی با USB Power Delivery](#آشنایی-با-usb-power-delivery)
- [مفاهیم و اصطلاحات کلیدی](#مفاهیم-و-اصطلاحات-کلیدی)
- [فایل‌های این مخزن](#فایلهای-این-مخزن)
- [مخاطبان و کاربردها](#مخاطبان-و-کاربردها)
- [منابع و ملاحظات فنی](#منابع-و-ملاحظات-فنی)

## معرفی USB Type-C

**USB Type-C** یک استاندارد برای شکل و ساختار کانکتور و کابل USB است که با طراحی متقارن و قابلیت اتصال از هر دو جهت، تجربه اتصال ساده‌تری فراهم می‌کند. با این حال، USB Type-C صرفاً یک شکل فیزیکی جدید نیست؛ این رابط مجموعه‌ای از مسیرهای سیگنال، خطوط پیکربندی و قابلیت‌های ارتباطی و تغذیه را در اختیار طراح قرار می‌دهد.

در طراحی یک درگاه USB-C باید میان شکل کانکتور، قابلیت‌های واقعی کنترلر، نوع کابل و استانداردهای پشتیبانی‌شده تمایز قائل شد. وجود کانکتور Type-C به‌تنهایی به معنی پشتیبانی از USB Power Delivery، سرعت بالای انتقال داده یا همه قابلیت‌های Alternate Mode نیست.

## آشنایی با USB Power Delivery

**USB Power Delivery (USB PD)** پروتکلی برای مذاکره و مدیریت توان میان دو تجهیز متصل است. تجهیزات می‌توانند قابلیت‌ها و نیازهای توان خود را اعلام کنند و بر اساس توافق انجام‌شده، ولتاژ و جریان مناسب را انتخاب کنند.

درک صحیح این سازوکار برای طراحی شارژرها، منابع تغذیه، تجهیزات قابل‌حمل، بردهای توسعه و محصولات دارای ورودی یا خروجی USB-C اهمیت دارد. پیاده‌سازی عملی USB PD به کنترلر و مدارهای سازگار، طراحی صحیح مسیر توان و رعایت محدودیت‌های الکتریکی و حرارتی وابسته است.

## مفاهیم و اصطلاحات کلیدی

| اصطلاح | توضیح |
|---|---|
| USB Type-C | ساختار کانکتور و رابط فیزیکی USB-C |
| CC (Configuration Channel) | کانال تشخیص اتصال، جهت‌گیری و اطلاعات پیکربندی |
| USB PD | پروتکل مذاکره و مدیریت توان |
| Source | تجهیز تأمین‌کننده توان |
| Sink | تجهیز دریافت‌کننده توان |
| DRP (Dual-Role Power) | پورتی با قابلیت ایفای نقش Source یا Sink |
| DFP / UFP | نقش‌های درگاه در ارتباط داده؛ به‌ترتیب Downstream Facing Port و Upstream Facing Port |
| PDO (Power Data Object) | ساختار اعلام قابلیت‌ها و پروفایل‌های توان |
| PPS (Programmable Power Supply) | قابلیت تنظیم‌پذیر ولتاژ و جریان در USB PD |
| EPR (Extended Power Range) | محدوده توان توسعه‌یافته در نسخه‌های پشتیبانی‌کننده USB PD |
| Alternate Mode | امکان استفاده از مسیرهای USB-C برای پروتکل‌های جایگزینِ تعریف‌شده |

> نکته طراحی: نقش‌های توان (Source/Sink) را با نقش‌های داده (DFP/UFP) یکسان در نظر نگیرید. این نقش‌ها مفاهیم مرتبط اما متمایزی هستند.

## فایل‌های این مخزن

### ۱. راهنمای فارسی MES

[**MES-USB-TypeC-Guide-FA v1_0.pdf**](MES-USB-TypeC-Guide-FA%20v1_0.pdf)

نسخه فارسی راهنمای USB Type-C و USB Power Delivery که برای مطالعه و استفاده آموزشی در اختیار قرار گرفته است.

### ۲. سند مرجع اصلی

[**SLYY228 – An Engineer's Guide to USB Type-C® (PDF)**](SLYY228_An_Engineer's_Guide_to_USB_Type_C%C2%AE.pdf)

سند انگلیسی مرجع از شرکت **Texas Instruments (TI)** که مبنای فنی این مجموعه قرار گرفته است.

### ۳. تصویر USB Type-C

[**USB-C.png**](USB-C.png)

تصویر مرتبط با کانکتور USB Type-C.

### ۴. دارایی‌های گرافیکی MES

پوشه [Images/GitHub-Assets](Images/GitHub-Assets/) شامل فایل‌های گرافیکی هویت بصری MES است؛ از جمله بنر، جداکننده، سربرگ بخش‌ها، کارت معرفی پروژه، نوار وضعیت، پانوشت و لوگوی متحرک.

برای مشاهده راهنمای استفاده از این فایل‌ها به [Images/GitHub-Assets/README.md](Images/GitHub-Assets/README.md) مراجعه کنید.

<p align="center">
  <img src="Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="راهنمای فنی و منابع MES">
</p>

## مخاطبان و کاربردها

این راهنما می‌تواند برای گروه‌های زیر مفید باشد:

- مهندسان الکترونیک و طراحان سخت‌افزار
- طراحان بردهای PCB و مدارهای تغذیه
- توسعه‌دهندگان تجهیزات دارای درگاه USB Type-C
- دانشجویان و علاقه‌مندان به طراحی سیستم‌های Embedded
- افرادی که با شارژرها، منابع تغذیه و کنترلرهای USB PD کار می‌کنند

## منابع و ملاحظات فنی

- سند اصلی و مشخصات رسمی استانداردها، مرجع نهایی تصمیم‌گیری در طراحی محصول هستند.
- قابلیت‌های قابل استفاده به نسخه استاندارد، کنترلر USB-C/PD، کابل و تجهیزات متصل وابسته‌اند.
- پیش از طراحی یا ساخت مدار، محدودیت‌های ولتاژ، جریان، توان، حفاظت، مسیرهای PCB و شرایط حرارتی را از دیتاشیت قطعات بررسی کنید.
- این راهنما محتوای آموزشی است و جایگزین بررسی استانداردهای رسمی، دیتاشیت‌ها و آزمون‌های انطباق محصول نیست.

## تصاویر و دیاگرام‌های راهنما

<p align="center">
  <img src="Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="100%" alt="MES - Thank You">
</p>

## تهیه و تدوین

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

- [GitHub سازمان MES](https://github.com/MEMAR-ELECTRONIC-SANAT)
- [کانال تلگرام](https://t.me/Memar_Electronic)
- [صفحه اینستاگرام](https://www.instagram.com/Memar.Electronic)

</div>

---

<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" width="100%" alt="MES Divider">
</p>

# MES-USB-TypeC-Guide
## Comprehensive Guide to USB Type-C and USB Power Delivery

<p align="center">
  <img src="Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="Memar Electronic Sanat - MES">
</p>

**MES-USB-TypeC-Guide** is an educational and technical resource introducing the **USB Type-C** interface, connector architecture, signaling, and **USB Power Delivery (USB PD)** power-management protocol. The project aims to provide a clear and practical learning path for engineers, hardware designers, embedded developers, and electronics enthusiasts.

This repository brings together a Persian guide, the original English reference document, and related visual assets. The Persian edition retains essential English technical terminology to make it easier to cross-reference datasheets, specifications, and vendor documentation.

<p align="center">
  <img src="USB-C.png" width="72%" alt="USB Type-C connector">
</p>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="MES Engineering Resources">
</p>

## Table of Contents
- [USB Type-C Overview](#usb-type-c-overview)
- [Introduction to USB Power Delivery](#introduction-to-usb-power-delivery)
- [Key Concepts and Terminology](#key-concepts-and-terminology)
- [Repository Contents](#repository-contents)
- [Target Audience and Applications](#target-audience-and-applications)
- [Technical Notes](#technical-notes)

## USB Type-C Overview

**USB Type-C** defines a USB connector and cable interface with a reversible, symmetrical plug design. However, USB Type-C is more than a new connector shape: it provides signal paths, configuration channels, and support for different data and power capabilities.

When designing a USB-C port, the physical connector must be distinguished from the actual capabilities of the controller, cable, and connected devices. A Type-C connector alone does not guarantee USB Power Delivery, high-speed data operation, or support for every Alternate Mode.

## Introduction to USB Power Delivery

**USB Power Delivery (USB PD)** is a protocol that enables connected devices to negotiate and manage power. Devices communicate their power capabilities and requirements, then select an appropriate voltage and current based on the negotiated contract.

Understanding this process is important when designing chargers, power supplies, portable equipment, development boards, and products with USB-C power input or output. A practical USB PD implementation depends on compatible controllers and power circuitry, sound power-path design, and compliance with electrical and thermal limits.

## Key Concepts and Terminology

| Term | Description |
|---|---|
| USB Type-C | The physical USB-C connector and interface |
| CC (Configuration Channel) | Channel used for attachment detection, orientation, and configuration |
| USB PD | Power negotiation and management protocol |
| Source | Power-providing device |
| Sink | Power-consuming device |
| DRP (Dual-Role Power) | A port capable of operating as either Source or Sink |
| DFP / UFP | Data-port roles: Downstream Facing Port and Upstream Facing Port |
| PDO (Power Data Object) | Data structure used to advertise power capabilities and profiles |
| PPS (Programmable Power Supply) | Adjustable voltage and current capability in USB PD |
| EPR (Extended Power Range) | Extended power range in supporting USB PD revisions |
| Alternate Mode | Use of USB-C high-speed lanes for supported alternative protocols |

> Design note: Power roles (Source/Sink) and data roles (DFP/UFP) are related but distinct concepts. Do not treat them as interchangeable.

## Repository Contents

### 1. MES Persian Guide

[**MES-USB-TypeC-Guide-FA v1_0.pdf**](MES-USB-TypeC-Guide-FA%20v1_0.pdf)

The Persian edition of the USB Type-C and USB Power Delivery guide, provided for study and educational use.

### 2. Original Reference Document

[**SLYY228 – An Engineer's Guide to USB Type-C® (PDF)**](SLYY228_An_Engineer's_Guide_to_USB_Type_C%C2%AE.pdf)

The original English reference document from **Texas Instruments (TI)**, which serves as the technical source for this collection.

### 3. USB Type-C Image

[**USB-C.png**](USB-C.png)

A visual reference related to the USB Type-C connector.

### 4. MES Graphic Assets

The [Images/GitHub-Assets](Images/GitHub-Assets/) directory contains MES visual identity assets, including the hero banner, divider, section header, project card, status strip, thank-you footer, and animated logo.

Refer to [Images/GitHub-Assets/README.md](Images/GitHub-Assets/README.md) for usage instructions and previews.

<p align="center">
  <img src="Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="MES Technical Guides and Resources">
</p>

## Target Audience and Applications

This guide may be useful for:

- Electronics engineers and hardware designers
- PCB designers and power-electronics developers
- Developers of products featuring USB Type-C ports
- Embedded-systems students and enthusiasts
- Engineers working with chargers, power supplies, and USB PD controllers

## Technical Notes

- Official specifications and vendor documentation remain the primary references for product design decisions.
- Available features depend on the USB specification revision, USB-C/PD controller, cable, and connected devices.
- Before building a circuit, verify voltage, current, power, protection, PCB layout, and thermal limits against the relevant component datasheets.
- This guide is an educational resource; it does not replace official specifications, datasheet review, or product compliance testing.

## Reference Diagrams and Images

<p align="center">
  <img src="Images/GitHub-Assets/MES-Thank-You-Footer.svg" width="100%" alt="MES - Thank You">
</p>

## Prepared and Maintained By

**Memar Electronic Sanat (MES)**

*Your partner in the design and development of reliable circuits.*

- [MES GitHub Organization](https://github.com/MEMAR-ELECTRONIC-SANAT)
- [Telegram Channel](https://t.me/Memar_Electronic)
- [Instagram](https://www.instagram.com/Memar.Electronic)

<p align="center">
  <img src="Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="180" alt="MES Animated Logo">
</p>
