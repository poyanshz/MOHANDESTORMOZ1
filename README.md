# مهندس ترمز — لندینگ‌پیج

سایت استاتیک (HTML/CSS/JS) آماده‌ی آپلود روی GitHub Pages.

## آپلود روی گیت‌هاب و بالا آمدن سایت

1. در گیت‌هاب یک ریپازیتوری جدید بساز (مثلاً `mohandestormoz`).
2. محتوای این پوشه (فایل‌ها و پوشه‌های داخلش، نه خود پوشه) را در ریشه‌ی ریپو آپلود/پوش کن.
3. برو به **Settings → Pages** و در بخش *Build and deployment*:
   - Source: **Deploy from a branch**
   - Branch: **main** و پوشه: **/ (root)** → Save
4. بعد از چند دقیقه سایت روی این آدرس بالا می‌آید:
   `https://<username>.github.io/<repo-name>/`

> نکته: آدرس‌ها به‌صورت نسبی تنظیم شده‌اند، پس هم روی `username.github.io/<repo>/` و هم روی دامنه‌ی اختصاصی (root) کار می‌کند. فایل `.nojekyll` را حذف نکن.

## ساختار فایل‌ها

- `index.html` — صفحه اصلی
- `assets/` — جاوااسکریپت، CSS و فونت‌ها
- `media/` — تصاویر (hero, workshop, pad, abs)
- `grok/` — آیکون اپل و manifest
- `favicon.svg`, `404.html`, `.nojekyll`

## اگر دامنه‌ی اختصاصی داری

در Settings → Pages → Custom domain دامنه را وارد کن؛ نیازی به تغییر کد نیست.
