# تقرير CTO اليومي — RAWAEA ERP
## LVE-2026-11-28-758 — إعادة التحقق الأمني، صلاحيات الأذونات المخزنية، واستمرارية الحالة

**التاريخ:** 2026-11-28 (Africa/Cairo)  
**المستودع المرجعي:** papamohammed77-glitch/rawaie-erp-New / main  
**HEAD قبل التقرير:** 8cc5ad76658ba124cf369de2eb8abef841f1d5da  
**CURRENT_STATE قبل التقرير:** blob 2e6b9a9b14203601c342817b2fcc53d9481ca2ff — 298,919 characters / 2,904 lines  
**الدستور:** blob 3a6b1e220af8509e314e94df76563bbc6f84910d — 19,916 characters / 310 lines  
**المستودع التشغيلي:** papamohammed77-glitch/erp-frontend / main / HEAD 095a344e20cafd768c88353c33ceecbc764a6cc4  
**Supabase:** SMART ERP / fiilmooggumokxanwiyx

---

## 1. نقطة البداية والاستئناف

- آخر حدث مثبت داخل CURRENT_STATE كان LVE-2026-11-27-755، وليس 756 أو 757.
- تقريران أحدث موجودان بالفعل في أرشيف التقارير:
  - Report756، blob 97aeb94a38fd7fa22f70c5ce2d1175e2821e4c95.
  - Report757، blob 54aad64aa4aed6fae4c9554143e1772e0c720a95.
- Report756 وReport757 أُضيفا إلى main، لكن CURRENT_STATE لم يُحدّث بعدهما. Report757 يذكر أن الحالة ستُثبت، لكن ذلك لم يحدث في الملف الحي. هذا **CONFLICT/استمرارية توثيقية**، وليس تعارضًا في قاعدة البيانات.
- استئناف اليوم من LVE755 مع تدقيق مستقل للتقريرين 756/757، ثم إعادة التحقق من GitHub وProduction. لم تُنقل حالة CONFIRMED من تقرير سابق دون إعادة فحص.
- الهدف الحالي: حسم مسار تصعيد الصلاحيات في role_permissions، وإعادة فحص categories، ثم استكمال تدقيق تفويض عمليات Stock Vouchers دون أي كتابة Production.

## 2. CONFIRMED

### 2.1 GitHub التشغيلي

- erp-frontend/main HEAD = 095a344e20cafd768c88353c33ceecbc764a6cc4.
- المقارنة 095a344...main أعادت identical، ahead_by=0، behind_by=0، ولا توجد ملفات متغيرة منذ هذا الأساس.
- Parent: companies/company-1/main.html blob 00456494de918b36fc6792bef302319a9f65605d.
- Core: companies/company-1/core.js blob 2b2211a3f95049042e27a7b2ecbab3640a584942.
- أُعيد جلب 35 ملفًا برمجيًا من شجرة company-1 وفُحصت أنماط role_permissions وStock Voucher endpoints وcategories. هذا فحص نصي للمستهلكين، وليس تدقيقًا وظيفيًا أو Direct-DML census شاملًا لكل أشكال SQL الديناميكية.

### 2.2 Supabase Production

- المشروع ACTIVE_HEALTHY، PostgreSQL 17.6.1.121، المنطقة eu-west-1.
- سجل migrations = 800؛ أحدث نسخة مسجلة 20261119010201.
- Edge Functions = 100.
- جميع جداول public الأساسية التي عُدّت في catalog: 190/190 عليها RLS، ولا يوجد جدول public أساسي بلا RLS. هذا لا يثبت صحة السياسات؛ ظهرت سياستان عامتان مفتوحتان أدناه.
- لم توجد صفوف في public.stock_vouchers وقت الفحص: 0 إجماليًا و0 Draft.

### 2.3 P0 — public.role_permissions

**الحالة: CONFIRMED / OPEN / NOT APPROVED / NOT APPLIED.**

لقطة catalog وACL في 2026-11-28 21:25 UTC تقريبًا:

- RLS=true، FORCE RLS=false.
- السياسة الحالية: Allow all for all، command=ALL، roles={public}، USING=true، WITH CHECK=true.
- anon وauthenticated يملكان فعليًا SELECT/INSERT/UPDATE/DELETE؛ TRUNCATE=false لكل منهما.
- direct ACL يحتوي أيضًا على REFERENCES وTRIGGER وMAINTAIN. service_role يحتفظ بصلاحياته.
- 21 صفًا، 3 role_id مميزة، و3 مستخدمين نشطين مرتبطين بهذه الأدوار. لا يوجد permission_key='*' حاليًا.
- توجد 19 RLS policy تستخدم current_user_has_effective_permission.
- get_my_effective_profile() يقرأ role_permissions ويضم permission_key إلى صلاحيات الدور.
- app_private.current_user_has_effective_permission(text) يعيد true عند وجود '*' أو permission_key المطلوب.
- Core RW_Auth يستهلك get_my_effective_profile؛ وapp.html يستخدمه في إعادة التوجيه.
- get_warehouse_hub_snapshot() يقرأ role_permissions مباشرة للتحقق من warehouse.
- لم يظهر استدعاء مباشر لجدول role_permissions في ملفات التطبيقات الـ35؛ ظهر RPC profile في core.js وapp.html، وذكر role_permissions داخل main.html كسجل تدقيق role_permissions_sync فقط.
- save-role v9 وdelete-role v4 وseed-roles v4 تستخدم service_role؛ delete-role يحذف صفوف role_permissions عبر المسار الإداري. سحب وصول anon/authenticated لا يستهدف service_role ولا هذه المسارات.

**سلسلة الخطر المثبتة بالتحليل، دون استغلال:**
GRANT CRUD + PUBLIC ALL policy تسمح بكتابة مباشرة على role_permissions؛ get_my_effective_profile يدمج هذه الصفوف؛ current_user_has_effective_permission يعامل '*' كصلاحية شاملة؛ Core يستهلك الملف الفعال. لذلك يمكن نظريًا إضافة '*' لدور قائم ورفع صلاحيات أعضائه. لم يُنفذ أي INSERT أو اختبار استغلال.

### 2.4 P0 — public.categories

**الحالة: CONFIRMED / OPEN / Change Set مستقل غير معتمد.**

- RLS=true، FORCE RLS=false.
- السياسة الحالية Allow all for all على PUBLIC، command=ALL، USING=true، WITH CHECK=true.
- anon وauthenticated يملكان SELECT/INSERT/UPDATE/DELETE؛ TRUNCATE=false.
- 5 تصنيفات حالية، و34 صنفًا مرتبطًا بها عبر items.category_id.
- items.category_id FK إلى categories.id مع ON DELETE SET NULL. لذلك حذف التصنيف مباشرة يمكن أن يزيل مرجع التصنيف من 34 صنفًا ويتجاوز منطق إعادة التعيين الموجود في واجهة/Edge Function.
- توجد مراجع FK أخرى من commercial_catalog_rules وpromotion_rules مع ON DELETE RESTRICT.
- المستهلكون المباشرون الذين ظهروا في 35 ملفًا:
  1. main.html
  2. sales/order-taker.html
  3. sales/telesales.html
  4. warehouse/data.html
- main.html وwarehouse/data.html وعمليات إدارة التصنيف تستخدم save-category Edge Function للكتابة؛ save-category v6 يستخدم service_role ويتحقق من جلسة المستخدم والشركة ووجود items/data-entry/* في users.permissions.
- القراءة المباشرة في order-taker/telesales لا تضيف company_id filter في الاستعلام؛ لذلك يجب أن تقوم سياسة SELECT الجديدة بعزل الشركة من auth.uid/profile، لا الاعتماد على فلتر الواجهة.
- الكتابة العامة المباشرة تتجاوز save-category والتحقق من الصنف البديل وإعادة ربط الأصناف. لم يُختبر هذا المسار ولم يُستغل.
- هذا التقرير يرفع التصنيف من P1 التاريخي إلى **P0** وفق تعريف المالك الحالي: صلاحية كتابة عامة على بيانات مرجعية مرتبطة بأصناف فعلية واحتمال فساد روابطها. لا يعني ذلك وجود فساد فعلي؛ لم يُرصد أي تغيير أو أثر اليوم.

### 2.5 Stock Voucher authorization — فجوات P2 جديدة/موسعة

تم فحص Edge Functions والعقود الحالية قراءة فقط:

| Edge Function | Version | verify_jwt | الملاحظة |
|---|---:|---|---|
| create-stock-voucher | 14 | false | يتحقق يدويًا من token عبر auth.getUser؛ false وحدها ليست إثبات تجاوز مصادقة |
| send-stock-voucher | 20 | true | مسار SEND مع RPC مركزي وبوابات صلاحية |
| receive-stock-voucher | 22 | true | مسار RECEIVE مع RPC مركزي وبوابات صلاحية |
| complete-stock-voucher | 4 | true | يحتاج إصلاح تفويض أنواع محددة |
| cancel-stock-voucher | 4 | true | لم يكن ضمن فحص Report757؛ ظهر مسار إضافي |
| send-stock-voucher-runtime-e2e-20260818 | 17 | false | retired؛ يرجع 410 ولا ينفذ عملية |

النتائج:

1. create_manual_stock_voucher_atomic: الـwrapper يستعمل service_role ويثبت المستخدم النشط والشركة، لكنه لا يفرض role gate موحدًا لكل الأنواع. في Transfer وSupplierReturn وDirectReturn قد تكفي branch scope لإنشاء Draft لمستخدم غير مخزني وفق شروط النوع. 19 مستخدمًا نشطًا غير مخزني لديهم branch scope؛ لا يعني ذلك أن كل واحد يستطيع كل نوع أو كل فرع.
2. delete_manual_stock_voucher_atomic: يتحقق من المستخدم والشركة وكون السجل Manual/Draft وعدم وجود inventory movement، لكنه لا يشترط creator ownership أو role محددًا. branch scope هو الحاجز المتبقي، مع مسارات bypass عندما تكون الصلاحيات wildcard أو allowed_branch_ids فارغة/NULL حسب الكود. لا توجد حاليًا أي صفوف stock_vouchers.
3. complete_manual_stock_voucher_atomic: بوابة SupplierReturn موجودة، لكن أنواع Transfer وDirectReturn وDirectSale لا يظهر لها role/branch gate مكافئ في الـwrapper. الـcore يغيّر حالة المستند لهذه الأنواع؛ SupplierReturn وحده يدخل المسار المالي الذي ينشئ supplier ledger/journal/tax effects بعد الشروط.
4. **إضافة لم يذكرها Report757:** cancel-stock-voucher v4 يستدعي cancel_manual_stock_voucher_atomic. الـcore يثبت مستخدمًا نشطًا في الشركة ويقفل السجل ويشترط Draft، لكنه لا يقيّد source='Manual' ولا creator ولا role ولا branch. لذلك المسار أوسع من اسم manual؛ يمكنه من حيث العقد إلغاء أي Draft stock_voucher داخل الشركة إذا عُرف voucher_code. لم تُنفذ أي محاولة.
5. update_manual_stock_voucher_atomic يتحقق من auth.uid ومن أدوار مخزنية/مدير مخازن ونطاق الفروع. create_branch_receipt_request_atomic يفرض مخزني/أمين مخزن مع active_warehouse_role محددًا وصلاحية warehouse ونطاق فرع. هذان المساران يختلفان عن فجوات create/delete/complete/cancel.
6. save-transfer-voucher v4 هو تحويل خزينة وليس Stock Voucher؛ لا يُخلط بالتحويل المخزني.
7. المستهلكون النصيون: main.html يستخدم create/send/receive؛ warehouse/vouchers.html وwarehouse/warehouse.html يستخدمان create/complete/cancel ومسارات الإذن. لم يظهر endpoint النصي نفسه في بقية ملفات company-1 التي فُحصت.
8. لا توجد سجلات stock_vouchers في Production، ولا Edge request لهذه المسارات في نافذة logs التي فُحصت. إذن الفجوة عقدية/مصدرية مؤكدة، لكن الاستغلال والسلوك الفعلي UNVERIFIED.

## 3. UNKNOWN

- لا يوجد إثبات أن Cloudflare Pages يخدم operational HEAD 095a344.
- لا يوجد Browser session متصل؛ Browser connector أعاد أن الوصول يتطلب originating browser context.
- رابط Pages لم يكن متاحًا عبر web fetch، ومحاولة تنزيل artifact لم تنجح. لذلك HTML المنشور وbytes/build lineage وheaders/cache/Service Worker UNVERIFIED.
- لا توجد جلسة مستخدم مصادق عليها لاختبار RLS وDOM وAPI.
- لا يوجد Staging قائم متاح، ولم يُنشأ Staging جديد.
- لا يوجد اختبار event delivery بين مستخدمين/أجهزة، ولا latency/reconnect/duplicate/out-of-order measurement.
- لا توجد رحلة أعمال E2E أو قياسات UX/Responsive/Accessibility/Barcode/Camera/Print اليوم.
- لا يوجد Benchmark حديث موحد اليوم مع SAP/Dynamics/Odoo/ERPNext/Daftra/Manager.io؛ لا ادعاء تفوق أو تكافؤ.
- لا تتوافر أدلة كافية لدرجات المجالات الـ11 الأخرى في مصفوفة النضج.

## 4. CONFLICT

1. CURRENT_STATE آخره LVE755، بينما Report756 وReport757 موجودان في HEAD 8cc5ad. يلزم تثبيت الحالة؛ عولج ذلك بهذا LVE758.
2. Report757 لم يتضمن cancel-stock-voucher/cancel_manual_stock_voucher_atomic في فحص صلاحيات الأذونات المخزنية. المصدر الحي الحالي يثبت وجوده؛ لذلك تغطية تقرير757 لهذا المسار غير مكتملة.
3. Report757 صنف categories كـP1. إعادة التحقق الحالية تثبت CRUD عام و34 صنفًا مرتبطًا وFK ON DELETE SET NULL؛ رُفعت الأولوية إلى P0 وفق تعريف المخاطر الحالي، دون ادعاء وقوع فساد فعلي.
4. branch protection: طلب GitHub API أعاد 403 Resource not accessible by integration؛ لا يمكن تأكيد حالة الحماية. التصنيف UNKNOWN، وليس دليلًا على عدم وجود حماية.

## 5. UNVERIFIED

- لا استغلال لثغرات role_permissions أو categories.
- لا HTTP/RPC call إلى create/delete/complete/cancel stock voucher.
- لا اختبار Auth/RLS على مستخدم غير مخول.
- لا Runtime/E2E أو Deployment parity.
- لا business-data effect ولا rollback test؛ لم تُنفذ كتابة أصلًا.
- لا اختبار أن Trigger functions التي يحذر منها Advisor قابلة للاستدعاء عبر PostgREST؛ هي RETURNS trigger ومربوطة بجدول stock_vouchers، ولا نعد تحذير linter وحده إثبات استغلال.
- لا اختبار تسرب أو brute-force على وظائف المتجر العامة.

## 6. مصفوفة الأدلة

| الطبقة | النتيجة |
|---|---|
| GitHub / Source | CONFIRMED: main HEAD ثابت؛ 35 ملفًا برمجيًا فُحصت نصيًا ضمن أنماط محددة؛ Parent/Core blobs الحالية جُلبت |
| Supabase Production | CONFIRMED: project ACTIVE_HEALTHY؛ catalog/ACL/RLS/RPC/Edge/advisors/logs قرئت read-only |
| Deployed Artifact | UNKNOWN: Pages artifact غير متاح |
| Runtime / E2E | UNVERIFIED: لا browser session ولا authenticated run |
| Business-Data Effects | CONFIRMED: لا كتابة؛ stock_vouchers=0؛ لا QA fixtures أو postings |
| Staging | UNKNOWN/غير متاح؛ لم يُنشأ |

## 7. ما تم فعليًا

- قراءة CURRENT_STATE كاملًا ثم الدستور كاملًا بالترتيب الإلزامي.
- قراءة Reports753–757 ذات الصلة ومراجعة ادعاءاتها مع المصدر الحي.
- إعادة فحص branch/HEAD/compare/tree وblobs.
- جلب Edge sources ذات الصلة وقراءة RPC definitions/ACL/security mode.
- تنفيذ SELECT-only catalog queries على schema/ACL/RLS/policies/constraints/FKs/rows.
- قراءة Security/Performance/Health Advisors و24h log aggregates.
- لم يتم أي DDL/DML/ACL/RLS write أو Edge deployment أو Cloudflare deployment أو business RPC أو إنشاء QA data.

## 8. ما لم يتم ولماذا

- لم يُطبق CS-748-P0-A لغياب موافقة المالك الصريحة على النص المحدد.
- لم يُطبق أي تغيير على categories؛ يحتاج Change Set منفصلًا وموافقة مستقلة.
- لم تُصلح فجوات Stock Voucher؛ تحتاج جردًا نهائيًا للعقود والـconsumers وChange Set وموافقة.
- لم يُختبر Runtime بسبب غياب Browser context وartifact access.
- لم تُختبر أي حركة مخزنية/مالية؛ توجيه المالك الأحدث يمنع committed QA postings أو تغيير أرصدة الأعمال الحقيقية.

## 9. صحة النظام والتطبيقات والتغطية

- Supabase project status = ACTIVE_HEALTHY؛ هذا لا ينفي ثغرات ACL أو timeouts.
- public base tables = 190، كلها RLS enabled. اثنتان فقط ظهرتا في استعلام السياسات العامة المفتوحة: categories وrole_permissions.
- Source coverage اليوم: 35 ملفًا برمجيًا تحت companies/company-1 فُحصت نصيًا للأنماط المحددة؛ لا يعني ذلك فحص 35 تطبيقًا وظيفيًا.
- ملفات consumers المؤكدة: main.html، core.js، app.html، sales/order-taker.html، sales/telesales.html، warehouse/data.html، warehouse/vouchers.html، warehouse/warehouse.html.
- لم يُنفذ فحص UI أو رحلة مستخدم لأي تطبيق اليوم. بقية التطبيقات لم تُفحص وظيفيًا؛ لا إعلان سلامة لها.

## 10. تدقيق التعديلات الأخيرة وموثوقية التقارير

- لا يوجد commit جديد في erp-frontend منذ HEAD 095a344 ضمن المقارنة الحالية.
- Report756: ادعاء role_permissions escalation متطابق مع ACL/policy/profile chain الحالي.
- Report757: معظم لقطة role_permissions وSupabase migration count والـParent/Core paths تطابقت.
- نقص جوهري في Report757: لم يفحص cancel-stock-voucher رغم وجوده Active v4 ومسار RPC مستقل.
- Report757 يقول إن CURRENT_STATE سيُثبت، لكن الملف الحي بقي LVE755؛ لذلك لا يُعتمد ذلك الادعاء دون commit state pin.
- في هذه المراجعة ظهرت قراءة أولية خاطئة لـAdvisors بسبب عدم فك طبقة JSON الداخلية؛ أُعيد جلب الاستجابة الخام وفكها. النتيجة الصحيحة ليست صفرًا: 24 INFO، 1 ERROR، 4 anon WARN، 142 authenticated WARN، وتحذير leaked-password واحد. لم يُسجل الصفر الخاطئ في هذا التقرير كنتيجة نهائية.

## 11. الأخطاء والفجوات والأولوية

| ID | الأولوية | الفجوة | الدليل | الإجراء |
|---|---|---|---|---|
| CS-748-P0-A | P0 | public role_permissions CRUD + PUBLIC ALL | ACL + policy + effective profile chain | اعتماد النص المحدد ثم تغيير الجدول وحده |
| CS-758-P0-B | P0 | public categories CRUD | ACL + policy + 34 linked items + SET NULL FK | Change Set مستقل يحافظ على authenticated SELECT scoped ويجعل الكتابة عبر Edge |
| CS-758-P2-VOUCHER | P2 | create/delete/complete/cancel role/ownership gaps | live RPC/Edge definitions | توحيد server-side authorization/idempotency/branch scope بعد consumer review |
| CS-758-P1-DEFAULT-ACL | P1 | default table ACL broad for postgres/supabase_admin | pg_default_acl | جرد creators والمigrations ثم Change Set مستقل |
| SECDEF-VIEW | P1 review | security definer view | Advisor ERROR؛ current view tenant/permission scoped وanon SELECT=false | مراجعة أعمق دون إسقاط عشوائي |
| SECDEF-ANON | P1 review | 4 anon SECURITY DEFINER warnings | 2 public storefront RPCs + 2 trigger functions | تحقق invocation semantics؛ لا revoke عشوائي |
| SECDEF-AUTH | P1 review | 142 authenticated SECURITY DEFINER warnings | Advisor | تصنيف حسب أثر الدالة وauth/company/role guards |
| DB-TIMEOUT | P2 | 7 PostgREST timeout log records | logs 24h | correlation مع query/trace غير متاح |
| DB-PERF | P2/P3 | 251 unindexed FKs, 66 auth initplan, 119 unused indexes, 18 multiple permissive policies, 8 duplicate indexes | Advisor | قياس قبل أي تعديل |

## 12. الكفاءة التشغيلية والميدانية

لم تُنفذ اليوم أي دورة شراء أو استلام أو تجهيز أو تحميل أو تسليم أو مرتجع أو تحصيل أو تسوية. لذلك:
- التصميم/الكود/النشر/الاختبار/الإثبات الميداني: لا تُرفع أي دورة إلى "مختبرة ميدانيًا".
- مسار Draft stock voucher منفصل عن SEND/RECEIVE في الكود المقروء، لكن صلاحيات بعض إجراءات الحالة غير مكتملة.
- لا بيانات stock_vouchers حالية تسمح بفحص أثر مستند موجود.
- بقية procure-to-pay وorder-to-cash والتوزيع والعهد والتسويات خارج نطاق الاختبار اليوم.

## 13. التخطيط والتنبؤ ومركز القرار

UNKNOWN. لم تُراجع اليوم نماذج demand forecast أو replenishment أو safety stock أو forecast accuracy أو تفسير التوصيات. وجود dashboards أو جداول لا يثبت دقة تنبؤ.

## 14. Benchmark تنافسي

لم يُنفذ اليوم. لا توجد مقارنة وظيفية متكافئة أو مصادر رسمية حديثة لهذا التقرير. يظل المقصود من أي منتج باسم Next غير محسوم؛ لا تتم المقارنة قبل تحديد الناشر والمنتج والإصدار.

## 15. مصفوفة النضج

| المجال | الدرجة | الثقة / الدليل |
|---|---:|---|
| السلامة التقنية والمعمارية | UNKNOWN | لا مراجعة معمارية شاملة اليوم |
| تكامل التطبيقات والبيانات | UNKNOWN | source paths جزئية بلا E2E |
| العمليات التجارية | UNKNOWN | لا دورة أعمال مختبرة |
| الرقابة المالية والمحاسبية | UNKNOWN | لا posting/settlement E2E |
| المخزون وسلاسل الإمداد | UNKNOWN | لا حركة مخزون مختبرة |
| التوزيع والعمل الميداني | UNKNOWN | لا جلسة ميدانية |
| التخطيط والتنبؤ | UNKNOWN | لا قياس forecast |
| التقارير وBI | UNKNOWN | لا تدقيق مؤشرات اليوم |
| الأمان والصلاحيات والتدقيق | 1/5 | P0 public ACL/policy exposure مؤكد في جدولين |
| الأداء والاستقرار والتوسع | UNKNOWN | timeout logs وadvisor lints بلا benchmark |
| تجربة المستخدم والإنتاجية | UNKNOWN | لا DOM/Responsive/Persona testing |
| الجاهزية التشغيلية والتنافسية | UNKNOWN | لا deployment parity أو benchmark |

## 16. خريطة Parent/Core والملفات المنبع

- Parent blob الحالي 00456494...؛ Core blob الحالي 2b2211a3....
- Core RW_Auth يقرأ get_my_effective_profile ويحول النتيجة إلى currentProfile؛ app.html يستخدم RPC نفسه.
- get_warehouse_hub_snapshot هو مسار snapshot لتطبيق warehouse.html، ويقرأ role_permissions داخل SECURITY DEFINER function.
- لا direct role_permissions table consumer ظهر في 35 script files؛ هذا لا يثبت عدم وجود dynamic SQL أو consumers خارج company-1.
- لا تعديل على main.html أو core.js أو التطبيقات التشغيلية.
- لا إثبات اليوم أن كل التطبيقات تشترك في عميل Supabase أو session أو authorization engine واحد.

## 17. مصفوفة المزامنة

- supabase_realtime publication موجودة وتضم 100 جدولًا.
- stock_vouchers ضمن publication؛ categories ليست ضمنها.
- Realtime logs في آخر 24 ساعة: 57 سجلًا، كلها معلوماتية في العينة المجمعة، مع رسائل no active subscriptions / tenant shutdown / replication initialization.
- لا event delivery أو reconnect أو cross-user latency test. لا توصف المزامنة بأنها لحظية مثبتة.
- Core يحتوي RW_Realtime حسب source history، لكن هذا التقرير لم يثبت تسليم حدث إلى واجهة مستخدم حية.

## 18. جاهزية المساعد واستلام الشعلة

**READY WITH LIMITATIONS** للقراءة والتوثيق والتحليل وتجهيز Change Sets.  
**BLOCKED** لأي Production ACL/RLS/DDL/DML أو تعديل Edge/RPC/Parent/Core أو نشر قبل Change Set وموافقة المالك المطلوبة.  
نقطة الاستئناف: CS-748-P0-A، ثم CS-758-P0-B كChange Set مستقل، ثم CS-758-P2-VOUCHER. لا حاجة لإعادة جرد المشروع من الصفر.

## 19. الالتزام بالدستور

- CURRENT_STATE قُرئ كاملًا أولًا، ثم الدستور كاملًا مباشرة.
- الدستور الحالي: main / blob 3a6b1e220af8509e314e94df76563bbc6f84910d.
- طُبقت بوابات §6.2 و§7: لا تغيير مؤثر دون نص محدد واعتماد؛ لا تعديل مباشر على main/core/apps؛ لا Production write أو deployment.
- طُبقت قاعدة عدم الأثر: لا Draft/approval/QA fixture/commit تجريبي ينشئ stock/finance/cash/journal/ledger/custody effect.
- التوجيه الأحدث يمنع committed QA posting أو تغيير أرصدة الأعمال الحقيقية؛ لم يُنفذ أي اختبار أثر.

## 20. المخاطر والاعتماديات وموافقات المالك

1. اعتماد أو رفض صريح لـCS-748-P0-A بالنص المحدد أدناه فقط.
2. CS-758-P0-B الخاص بـcategories مستقل؛ لا تغطيه موافقة CS-748-P0-A.
3. Stock Voucher authorization يحتاج Change Set مستقلًا يشمل create/delete/complete/cancel، ولا يغطيه أي تفويض سابق.
4. Default ACL وSECURITY DEFINER triage وbranch protection مستقلة.
5. لا موافقة صريحة على أي من هذه التغييرات الجديدة مثبتة في المصادر المتاحة.

### CS-748-P0-A — النص المحدد المقترح، غير مطبق

~~~sql
BEGIN;
REVOKE ALL ON TABLE public.role_permissions FROM anon, authenticated;
DROP POLICY IF EXISTS "Allow all for all" ON public.role_permissions;
COMMIT;
~~~

النطاق: public.role_permissions فقط. لا تعديل للصفوف أو users أو roles أو service_role أو RPCs أو categories أو default ACL أو Parent/Core أو Edge.

قبول التغيير بعد موافقة المالك والتطبيق:
- anon/authenticated effective SELECT/INSERT/UPDATE/DELETE/REFERENCES/TRIGGER/MAINTAIN/TRUNCATE = false.
- اختفاء Allow all for all.
- service_role privileges محفوظة.
- استمرار EXECUTE للمصادقين على get_my_effective_profile وget_warehouse_hub_snapshot.
- قراءة profile في جلسة مصادق عليها، دون تعديل rows.
- بقاء عدد الصفوف 21 وdistinct role_id=3.
- عدم وجود أي أثر مخزني/مالي أو تغيير بيانات أعمال.
- لا rollback يعيد الوصول العام المفتوح؛ أي تراجع بديل يحتاج Change Set وموافقة.

### CS-758-P0-B — تصور مستقل غير معتمد

المبدأ المقترح بعد اكتمال مراجعة المستهلكين: سحب كل صلاحيات anon، وسحب INSERT/UPDATE/DELETE من authenticated، والإبقاء على SELECT للمصادقين فقط بسياسة company-scoped تستند إلى get_my_effective_profile، مع بقاء كتابة Edge save-category عبر service_role. هذا ليس أمر تنفيذ ولا موافقة، ويجب تثبيت نص SQL النهائي واختبار سياسة القراءة قبل عرضه للاعتماد.

## 21. الخطوة التالية الواحدة ذات الأولوية

الحصول على موافقة أو رفض صريح من المالك للنص المحدد CS-748-P0-A أعلاه. بعد الموافقة فقط: تطبيق الجدول الواحد ثم التحقق من ACL/policy/profile دون لمس rows أو users/roles أو categories أو default ACL. تظل CS-758-P0-B مستقلة ولا تُضم تلقائيًا.

## 22. سجل تغطية مختصر

| النطاق | الحالة اليوم |
|---|---|
| CURRENT_STATE والدستور | قُرئا كاملين |
| Reports753–757 | قُرئت السلسلة ذات الصلة |
| GitHub operational branch/HEAD/compare | CONFIRMED |
| Parent/Core blobs | جُلبت النسخ الحالية |
| company-1 script files | 35 ملفًا — بحث نصي محدد |
| role_permissions ACL/RLS/functions | CONFIRMED read-only |
| categories ACL/RLS/consumers/FKs | CONFIRMED read-only |
| Stock Voucher Edge/RPC paths | تعريفات مختارة قُرئت؛ لا runtime |
| all 100 Edge sources | لم تُفحص كلها |
| all 190 tables/policies | counts and targeted lints; not full per-table review |
| Deployment / Browser / Runtime | UNVERIFIED |
| UX / Persona journeys | لم تُفحص |
| Business E2E / posting | لم يُنفذ |
| Benchmark | لم يُنفذ |
| Staging | غير متاح؛ لم يُنشأ |

---

**الحكم النهائي:** READY WITH LIMITATIONS لأعمال القراءة والتوثيق. BLOCKED للتغييرات الأمنية والتشغيلية التي تتطلب موافقة. تم تأكيد مسار P0 في role_permissions، وإعادة تصنيف categories إلى P0 بسبب CRUD العام على بيانات مرجعية مرتبطة بـ34 صنفًا، واكتشاف مسار cancel إضافي لم يشمله Report757. لا يوجد أي تغيير في كود التشغيل أو Production، ولا أي أثر أعمال جديد.
