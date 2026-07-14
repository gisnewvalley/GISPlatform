# متابعة تنفيذ مشروع GISWorkflow

آخر تحديث: 2026-07-13 بعد تجربة التشغيل

## الحالة الحالية

تمت قراءة الملفات المرفقة:

- وثيقة متطلبات النظام بصيغة Word.
- ملف `SPEC-KIT.md`.
- مجلد `templates/` الذي يحتوي شعار الجهاز والنماذج الرسمية.

في بداية العمل لم تكن أوامر `php` أو `composer` أو `node` أو `npm` ظاهرة في PATH داخل جلسة Codex، لذلك تم بناء ملفات المصدر يدويًا. بعد تجربة التشغيل ووجود `vendor` و`.env` و`composer.lock`، تم العثور على PHP داخل Laragon في المسار:

`C:\laragon\bin\php\php-8.3.30-Win32-vs16-x64\php.exe`

## ما تم تنفيذه

- إنشاء ملف المتابعة هذا داخل المشروع.
- تجهيز هيكل مجلدات Laravel الأساسي.
- إضافة ملفات إعداد المشروع: `composer.json`, `.env.example`, `artisan`, `bootstrap/app.php`.
- إضافة إعدادات Laravel الأساسية: التطبيق، قاعدة البيانات، التخزين، الصلاحيات.
- إضافة Migrations للجداول المطلوبة في SpecKit، بما يشمل:
  - `users`
  - `centers`
  - `service_types`
  - `client_files`
  - `client_file_attachments`
  - `payment_permits`
  - `payment_receipts`
  - `field_survey_coordinates`
  - `field_survey_data`
  - `technical_processing`
  - `plot_boundaries`
  - `certificates`
  - `certificate_deliveries`
  - `notifications`
  - `audit_logs`
  - `file_status_history`
  - `system_settings`
  - جداول Spatie Permission الأساسية.
- إضافة Seeders للأدوار والصلاحيات والمستخدم الأولي والإعدادات والمراكز وأنواع الخدمة التجريبية.
- إضافة Models الأساسية.
- إضافة خدمة `WorkflowEngine` كبداية مركزية لقواعد الانتقال بين الحالات.
- إضافة Middleware لتفعيل المستخدم، مهلة الجلسة، وفحص الدور.
- إضافة Controllers وRoutes أولية لمسارات العمل الرئيسية.
- إضافة واجهات Blade عربية RTL أساسية لتسجيل الدخول، لوحة التحكم، ملفات العملاء، إذن الدفع، المعاينة الميدانية، المعالجة الفنية، الاعتماد، والإعدادات.
- إضافة قوالب PDF أولية لإذن الدفع والمستند النهائي مع استخدام صور القوالب من `templates/`.
- نسخ صور القوالب إلى `public/templates/` حتى يمكن استخدامها داخل الواجهة وقوالب الطباعة.
- إضافة `public/index.php`, `bootstrap/providers.php`, إعدادات session/cache/queue/logging، وملفات التخزين اللازمة.
- تشغيل فحوص Laravel الأساسية باستخدام PHP الموجود في Laragon:
  - `php artisan about` يعمل.
  - `php artisan route:list` يعرض 35 route.
  - `php artisan migrate:status` يؤكد تشغيل كل migrations.
  - `php artisan storage:link` تم تنفيذه.
  - `php artisan view:clear`, `route:clear`, `config:clear` تمت بنجاح.
- إضافة `phpunit.xml.dist` واختبارين أوليين:
  - `tests/Unit/ProjectStructureTest.php`
  - `tests/Feature/LoginPageTest.php`
- تشغيل `php artisan test` ونجاح 2 اختبار / 8 assertions.

## الخطوة الحالية غير المكتملة

المرحلة 0 أصبحت قابلة للتشغيل جزئيًا بعد التثبيت، وتم حسم قرار إصدار Laravel:

- ملف `composer.json` الحالي يحتوي `laravel/framework` بالقيمة `^12.0`، والتطبيق يعمل فعليًا على Laravel `12.63.0`.
- تم تحديث `SPEC-KIT.md` لاعتماد Laravel `12.63.0` بدل Laravel 11 بناءً على قرار صاحب المشروع.
- لم يتم تشغيل Laravel Breeze فعليًا؛ يوجد تسجيل دخول يدوي مبني داخل المشروع ويعمل على مستوى route/view، لكن يجب اختباره بحساب فعلي بعد seed.

آخر نقطة عمل: تم التحقق من bootstrapping وroutes وmigrations والاختبارات الأولية. الخطوة التالية الأفضل هي اختبار تسجيل الدخول فعليًا، ثم إكمال مرحلة ملفات العملاء والمرفقات حسب SpecKit.

## الخطوات التالية عند توفر PHP/Composer

1. الاستمرار على Laravel `12.63.0` وعدم الرجوع إلى Laravel 11.
2. من جذر المشروع يمكن تشغيل:

```bash
php artisan migrate --seed
php artisan storage:link
```

3. تثبيت الواجهة والحزم الأمامية عند الحاجة:

```bash
npm install
npm run build
```

4. إعداد قاعدة بيانات MySQL/MariaDB في `.env`.
5. اختبار الدخول بالمستخدم الأولي:

- اسم الدخول: `admin`
- كلمة المرور: `password`

6. اختبار الدخول بالمستخدمين التجريبيين، ثم إضافة اختبارات Feature لكل دور.
7. استكمال تطبيق Laravel Breeze فعليًا أو توثيق الاكتفاء بتسجيل الدخول اليدوي الحالي.

## المهام المتبقية حسب SpecKit

- استكمال المرحلة 0 بعد توفر الأدوات.
- اختبار المرحلة 1: الصلاحيات والأدوار ورفض الوصول.
- استكمال المرحلة 2: رفع المرفقات مع التحقق الكامل ومعاينة داخل Modal.
- استكمال المرحلة 3: دورة إذن الدفع كاملة وتوليد PDF حقيقي عبر DomPDF.
- استكمال المرحلة 4: نماذج المعاينة الميدانية بتجربة هاتف محسنة.
- استكمال المرحلة 5: المعالجة الفنية والمعاينة الحية الدقيقة للقالب.
- استكمال المرحلة 6: الاعتماد المتسلسل وتجميد المستند النهائي.
- استكمال المرحلة 7: مركز الإشعارات وPolling.
- استكمال المرحلة 8: لوحة التحكم والرسوم البيانية.
- استكمال المرحلة 9: Excel Import/Export.
- استكمال المرحلة 10: البحث والفلترة والأرشفة.
- استكمال المرحلة 11: إعدادات الإدارة كاملة.
- استكمال المرحلة 12: النسخ الاحتياطي، الاختبارات، توثيق النشر ودليل المستخدم.
