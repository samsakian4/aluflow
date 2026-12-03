# AluFlow – شبیه‌ساز ظرفیت و جریان تولید فویل آلومینیوم

شبیه‌ساز رویدادمحور ظرفیت سالن نورد فویل (Q2–Q5 و داپلر ۱ و ۲): مسیر چندمحصولی، خنک‌کاری، اولویت دستگاه‌ها، گانت، گلوگاه، مقایسه چند برنامه و ارزش همگن.

- آدرس: https://samsakian4.github.io/aluflow/
- فایل واحد `index.html` بدون build؛ داده‌ها در localStorage مرورگر ذخیره می‌شود.

## نصب به‌صورت اپ (PWA)
- **دسکتاپ (Chrome/Edge):** دکمه «نصب برنامه» بالای صفحه یا آیکون نصب در نوار آدرس.
- **اندروید:** منوی Chrome ← Install app.
- **iOS:** Safari ← Share ← Add to Home Screen.
- **اجرای خودکار با روشن شدن رایانه:** بعد از نصب، `chrome://apps` (یا `edge://apps`) ← راست‌کلیک روی AluFlow ← «Start app when you sign in». (Chrome/Edge 91+ روی Windows/Linux/macOS؛ خود اپ نمی‌تواند آن را فعال کند.)
- بعد از اولین بازدید آفلاین هم باز می‌شود (Service Worker در `sw.js`).

## بسته اندروید (TWA)
1. در https://www.pwabuilder.com آدرس سایت را وارد کنید و Android (Trusted Web Activity) را بسازید؛ فایل APK/AAB امضاشده و `assetlinks.json` تولید می‌شود.
2. برای حذف نوار آدرس در اپ، فایل `assetlinks.json` باید در ریشه دامنه یعنی `https://samsakian4.github.io/.well-known/assetlinks.json` باشد. این یعنی ریپوی جداگانه‌ای با نام `samsakian4.github.io` لازم است (یا دامنه اختصاصی). بدون آن، اپ با نوار آدرس باز می‌شود.

## فایل‌ها
`index.html` · `manifest.webmanifest` · `sw.js` · `icons/`

## همگام‌سازی ابری (تک‌کاربره)
داده‌ها در ریپوی **خصوصی** `samsakian4/aluflow-data` (فایل `data.json`) ذخیره می‌شوند. در اپ: تنظیمات ← همگام‌سازی ابری ← ریپو و توکن را وارد کنید.
- توکن: Fine-grained token فقط برای ریپوی `aluflow-data` با Contents = Read and write. توکن فقط روی هر دستگاه ذخیره می‌شود و داخل داده همگام نیست.
- هر تغییر چند ثانیه بعد ذخیره می‌شود؛ دستگاه‌های دیگر حداکثر تا یک دقیقه بعد (یا هنگام باز کردن اپ) آن را می‌گیرند. در تداخل، آخرین تغییر برنده است.
- هر ذخیره یک commit است؛ برگشت به نسخه قبلی از تاریخچه ریپو ممکن است.
