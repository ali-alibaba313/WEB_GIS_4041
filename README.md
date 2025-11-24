# Personal Website – HTML & CSS Project

این پروژه مرحله اول طراحی یک وب‌سایت شخصی است که بدون استفاده از JavaScript و بدون هیچ کتابخانه‌ی آماده‌ی CSS ساخته شده است.  
طراحی شامل ۵ صفحه‌ی اصلی است:

- Home
- About
- Skills / Resume
- Portfolio
- Contact

تمام صفحات با ساختار مینیمال، سبک روشن و کاملاً واکنش‌پذیر، با HTML و CSS خالص پیاده‌سازی شده‌اند.

---

## 📌 ساختار پروژه

```
project
│── index.html
│── about.html
│── skills.html
│── portfolio.html
│── contact.html
└── styles.css
```

---

## 🎨 مرحله ۱ – بررسی ابزارهای AI برای طراحی UI

در این مرحله ابزارهای مناسب برای ساخت ظاهر گرافیکی وب‌سایت بررسی شدند.  
هدف: یافتن ابزاری که بتواند با **پرامپت** ظاهر گرافیکی (UI Mockup) بسازد.

### ابزارهای بررسی‌شده

<table style="width:100%; border-collapse: collapse; text-align:right; direction:rtl; font-family:Tahoma; font-size:15px;">
  <tr style="background:#e8eef7; border:1px solid #777;">
    <th style="padding:10px; border:1px solid #777;">ابزار</th>
    <th style="padding:10px; border:1px solid #777;">کیفیت UI</th>
    <th style="padding:10px; border:1px solid #777;">مناسب برای وب</th>
    <th style="padding:10px; border:1px solid #777;">مزایا</th>
    <th style="padding:10px; border:1px solid #777;">معایب</th>
    <th style="padding:10px; border:1px solid #777;">لینک</th>
  </tr>

  <tr>
    <td style="padding:10px; border:1px solid #777;">Galileo AI</td>
    <td style="padding:10px; border:1px solid #777;">عالی</td>
    <td style="padding:10px; border:1px solid #777;">بله</td>
    <td style="padding:10px; border:1px solid #777;">طراحی UI واقعی قابل تبدیل به HTML/CSS</td>
    <td style="padding:10px; border:1px solid #777;">ظاهر کمتر هنری</td>
    <td style="padding:10px; border:1px solid #777;"><a href="https://www.usegalileo.ai">لینک</a></td>
  </tr>

  <tr>
    <td style="padding:10px; border:1px solid #777;">Figma AI</td>
    <td style="padding:10px; border:1px solid #777;">بسیار خوب</td>
    <td style="padding:10px; border:1px solid #777;">بله</td>
    <td style="padding:10px; border:1px solid #777;">تولید Layout واقعی و منظم</td>
    <td style="padding:10px; border:1px solid #777;">ظاهر هنری کم</td>
    <td style="padding:10px; border:1px solid #777;"><a href="https://www.figma.com/ai">لینک</a></td>
  </tr>

  <tr>
    <td style="padding:10px; border:1px solid #777;">Uizard</td>
    <td style="padding:10px; border:1px solid #777;">متوسط رو به خوب</td>
    <td style="padding:10px; border:1px solid #777;">بله</td>
    <td style="padding:10px; border:1px solid #777;">خروجی سریع برای Mockup</td>
    <td style="padding:10px; border:1px solid #777;">محدودیت در جزئیات</td>
    <td style="padding:10px; border:1px solid #777;"><a href="https://uizard.io">لینک</a></td>
  </tr>

  <tr>
    <td style="padding:10px; border:1px solid #777;">Relume AI</td>
    <td style="padding:10px; border:1px solid #777;">خوب</td>
    <td style="padding:10px; border:1px solid #777;">بله</td>
    <td style="padding:10px; border:1px solid #777;">Wireframe تمیز و ساختاریافته</td>
    <td style="padding:10px; border:1px solid #777;">ظاهر ساده</td>
    <td style="padding:10px; border:1px solid #777;"><a href="https://www.relume.io/ai">لینک</a></td>
  </tr>

  <tr>
    <td style="padding:10px; border:1px solid #777;">Midjourney</td>
    <td style="padding:10px; border:1px solid #777;">عالی (هنری)</td>
    <td style="padding:10px; border:1px solid #777;">خیر</td>
    <td style="padding:10px; border:1px solid #777;">تصاویر فوق‌العاده جذاب و خلاقانه</td>
    <td style="padding:10px; border:1px solid #777;">UI واقعی تولید نمی‌کند</td>
    <td style="padding:10px; border:1px solid #777;"><a href="https://midjourney.com">لینک</a></td>
  </tr>

  <tr>
    <td style="padding:10px; border:1px solid #777;">Framer AI</td>
    <td style="padding:10px; border:1px solid #777;">خوب</td>
    <td style="padding:10px; border:1px solid #777;">نسبتاً بله</td>
    <td style="padding:10px; border:1px solid #777;">تولید صفحات کامل با پرامپت</td>
    <td style="padding:10px; border:1px solid #777;">نیازمند JS (مغایر با تمرین)</td>
    <td style="padding:10px; border:1px solid #777;"><a href="https://framer.com/ai">لینک</a></td>
  </tr>
</table>

---

## ⭐ انتخاب نهایی مرحله ۱: Galileo AI

دلیل انتخاب:
- خروجی ساختاری و ساده تولید می‌کند.
- مناسب برای پیاده‌سازی با HTML/CSS خالص.
- پیچیدگی گرافیکی ندارد و سبک مینیمال به‌صورت پیش‌فرض ارائه می‌شود.

---

## 🎬 مرحله ۳ – ویدئوی یک دقیقه‌ای

در این مرحله یک ویدئوی کوتاه از:

- نمایش ۵ صفحه سایت  
- ساختار ناوبری  
- کارت‌ها، فرم تماس، صفحه نمونه‌کار  
- نمایش ظاهر و طراحی مینیمال

تهیه شده و داخل بخش تحویل تمرین بارگذاری می‌شود.

---

## 📝 توضیحات فنی

- این پروژه **بدون JavaScript** ساخته شده است.  
- از هیچ کتابخانه آماده CSS مانند Bootstrap استفاده نشده است.  
- طراحی کاملاً دستی و سبک مینیمال است.  
- Commit Messageها مطابق استاندارد Git نگارش شده‌اند.

---

## 🔐 مدیریت دسترسی

این Repository به‌صورت **Private** ایجاد شده و دسترسی `mahdin75` به آن داده شده است.

---

## ✨ توسعه‌های آینده (Stage 2 & 3)

- بهبود ریسپانسیو برای نسخه موبایل  
- افزودن بخش Blog  
- افزودن فرم واقعی تماس با Backend  

---

## 🙌 سازنده

This project is developed as part of Exercise 1 – Web Programming (No JavaScript, HTML/CSS Only).
