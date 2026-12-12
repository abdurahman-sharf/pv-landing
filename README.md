# صفحة هبوط عيادة P&V البيطرية

صفحة ثابتة (HTML وCSS فقط) تُنشر على GitHub Pages، وجهة لإعلانات Google Ads.

- الملف الرئيسي: `index.html`
- الشعارات: `assets/` (مأخوذة من ملفات نظام الهوية كما هي)

## تفعيل تتبع التحويلات
1. في رأس `index.html` احذف علامتي التعليق حول وسم gtag وضع معرّف الحساب بدل `AW-XXXXXXXXXX`.
2. في أسفل الصفحة ضع تسميات التحويل في `PV_ADS` (واتساب، اتصال، الاتجاهات).
كل زر يحمل `data-conv` ويرسل حدثاً إلى `dataLayer` أيضاً (`pv_whatsapp_click` و`pv_call_click` و`pv_directions_click`) لمن يستخدم Google Tag Manager.
