# Report764 — مراجعة CTO اليومية لـRAWAEA ERP: إعادة تحقق P0 للصلاحيات ومراجعة Security Definer

**التاريخ والوقت:** 2026-12-08 21:37 Africa/Cairo  
**Checkpoint:** LVE-2026-12-08-764  
**الحكم:** READY WITH LIMITATIONS للقراءة والتحليل والتوثيق فقط؛ BLOCKED لأي تغيير تشغيلي أو Production write أو نشر يتطلب موافقة محددة.

## 1. نقطة البداية والاستئناف

- جُلب `CURRENT_STATE.md` أولًا من `papamohammed77-glitch/rawaie-erp-New/main`؛ SHA قبل هذا التحديث: `c0425eeabc24260651ccfc8e7360ff018b655c1c`. آخر حدث مثبت في النسخة هو LVE-2026-12-04-763.
- قُرئ بعده مباشرة `doc/Draft/Reprots/الدستور التشغيلي الدائم.md` كاملًا من `main`؛ SHA `3a6b1e220af8509e314e94df76563bbc6f84910d`. شمل §6.1–§6.4 وبوابات §6.2 و§7 و§8–§14.
- استُعيد Report763 كاملًا، وطوبقت ادعاءاته الأساسية بالمصادر الحية؛ لا يُعامل التقرير السابق كدليل حالي مستقل.
- آخر operational HEAD: `erp-frontend/main` = `095a344e20cafd768c88353c33ceecbc764a6cc4`. المقارنة من `b48e384319436e22a2464b6d3749c3e0069f7b14` إلى `main`: commit واحد، ملف واحد فقط `companies/company-2/Counting/CURRENT_STATE.md`، +70/-0. لا تغيير في `company-1` ضمن هذه المقارنة. CountFlow مستقل وخارج نطاق RAWAEA.
- أعيد جلب Parent `companies/company-1/main.html` كاملًا (1,935,680 character)؛ blob SHA `00456494de918b36fc6792bef302319a9f65605d`. وأعيد جلب Core `companies/company-1/core.js` كاملًا (53,676 character)؛ blob SHA `2b2211a3f95049042e27a7b2ecbab3640a584942`. تطابقا مع LVE-763. هذا يثبت هوية المصدرين، وليس تدقيقًا سطريًا لكل منطق التطبيق.
- Governance repo آخر commit قبل هذا التقرير: `23403973c6864c6310176d0afde46b6554e2de17`، الذي ثبّت LVE-763 في CURRENT_STATE.

## 2. CONFIRMED

### GitHub / Source
- HEAD التشغيلي `095a344e20cafd768c88353c33ceecbc764a6cc4`؛ لا تعديل جديد في RAWAEA company-1 منذ checkpoint المقارن.
- مسار Core الفعلي `companies/company-1/core.js`، وParent `companies/company-1/main.html`.
- آخر commit تشغيلي الموصوف أعلاه هو تحديث توثيق CountFlow داخل company-2؛ لا يجوز دمج CountFlow في RAWAEA.

### Supabase SMART ERP — قراءة مباشرة
- Project `fiilmooggumokxanwiyx`، الاسم SMART ERP، المنطقة `eu-west-1`، الحالة `ACTIVE_HEALTHY`، PostgreSQL `17.6.1.121`.
- migrations=800، وآخر migration `20261119010201` (`quick_market_supplier_credit_receiving_trigger_guard`).
- public base tables=190؛ RLS enabled=190/190؛ FORCE RLS=11.
- Realtime publication الحالي = 100 جدول وفق `pg_publication_tables`. هذا يعيد تأكيد قياس LVE-763، ولا يحل تعارض 165 في Report762 بتاريخ 2026-12-02 مقابل 100 في 2026-12-04/اليوم.
- `public.role_permissions`: policy `Allow all for all`، command ALL، roles PUBLIC، USING=true وWITH CHECK=true. امتيازات anon وauthenticated المباشرة تشمل SELECT/INSERT/UPDATE/DELETE، إضافة REFERENCES/TRIGGER. الصفوف=21 وفق لقطة الجداول. النتيجة تثبت سطح كتابة واسعًا، لكنها لا تثبت وحدها استغلالًا أو هوية مهاجم أو وقوع تعديل غير مصرح.
- `public.categories`: السياسة العامة نفسها ALL/true، وanon/authenticated يملكان SELECT/INSERT/UPDATE/DELETE وREFERENCES/TRIGGER. الصفوف=5. لم يُنفذ أي DML أو حذف أو تغيير ACL/RLS.
- Security Advisor الحالي أعاد finding واحدًا Critical: `security_definer_view` على `public.v_finance_employee_directory`.
- تعريف العرض الحالي يحدد الشركة عبر `app_private.current_user_company_id()` ويشترط صلاحية finance أو finance_manager أو hr أو تطابق `auth_id = auth.uid()`. مالك العرض `postgres`، وخياراته `security_barrier=true` فقط؛ لا يظهر `security_invoker=true`. امتياز SELECT ممنوح لـauthenticated، ولا يظهر anon ضمن grants للعرض. هذه خصائص تنفيذية مهمة: security_barrier لا يحوّل العرض إلى security-invoker. لا يوجد في هذه الجولة اختبار استغلال أو cross-tenant، لذلك **قابلية التسريب الفعلية UNKNOWN**، لكن finding الأمني حقيقي ويحتاج مراجعة عاجلة للـcallers وRLS/grants والـhelper functions قبل أي تعديل.
- `users` underlying table لديها grants مباشرة لـanon/authenticated تشمل CRUD/REFERENCES/TRIGGER؛ لا يجوز استنتاج أن العرض آمن أو مستغل من هذه المعلومة وحدها، ويجب فحص RLS الفعلي وسياق الدوال قبل الحكم.
- Edge Functions=100 ACTIVE. إصدارات مرتبطة بالنطاق: `save-role v9`, `save-category v6`, `create-stock-voucher v14`, `send-stock-voucher v20`, `receive-stock-voucher v22`, `complete-stock-voucher v4`, `cancel-stock-voucher v4`. لم تُستدعَ أو تُنشر أي Function.
- Logs في نافذة 2026-12-07 19:37Z إلى 2026-12-08 19:37Z: 14 سجل postgres فقط، أحدثها 19:26:05Z. العينة لا تشمل دليلًا كافيًا على Edge/Realtime/HTTP request paths ولا تثبت الصحة أو غياب الأخطاء.

## 3. UNKNOWN

- هل تم استغلال صلاحيات الكتابة المفتوحة في `role_permissions` أو `categories`، ومن قام بأي تغيير تاريخي؛ لم يُنفذ forensic audit كامل للـaudit_log ولا ربط لكل تغييرات الصلاحيات.
- هل `v_finance_employee_directory` يكشف بيانات خارج نطاق المستخدم في مسار فعلي؛ لم تُفحص جميع callers ولا RLS policies على users ولا تعريفات/grants كل helper functions ولا authenticated negative tests.
- تفسير فرق publication count (165 مقابل 100)؛ لا توجد قائمتا table names مؤرختان للمقارنة في هذه الجولة.
- Cloudflare artifact bytes/build lineage وService Worker/cache parity.
- Browser Runtime وDOM/Network/Console وauthenticated E2E وcross-device Realtime event delivery/reconnect/latency.
- التغطية الكاملة لتطبيقات company-1، وتجارب UX/Responsive/Accessibility الميدانية.
- دقة التنبؤات، نضج BI، وBenchmark وظيفي حديث قابل للمقارنة.

## 4. CONFLICT

- **Realtime publication count:** Report762 (2026-12-02) سجل 165، بينما Report763 وقراءة catalog الحالية تسجل 100. القياس الحالي 100 متكرر؛ سبب الاختلاف لم يُحسم. لا نستنتج حذف 65 جدولًا ولا نغيّر publication قبل استخراج القائمة التاريخية ومقارنتها بالمigrations والـconsumers.

## 5. UNVERIFIED

- لم يُجر اختبار دخول أو استغلال أو DML على role_permissions/categories.
- لم يُنفذ authenticated cross-tenant test للعرض الأمني.
- لم تُجر أي كتابة أو DDL/DML/ACL/RLS أو business RPC أو Edge deploy أو Cloudflare deploy.
- لم يُنفذ Browser E2E أو business effect test أو QA fixture.
- لم يُثبت نشر HEAD التشغيلي الحالي على Cloudflare أو تطابق bytes.
- لم يُنفذ Benchmark أو UX field study أو forecasting validation.

## 6. مصفوفة الطبقات

| الطبقة | النتيجة | الدليل والحد |
|---|---|---|
| GitHub Source | CONFIRMED ضمن النطاق | HEAD 095a344؛ diff واحد خارج company-1؛ Parent/Core blobs ثابتة |
| Supabase Production | CONFIRMED ضمن الاستعلامات | SMART ERP healthy؛ 190/190 RLS؛ 11 FORCE؛ 800 migrations؛ ACL/policies وview catalog |
| Deployed Artifact | UNKNOWN | لم تُجلب bytes أو build lineage |
| Runtime / E2E | UNVERIFIED | لا جلسة مصادق عليها ولا Browser E2E |
| Business-data effects | لا أثر جديد | لا DML/RPC أعمال ولا ترحيل |
| Staging | لم يستخدم | لا مشروع/فرع بديل جديد |

## 7. ما تم فعليًا

1. قراءة CURRENT_STATE ثم الدستور كاملًا بالترتيب الإلزامي.
2. استعادة Report763 ومقارنة ادعاءاته الأساسية بالمصدر الحالي.
3. مقارنة operational commits منذ `b48e384` وإعادة جلب Parent/Core.
4. استعلام Supabase read-only عن project status، الجداول، migrations، RLS/FORCE RLS، publication count، policies، grants، view definition/owner/options/grants، Edge inventory، Security Advisor، Logs.
5. حفظ نتيجة الفحص دون أي تغيير على بيانات الأعمال أو الكود التشغيلي.

## 8. ما لم يتم ولماذا

- لم يُطبق CS-748-P0-A على `role_permissions`: موافقة المالك المحددة على Change Set لم تظهر في مصادر هذا التشغيل، وبوابة §6.2 تمنع التنفيذ.
- لم يُطبق CS-758-P0-B على `categories`: تغيير منفصل يحتاج impact review للمستهلكين والـFKs وموافقة منفصلة.
- لم يُعدّل `v_finance_employee_directory`: finding جديد/مؤكد يتطلب تدقيق callers وRLS وhelper function semantics وتغييرًا محددًا وموافقة مالك.
- لم تُحل مشكلة Realtime 165/100: يلزم استخراج قوائم مؤرخة لا مجرد عدّ.
- لم تُختبر Cloudflare/Browser: أدوات Artifact parity والجلسة المصادق عليها غير مثبتة في هذا التشغيل.

## 9. نطاق التغطية

| النطاق | فُحص اليوم | لم يفحص |
|---|---|---|
| Git | commits من b48e384 إلى main | جميع الفروع والحماية branch rules |
| Source | blob identity لParent/Core | قراءة وتحليل كل التطبيقات الـ31 وكل المستهلكين |
| Supabase | project، 190 table summary، migrations، ACL/policies للجدولين، view، Edge inventory، advisors، logs | جميع policies/triggers/FKs/RPC bodies و142 SECURITY DEFINER function |
| Runtime | logs summary فقط | Browser، DOM، Network، authenticated flows |
| Business | no-write boundary | جميع رحلات الشراء/البيع/المخزون/التسوية |
| UX/BI/Benchmark | لم ينفذ | field study وقياسات الأداء والتنبؤ ومقارنة المنافسين |

## 10. تدقيق موثوقية Report763

- **مطابق حاليًا:** HEAD التشغيلي 095a344، Parent/Core blobs، SMART ERP ACTIVE_HEALTHY، 800 migrations وآخرها 20261119010201، 190/190 RLS، 11 FORCE، publication=100، ووجود policy/grants المفتوحة على role_permissions/categories.
- **توسيع مثبت اليوم:** finding SECURITY DEFINER على view لم يكتفِ بوجود Advisor؛ فُحصت owner/options/definition/grants. هذا يثبت أن view لا يعلن security_invoker وأنه مملوك postgres، لكنه لا يثبت وحده data leak.
- **قديم/غير محسوم:** publication=165 في Report762 ما زال CONFLICT مع 100 الحالي.
- **نطاق Report763:** لم يدّعِ فحص كل التطبيقات أو كل functions، وظل Runtime/E2E UNKNOWN؛ لم يظهر تناقض جديد في هذه الحدود.
- لا توجد أدلة تسمح بإعلان أي P0 مغلق.

## 11. الفجوات وترتيب الأولوية

| الأولوية | الفجوة | المالك/الإجراء | اختبار/شرط الإغلاق |
|---|---|---|---|
| P0 | `role_permissions` public ALL + anon/authenticated direct DML | المالك يوافق/يرفض CS-748-P0-A المحدد؛ لا تعديل قبل الموافقة | catalog ACL/policy بعد التنفيذ + تحقق صلاحيات profile بأمان، دون تغيير rows |
| P0 | `categories` public ALL + direct DML | Change Set مستقل CS-758-P0-B بعد حصر consumers/FK | cross-company denial + حفظ روابط items + catalog parity |
| P1 | `v_finance_employee_directory` SECURITY DEFINER view | تدقيق كل callers وRLS/grants/helper semantics ثم Change Set محدد | authenticated positive/negative + cross-tenant denial مع عدم تسريب بيانات |
| P1 | publication 165/100 | استخراج list snapshots ومقارنتها بالمigrations/consumers | تفسير كل فرق table-by-table |
| P1 | permission-source divergence الموثق تاريخيًا | مطابقة users.permissions/roles.permissions/role_permissions وsave-role v9 | مصدر صلاحية واحد مقصود ومختبر، لا مزامنة عشوائية |
| P2 | 142 SECURITY DEFINER functions و4 anon functions | تصنيف bodies/grants/guards حسب المخاطر | مصفوفة function-level، لا REVOKE جماعي |
| P2 | UX/field journeys/BI/forecasting | بناء inventory وقياسات موثقة في دورة لاحقة | بسط/مقام وعينة وعتبة قبول ونتيجة فعلية |

## 12. دورة الأعمال والأثر

المراجعة الحالية أمنية/حوكمية ولا تثبت دورة procure-to-pay أو order-to-cash. لا يوجد أي أثر جديد في المخزون أو الخزينة أو الصندوق أو دفاتر الموردين/العملاء أو journal. تظل سياسة §6.1 و§6.3 ملزمة: Draft/approval لا ينشئ أثرًا، والأثر فقط بعد الواقعة الفعلية عبر المسار المركزي والمستند المعتمد ومنفذ مخول. لم تُستدعَ أي RPC أعمال.

## 13. الرؤية الثلاثية

- **التنافسية المؤسسية:** UNKNOWN؛ لم ينفذ Benchmark حديث.
- **تكامل Parent والتطبيقات:** UNKNOWN على مستوى رحلة المستخدم؛ لا code diff جديد في company-1، لكن ذلك لا يثبت التكامل.
- **Core والمزامنة اللحظية:** Core blob ثابت، لكن لا اختبار event delivery/reconnect/latency؛ الحالة UNVERIFIED.

## 14. مصفوفة نضج المجالات الاثني عشر

كل الدرجات التشغيلية/الميدانية: **UNKNOWN** في هذه الجولة لغياب عينة E2E وقياسات UX/BI/الأداء. لا تُمنح درجة من وجود الجداول أو الواجهات أو Advisor counts.

## 15. الالتزام بالدستور والجاهزية

- الدستور: main، SHA `3a6b1e220af8509e314e94df76563bbc6f84910d`، قُرئ كاملًا.
- التزمنا بـ§6.1 عدم الأثر قبل الواقعة، §6.2 موافقة محددة، §6.3 السياسة المالية/المخزنية، §6.4 ضوابط QA، §7 عدم تعديل Parent/apps مباشرة، §8–§14 التحقق والتوثيق.
- **READY WITH LIMITATIONS** لاستكمال القراءة والتحليل وتجهيز Change Sets فقط.
- **BLOCKED** لأي تغيير في role_permissions/categories/view/RLS/ACL أو Edge/Cloudflare أو Parent/Core حتى Change Set محدد وموافقة المالك.

## 16. الخطوة التالية الواحدة ذات الأولوية

الخطوة التالية: إغلاق قرار المالك على CS-748-P0-A الخاص بـ`public.role_permissions` دون توسيع النطاق. لا يدمج معه categories أو SECURITY DEFINER view أو Realtime/default ACL. بعد الاعتماد فقط، يُطبق التغيير المحدد ويُتحقق من catalog ومن بقاء إدارة الأدوار عبر المسار المركزي. يظل كل تغيير آخر OPEN بمالكه واختباره المستقل.

**لم يُنفذ أي تعديل تشغيلي أو Production write أو نشر في هذه الجولة. لا ادعاء FIXED/CLOSED أو E2E أو READY للمشروع ككل.**
