# Report760 — مراجعة RAWAEA ERP اليومية: بوابة الصلاحيات، مصدر الحقيقة، والمزامنة

**التاريخ:** 2026-11-30 (Africa/Cairo)  
**النطاق:** RAWAEA ERP / companies/company-1 فقط  
**الحالة:** READY WITH LIMITATIONS للقراءة والتوثيق؛ BLOCKED لتغييرات Production والصلاحيات والنشر والاختبارات ذات الأثر  
**Checkpoint السابق:** LVE-2026-11-29-759  
**مبدأ التنفيذ:** قراءة GitHub وSupabase والسجلات فقط؛ لا DDL/DML/ACL/RLS أو RPC أعمال أو Edge/Cloudflare deployment أو QA fixture أو business posting.

---

## 1. نقطة البداية والاستئناف

- جُلب CURRENT_STATE.md كاملًا أولًا من rawaie-erp-New/main: blob SHA 7e7238e294497b80a4d55f9f0aa49ac325f811c6، 309,360 حرفًا / 2,991 سطرًا.
- بعده مباشرة جُلب الدستور التشغيلي الدائم كاملًا: blob SHA 3a6b1e220af8509e314e94df76563bbc6f84910d، 19,916 حرفًا / 310 أسطر.
- آخر حدث مثبت قبل هذا التشغيل: LVE-2026-11-29-759، Report759 commit 8bcc03e5d50bfb6975e3379d18fcd73694fbb66c، blob 8dde517aee27d8ba5a53efaf7fbce47560f94431.
- تمت قراءة Report759 كاملًا، ثم تقارير 758 و757 و756 و755، والرجوع إلى Report753 وReport754 لتتبع أصل CS-748-P0-A وسلسلة إعادة التحقق.
- الهدف التنفيذي القائم لم يتغير: احتواء الكتابة المباشرة إلى public.role_permissions، ثم معالجة categories وdefault ACL كلٌّ في Change Set مستقل، مع بقاء Stock Voucher authorization مراجعة منفصلة.
- لا يوجد اعتماد مالك محدد لـCS-748-P0-A في الأدلة المتاحة. لم تُفسر الصلاحية العامة للمهمة على أنها موافقة على هذا SQL.

## 2. CONFIRMED

### 2.1 GitHub / Source

- المستودع التشغيلي: papamohammed77-glitch/erp-frontend، الفرع main، HEAD 095a344e20cafd768c88353c33ceecbc764a6cc4.
- commit الحالي مؤرخ 2026-11-20 19:50:17Z ورسالة commit: Docs: add LVE-747 CountFlow security and acceptance revalidation. التغيير الوحيد في المقارنة هو companies/company-2/Counting/CURRENT_STATE.md؛ لا يوجد تغيير في companies/company-1.
- مسار CountFlow داخل company-2 لا يدخل في نطاق RAWAEA ERP. المشروع المستقل يظل مستبعدًا من بيانات الروائع ونتائجه ومقاييسه واختباراته.
- مستودع الحالة rawaie-erp-New/main HEAD d2bf6864ef084ce8d30bfad2563c9ccbbc9f9654.
- Branch API أعاد protected=false وprotection.enabled=false وrequired checks enforcement=off لكلا main في المستودعين. Rulesets في المستودعين أعادت []. Combined status على operational HEAD فارغ، وPR-triggered workflow runs المرتبطة به فارغة. هذا يثبت غياب الحماية/الفحوص المطلوبة في بيانات GitHub الحالية، ولا يثبت شيئًا عن نشر Cloudflare.
- الملفات الحالية التي فُحصت ضمن النطاق:
  - companies/company-1/main.html blob 00456494de918b36fc6792bef302319a9f65605d، 1,935,680 حرفًا.
  - companies/company-1/core.js blob 2b2211a3f95049042e27a7b2ecbab3640a584942، 53,676 حرفًا / 1,094 سطرًا.
  - companies/company-1/app.html blob 2e47a68fe83956e27d569e786a08dcee91af2924.
  - warehouse/warehouse.html blob b9c132a6f10db7524cdc9f0767935069371d5562.
  - warehouse/vouchers.html blob f251b6d894a5983cb2344b9c13c584dd9c05142c.
  - sales/order-taker.html blob bd4bd542770c774265d06b8adeee70bf6171026b.
  - sales/telesales.html blob 290a8fdfb6aaaa27cdc1b7c0560f7127efffd647.
  - warehouse/data.html blob 555b90a9a1c872381bf8f40ff6a6d2ab421fee23.
- هذه تغطية ثابتة موجّهة للملفات الثمانية، وليست مراجعة كاملة لكل مستهلك أو Direct-DML census شامل.

### 2.2 Supabase Production

- المشروع SMART ERP، ref fiilmooggumokxanwiyx، الحالة ACTIVE_HEALTHY، PostgreSQL 17.6.1.121.
- Migration ledger = 800؛ آخر migration 20261119010201 (quick_market_supplier_credit_receiving_trigger_guard). لم يظهر migration أحدث.
- عدد public base tables = 190؛ RLS enabled على 190/190؛ FORCE RLS على 11 جدولًا.
- عدد Edge Functions النشطة = 100.

### 2.3 P0 — public.role_permissions

إعادة الفحص الحي أكدت:

| الخاصية | النتيجة |
|---|---|
| RLS / FORCE RLS | true / false |
| Policy | واحدة: Allow all for all |
| Policy role | PUBLIC |
| USING / WITH CHECK | true / true |
| الصفوف | 21 |
| role_id المميز | 3 |
| wildcard rows | 0 |
| direct anon/authenticated | SELECT/INSERT/UPDATE/DELETE/REFERENCES/TRIGGER/MAINTAIN = true |
| anon/authenticated TRUNCATE | false |
| role memberships لـanon/authenticated | لا توجد عضويات |

الـACL المباشر لا يحتوي grantee باسم PUBLIC؛ المنح الصريحة للـanon/authenticated، بينما سياسة RLS نفسها تنطبق على PUBLIC. يجب إبقاء ACL وRLS policy منفصلين في التحليل.

المسار الفعلي للصلاحيات:
- public.get_my_effective_profile() يدمج users.permissions وroles.permissions وrole_permissions.permission_key.
- app_private.current_user_has_effective_permission(text) يعتمد على profile ويعامل * كصلاحية شاملة.
- RW_Auth.checkPermission() في Core يعامل * كصلاحية شاملة للمستخدم الذي لا يملك حالة Owner.
- app.html يستخدم get_my_effective_profile() قبل توجيه المستخدم إلى التطبيق المناسب.

**تأكيد إضافي جديد:** جدول role_permissions ليس مصدرًا ميتًا أو مجرد بقايا غير مستخدمة. القراءة الحية للبيانات أظهرت grants فعالة إضافية:
- دور «أمين مخزن»: roles.permissions فارغة، users.permissions تحتوي warehouse، بينما role_permissions تضيف branches وdash وitems وwarehouse. الإضافات branches/dash/items لا تظهر في المصدرين الآخرين.
- دور «مدير عام»: roles.permissions وusers.permissions متطابقتان، لكن role_permissions تضيف finance وorders وpos وpurchases وwarehouse فوقهما.
- دور «محاسب»: role_permissions تكرر مفاتيح موجودة أصلًا في roles.permissions.
- يوجد 3 أدوار مرتبطة بصفوف role_permissions، ولكل منها مستخدم نشط واحد في اللقطة.

**تعارض عقد الصلاحيات الجديد:** Edge Function save-role v9 يحدّث roles.permissions وusers.permissions وينشرها إلى أعضاء الدور، لكنه لا يكتب أو يحذف أو يزامن role_permissions. لا يوجد trigger على roles أو role_permissions للمزامنة؛ trigger roles الوحيد المرصود هو trg_roles_updated_at. لذلك فإن profile الفعال يقرأ مصدرًا ثالثًا لا يديره مسار تحرير الدور الحالي. نية هذه المنح الإضافية غير محسومة، لكن بقاءها بعد تعديل الدور محتمل ومسنود بعقد المصدر/البيانات. يصنف هذا P1 permission-source divergence منفصلًا عن P0 direct-DML exposure.

### 2.4 P0 — public.categories

- RLS=true وFORCE RLS=false.
- Policy واحدة Allow all for all بدور PUBLIC مع USING/WITH CHECK = true.
- anon وauthenticated لديهما direct SELECT/INSERT/UPDATE/DELETE/REFERENCES/TRIGGER/MAINTAIN؛ TRUNCATE=false.
- عدد السجلات الحالي 5، وعدد items المرتبطة بـcategory_id غير الفارغ 34.
- items.category_id مرتبط بـcategories عبر FK من نوع ON DELETE SET NULL؛ توجد مراجع أخرى من قواعد الكتالوج/العروض بقيود تمنع حذف بعض التصنيفات عند وجود ارتباطات.
- save-category Edge v6 يستخدم service_role، ويتحقق من JWT وربط المستخدم بالشركة والصلاحية قبل الإنشاء/التعديل/الحذف. لكن منح DML المباشر مع PUBLIC ALL يسمح بتجاوز هذا المسار.
- main.html يستعلم عن categories ضمن نطاق الشركة، لكن sales/order-taker.html وsales/telesales.html يحتويان استعلامي categories لا يضيفان company_id filter. مع policy/grants الحاليين، عزل الشركة لا يفرضه RLS لهذه القراءة.
- categories غير موجودة في publication supabase_realtime؛ لا يوجد دليل على تحديث حي لقوائم التصنيفات عند تغييرها.
- لا توجد كتابة أو تجربة anon/authenticated فعلية لإثبات استغلال؛ التعرض هنا ثابت من ACL/RLS وعقد المستهلكين.

### 2.5 Default ACL

- default table ACL للمالك postgres يمنح anon/authenticated مجموعة واسعة تشمل SELECT/INSERT/UPDATE/DELETE/REFERENCES/TRIGGER/MAINTAIN، ولا يتضمن TRUNCATE.
- default table ACL للمالك supabase_admin يمنح المجموعة الواسعة نفسها ويتضمن TRUNCATE.
- لا توجد عضويات role تمنح anon/authenticated هذه الصلاحيات بالوراثة في اللقطة.
- هذا خطر مستقبلي على الجداول التي ينشئها هذان المالكان، وهو Change Set مستقل. لا يعالجه CS-748-P0-A ولا يجب ضمه إليه.

### 2.6 Advisor / View / Logs

- Security Advisor الحالي: 24 RLS-enabled tables without policies (INFO)، 1 SECURITY DEFINER view (CRITICAL في استجابة اليوم؛ كان التقرير السابق يسميه ERROR)، 4 anon SECURITY DEFINER functions (WARN)، 142 authenticated SECURITY DEFINER functions (WARN)، وLeaked Password Protection disabled (WARN).
- Performance Advisor: 251 unindexed FK، 66 auth_rls_initplan، 119 unused indexes، 18 multiple permissive policies، 8 duplicate indexes. Health Advisor لم يعرض finding.
- اختلاف تسمية severity للـview من ERROR إلى CRITICAL لا يغيّر عدد findings؛ هذه ملاحظات Advisor وليست عداد ثغرات مستغلة.
- v_finance_employee_directory مملوكة postgres وsecurity_barrier، anon SELECT=false وauthenticated SELECT=true؛ تعريفها يقيد الشركة الحالية ويشترط finance/finance_manager/hr أو سجل المستخدم نفسه. لم يثبت bypass للـanon؛ runtime multi-company لم يختبر.
- آخر 24 ساعة في logs: 9 سجلات postgres و1 edge في العينة المتاحة. العينة محدودة ولا تكفي لإثبات صحة التشغيل أو غياب أخطاء المستخدمين.

### 2.7 Stock Voucher — P2 source/catalog only

- stock_vouchers حاليًا = 0 rows؛ لا يوجد مستند Draft يمكن اختباره بأمان، ولم يتم استدعاء أي Edge أو RPC.
- الإصدارات المنشورة: create-stock-voucher v14 ACTIVE/verify_jwt=false (يتحقق يدويًا من Bearer/JWT داخل الكود)، send-stock-voucher v20 ACTIVE/true، receive-stock-voucher v22 ACTIVE/true، complete-stock-voucher v4 ACTIVE/true، cancel-stock-voucher v4 ACTIVE/true.
- cancel core يثبت المستخدم النشط والشركة وحالة Draft، لكنه لا يفرض في جسمه role/source/creator/branch scope. complete core يفرض فحصًا صريحًا لصلاحية SupplierReturn؛ لا يعمم ذلك على جميع الأنواع.
- هذه ملاحظات مصدر/كتالوج فقط؛ لا يوجد استدعاء HTTP أو اختبار مصادق عليه أو أثر مخزني/مالي. تبقى P2 منفصلة، ولا تُجرى أي كتابة لتجربتها.

## 3. UNKNOWN

- Cloudflare deployment artifact الفعلي، commit/build lineage، headers/cache، Service Worker artifact، ومقارنة bytes مع GitHub.
- Authenticated Browser E2E، console/network، سلوك الجلسة وRLS على واجهة حية.
- Realtime event delivery وcross-user/cross-device وreconnect وduplicate/out-of-order وlatency.
- عزل شركتين فعليًا في Runtime.
- دورة المورد إلى المخزن إلى الفرع إلى العميل ثم الخزينة/الحسابات كمسار E2E.
- اختبارات أثر الأعمال، عدم الأثر قبل الواقعة، idempotency وrollback في سياق معتمد.
- قياسات UX على الهاتف/اللوحي/سطح المكتب، زمن إنجاز المهمة، الأخطاء، إعادة العمل، واختبارات الموظف الميداني.
- دقة التنبؤ والطلب وإعادة التوريد؛ لا توجد نتائج forecast-versus-actual مقاسة ضمن هذا التشغيل.
- Benchmark رسمي حديث للمنتجات المنافسة لم يُنفذ في هذا التشغيل.

## 4. CONFLICT / CONTRACT DIVERGENCE

1. **Permission source:** get_my_effective_profile يقرأ role_permissions كمصدر صلاحيات ثالث؛ save-role v9 لا يزامن هذا الجدول. هذا تعارض بين عقد القراءة وعقد الكتابة، وليس مجرد تقرير تاريخي.
2. **Realtime adoption:** وجود RW_Realtime مركزي صحيح، لكن Parent يحتوي 13 إنشاء قناة مباشرة، وwarehouse/warehouse.html يحتوي قناة مباشرة أخرى. هذا يثبت أن تبني المحرك المركزي غير مكتمل.
3. **Category tenant scope:** مستهلكا order-taker وtelesales لا يضيفان company_id filter؛ RLS الحالي لا يفرض tenant scope لأن policy PUBLIC ALL/true.
4. **Advisor label:** security-definer view finding واحد؛ تسمية severity تغيرت من ERROR إلى CRITICAL بين استجابتين، دون تغير العدد.
5. **Branch protection:** Report758 سجل UNKNOWN بسبب فشل protection endpoint؛ Report759 ثم API الحالي أعادا protected=false وprotection.enabled=false. القيمة الحالية المباشرة supersedes UNKNOWN التاريخي.

## 5. UNVERIFIED

- لم تُختبر إمكانية الكتابة المباشرة إلى role_permissions أو categories، ولم يُنفذ exploit.
- لم يُختبر profile read في جلسة authenticated بعد أي ACL change؛ لا يوجد change أصلًا.
- لم يُختبر أي voucher create/send/receive/complete/cancel أو أثره.
- لم تُختبر قناة Realtime أو زمن الانعكاس؛ وجود listener/publication لا يثبت التسليم.
- لم تُقارن Edge source bytes بملفات GitHub canonical لكل الوظائف المذكورة.
- لم يُجلب artifact المنشور. Browser connector لا يحتوي tabs في السياق الحالي، وفتح رابط النشر وجلبه لم يوفرا artifact قابلًا للمقارنة.

## 6. مصفوفة التحقق

| الطبقة | النتيجة | دليل اليوم |
|---|---|---|
| GitHub / Source | CONFIRMED | main HEAD وdiff و8 ملفات مصدر محددة |
| Supabase Production | CONFIRMED | project status، 800 migrations، catalog/ACL/RLS/functions/Edge |
| Deployed Artifact | UNKNOWN | لم يتوفر HTML/JS منشور قابل للمقارنة |
| Runtime / Authenticated E2E | UNVERIFIED | لا Browser session أو اختبار حي |
| Business-data effects | CONFIRMED: لم يُنفذ أي أثر | لا DML/RPC/fixture/posting |
| Staging | UNKNOWN | لا بيئة RAWAEA معزولة معتمدة تم استخدامها؛ لم تُنشأ بيئة جديدة |

## 7. ما تم فعليًا

- قراءة CURRENT_STATE والدستور كاملين بالترتيب الإلزامي.
- قراءة تقارير 753–759 ذات الصلة، وتدقيق CS-748-P0-A الأصلي ونصه الكامل.
- إعادة التحقق من GitHub HEAD/diff/branch protection/rulesets/status.
- إعادة التحقق من Supabase project/migrations/tables/RLS/ACL/default ACL/policies/functions/Edge versions/Realtime publication/advisors/logs.
- فحص مصدر Parent/Core/router/warehouse/voucher/category consumers في 8 ملفات محددة.
- مقارنة مقطع اشتراك Voucher بين النسختين المضمنة والمستقلة؛ كتلة الاشتراك الأساسية متقاربة/متطابقة في الجزء المفحوص، بينما يختلف ما حولها. لا يوجد اختبار parity كامل.

## 8. ما لم يتم ولماذا

- لم يطبق CS-748-P0-A أو CS-758-P0-B أو default ACL؛ لا توجد موافقة مالك محددة لكل Change Set.
- لم تعدل main.html أو core.js أو أي تطبيق تشغيلي؛ الدستور يمنع التعديل المباشر.
- لم تنشر Edge Functions أو Cloudflare؛ لا يوجد Change Set معتمد ولا parity test.
- لم تنفذ business E2E أو QA effectful؛ لا يوجد سياق اختبار معزول معتمد، والمهمة تمنع أي حركة دائمة أو تغيير رصيد Production.
- لم يُنشأ Staging جديد؛ هذا ممنوع في التوجيه الحالي.
- لم يُنفذ Benchmark رسمي؛ الأولوية اليوم لبوابة صلاحيات P0، ويظل benchmark OPEN وليس مستنتجًا.

## 9. صحة النظام والتطبيقات ونطاق التغطية

- SMART ERP يعرض ACTIVE_HEALTHY، لكن هذا لا يثبت سلامة التطبيقات أو دورات الأعمال.
- فُحص اليوم 8 ملفات مصدر محددة و9 Edge Functions محددة و190 public base tables على مستوى RLS count، مع استعلامات تفصيلية لجدولين P0 وعدد من الجداول المرتبطة بالمزامنة.
- لم تُفحص جميع التطبيقات أو كل المستهلكين أو كل مسارات المستندات؛ لا يوجد ادعاء تغطية كاملة.
- نطاق التطبيقات اليوم: Parent/router/Core، Warehouse/Vouchers، Category readers. باقي التطبيقات: لم تُفحص اليوم لعدم وجود diff في company-1 أو اعتماد متأثر مثبت، وتحتاج إعادة فحص عند تغير العقود أو ظهور دليل جديد.

## 10. تدقيق التعديلات الأخيرة

- لا يوجد operational company-1 diff منذ HEAD 095a344.
- commit الموجود في erp-frontend يخص CountFlow/company-2 فقط، ولا يدخل في RAWAEA ERP.
- لا توجد migration جديدة بعد 20261119010201.
- لا يوجد deployment evidence يثبت أن HEAD الحالي منشور.
- لا يوجد تغيير Production أو أثر أعمال في هذا التشغيل.

## 11. الأخطاء والفجوات وترتيب الأولوية

| الأولوية | الفجوة | الدليل | الإجراء التالي | حالة الاختبار |
|---|---|---|---|---|
| P0 | role_permissions public write surface | direct ACL + PUBLIC ALL/true + profile consumes table | CS-748-P0-A بعد موافقة محددة | catalog confirmed، exploit not run |
| P0 | categories public CRUD + unscoped readers | ACL/policy + order-taker/telesales queries | CS-758-P0-B مستقل مع RLS tenant design | catalog/source confirmed، runtime untested |
| P1 | permission source divergence | profile reads role_permissions; save-role does not sync it | تصميم مصدر حقيقة واحد أو sync contract؛ لا تعديل الآن | source/data confirmed، intent unknown |
| P1 | broad default ACL | postgres/supabase_admin future table defaults | Change Set مستقل بعد جرد creators/objects | catalog confirmed |
| P1 | main branch unprotected | protected=false, no rulesets, no required checks | سياسة حماية main وchecks بموافقة المالك | API confirmed |
| P1/P2 | Realtime channels bypass central engine | 13 direct channels in main + direct voucher channels | جرد كامل للمستهلكين ثم خطة توحيد مرحلية | source confirmed، delivery unknown |
| P2 | voucher cancel/complete authorization gaps | live function definitions and Edge versions | Change Set منفصل بعد مراجعة كل consumers/roles | source/catalog only |
| P2 | categories missing from Realtime publication | publication membership absent | تضمين/تحديث عبر Change Set بعد مراجعة الحاجة | catalog confirmed |
| P3 | duplicated voucher workbench copies | embedded + standalone source copies | parity inventory and single canonical source decision | source confirmed, full diff not done |

## 12. الكفاءة التشغيلية والميدانية

لا توجد رحلة مستخدم ميدانية مختبرة اليوم. ما ثبت هو وجود Parent/router/Core وWarehouse/Voucher UI ومسارات قراءة وتصنيف، وليس اكتمال رحلة الشراء/الاستلام/التخزين/التجهيز/التسليم/التحصيل. جميع سيناريوهات المورد إلى المخزن والفرع والعميل ثم الخزينة/الحسابات تبقى UNKNOWN حتى اختبار مصادق عليه آمن مع أثر بيانات قابل للتتبع.

## 13. التخطيط والتنبؤ ومركز القرار الذكي

لا توجد بيانات قياس forecast-versus-actual أو دقة تنبؤ أو قياس نفاد/ركود/مخزون أمان ضمن هذا التشغيل. لا تُمنح أي درجة لقدرة تنبؤية بناءً على Dashboard أو وجود حقول فقط.

## 14. المقارنة التنافسية

لم يُنفذ Benchmark رسمي حديث اليوم مع SAP S/4HANA/Business One أو Dynamics 365 أو Odoo أو ERPNext أو Daftra أو Manager.io. لا توجد نتيجة تفوق/تكافؤ. يجب تحديد منتج Next ERP بالناشر والإصدار قبل إدخاله في المقارنة. هذا البند OPEN وليس UNKNOWN بمعنى غياب المنتج؛ لم يتم البحث اليوم.

## 15. مصفوفة النضج

| المجال | درجة اليوم | أساس التقييم | الثقة |
|---|---:|---|---|
| السلامة التقنية والمعمارية | 2/5 | Core/Auth مركزيان جزئيًا مع قنوات مباشرة وتعدد مصادر صلاحيات | متوسطة للمصدر فقط |
| تكامل التطبيقات والبيانات | 2/5 | بعض العقود مشتركة، adoption غير مكتمل، Runtime غير مختبر | متوسطة للمصدر فقط |
| العمليات التجارية | UNKNOWN | لا E2E ميداني | — |
| الرقابة المالية والمحاسبية | UNKNOWN | لا دورة مالية مختبرة اليوم | — |
| المخزون وسلاسل الإمداد | UNKNOWN | لا دورة مخزنية E2E | — |
| التوزيع والعمل الميداني | UNKNOWN | لا اختبار جهاز/سائق/مندوب | — |
| التخطيط والتنبؤ | UNKNOWN | لا قياس دقة | — |
| التقارير وBI | UNKNOWN | لا اختبار صحة مؤشرات | — |
| الأمان والصلاحيات والتدقيق | 2/5 | RLS على 190/190، لكن P0 grants/policies مفتوحة | مرتفعة للكتالوج، منخفضة للـRuntime |
| الأداء والاستقرار والتوسع | UNKNOWN | لا load/performance runtime | — |
| تجربة المستخدم والإنتاجية | UNKNOWN | لا Browser/field test | — |
| الجاهزية التشغيلية والتنافسية | UNKNOWN | لا إثبات تشغيل ميداني أو Benchmark | — |

هذه الدرجات لا تعني أن المنتج ناضج ميدانيًا؛ هي تقدير جزئي للمعمارية/الكتالوج فقط.

## 16. خريطة النظام الأم والقلب المركزي

- app.html صفحة دخول/توجيه مستقلة؛ تنشئ Supabase client خاصًا بها، تستدعي get_my_effective_profile()، ثم توجه حسب isOwner وpermissions وactive_warehouse_role.
- main.html ينشئ window.RW_SUPABASE_CLIENT وwindow.RW_SHARED_SUPABASE، ثم يحمل core.js. في هذا المسار يتشارك Parent وCore العميل نفسه.
- core.js يحتوي RW_Auth وRW_DB وRW_Realtime وRW_EmployeeCustody؛ المسار الحالي المؤكد هو companies/company-1/core.js.
- warehouse/warehouse.html وwarehouse/vouchers.html يحملان Core في مستندات مستقلة؛ كائنات JavaScript لا تعبر document navigation، لذلك يوجد client instance لكل صفحة/مستند، وليس كائن واحد عابرًا للصفحات. هذا وحده ليس عيبًا؛ المعيار هو توحيد bootstrap والهوية والعقود.
- RW_Auth يستعيد الجلسة من Supabase ثم يطلب profile فعّالًا؛ عند فشل profile لا يعتمد Parent على JWT permissions القديمة.
- خريطة كل التطبيقات والمستهلكين والـRPCs/Edge لا تزال جزئية؛ لا يُدعى اكتمال Core census.

## 17. مصفوفة المزامنة

- RW_Realtime في Core يقبل INSERT/UPDATE فقط؛ يرفض DELETE في normalizeTables.
- ينشئ قناة بحسب appId/companyId، ويتحقق من company_id عبر RW_Auth، ويعمل debounce للأحداث، ويعيد reconciliation بعد الاشتراك/إعادة الاتصال، ويشغل reconciliation دوريًا (افتراضيًا 60 ثانية وحد أدنى 15 ثانية).
- لا يوجد قياس latency أو اختبار reconnect أو duplicate/out-of-order أو cross-device اليوم.
- main.html يحتوي 13 إنشاء قناة مباشرة عبر supabase.channel، من بينها sales decision/targets، loyalty، orders، runsheets، purchasing، parent history/unloading، inventory control، customer payments، installments، commissions، HR.
- بعض الاشتراكات المباشرة لا تحدد company_id filter وتعتمد على RLS؛ وبعض الجداول التي يستمع إليها Parent (مثل commission_* وsales_payment_receipts/allocations) لديها سياسات service_role-only في الكتالوج، ولذلك لا يثبت أن authenticated client يتلقى أحداثها.
- warehouse/warehouse.html وwarehouse/vouchers.html يحتويان اشتراكًا مباشرًا على stock_vouchers وstock_voucher_details وstock_branches، خارج RW_Realtime. stock_voucher_details لا يحمل filter في الاشتراك؛ RLS policy الحالية scoped by company، لكن event delivery لم يختبر.
- categories غير منشورة في supabase_realtime.
- النتيجة: وجود محرك مركزي مؤكد؛ استخدامه ليس شاملًا؛ التسليم اللحظي غير مثبت.

## 18. جاهزية المساعد واستلام شعلة التطوير

- نقطة الاستئناف: LVE-2026-11-29-759، والهدف الحالي P0 role_permissions.
- الأدوات المتاحة اليوم: GitHub read/write documentation، Supabase read-only catalog/logs/Edge source، Automations peek. Browser tabs غير متاحة في السياق الحالي.
- الصلاحيات: قراءة Production متاحة؛ لا موافقة محددة لـACL/RLS/DDL أو Edge/Cloudflare أو Parent/Core changes.
- الحكم: READY WITH LIMITATIONS للقراءة والتوثيق؛ BLOCKED لأي تطبيق Change Set أو effectful QA دون الموافقة/السياق الآمن المطلوب.

## 19. الالتزام بالدستور التشغيلي الدائم

- الدستور الحالي قُرئ كاملًا بعد CURRENT_STATE مباشرة، SHA 3a6b1e220af8509e314e94df76563bbc6f84910d.
- لم تُنفذ أي كتابة Production أو تغيير صلاحيات أو نشر أو اختبار ذي أثر.
- CS-748-P0-A يتطلب موافقة مالك صريحة على النص المحدد؛ لا تكفي الموافقة العامة على المهمة.
- CS-758-P0-B وdefault ACL وvoucher authorization تغييرات منفصلة لا يجوز دمجها في موافقة CS-748.
- تعارض حوكمة الاختبار التاريخي بين §6.4 وبين القيود الأحدث في §§19/25.E/25.F لم يُحسم؛ القاعدة الأكثر حماية مطبقة: لا effectful Production QA ولا إنشاء Staging جديد.

## 20. المخاطر والاعتماديات وقرارات المالك

1. اعتماد CS-748-P0-A بالنص المحدد في Report753 §20، دون تعديل النطاق.
2. اعتماد منفصل لاحقًا لـCS-758-P0-B بعد تثبيت سياسة tenant read/write للتصنيفات.
3. قرار تصميمي موثق بشأن كون role_permissions مصدرًا تكميليًا مستقلًا أو جدولًا يجب أن يطابق roles.permissions؛ لا يجوز حذف الصفوف أو تعديلها قبل القرار.
4. اعتماد منفصل لمعالجة default ACL وbranch protection.
5. مراجعة جميع مستهلكي Realtime قبل توحيد القنوات أو تغيير publication/RLS.

## 21. الخطوة التالية الواحدة

**الحصول على موافقة صريحة على CS-748-P0-A فقط** كما ورد في Report753 §20:

~~~sql
BEGIN;
REVOKE ALL ON TABLE public.role_permissions FROM anon, authenticated;
DROP POLICY IF EXISTS "Allow all for all" ON public.role_permissions;
COMMIT;
~~~

نطاقه جدول public.role_permissions فقط. لا يغير الصفوف أو users/roles أو service_role أو profile RPCs أو categories أو default ACL أو Parent/Core/Edge. بعد الموافقة فقط تُطبق العملية وتُراجع privileges/policy/profile grants، مع بقاء authenticated runtime acceptance UNVERIFIED إن لم تتوفر جلسة مصادق عليها. لا rollback بإعادة فتح grants العامة.

## 22. تدقيق موثوقية التقارير وسجل التغطية والإغلاق

- Report759 claims الأساسية عن role_permissions/categories/default ACL/branch protection/Supabase counts أعيد التحقق منها.
- Report758 branch protection UNKNOWN superseded by direct Branch API: protected=false.
- إضافة اليوم لا تنقض قول Report759 إن فحص 35 ملفًا لم يجد direct table consumer في المصدر؛ لكنها توسع الدليل بأن get_my_effective_profile في Production يقرأ role_permissions، وأن save-role لا يزامن الجدول.
- إضافة اليوم: 13 direct Parent channels + voucher channels خارج RW_Realtime، وpermission-source divergence في بيانات الأدوار الحالية.
- لا يوجد تغيير تشغيلي أو business effect. لم تُنشأ QA artifacts. لم يُنفذ test transaction أو exploit.
- التغطية: 8 source files، 9 Edge Functions محددة، 190 base tables RLS count، ACL/policy/function/publication queries محددة؛ لم تُفحص كل التطبيقات أو كل المستهلكين أو كل business journeys.
- لا benchmark حديث، ولا UX/field E2E، ولا authenticated Runtime، ولا Cloudflare artifact parity.
- المهمة اليومية الحالية موجودة ومفعّلة في Africa/Cairo على جدول DAILY؛ لم يُغير الجدول أو نص المهمة في هذا التشغيل.

**الحكم النهائي:** READY WITH LIMITATIONS للقراءة والتوثيق فقط. P0 role_permissions وP0 categories ما زالا OPEN. لا يوجد ادعاء FIXED/CLOSED/READY FOR PRODUCTION.

---
**نهاية Report760**
