# نظام إدارة الديون | Debt Management System

تطبيق ويب عربي للمتاجر الصغيرة لإدارة حسابات العملاء: تسجيل الديون والدفعات، متابعة الأرصدة، وعرض كشوف الحساب والتقارير.

An Arabic-first web app for tracking customer debts, payments, balances, and statements in small shops.

## المزايا

- إدارة العملاء وعرض كشف حساب كل عميل.
- تسجيل الديون والدفعات ومراجعة سجل الحركات.
- لوحة ملخص وتقارير للأرصدة والمعاملات.
- حسابات مستخدمين بأدوار مختلفة وإعدادات خاصة بالمتجر.

## التقنية وهيكل المشروع

| المسار | المحتوى |
| --- | --- |
| [`backend/`](backend/) | واجهة API مبنية بـLaravel 12 وLaravel Sanctum، مع ترحيلات قاعدة البيانات. |
| [`frontend/`](frontend/) | واجهة عربية مبنية بـReact وVite وTailwind CSS. |

## التشغيل محليًا

**المتطلبات:** Git، وPHP ‏8.2 أو أحدث مع تفعيل `pdo_sqlite`، وComposer 2، وNode.js ‏22.13 أو أحدث مع npm.

الخطوات التالية لـPowerShell ومن نسخة جديدة بقاعدة SQLite محلية فارغة. لا تحتاج إلى تحميل قاعدة بيانات جاهزة أو بيانات عملاء.

### 1. تنزيل الكود وتشغيل الـBackend

```powershell
git clone https://github.com/qosaibadani/debt-management-system.git
cd debt-management-system/backend
composer install
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
if (-not (Test-Path database/database.sqlite)) { New-Item -ItemType File database/database.sqlite | Out-Null }
php artisan key:generate
php artisan migrate
php artisan serve --host=localhost --port=8000
```

أمر `key:generate` خاص بالإعداد الأول. اترك هذه الطرفية مفتوحة لتظل واجهة API شغالة على `http://localhost:8000/api`.

### 2. تشغيل الـFrontend

افتح طرفية ثانية **من جذر المستودع**:

```powershell
cd frontend
npm ci
npm run dev -- --host localhost --port 5173 --strictPort
```

### 3. إعداد المتجر والحساب الأول

افتح [صفحة الإعداد](http://localhost:5173/setup) لإنشاء المتجر وحساب المالك الأول. بعد الإعداد، استخدم [صفحة تسجيل الدخول](http://localhost:5173/login). لا يلزم تشغيل `db:seed` لإنشاء حساب المالك.

**لو الواجهة ما اتصلت بالخادم:** تأكد أن الطرفيتين ما زالتا شغالتين. الواجهة تتصل حاليًا بـ`http://localhost:8000/api` من [ملف Axios](frontend/src/api/axios.js)، لذلك استخدم المنفذين المذكورين أعلاه للتجربة المحلية.

## الفحوص

- داخل `backend/`: شغّل `php artisan test`. الاختبارات المرفقة حاليًا أمثلة أولية، وليست تغطية لتدفق الديون والدفعات.
- داخل `frontend/`: شغّل `npm run lint` لفحص الكود و`npm run build` للتحقق من البناء.

للتحقق يدويًا، جرّب إنشاء متجر تجريبي، وإضافة عميل، وتسجيل دين ثم دفعة، وتأكد أن الرصيد في كشف الحساب يتغير حسب الدفعة. استخدم بيانات وهمية أثناء العرض ولا ترفع `.env` أو نسخة من قاعدة البيانات إلى GitHub.
