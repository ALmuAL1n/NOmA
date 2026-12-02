# NOMA — سامانه منابع آموزشی دانشگاه

نسخه اولیه رابط کاربری سامانه جزوات و منابع آموزشی دانشگاه با React، TypeScript و Vite.

## امکانات نمایشی

- رابط دو‌زبانه فارسی و انگلیسی با چینش راست‌چین/چپ‌چین
- داشبورد دانشجو و صفحه حساب کاربری
- دسته‌بندی نمونه درس‌ها و نمایش جزوه‌ها، تمرین‌ها و منابع
- جست‌وجو و فیلتر کتابخانه منابع
- صفحه اطلاعیه‌های آموزشی
- فرم ورود و ثبت‌نام دانشجو با فیلد شماره دانشجویی و ایمیل دانشگاهی
- پیش‌نمایش پنل ادمین و فرم انتخاب فایل برای هر درس
- طراحی واکنش‌گرا برای موبایل و دسکتاپ

## اجرای پروژه در ویندوز

1. Node.js نسخه 20.19 یا بالاتر (یا 22.12 به بالا) را نصب کن.
2. این پوشه را در VS Code باز کن.
3. در ترمینال VS Code اجرا کن:

```bash
npm install
```

4. سپس اجرا کن:

```bash
npm run dev
```

5. آدرسی را که Vite در ترمینال نشان می‌دهد باز کن؛ پورت پیش‌فرض این پروژه `3000` است.

برای بررسی نسخه نهایی:

```bash
npm run build
```

## وضعیت فعلی و محدودیت‌ها

این نسخه **پیش‌نمونه رابط کاربری (UI prototype)** است و بک‌اند ندارد. بنابراین:

- فرم ورود و ثبت‌نام هنوز حساب واقعی ایجاد نمی‌کند و هویت دانشجو را تأیید نمی‌کند.
- افزودن فایل در پیش‌نمایش ادمین فقط یک ردیف موقت به فهرست همان صفحه اضافه می‌کند؛ فایل روی سرور ذخیره نمی‌شود.
- دکمه دانلود هنوز به فایل واقعی متصل نیست.
- دکمه «پیش‌نمایش ادمین» فقط برای مشاهده طراحی است و کنترل دسترسی امنیتی محسوب نمی‌شود.

برای انتشار واقعی باید سرویس احراز هویت دانشگاه، پایگاه داده و فضای ذخیره‌سازی فایل متصل شوند. نقش ادمین و مجوز آپلود باید **در بک‌اند و روی سرور** بررسی شود؛ مخفی‌کردن دکمه یا صفحه در فرانت‌اند به‌تنهایی امنیت ایجاد نمی‌کند.

## داده‌های نمونه

نام درس‌ها، استادها، ترم، اطلاعیه‌ها و آمار داخل برنامه فعلاً نمونه هستند و باید با اطلاعات واقعی دانشگاه جایگزین شوند.
## Custom login / registration screen

The login and registration UI has been adapted from the HTML/CSS/JavaScript page supplied by the project owner. The animated sliding panel and blue gradient look are retained, while the form fields, language toggle, NOMA branding, and student-only registration copy are integrated into React. The original source files are preserved under `design-reference/login-page-original/`.

The forms are still demo-only and display a preview message on submit. Real sign-in, student verification, password recovery, and access control require a backend/authentication provider.
