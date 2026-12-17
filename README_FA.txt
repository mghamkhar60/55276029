بسته آیکون بارسا لایو

فایل اصلی:
assets/icon-only.png (1024×1024)

برای استفاده در GitHub:
1) مخزن Barca-Live را باز کنید.
2) Add file > Upload files را انتخاب کنید.
3) پوشه assets را از این بسته آپلود کنید (درون آن icon-only.png قرار دارد).
4) Commit changes را بزنید.

نکته مهم:
صرف آپلود تصویر، آیکون نصب‌شده اندروید را عوض نمی‌کند. برای ساخت آیکون لانچر، باید ابزار Capacitor Assets اجرا شود:
npm install --save-dev @capacitor/assets
npx capacitor-assets generate --android

همچنین در GitHub Actions، دستور بالا باید بعد از نصب وابستگی‌ها و پیش از اجرای npx cap sync android اجرا شود. اگر پروژه اندروید در هر بار ساخت از نو ایجاد می‌شود، این دستور باید پس از npx cap add android و پیش از ساخت APK اجرا شود.
