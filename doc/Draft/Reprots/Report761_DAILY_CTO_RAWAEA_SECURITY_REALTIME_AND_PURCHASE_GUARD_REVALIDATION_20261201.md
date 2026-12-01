# تقرير CTO اليومي — RAWAEA ERP
## LVE-2026-12-01-761 — إعادة تحقق الصلاحيات والمزامنة ومسارات الشراء

**التاريخ:** 2026-12-01 — Africa/Cairo  
**وقت المراجعة:** 21:48 تقريبًا بالتوقيت المحلي؛ آخر رصد Supabase Advisor عند 19:59:59Z  
**النطاق:** قراءة وتحليل فقط. لم تُنفذ كتابة SQL أو DML أو ACL/RLS أو RPC أعمال أو نشر أو اختبار يغيّر بيانات.  
**الحكم العام:** READY WITH LIMITATIONS للأعمال القرائية والتوثيقية فقط؛ BLOCKED لأي تطبيق Change Set إنتاجي أو اختبار ذي أثر قبل الموافقات المحددة.

---

## 1. نقطة البداية والاستئناف

- مستودع الحالة: \`papamohammed77-glitch/rawaie-erp-New\`، الفرع \`main\`.
- \`CURRENT_STATE.md\`: SHA \`3eeed09e5a58b8c2d3a4d095d1698ab1db295077\`، 3038 سطرًا.
- أحدث حدث مثبت هو **LVE-2026-11-30-760** في نهاية الملف، وليس أول قسم ظاهر فيه؛ أول الملف ما زال يبدأ تاريخيًا من LVE-733. لذلك يجب قراءة الملف حتى نهايته وعدم اعتبار أول حدث هو الأحدث.
- Checkpoint المستأنف: \`RAWAEA-P0-ROLE-PERMISSIONS-20261130\`.
- الهدف المفتوح: معالجة تعرض \`public.role_permissions\` للصلاحيات العامة، مع إبقاء تعرض \`public.categories\` وDefault ACL ومخاطر Stock Voucher في Change Sets منفصلة.
- آخر إغلاق موثق: إعادة التحقق القرائي في LVE-760؛ لم يُغلق أي P0 ولم يُطبّق CS-748-P0-A.
- الدستور التشغيلي الدائم: SHA \`3a6b1e220af8509e314e94df76563bbc6f84910d\`، 310 أسطر، قُرئ كاملًا بعد CURRENT_STATE.
- التقارير التي استُعيدت وراجعت صلتها: Report760 وReport759 وReport735 وReport733 وReport732 وReport731. Report760 هو آخر تقرير CTO قبل هذا التشغيل.

**روابط الاستئناف:**
- [CURRENT_STATE.md](https://github.com/papamohammed77-glitch/rawaie-erp-New/blob/main/CURRENT_STATE.md)
- [الدستور التشغيلي الدائم](https://github.com/papamohammed77-glitch/rawaie-erp-New/blob/main/doc/Draft/Reprots/%D8%A7%D9%84%D8%AF%D8%B3%D8%AA%D9%88%D8%B1%20%D8%A7%D9%84%D8%AA%D8%B4%D8%BA%D9%8A%D9%84%D9%8A%20%D8%A7%D9%84%D8%AF%D8%A7%D8%A6%D9%85.md)
- [Report760](https://github.com/papamohammed77-glitch/rawaie-erp-New/blob/main/doc/Draft/Reprots/Report760_DAILY_CTO_RAWAEA_P0_PERMISSION_AND_REALTIME_REVALIDATION_20261130.md)
- [Report759](https://github.com/papamohammed77-glitch/rawaie-erp-New/blob/main/doc/Draft/Reprots/Report759_DAILY_CTO_RAWAEA_SECURITY_GATE_REVALIDATION_20261129.md)

## 2. CONFIRMED — الأدلة الحية

### 2.1 GitHub / Source

- المستودع التشغيلي: \`papamohammed77-glitch/erp-frontend\`، الفرع الافتراضي \`main\`.
- أحدث Commit ظاهر في سجل commits: \`095a344e20cafd768c88353c33ceecbc764a6cc4\`. آخر Commit برمجي معروف في نقطة الاستئناف: \`b48e384319436e22a2464b6d3749c3e0069f7b14\`.
- المقارنة بين b48e و095a تُظهر أن التغيير الأحدث وثائقي في المسار القديم \`companies/company-2/Counting/CURRENT_STATE.md\`؛ لا يظهر تغيير جديد على \`companies/company-1\` منذ نقطة الاستئناف.
- حالة Combined Status على HEAD 095a فارغة، ولم تُرجع أداة PR workflow runs تشغيلًا مرتبطًا بهذا الـCommit. هذا لا يثبت نجاح build أو deployment.
- ملفات RAWAEA التي أعيد جلبها من main:
  - \`companies/company-1/main.html\` — blob \`00456494de918b36fc6792bef302319a9f65605d\`.
  - \`companies/company-1/core.js\` — blob \`2b2211a3f95049042e27a7b2ecbab3640a584942\`.
  - \`companies/company-1/app.html\` — blob \`2e47a68fe83956e27d569e786a08dcee91af2924\`.
  - \`companies/company-1/purchasing/buyer.html\` — blob \`387a26c9ef43818430f88f8af143f785aada188f\`.
  - \`companies/company-1/purchasing/buyer.tailwind.css\` — blob \`da868d771f365088e85384afd009aa7595b6ad8b\`.
  - \`companies/company-1/warehouse/warehouse.html\` — blob \`b9c132a6f10db7524cdc9f0767935069371d5562\`.
  - \`companies/company-1/warehouse/vouchers.html\` — blob \`f251b6d894a5983cb2344b9c13c584dd9c05142c\`.
  - \`companies/company-1/sales/order-taker.html\` — blob \`bd4bd542770c774265d06b8adeee70bf6171026b\`.
  - \`companies/company-1/sales/telesales.html\` — blob \`290a8fdfb6aaaa27cdc1b7c0560f7127efffd647\`.
  - \`companies/company-1/warehouse/data.html\` — blob \`555b90a9a1c872381bf8f40ff6a6d2ab421fee23\`.
- \`core.js\` يصدّر الوحدات: RW_SHARED_SUPABASE وRW_Auth وRW_DB وRW_API وRW_UI وRW_ImageCache وRW_SW وRW_Realtime وRW_EmployeeCustody. ويُحمّل Parent \`main.html\` الملف \`core.js\`.
- لا يُعد وجود هذه الوحدات إثباتًا أن كل التطبيقات تستخدم محركًا مركزيًا واحدًا أو أن جميع المستهلكين موحدون.

### 2.2 Supabase Production

- المشروع: **SMART ERP**، ref \`fiilmooggumokxanwiyx\`، region \`eu-west-1\`، الحالة \`ACTIVE_HEALTHY\`.
- migrations: **800**؛ أحدث ledger version \`20261119010201\`.
- Edge Functions: **100**.
- الإصدارات النشطة ذات الصلة:
  - save-role v9، verify_jwt=true.
  - save-category v6، verify_jwt=true.
  - create-stock-voucher v14، verify_jwt=false مع تحقق Bearer يدوي داخل الكود.
  - send-stock-voucher v20، receive-stock-voucher v22، complete-stock-voucher v4، cancel-stock-voucher v4، وكلها verify_jwt=true.
  - save-purchase-order v44 وreceive-purchase v18، verify_jwt=true.
- عدد public base tables = 190؛ RLS enabled = 190؛ FORCE RLS = 11.
- 19 RLS policies تستخدم \`current_user_has_effective_permission\`.
- 24 جدولًا RLS-enabled بلا policy؛ هذا يترجم إلى default deny في المسارات المباشرة، وليس إثباتًا لخلل بحد ذاته.

### 2.3 P0 — public.role_permissions

تمت إعادة قراءة الكتالوج الحي مباشرة:

- RLS=true، FORCE RLS=false.
- Policy واحدة على دور PUBLIC بصيغة ALL و\`USING (true)\` و\`WITH CHECK (true)\`.
- \`anon\` و\`authenticated\` يملكان فعليًا SELECT/INSERT/UPDATE/DELETE، إضافة إلى REFERENCES/TRIGGER/MAINTAIN؛ TRUNCATE=false.
- الجدول يحوي 21 صفًا تخص 3 role IDs، مع مستخدم نشط واحد في كل دور من هذه الأدوار. لا يوجد حاليًا صف permission_key='*'؛ غياب wildcard الآن لا يغلق مسار التصعيد.
- لا يوجد عمود company_id في role_permissions، ولم يظهر trigger على الجدول.
- \`get_my_effective_profile\` يدمج صلاحيات المستخدم والدور وصفوف role_permissions. كما أن \`current_user_has_effective_permission\` يفسر wildcard '*' كصلاحية شاملة.
- الصفوف الحالية تضيف صلاحيات فعالة لأدوار أمين المخزن والمدير العام مقارنةً بمصفوفات \`roles.permissions\` و\`users.permissions\`؛ مصدر الحقيقة غير موحد.
- save-role Edge v9 يحدّث roles.permissions وusers.permissions وبيانات Auth، لكنه لا يزامن role_permissions. كما أن مصدر Edge save-role غير موجود كملف مطابق في Git main؛ لذلك مصدر النشر غير قابل لإعادة الإنتاج من المستودع وحده.
- النتيجة: **تعرض P0 مؤكد**. لا يوجد exploit test ولا DML؛ الدليل ACL + RLS + مستهلك الصلاحية كافٍ لتأكيد التعرض دون استغلاله.

### 2.4 P0 — public.categories

- RLS=true، FORCE RLS=false.
- Policy واحدة على PUBLIC بصيغة ALL وUSING/WITH CHECK=true.
- anon وauthenticated يملكان SELECT/INSERT/UPDATE/DELETE وREFERENCES/TRIGGER/MAINTAIN؛ TRUNCATE=false.
- عدد الصفوف 5، وعدد الأصناف المرتبطة عبر items.category_id هو 34. جميع صفوف الفئات الحالية تنتمي إلى شركة واحدة؛ لم يُرصد تسرب صفوف فعلي بين شركتين في البيانات الحالية، لكن سياسة الجدول لا تفرض نطاق الشركة.
- لا يوجد trigger على categories.
- FK من items.category_id إلى categories.id يستخدم ON DELETE SET NULL؛ الحذف المباشر يتجاوز منطق Edge وقد يترك النص المنسوخ في items.category غير متزامن مع المرجع.
- sales/order-taker.html وsales/telesales.html يقرآن categories دون company_id filter. main.html وwarehouse/data.html يطبقان نطاق الشركة.
- save-category Edge v6 يطبق تحقق JWT/company/permission، لكنه غير موجود كملف مطابق في Git main؛ كما أن direct table DML يتجاوز هذا المسار.
- categories غير موجودة في publication supabase_realtime؛ تحديث الفئة لا يملك مسار Postgres Changes مثبتًا.
- النتيجة: **تعرض P0 مؤكد**، وخلل نطاق قراءة محتمل عند تعدد الشركات؛ لم يُرصد cross-company row فعليًا اليوم.

### 2.5 Default ACL

تحليل aclexplode للـdefault ACLs في public:

- إعدادات postgres الافتراضية تمنح anon/authenticated صلاحيات الجدول العامة المذكورة أعلاه، لكن لا تمنحهما TRUNCATE؛ TRUNCATE موجود لـservice_role.
- إعدادات supabase_admin الافتراضية تمنح anon/authenticated أيضًا TRUNCATE على الجداول المستقبلية التي ينشئها هذا الدور.
- هذه فجوة P1 مستقبلية في إنشاء الجداول، منفصلة عن إصلاح role_permissions وcategories. لم يتم إنشاء جدول اختبار أو تغيير default ACL.

### 2.6 Security / Performance Advisors

آخر رصد مباشر: 2026-12-01 19:59:59Z.

- Security:
  - 24 RLS enabled/no policy — INFO.
  - 1 SECURITY DEFINER view — ERROR.
  - 4 anon-executable SECURITY DEFINER functions — WARN.
  - 142 authenticated-executable SECURITY DEFINER functions — WARN.
  - leaked password protection — WARN.
- Performance:
  - 251 unindexed foreign keys — INFO.
  - 66 auth_rls_initplan — WARN.
  - 119 unused indexes — INFO.
  - 18 multiple permissive policies — WARN.
  - 8 duplicate indexes — WARN.
- Health Advisor لم يرجع finding.
- SECURITY DEFINER view هو \`v_finance_employee_directory\`: owner postgres، security_invoker=false، لكن anon SELECT=false؛ تعريفه يقيّد الصفوف بالشركة وصلاحية finance/finance_manager/hr أو سجل المستخدم نفسه. لا يوجد bypass مثبت.
- تحذيرات anon الأربعة تشمل دالتي storefront عامتين ودالتي trigger. trigger functions لا تُستدعى كـRPC عاديًا؛ لم يُنفذ اختبار استغلال. تحذيرات 142 دالة authenticated ليست 142 ثغرة مثبتة.


### 2.7 سجلات التشغيل — نافذة 24 ساعة

- النافذة: 2026-11-30T19:48:19Z إلى 2026-12-01T19:48:19Z.
- إجمالي السجلات: 145؛ edge_logs=68، postgres_logs=22، realtime_logs=21، pgbouncer_logs=10، auth_logs=7، function_logs=6، postgrest_logs=4، function_edge_logs=4، auth_audit_logs=2، storage_logs=1.
- لم تظهر رسائل Edge error/failed/timeout في مرشح الأخطاء المستخدم.
- ظهرت 4 رسائل PostgREST من timeout manager، ورسالتا pgbouncer idle timeout، ورسالة Realtime connection initialization/disconnected تحتوي query_timeout؛ لا تتضمن السجلات request-path correlation كافيًا لتحديد عملية تطبيقية أو سبب جذري.
- أحدث سجل في النافذة كان 2026-12-01T12:19:09Z؛ عدم وجود سجلات بعده لا يثبت عدم النشاط أو سلامة Runtime.

## 3. CONFIRMED — Realtime والتكامل

- \`RW_Realtime\` في core.js يستخدم company context، ويطبّق debounce وreconciliation دوريًا: الافتراضي 60 ثانية والحد الأدنى 15 ثانية.
- محرك Core يقبل INSERT وUPDATE؛ لا يظهر دعم DELETE ضمن normalizeTables.
- main.html يحتوي 13 إنشاء channel مباشرًا خارج RW_Realtime. كما يوجد channel مباشر في warehouse/warehouse.html وآخر في warehouse/vouchers.html، بالإضافة إلى قناة Core المركزية.
- عدد جداول publication supabase_realtime = 100.
- توجد اشتراكات لا يمكن اعتبارها قابلة للتسليم إلى مستخدم authenticated:
  - sales_decision_policies/evaluations/approvals: غير منشورة، وauthenticated SELECT=false، وRLS policy false.
  - loyalty_programs/rewards/accounts/transactions: غير منشورة، وauthenticated SELECT=false، وRLS policy false.
  - commission_plans/assignments/runs/run_lines: منشورة لكن RLS service_role-only.
  - sales_payment_receipts/allocations: منشورة لكن RLS service_role-only.
  - categories: غير منشورة.
- بعض قنوات main لا تضع company filter وتترك العزل لـRLS. وجود القناة لا يثبت وصول الحدث.
- لم يجر اختبار cross-user/cross-device أو reconnect أو out-of-order/duplicate delivery أو latency. لذلك لا توجد دعوى أن المزامنة لحظية.

## 4. CONFIRMED — Stock Voucher Authorization

- جدول stock_vouchers يحوي صفر صفوف حاليًا؛ لم تُنشأ بيانات اختبار.
- Edge cancel-stock-voucher v4 يتحقق من JWT ويستخرج company_id ثم يستدعي cancel_manual_stock_voucher_atomic عبر service_role.
- الـcore cancel يتحقق من مستخدم نشط داخل الشركة ومن أن المستند Draft، لكنه لا يفرض role أو branch أو source أو creator scope. لذلك يستطيع أي مستخدم نشط بالشركة الوصول إلى إلغاء Draft إذا عرف voucher_code. لا توجد حركة مخزون في حالة Draft؛ الخطر الأساسي صلاحية وإدارة مستند.
- complete-stock-voucher v4 يتحقق من JWT/company. الـwrapper يطبق قيودًا خاصة بـSupplierReturn، لكن مسارات Transfer/DirectReturn/DirectSale لا يظهر لها تحقق عام مماثل للدور/الفرع قبل استدعاء core الذي يتحقق من المستخدم النشط والحالة.
- send_stock_voucher_atomic يطبق role/branch checks ويستدعي SupplierReturn contract عند انطباقه.
- create_manual_stock_voucher_atomic ذو 12 argument يطبق role/branch وoperation_id؛ واجهة vouchers.html تحفظ operation_id/fingerprint في localStorage وتستخدم مسار الإنشاء ذي operation_id. يوجد overload أقدم من 10 arguments كمسار legacy؛ لم يُجر census كامل لكل مستهلكيه.
- لم تُستدعَ أي RPC أو Edge Function من هذه المسارات؛ جميع الفجوات مصدر/كتالوج فقط حتى الآن.

## 5. CONFIRMED — المشتريات والأثر التجاري الحالي

- إعدادات الشراء الحية: default_currency=EGP، require_request_approval=true، require_inventory_on_invoice=true، require_invoice_before_payment=true، وrequire_receiving_before_invoice=false.
- create/update PO invoice guards الجديدة موجودة في Production:
  - \`purchase_create_po_invoice_atomic\` و\`purchase_update_po_invoice_atomic\` متاحتان للمستخدم authenticated وتتحققان من سياق المستخدم والصلاحيات.
  - Edge save-purchase-order v44 يوجّه CREATE_PO_INVOICE وUPDATE_PO_INVOICE إلى هاتين الدالتين.
- مسار Parent مختلف: \`RW_PurchaseGold.createInvoice\` في main.html يعرض أوامر شراء بحالات Draft/Confirmed/Approved/Partially Received/Received، ثم يرسل CREATE_INVOICE. Edge يوجه هذا إلى \`purchase_create_invoice_atomic_v2\` ثم المسار العام \`purchase_create_invoice_atomic\`، وليس إلى Buyer-specific guard. إعداد require_receiving_before_invoice=false يسمح بإنشاء Draft قبل الاستلام؛ لكن \`purchase_post_invoice_atomic\` يفرض مستند استلام وكميات مستلمة قبل الترحيل. لذلك الفجوة الحالية هي عدم اتساق إنشاء Draft بين Parent وBuyer، وليست إثباتًا أن Draft يرحّل مخزونًا أو مالًا.
- مسار UPDATE_DRAFT_INVOICE العام موجود في Edge ويستدعي \`purchase_update_draft_invoice_atomic\`; لم يُثبت في هذا الفحص وجود callsite نشط له داخل main.html.
- \`RW_Purchases.savePO\` يولّد operation_id جديدًا لكل استدعاء باستخدام crypto.randomUUID أو fallback عشوائي، ولا يحفظ المفتاح عبر retry غير المؤكد. Edge v44 يستقبل المفتاح؛ إعادة المحاولة باستدعاء جديد قد تنتج مفتاحًا جديدًا، وبالتالي لا تضمن idempotency بين المحاولات.
- \`receive_purchase_atomic\` يغيّر المخزون ويسجل Journal وSupplier Ledger عند واقعة الاستلام الفعلية. سجل PO-20260928 الحالي Received بقيمة 700 EGP دون فاتورة مرتبطة، ومعه قيد Dr124/Cr211 ورصيد دائن للمورد 700. هذا أثر قائم من بيانات المشروع وليس أثرًا أنشأه هذا التشغيل.
- لا يزال قرار تصنيف هذا الأثر AP أم GRNI، وتوقيت ترحيل المحاسب، قرارًا تجاريًا/محاسبيًا للمالك. لا يجوز تعديل المسار قبل اعتماد السياسة.
- لقطة البيانات الحالية: 4 POs، 7 purchase invoices، 7 receiving headers، 10 receiving details، 86 inventory_log، 60 stock_branches، 21 journal_entries، 3 supplier_ledger، 8 buyer_goods_custody_events، و2 buyer_custody_expenses.
- لا توجد فاتورة Quick Market بمصدر SUPPLIER_CREDIT حاليًا؛ الأربع QMP الحالية EmployeeCustody. مسار Supplier Credit موجود في buyer.html وreceive_quick_market_purchase_atomic، لكن لا يوجد سجل فعلي يثبت E2E.
- توجد حالة legacy تحتاج معالجة لاحقة دون تعديل الآن: فاتورة PO-20260927 في Draft مع is_received=true وreceipt_status=LEGACY_UNVERIFIED.

## 6. UNKNOWN / UNVERIFIED

- Deployment artifact الفعلي على Cloudflare Pages، وHEAD/build lineage، ومقارنة bytes مع Git: UNVERIFIED.
- Runtime/Console/Network/Service Worker وطلبات RPC الفعلية: UNVERIFIED.
- Browser E2E مصادق عليه مع RLS وDOM وAPI وDB: لم يُنفذ؛ لا توجد جلسة Browser متاحة.
- Staging/بيئة QA معزولة: لم تُستخدم ولم تُنشأ.
- Realtime event delivery وreconnect وlatency: UNVERIFIED.
- أداء 90k item/مئات المستخدمين وقياسات الضغط: UNKNOWN.
- اكتمال جميع التطبيقات والـconsumers والـdynamic DML census: UNKNOWN؛ نطاق هذا التقرير محدد أدناه.
- الرحلات الميدانية لكل Persona، وUX بصري Responsive، واختبارات الكاميرا/الباركود والطباعة: UNVERIFIED.
- التنبؤ ودقة الطلب ومؤشرات BI مقابل نتائج فعلية: UNKNOWN.
- Benchmark رسمي حديث مع SAP/Dynamics/Odoo/ERPNext/Daftra/Manager.io وشركات النظير: لم يُنفذ في هذا التشغيل؛ يبقى OPEN.

## 7. CONFLICT / ملاحظات اتساق التقارير

1. تقرير LVE-760 السابق سجل SECURITY DEFINER view بوسم CRITICAL في ملخصه، بينما Advisor الحالي يعرض المستوى ERROR. اسم الـview ومسار الوصول لم يتغيرا في الفحص الحالي؛ اختلاف الوسم لا يثبت تغير الخطر.
2. ملفات save-role وsave-category المنشورة في Supabase لا توجد كملفات مطابقة في Git main؛ هذا اختلاف في قابلية إعادة الإنتاج/مصدر الحقيقة، وليس دليلًا على أن Edge runtime مختلف عن المصدر الذي جرى فحصه.
3. ملفات Git الخاصة بآخر مساري Quick Market تحمل timestamp prefixes 20261119004000 و20261119005000، بينما migration ledger الحي يعرض 20261119005759 و20261119010201 بالأسماء الوظيفية نفسها. اختلاف timestamp وحده لا يثبت SQL drift؛ لم تُجر مقارنة byte/function كاملة لهذه النسخ.
4. CURRENT_STATE يبدأ تاريخيًا بـLVE-733 ويضع LVE-760 في آخر الملف. لا يوجد تعارض في الحدث نفسه، لكن موضع الأحدث في نهاية ملف طويل يرفع احتمال أن يقرأ الوكيل الحدث الخطأ إذا توقف عند المقدمة.
5. branch protection=false وغياب rulesets كانا مثبتين مباشرة في LVE-760 بتاريخ 2026-11-30؛ لم تتوفر أداة branch-protection مستقلة لإعادة الاستعلام في هذا التشغيل. Combined Status على HEAD الحالي فارغ.

## 8. مصفوفة الأدلة

| الطبقة | النتيجة | التصنيف |
|---|---|---|
| GitHub Source / main | HEAD 095a؛ الملفات المستهدفة أعيد جلبها؛ لا company-1 diff جديد منذ checkpoint | CONFIRMED |
| Supabase Production | SMART ERP ACTIVE_HEALTHY؛ 800 migrations؛ 100 Edge Functions؛ P0 ACL/RLS ما زال قائمًا | CONFIRMED |
| Deployed Artifact | لا bytes أو build lineage من Cloudflare | UNKNOWN |
| Runtime / Authenticated E2E | لا Browser session ولا DOM/Network test | UNVERIFIED |
| Business Data Effects | قراءة السجلات والقيد القائم فقط؛ لم يحدث أي أثر من هذا التشغيل | CONFIRMED |
| Staging | لم تستخدم ولم تنشأ | UNKNOWN / NOT RUN |

## 9. ما نُفذ فعليًا

- قراءة CURRENT_STATE كاملًا حتى 3038 سطرًا، ثم الدستور كاملًا 310 أسطر.
- تدقيق Report760 وReport759 وReport735 والتقارير التاريخية المرتبطة بـBuyer/Parent.
- إعادة جلب الملفات المصدرية المحددة من Git main، وقراءة blob كامل لـmain.html وbuyer.html عند تحليل الوظائف المستهدفة.
- قراءة كتالوج PostgreSQL وRLS/ACL/default ACL/publication/policies/functions/triggers/constraints ذات الصلة.
- قراءة Edge source الحالي للإصدارات التسعة المذكورة ومقارنة الملفات المتاحة في Git.
- مراجعة سجلات Supabase لآخر 24 ساعة.
- لم تُنفذ أي كتابة أو استدعاء أعمال أو اختبار ينتج حركة.

## 10. ما لم يُنفذ ولماذا

- لم يُطبق CS-748-P0-A أو CS-758-P0-B أو Default ACL أو voucher authorization: تتطلب موافقة المالك على Change Set محدد.
- لم تُختبر أي عملية مخزنية/مالية: لا يجوز إنشاء posting دائم أو استخدام رصيد عمل حقيقي، ولا يتوفر سياق rollback/QA آمن موثق لهذا المسار.
- لم يُنفذ Browser E2E: لا توجد جلسة Browser مصادق عليها في هذا التشغيل.
- لم يُنفذ Deployment parity: تعذر جلب Artifact المنشور من Cloudflare.
- لم يُنفذ Benchmark تنافسي: تم تخصيص الدورة لإعادة التحقق من P0؛ يسجل هذا كبند مفتوح بدل ادعاء إتمامه.

## 11. سجل التغطية

| النطاق | فُحص اليوم | الاستثناء |
|---|---|---|
| CURRENT_STATE / الدستور | كامل | لا استثناء |
| تقارير CTO | 760، 759، 735، 733، 732، 731 | لم تُعد قراءة كل التقارير الأقدم |
| Parent / Core | main.html وcore.js وapp.html | لم تُجر مراجعة كل الدوال والمستهلكين |
| Procurement | buyer.html وEdge save-purchase-order/receive-purchase وRPCs الأساسية | لا Runtime/E2E |
| Warehouse/Vouchers | warehouse.html وvouchers.html وEdge/RPC create/send/receive/complete/cancel | لا بيانات vouchers حية، ولا اختبار |
| Sales | order-taker.html وtelesales.html | فحص category consumer فقط، لا دورة مبيعات كاملة |
| Categories | schema/policy/ACL/FK/consumers/publication | لا تعديل أو اختبار DML |
| Roles/Permissions | schema/policy/ACL/rows/functions/Edge save-role | لا استغلال ولا تغيير صلاحيات |
| Realtime | Core + 13 Parent channels + قناتا warehouse/vouchers + publication/RLS | لا event delivery/latency test |
| Supabase | 190 base tables، migrations، 100 Edge Functions، Advisors، Logs | ليس census كاملًا لكل RPC/Edge/consumer |
| Deployment/Runtime | لم يُفحص مباشرة | Browser/Cloudflare غير متاحين |
| المنافسون / التخطيط | لم يُبحث اليوم | OPEN |

## 12. الأخطاء والفجوات وترتيبها

### P0 — مفتوح

- **CS-748-P0-A — role_permissions public DML:** أي anon/authenticated يستطيع قراءة/إضافة/تعديل/حذف صفوف صلاحيات الدور؛ 19 policy تعتمد على helper الذي يستهلك هذه الصفوف. لا wildcard حاليًا، لكن القدرة على إدخاله موجودة. **مالك القرار:** المالك. **الإغلاق:** اعتماد وتطبيق SQL المحدد في Report760/السجل السابق ثم تحقق ACL/policy/profile دون تعديل صفوف صلاحيات.
- **CS-758-P0-B — categories public DML:** direct CRUD عام يتجاوز save-category، بلا company policy، مع FK SET NULL وقراءات غير مقيدة في تطبيقين. **مالك القرار:** المالك. **الإغلاق:** Change Set مستقل يشمل ACL/RLS، scope الشركة، مزامنة النص والمرجع، واختبارات عدم الأثر.

### P1 — مفتوح

- **Default ACL:** supabase_admin يمنح TRUNCATE لـanon/authenticated في الجداول العامة المستقبلية.
- **Permission source divergence:** users.permissions وroles.permissions وrole_permissions ثلاثة مصادر فعالة؛ save-role لا يزامن الجدول الثالث، والـEdge غير محفوظ في Git.
- **AP/GRNI:** الاستلام الفعلي يكتب Journal/Supplier Ledger؛ تصنيف الحساب وتوقيت ترحيل المحاسب غير محسومين.
- **Edge source reproducibility:** save-role وsave-category منشوران دون ملف مطابق في Git.
- **Parent PO invoice guard parity:** Parent ينشئ Draft عبر generic RPC ولا يمر على Buyer-specific Approved/no-receipt guard؛ الترحيل ما زال يتطلب استلامًا فعليًا. لا أثر مالي/مخزني عند Draft، لكن عقد الإنشاء غير موحد.

### P2 — مفتوح

- **Realtime adoption:** 13 قناة مباشرة في Parent، وقناتان مستقلتان في warehouse/vouchers؛ بعض الجداول غير منشورة أو RLS يمنع authenticated من قراءتها، وCore لا يستهلك DELETE.
- **Voucher cancel/complete authorization:** cancel لا يفرض role/source/creator/branch؛ complete يطبق قيودًا خاصة بـSupplierReturn ولا يطبق عقدًا عامًا مماثلًا لباقي الأنواع.
- **PO save idempotency:** operation_id جديد لكل محاولة في Parent؛ retry بعد نتيجة شبكة غير مؤكدة قد لا يعيد المفتاح السابق.
- **Category propagation:** categories غير منشورة في Realtime؛ لا event refresh مثبت.
- **PostgREST timeouts:** 4 رسائل timeout-manager خلال نافذة 24 ساعة، دون request-path correlation؛ تحتاج مراقبة لا استنتاج سبب جذري.
- **Auth hardening:** leaked password protection غير مفعّل وفق Advisor.

## 13. كفاءة التشغيل وسيناريوهات الأعمال

المسار المثبت على مستوى المصدر/البيانات فقط:

Supplier → PR/RFQ/Quotation/PO → Receiving → Stock + Journal/Supplier Ledger عند الاستلام → Invoice status/post بعد التحقق من الاستلام → Payment عبر RPC مستقل.

- Draft/PO لا يرحّل بذاته وفق الدوال الحالية.
- الاستلام الفعلي هو نقطة تحديث المخزون في receive_purchase_atomic.
- المسار الحالي يكتب أيضًا Journal وSupplier Ledger عند الاستلام؛ AP أم GRNI وتوقيت اعتماد المحاسب لم يُحسما.
- Quick Market: إنشاء Draft لا يكفي للأثر؛ مسار EmployeeCustody قائم في البيانات، ومسار SupplierCredit موجود في الكود/DB دون سجل فعلي.
- Stock Voucher: create/send/receive/complete/cancel موجودة، لكن الجدول خالٍ اليوم ولا يوجد إثبات ميداني.
- البيع/التسليم/POD/التحصيل/التسوية والمرتجعات والتوزيع لم تُختبر اليوم عبر دورة كاملة.

لا يُصنف أي سيناريو على أنه "ميداني مثبت" أو "E2E مكتمل" من وجود الشاشة أو RPC فقط.

## 14. التخطيط والتنبؤ ومركز القرار

UNKNOWN في هذا التشغيل. لم تُقاس دقة forecast أو MAPE/WAPE أو stockout prediction أو replenishment recommendation أو cash forecast. وجود Dashboard أو قواعد تنبيه لا يثبت قدرة تنبؤية.

## 15. Benchmark التنافسي

لم يُنفذ بحث رسمي حديث اليوم مع SAP S/4HANA / Business One أو Dynamics 365 أو Odoo أو ERPNext أو Daftra أو Manager.io. لا توجد دعوى تفوق أو تكافؤ. يجب تنفيذ مقارنة سيناريوهات procure-to-pay وorder-to-cash وwarehouse execution وreturns وtreasury/BI في دورة منفصلة بمصادر رسمية وتاريخ إصدار واضح.

## 16. مصفوفة نضج RAWAEA — 12 مجالًا

| المجال | الدرجة | الدليل / الثقة |
|---|---:|---|
| السلامة التقنية والمعمارية | UNKNOWN | مراجعة مصدر وكتالوج جزئية؛ P0 مفتوح |
| تكامل التطبيقات والبيانات | UNKNOWN | توجد خدمات مشتركة لكن توجد قنوات ومسارات موازية |
| العمليات التجارية | UNKNOWN | لا E2E |
| الرقابة المالية والمحاسبية | UNKNOWN | AP/GRNI غير محسوم؛ لا اختبار ترحيل |
| المخزون وسلاسل الإمداد | UNKNOWN | كود واستلامات قائمة؛ لا اختبار ميداني |
| التوزيع والعمل الميداني | UNKNOWN | لا رحلة سائق/مندوب مختبرة |
| التخطيط والتنبؤ | UNKNOWN | لا قياس دقة |
| التقارير وBI | UNKNOWN | لا مطابقة أرقام التقرير مع نتائج الأعمال |
| الأمان والصلاحيات والتدقيق | **1/5 — نطاق محدود** | P0 role_permissions وcategories مثبتان؛ ليس تقييمًا لكل النظام |
| الأداء والاستقرار والتوسع | UNKNOWN | لا load/latency benchmark |
| تجربة المستخدم والإنتاجية | UNKNOWN | لا Browser/Persona usability test |
| الجاهزية التشغيلية والتنافسية | UNKNOWN | Artifact وRuntime وBenchmark غير مثبتة |

لا تُقارن هذه القيم بدرجات سابقة إلا بعد توحيد المقام ومعايير القياس.

## 17. خريطة النظام الأم والقلب المركزي

- Parent: \`companies/company-1/main.html\`.
- Core: \`companies/company-1/core.js\`؛ الوحدات العامة الظاهرة تشمل RW_Auth/RW_DB/RW_API/RW_UI/RW_Realtime وغيرها.
- \`app.html\` ينشئ Supabase client خاصًا بالصفحة ويستدعي get_my_effective_profile.
- main.html وCore يشتركان في عميل Parent؛ صفحات standalone تنشئ عملاء على مستوى الوثيقة. هذا لا يثبت singleton عالميًا عبر كل التطبيقات.
- هناك 13 channel مباشرًا في Parent خارج RW_Realtime، وقنوات مستقلة في warehouse/vouchers؛ لذلك تبني القلب المركزي والمزامنة لم يكتمل.
- لم يُنجز في هذا التشغيل census كامل لكل المستهلكين أو direct-DML الديناميكي؛ لا يجوز إعلان Core موحدًا بالكامل.

## 18. مصفوفة المزامنة

| المجموعة | الآلية الظاهرة | قيد مثبت |
|---|---|---|
| RW_Realtime | Postgres Changes INSERT/UPDATE + reconcile 60s (min 15s) | لا DELETE؛ لا latency أو reconnect proof |
| Parent direct channels | 13 اشتراكًا مباشرًا | بعض filters غائبة؛ بعض الجداول غير منشورة/غير مقروءة |
| Warehouse/Vouchers | اشتراكات مباشرة مستقلة | لا توحيد كامل مع Core |
| categories | قراءة مباشرة | غير موجودة في publication |
| loyalty / sales_decision | اشتراك مصدر | غير منشورة وauthenticated SELECT=false |
| commission / sales_payment | اشتراك مصدر | RLS service_role-only |
| cross-device | غير مختبر | UNKNOWN |

## 19. جودة الاختبارات وQA

- Static/Contract: تم فحص ملفات ووظائف محددة.
- Schema/Permissions: تم فحص الجداول والسياسات والـACL والدوال ذات الصلة.
- Unit/Integration: لم تُنفذ.
- Staging: لم تُستخدم ولم تُنشأ.
- Browser E2E/Auth/RLS: لم تُنفذ.
- Deployment parity: لم يُثبت.
- Business-data effects: قراءة فقط؛ لا حركة جديدة.
- Fixtures: صفر؛ لم تُنشأ أي بيانات اختبار.
- Cleanup: لا يلزم تنظيف لأن هذا التشغيل لم ينشئ بيانات.
- لا يُسمى أي من ذلك E2E.

## 20. الالتزام بالدستور وحماية Production

- CURRENT_STATE والدستور قُرئا كاملين وبالترتيب.
- لم يُنفذ أي DDL/DML/ACL/RLS أو استدعاء RPC أعمال أو Edge deploy أو Cloudflare deploy.
- لم تُنشأ فروع أو مشاريع أو Staging أو Fixtures أو ملفات اختبار تشغيلية.
- لم تُمس الأرصدة أو المخزون أو الخزينة أو القيود أو سجلات التدقيق.
- لا توجد موافقة صريحة جديدة على CS-748-P0-A أو CS-758-P0-B أو Default ACL أو Voucher authorization؛ لذلك بقيت كلها دون تطبيق.
- تم التعامل مع بيانات SMART ERP الموجودة كبيانات أعمال قائمة، لا كبيانات اختبار قابلة للحذف.

## 21. المخاطر والقرارات التي تحتاج المالك

1. الموافقة أو الرفض على CS-748-P0-A المحدد سابقًا لإغلاق direct DML على role_permissions.
2. اعتماد Change Set مستقل CS-758-P0-B لـcategories.
3. حسم سياسة AP مقابل GRNI وتوقيت ترحيل المحاسب عند الاستلام.
4. اعتماد مصدر صلاحيات واحد وتحديد ترحيل role_permissions أو إلغائه؛ لا حذف صفوف أو مزامنة تلقائية قبل القرار.
5. اعتماد صلاحيات cancel/complete في Stock Voucher بحسب النوع والدور والفرع والمنشئ.
6. اعتماد معالجة Default ACL لـsupabase_admin.
7. تحديد مسار آمن موثق لاختبار Runtime/E2E دون ترك حركات مالية/مخزنية.

## 22. الجاهزية والخطوة التالية الواحدة

**READY WITH LIMITATIONS** لاستمرار القراءة والتوثيق والتحليل.  
**BLOCKED** لتطبيق CS-748-P0-A أو أي تعديل إنتاجي، وللاختبارات التي قد تُحدث أثرًا، بسبب موافقة المالك غير المتاحة.

**الخطوة التالية ذات الأولوية الوحيدة:** الحصول على اعتماد/رفض المالك الصريح لـ **CS-748-P0-A** كما هو محدد في Report760 وسجل CURRENT_STATE السابق. بعد الاعتماد فقط، يُطبّق ذلك Change Set المحدد ويُتحقق من ACL/policy/profile. تبقى categories وDefault ACL وvoucher authorization وAP/GRNI منفصلة ولا تُضم إلى نفس الموافقة.

---

**خلاصة الإغلاق:** لم يُغلق P0. تم إثبات استمرار تعرض role_permissions وcategories من Production catalog، وتحديد قنوات Realtime غير قابلة للتسليم لبعض الجداول، وتأكيد فجوات صلاحيات cancel/complete. لم يحدث أي تغيير إنتاجي أو أثر بيانات في هذا التشغيل.
