# خريطة الاعتماديات البيانية وترابط المعاملات (Data Dependency Map — PH-06)

**المرحلة:** PH-06 | **المخطط البصري:** [Data_Dependency_Map.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/06_Data_to_Function_Mapping/Data_Dependency_Map.svg) | **المصدر النصي:** [Data_Dependency_Map.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/06_Data_to_Function_Mapping/Data_Dependency_Map.mmd) | **ملف Excel:** [Data_Dependency_Map.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/06_Data_to_Function_Mapping/Data_Dependency_Map.xlsx)

![خريطة الاعتماديات البيانية](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/06_Data_to_Function_Mapping/Data_Dependency_Map.svg)

## 1. الوظائف متعددة الجداول وتكوين الماستر/تفاصيل (Multi-Table & Master/Detail)
- **أعلى الوظائف تشابكاً:** FUN-024 (props: 12+ جدولاً)، FUN-009 (tawgih_tamem: 9 كيانات)، FUN-013 و FUN-017 (wared و sader: 8+ كيانات)، FUN-008/014/018 (all_* تحذف 4 جداول وتغفل rodod دوماً).
- **أنماط الماستر/تفاصيل الموثَّقة:** tamem -> tamem_sub (مع شجرة ذاتية ParentFieldName) -> rodod و notes و Tb_Files؛ ونفس النمط المتوازي في wared و sader مع الربط الثنائي المتبادل بينهما.

## 2. القيم المحسوبة وتغييرات الحالة (Calculated Values & State Transitions)

| المعرف | القيمة المحسوبة | الكيانات المتأثرة | المنطق الموثَّق | طبقة التنفيذ | المخاطر المكتشفة |
|---|---|---|---|---|---|
| CALC-01 | الرقم التسلسلي الأقصى MAX()+1 | maxid_tamem, maxid_wared, maxid_sader | توليد أعلى رقم من الجدول/عرض un_id مع تقييد صلب h_yr=1447 في tamem | VB.NET (IL) | مخاطر تصادم التزامن (t_id=596) |
| CALC-02 | تركيب المعرف المنطقي id_ky | tamem, wared, sader, *_sub, notes, Tb_Files | دمج <رقم>-<فرع>-<سنة_ميلادية>-<سنة_هجرية> (طول 13–15 محرفاً) | VB.NET (IL) | مفتاح الربط الرئيسي رغم غياب FK |
| CALC-03 | التاريخ الهجري النصي m_date | tamem, *_sub, notes, Tb_Files | التحويل عبر .NET UmAlQuraCalendar بمطابقة 99.98%+ | VB.NET (.NET Globalization) | يتعارض مع SQL CONVERT 131 في ~100% (325 شذوذاً) |
| CALC-04 | تاريخ الاستحقاق date_b_rd وحساب baky | tamem_sub, *_inbox | date_b_rd = b_date + khlal (مطابقة 100%) وحساب الأيام المتبقية baky | VB.NET + *_inbox | 34.76% متأخر و78 مدة سالبة |
| CALC-05 | تاريخ بدء تنبيه الرد DATEADD | wared_w_rd, sader_w_rd (Views) | DATEADD(Day, -w_rd_khlal, w_rd_b_date) عند وجوب الرد | SQL Server View | يعمل بالقاعدة ولا يستدعى في EXE الرئيسي |
| CALC-06 | إحصائيات الإنجاز التجميعية | tamemtrueCount, tamemFalseCount, sum_Sajal, View_1 | تجميع COUNT(to_kesm_name) ومقارنة المنتهي بالمفتوح لكل قسم | SQL Server View | تعتمد على التطابق النصي لأسماء aksam |
| CALC-07 | تشفير الاتصال وتحويل SMS | conn.txt / sendsms | TripleDES بمفتاح MD5("123") وترميز عربي Unicode Hex مع +966 | VB.NET (Mod2/sendsms) | ثغرة أمنية حرجة وتوطين سعودي |

## 3. اعتماديات التقارير الـ 30 (Report Dependencies)

| المعرف | التقرير | الوحدة | الشاشات المستدعية | مصدر البيانات | المحرك | الحالة والمخاطر |
|---|---|---|---|---|---|---|
| REP-001 | p_tamem | MOD-02 | tamem | tamem JOIN tamem_sub | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-002 | p_tamem_memo | MOD-02 | tamem | tamem JOIN notes | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-003 | all_tamem_01 | MOD-02 | all_tamem | all_tamem search results | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-004 | all_tam_01_t | MOD-02 | all_tamem_t | all_tamem_t search results | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-005 | all_tam_01_t2 | MOD-02 | all_rd_memo | tamem_inbox by id_ky_sub | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-006 | p_wared | MOD-03 | wared | wared JOIN wared_sub | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-007 | p_wared_memo | MOD-03 | wared | wared JOIN notes | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-008 | all_wared_01 | MOD-03 | all_wared | all_wared search results | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-009 | all_wared_01_t | MOD-03 | all_wared_t | all_wared_t search results | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-010 | all_wared_01_t2_w | MOD-03 | all_rd_memo_w | wared_inbox by id_ky_sub | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-011 | all_wared_01_tas | MOD-03 | all_wared_t, k_taslem_w, wared | wared_sub JOIN wared | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-012 | all_wared_01_tas_s | MOD-03 | all_wared | all_wared search results | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-013 | p_sader | MOD-04 | sader | sader JOIN sader_sub | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-014 | p_sader_memo | MOD-04 | sader | sader JOIN notes | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-015 | all_sader_01 | MOD-04 | all_sader | all_sader search results | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-016 | all_sader_01_t | MOD-04 | all_sader_t | all_sader_t search results | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-017 | all_sader_01_t2_s | MOD-04 | all_rd_memo_s | sader_inbox by id_ky_sub | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-018 | all_sader_01_tas | MOD-04 | all_sader_t, k_taslem, sader, all_tamem_t[BUG] | sader_sub JOIN sader | XtraReport (مع شعار prop.logo_img) | تحذير: يستدعى خطأً من all_tamem_t |
| REP-019 | all_sader_01_tasout | MOD-04 | all_sader | all_sader search results | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-020 | bar_p | MOD-07 | print_barcode | barcode + transaction | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-021 | bar_p2 | MOD-07 | barcode, print_barcode | barcode / multi_barcode | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-022 | arch_par | MOD-05 | print_arch | Tb_Files + barcode | XtraReport (مع شعار prop.logo_img) | جاهز برمجياً — مقيد بتسجيل الدخول |
| REP-023 | bar1 | MOD-10 | UNREACHABLE | Legacy POS | XtraReport (مع شعار prop.logo_img) | غير مربوط (Dead/Unreachable) |
| REP-024 | print_k | MOD-10 | koyod (UNREACHABLE) | Legacy Accounting | XtraReport (مع شعار prop.logo_img) | غير مربوط (Dead/Unreachable) |
| REP-025 | All_waradFinl::CrystalReport1 | MOD-09 | All_waradFinl::Form1 | DB_A2DB0F_barcode | Crystal Report | يفشل عند التشغيل الحي لتعارض DotNetBar2 |
| REP-026 | All_waradFinl::eng | MOD-09 | All_waradFinl::Form1 | DB_A2DB0F_barcode | Crystal Report | يفشل عند التشغيل الحي لتعارض DotNetBar2 |
| REP-027 | All_waradFinl::ReportGraduates_sngail | MOD-09 | All_waradFinl | قالب غير مستخدم؟ | Crystal Report | يفشل عند التشغيل الحي لتعارض DotNetBar2 |
| REP-028 | All_waradFinl::report_ahala2 | MOD-09 | All_waradFinl | DB_A2DB0F_barcode | Crystal Report | يفشل عند التشغيل الحي لتعارض DotNetBar2 |
| REP-029 | All_waradFinl::Rqst_sum | MOD-09 | All_waradFinl | DB_A2DB0F_barcode | Crystal Report | يفشل عند التشغيل الحي لتعارض DotNetBar2 |
| REP-030 | cover2021/Cover2022::sanad | MOD-09 | wared.Button10/12 via D:\cover.txt | Trasal (config) / D:\cover.txt | Crystal Report | تعارض قاعدة Trasal الموجهة في Cover2022.exe.config |
