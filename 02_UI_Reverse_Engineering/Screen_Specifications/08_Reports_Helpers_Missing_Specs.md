# مواصفات التقارير المدمجة والوحدات المساعدة والملفات المفقودة

**المرحلة:** PH-02 | **العودة للفهرس:** [00_INDEX.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Specifications/00_INDEX.md)

---

## القسم الأول: التقارير المدمجة في التطبيق الرئيسي (24 تقريراً)

### REP-001: بيان معاملة سجل مع خط السير (`p_tamem`)
- **الوحدة:** MOD-02 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> tamem -> p_tamem`
- **الشاشات المستدعية:** tamem
- **مصدر البيانات:** tamem JOIN tamem_sub
- **عناصر/حقول التصميم المستخرجة (عينة من 25):** _s_general_kind (بيان رسالة داخليه)، _XrLabel3 (: رقم القيد)، _XrLabel11 (: حالة المعاملة)، _XrLabel6 (: التاريخ)، _w_m_hala، _s_b_date، _t_id، _t_subject، _g1 (: الموضوع)، _to_edara، _to_kesm_name، _to_emplo_name، _titlet، _XrLabel4 (: عنوان الرسالة)، _XrLabel2 (الإدارة)، _XrLabel17 (الموظف)، _XrLabel16 (القسم)، _geha، _XrLabel22 (: جهة التحرير الإدارة)، _XrLabel26 (: الإحالات والتوجيهات)، _hala، _b_date، _XrLabel29 (حالة المعاملة)، _XrLabel27 (التاريخ)، _XrLabel31 (: تاريخ وقت الإعداد)

### REP-002: بيان معاملة سجل مع الملاحظات (`p_tamem_memo`)
- **الوحدة:** MOD-02 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> tamem -> p_tamem_memo`
- **الشاشات المستدعية:** tamem
- **مصدر البيانات:** tamem JOIN notes
- **عناصر/حقول التصميم المستخرجة (عينة من 23):** _s_general_kind (بيان رسالة داخليه)، _XrLabel3 (: رقم القيد)، _XrLabel11 (: حالة المعاملة)، _XrLabel6 (: التاريخ)، _w_m_hala، _s_b_date، _t_id، _t_subject، _g1 (: الموضوع)، _n_datetime، _nots، _emplo_name، _titlet، _XrLabel4 (: عنوان الرسالة)، _XrLabel2 (التاريخ)، _XrLabel17 (الموظف)، _XrLabel16 (ملاحظة)، _geha، _XrLabel22 (: جهة التحرير الإدارة)، _XrLabel26 (: ملاحظات)، _XrLabel31 (: تاريخ وقت الإعداد)، _UserCreated، _XrLabel10 (: بواسطة)، _DateCreated، _XrLabel9 (: تاريخ وقت التعديل)

### REP-003: تقرير كشف المعاملات خلال فترة (`all_tamem_01`)
- **الوحدة:** MOD-02 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_tamem -> all_tamem_01`
- **الشاشات المستدعية:** all_tamem
- **مصدر البيانات:** all_tamem search results
- **عناصر/حقول التصميم المستخرجة (عينة من 14):** _XrLabel2 (رقم المعاملة)، _XrLabel3 (رقم الملف)، _XrLabel5 (التاريخ)، _XrLabel6 (الموافق)، _XrLabel16 (اسم صاحب المعاملة)، _XrLabel35 (رقم البطاقة ملاحظات)، _t_id (0)، _t_taksem (0)، _b_date (0)، _m_date (0)، _t_title (0)، _t_subject (0)، _XrLabel1 (تقرير كشف المعاملات خلال فترة)، _countt، _XrLabel10 (عدد المعاملات)، _copmpany_a، _eta، _ete، _copmpany_e

### REP-004: تقرير كشف المعاملات المحولة (`all_tam_01_t`)
- **الوحدة:** MOD-02 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_tamem_t -> all_tam_01_t`
- **الشاشات المستدعية:** all_tamem_t
- **مصدر البيانات:** all_tamem_t search results
- **عناصر/حقول التصميم المستخرجة (عينة من 19):** _XrLabel2 (رقم القيد)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel15 (واجب الرد)، _XrLabel16 (صاحب المعاملة)، _XrLabel35 (رقم البطاقة)، _t_id (0)، _t_taksem (0)، _b_date (0)، _t_title (0)، _t_subject (0)، _XrLabel1 (تقرير كشف الرسايل المحوله)، _countt، _XrLabel10 (عدد المـعامـلات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _to_emplo_name (0)، _s_b_date (0)، _XrLabel7 (محال إلى)، _XrLabel4 (تاريخ الإحالة)، _XrLabel9 (تم الرد)

### REP-005: تقرير جميع الإحالات والملاحظات (سجل) (`all_tam_01_t2`)
- **الوحدة:** MOD-02 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> tamem_inbox -> all_rd_memo -> all_tam_01_t2`
- **الشاشات المستدعية:** all_rd_memo
- **مصدر البيانات:** tamem_inbox by id_ky_sub
- **عناصر/حقول التصميم المستخرجة (عينة من 24):** _XrLabel15 (واجب الرد)، _t_id (0)، _t_taksem (0)، _b_date (0)، _t_title (0)، _t_subject (0)، _XrLabel1 (رسالة)، _countt، _XrLabel10 (عدد الاحالات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _from_emplo_name (0)، _s_b_date (0)، _XrLabel7 (محال من)، _XrLabel4 (تاريخ الإحالة)، _XrLabel9 (تم الرد)، _XrLabel13 (الموضوع :)، _XrLabel12 (عنوان الرساله :)، _XrLabel11 (التاريخ :)، _XrLabel8 (تقسيم :)، _XrLabel6 (رقم القيد :)، _to_emplo_name (0)

### REP-006: بيان وارد مع خط السير (`p_wared`)
- **الوحدة:** MOD-03 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> contorolform -> wared -> p_wared`
- **الشاشات المستدعية:** wared
- **مصدر البيانات:** wared JOIN wared_sub
- **عناصر/حقول التصميم المستخرجة (عينة من 34):** _w_general_kind (بيان وارد)، _XrLabel3 (: رقم القيد)، _XrLabel11 (: حالة المعاملة)، _XrLabel6 (: التاريخ)، _w_m_hala، _w_b_date، _w_id، _w_m_date، _w_madoo، _g1 (: الموضوع)، _to_edara، _to_kesm_name، _to_emplo_name، _w_link_sader_date، _XrLabel14 (: وتاريخ)، _w_link_sader_id، _XrLabel12 (: الرد بصادر رقم)، _w_morfk، _XrLabel7 (: مرفقات المعاملة)، _w_nom، _XrLabel4 (: رقم المعاملة)، _XrLabel2 (الإدارة)، _XrLabel17 (الموظف)، _XrLabel16 (القسم)، _g_estlam

### REP-007: بيان وارد مع الملاحظات (`p_wared_memo`)
- **الوحدة:** MOD-03 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> contorolform -> wared -> p_wared_memo`
- **الشاشات المستدعية:** wared
- **مصدر البيانات:** wared JOIN notes
- **عناصر/حقول التصميم المستخرجة (عينة من 29):** _w_general_kind (بيان وارد)، _XrLabel3 (: رقم القيد)، _XrLabel11 (: حالة المعاملة)، _XrLabel6 (: التاريخ)، _w_m_hala، _w_b_date، _w_id، _w_m_date، _w_madoo، _g1 (: الموضوع)، _n_datetime، _nots، _emplo_name، _w_link_sader_date، _XrLabel14 (: وتاريخ)، _w_link_sader_id، _XrLabel12 (: الرد بصادر رقم)، _w_morfk، _XrLabel7 (: مرفقات المعاملة)، _w_nom، _XrLabel4 (: رقم المعاملة)، _XrLabel2 (التاريخ)، _XrLabel17 (الموظف)، _XrLabel16 (الملاحظة)، _g_estlam

### REP-008: تقرير كشف المعاملات الواردة (`all_wared_01`)
- **الوحدة:** MOD-03 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_wared -> all_wared_01`
- **الشاشات المستدعية:** all_wared
- **مصدر البيانات:** all_wared search results
- **عناصر/حقول التصميم المستخرجة (عينة من 23):** _XrLabel2 (رقم القيد)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel6 (الموافق)، _XrLabel7 (رقم المعاملة)، _XrLabel15 (واجب الرد)، _XrLabel16 (جهة الورورد)، _XrLabel17 (نوع المعاملة)، _XrLabel35 (الموضوع)، _w_id (0)، _w_tak (0)، _w_b_date (0)، _w_m_date (0)، _w_nom (0)، _w_rd_set (0)، _w_geha (0)، _w_kind (0)، _w_madoo (0)، _XrLabel1 (تقرير كشف المعاملات الوارده)، _w_date (0)، _XrLabel4 (تاريخها)، _countt، _XrLabel10 (عدد المـعامـلات)، _copmpany_a، _eta

### REP-009: تقرير كشف الوارد المحال (`all_wared_01_t`)
- **الوحدة:** MOD-03 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_wared_t -> all_wared_01_t`
- **الشاشات المستدعية:** all_wared_t
- **مصدر البيانات:** all_wared_t search results
- **عناصر/حقول التصميم المستخرجة (عينة من 19):** _XrLabel2 (رقم القيد)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel15 (واجب الرد)، _XrLabel16 (جهة الورورد)، _XrLabel35 (الموضوع)، _w_id (0)، _w_tak (0)، _w_b_date (0)، _w_geha (0)، _w_madoo (0)، _XrLabel1 (تقرير كشف المعاملات الوارده المحالة)، _countt، _XrLabel10 (عدد المـعامـلات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _to_emplo_name (0)، _b_date (0)، _XrLabel7 (محال إلى)، _XrLabel4 (تاريخ الإحالة)، _XrLabel9 (تم الرد)

### REP-010: تقرير جميع الإحالات والملاحظات (وارد) (`all_wared_01_t2_w`)
- **الوحدة:** MOD-03 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> wared_inbox -> all_rd_memo_w -> all_wared_01_t2_w`
- **الشاشات المستدعية:** all_rd_memo_w
- **مصدر البيانات:** wared_inbox by id_ky_sub
- **عناصر/حقول التصميم المستخرجة (عينة من 24):** _XrLabel15 (واجب الرد)، _t_id (0)، _t_taksem (0)، _b_date (0)، _w_geha (0)، _t_subject (0)، _XrLabel1 (وارد)، _countt، _XrLabel10 (عدد الاحالات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _from_emplo_name (0)، _s_b_date (0)، _XrLabel7 (محال من)، _XrLabel4 (تاريخ الإحالة)، _XrLabel9 (تم الرد)، _XrLabel13 (الموضوع :)، _XrLabel12 (وارد من :)، _XrLabel11 (التاريخ :)، _XrLabel8 (تقسيم :)، _XrLabel6 (رقم القيد :)، _to_emplo_name (0)

### REP-011: كشف تسليم معاملات واردة محالة (`all_wared_01_tas`)
- **الوحدة:** MOD-03 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_wared_t -> all_wared_01_tas`
- **الشاشات المستدعية:** all_wared_t, k_taslem_w, wared
- **مصدر البيانات:** wared_sub JOIN wared
- **عناصر/حقول التصميم المستخرجة (عينة من 22):** _XrLabel1 (كشف تسليم معاملات وارده محاله)، _countt، _XrLabel10 (عدد الإحالات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _XrLabel35 (الموضوع)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel15 (التوقيع)، _XrLabel16 (وارد من)، _XrLabel2 (رقم القيد)، _XrLabel4 (تاريخ الإحالة)، _XrLabel7 (محال إلى)، _XrLabel8 (التاريخ هـ)، _XrLabel9 (الموافق)، _w_madoo (0)، _w_geha (0)، _w_b_date (0)، _w_tak (0)، _w_id (0)، _b_date (0)، _to_emplo_name (0)

### REP-012: كشف تسليم معاملات واردة (`all_wared_01_tas_s`)
- **الوحدة:** MOD-03 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_wared -> all_wared_01_tas_s`
- **الشاشات المستدعية:** all_wared
- **مصدر البيانات:** all_wared search results
- **عناصر/حقول التصميم المستخرجة (عينة من 25):** _XrLabel1 (كشف تسليم معاملات وارده)، _countt، _XrLabel10 (عدد المعاملات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _XrLabel35 (المرفقات)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel15 (التوقيع)، _XrLabel16 (وارد من)، _XrLabel2 (رقم القيد)، _XrLabel7 (جهة الاستلام)، _XrLabel8 (التاريخ هـ)، _w_morfk (0)، _w_geha (0)، _w_b_date (0)، _w_tak (0)، _w_id (0)، _tas_dir (0)، _XrLabel13، _w_m_date (0)، _w_nom (0)

### REP-013: بيان صادر مع خط السير (`p_sader`)
- **الوحدة:** MOD-04 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> sader_rd_atention -> sader -> p_sader`
- **الشاشات المستدعية:** sader
- **مصدر البيانات:** sader JOIN sader_sub
- **عناصر/حقول التصميم المستخرجة (عينة من 34):** _s_general_kind (بيان صادر)، _XrLabel3 (: رقم القيد)، _XrLabel11 (: حالة المعاملة)، _XrLabel6 (: التاريخ)، _s_m_hala، _s_b_date، _s_id، _s_m_date، _s_madoo، _g1 (: الموضوع)، _to_edara، _to_kesm_name، _to_emplo_name، _s_link_sader_date، _XrLabel14 (: وتاريخ)، _s_link_sader_id، _XrLabel12 (: الرد بوارد رقم)، _s_morfk، _XrLabel7 (: مرفقات المعاملة)، _s_nom، _XrLabel4 (: رقم المعاملة)، _XrLabel2 (الإدارة)، _XrLabel17 (الموظف)، _XrLabel16 (القسم)، _g_tahrer

### REP-014: بيان صادر مع الملاحظات (`p_sader_memo`)
- **الوحدة:** MOD-04 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> sader_rd_atention -> sader -> p_sader_memo`
- **الشاشات المستدعية:** sader
- **مصدر البيانات:** sader JOIN notes
- **عناصر/حقول التصميم المستخرجة (عينة من 30):** _s_general_kind (بيان صادر)، _XrLabel3 (: رقم القيد)، _XrLabel11 (: حالة المعاملة)، _XrLabel6 (: التاريخ)، _s_m_hala، _s_b_date، _s_id، _s_m_date، _s_madoo، _g1 (: الموضوع)، _n_datetime، _nots (1)، _emplo_name، _s_link_sader_date، _XrLabel14 (: وتاريخ)، _s_link_sader_id، _XrLabel12 (: الرد بوارد رقم)، _s_morfk، _XrLabel7 (: مرفقات المعاملة)، _s_nom، _XrLabel4 (: رقم المعاملة)، _XrLabel2 (التاريخ)، _XrLabel17 (بواسطة)، _XrLabel16 (الملاحظة)، _g_tahrer

### REP-015: تقرير كشف المعاملات الصادرة (`all_sader_01`)
- **الوحدة:** MOD-04 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_sader -> all_sader_01`
- **الشاشات المستدعية:** all_sader
- **مصدر البيانات:** all_sader search results
- **عناصر/حقول التصميم المستخرجة (عينة من 23):** _XrLabel2 (رقم القيد)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel6 (الموافق)، _XrLabel7 (رقم المعاملة)، _XrLabel15 (واجب الرد)، _XrLabel16 (صادر إلى)، _XrLabel17 (نوع المعاملة)، _XrLabel35 (الموضوع)، _s_id (0)، _s_tak (0)، _s_b_date (0)، _s_m_date (0)، _s_nom (0)، _s_rd_set (0)، _s_geha (0)، _s_kind (0)، _s_madoo (0)، _XrLabel1 (تقرير كشف المعاملات الصادرة)، _s_date (0)، _XrLabel4 (تاريخها)، _countt، _XrLabel10 (عدد المـعامـلات)، _copmpany_a، _eta

### REP-016: تقرير كشف الصادر المحال (`all_sader_01_t`)
- **الوحدة:** MOD-04 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_sader_t -> all_sader_01_t`
- **الشاشات المستدعية:** all_sader_t
- **مصدر البيانات:** all_sader_t search results
- **عناصر/حقول التصميم المستخرجة (عينة من 19):** _XrLabel2 (رقم القيد)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel15 (واجب الرد)، _XrLabel16 (صادر إلى)، _XrLabel35 (الموضوع)، _s_id (0)، _s_tak (0)، _s_b_date (0)، _s_geha (0)، _s_madoo (0)، _XrLabel1 (تقرير كشف المعاملات الصادره المحالة)، _countt، _XrLabel10 (عدد المـعامـلات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _to_emplo_name (0)، _b_date (0)، _XrLabel7 (محال إلى)، _XrLabel4 (تاريخ الإحالة)، _XrLabel9 (تم الرد)

### REP-017: تقرير جميع الإحالات والملاحظات (صادر) (`all_sader_01_t2_s`)
- **الوحدة:** MOD-04 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> sader_inbox -> all_rd_memo_s -> all_sader_01_t2_s`
- **الشاشات المستدعية:** all_rd_memo_s
- **مصدر البيانات:** sader_inbox by id_ky_sub
- **عناصر/حقول التصميم المستخرجة (عينة من 24):** _XrLabel15 (واجب الرد)، _t_id (0)، _t_taksem (0)، _b_date (0)، _s_geha (0)، _t_subject (0)، _XrLabel1 (صادر)، _countt، _XrLabel10 (عدد الاحالات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _from_emplo_name (0)، _s_b_date (0)، _XrLabel7 (محال من)، _XrLabel4 (تاريخ الإحالة)، _XrLabel9 (تم الرد)، _XrLabel13 (الموضوع :)، _XrLabel12 (الجهة الصادر إليها :)، _XrLabel11 (التاريخ :)، _XrLabel8 (تقسيم :)، _XrLabel6 (رقم القيد :)، _to_emplo_name (0)

### REP-018: كشف تسليم معاملات صادرة محالة (`all_sader_01_tas`)
- **الوحدة:** MOD-04 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_sader_t -> all_sader_01_tas`
- **الشاشات المستدعية:** all_sader_t, k_taslem, sader, all_tamem_t[BUG]
- **مصدر البيانات:** sader_sub JOIN sader
- **عناصر/حقول التصميم المستخرجة (عينة من 22):** _XrLabel2 (رقم القيد)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel15 (التوقيع)، _XrLabel16 (صادر إلى)، _XrLabel35 (الموضوع)، _s_id (0)، _s_tak (0)، _s_b_date (0)، _s_geha (0)، _s_madoo (0)، _XrLabel1 (كشف تسليم معاملات صادرة محاله)، _countt، _XrLabel10 (عدد الإحالات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _to_emplo_name (0)، _b_date (0)، _XrLabel7 (محال إلى)، _XrLabel4 (تاريخ الإحالة)، _XrLabel6، _m_date (0)

### REP-019: كشف تسليم معاملات صادرة (`all_sader_01_tasout`)
- **الوحدة:** MOD-04 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> all_sader -> all_sader_01_tasout`
- **الشاشات المستدعية:** all_sader
- **مصدر البيانات:** all_sader search results
- **عناصر/حقول التصميم المستخرجة (عينة من 17):** _XrLabel2 (رقم القيد)، _XrLabel3 (تقسيم)، _XrLabel5 (التاريخ)، _XrLabel15 (التوقيع)، _XrLabel16 (صادر إلى)، _XrLabel35 (الموضوع)، _s_id (0)، _s_tak (0)، _s_b_date (0)، _s_geha (0)، _s_madoo (0)، _XrLabel1 (كشف تسليم معاملات صادرة)، _countt، _XrLabel10 (عدد المـعامـلات)، _copmpany_a، _eta، _ete، _copmpany_e، _w_general_kind (0)، _XrLabel6، _XrLabel7، _XrLabel4 (الاسم)، _s_m_date (0)، _XrLabel8 (الموافق)

### REP-020: ملصق باركود قياسي (`bar_p`)
- **الوحدة:** MOD-07 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> barcode -> print_barcode -> bar_p`
- **الشاشات المستدعية:** print_barcode
- **مصدر البيانات:** barcode + transaction
- **عناصر/حقول التصميم المستخرجة (عينة من 6):** _enw_1 (22)، _enw_7 (report11)، _enw_4 (22)، _enw_5 (22)، _enw_3 (رقم الوارد : 56/IT)، _enw_2 (= عنوان فرعي)، _enw_6

### REP-021: ملصق باركود متعدد النماذج (`bar_p2`)
- **الوحدة:** MOD-07 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> barcode -> bar_p2`
- **الشاشات المستدعية:** barcode, print_barcode
- **مصدر البيانات:** barcode / multi_barcode
- **عناصر/حقول التصميم المستخرجة (عينة من 6):** _enw_1 (22)، _enw_7 (report11)، _enw_4 (22)، _enw_5 (22)، _enw_3 (رقم الوارد : 56/IT)، _enw_2 (= عنوان)، _enw_6

### REP-022: ملصق باركود الأرشفة (`arch_par`)
- **الوحدة:** MOD-05 | **حالة الوصول:** متاح ضمن تدفق التشغيل | **حالة اللقطة:** `REQUIRES_AUTH_LIVE` | **الثقة:** VERIFIED
- **مسار التنقل:** `pass -> g_mainform -> frm_attchmentsMange_2 -> print_arch -> arch_par`
- **الشاشات المستدعية:** print_arch
- **مصدر البيانات:** Tb_Files + barcode
- **عناصر/حقول التصميم المستخرجة (عينة من 1):** _enw_1 (enw_1)

### REP-023: ملصق باركود أصناف قديم (غير مربوط) (`bar1`)
- **الوحدة:** MOD-10 | **حالة الوصول:** غير مربوط (مهجور UNREACHABLE) | **حالة اللقطة:** `NOT_ACCESSIBLE` | **الثقة:** VERIFIED
- **مسار التنقل:** `UNREACHABLE_FROM_ENTRY`
- **الشاشات المستدعية:** UNREACHABLE
- **مصدر البيانات:** Legacy POS
- **عناصر/حقول التصميم المستخرجة (عينة من 3):** _b_adress، _k_name (k_name)، _k_price (report11)، _k_kode (report11)

### REP-024: طباعة مستند قيد محاسبي (غير مربوط) (`print_k`)
- **الوحدة:** MOD-10 | **حالة الوصول:** غير مربوط (مهجور UNREACHABLE) | **حالة اللقطة:** `NOT_ACCESSIBLE` | **الثقة:** VERIFIED
- **مسار التنقل:** `UNREACHABLE_FROM_ENTRY`
- **الشاشات المستدعية:** koyod (UNREACHABLE)
- **مصدر البيانات:** Legacy Accounting
- **عناصر/حقول التصميم المستخرجة (عينة من 0):** _us

---

## القسم الثاني: الوحدات المساعدة (38 نموذجاً وتقريراً عبر 6 ملفات مساعدة)

| ID | الملف التنفيذي / المكتبة | الكلاس | النوع | العنوان | عناصر | الملاحظات / المخاطر | الحالة |
| --- | --- | --- | --- | --- | ---: | --- | --- |
| SCR-119 | `ConnectionStringDialog.dll` | `AdvancedPropertiesDialog` | Form/UserControl (System.Windows.Forms.Form) | Advanced Properties | 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-120 | `ConnectionStringDialog.dll` | `ConnectionEditorBase` | Form/UserControl (System.Windows.Forms.UserControl) | - | 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-121 | `ConnectionStringDialog.dll` | `MSAccessConnectionEditor` | Form/UserControl (System.Data.Common.ConnectionStringDialog.ConnectionEditorBase) | - | 1 1 1 1 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-122 | `ConnectionStringDialog.dll` | `MSSQLConnectionEditor` | Form/UserControl (System.Data.Common.ConnectionStringDialog.ConnectionEditorBase) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-123 | `ConnectionStringDialog.dll` | `ODBCConnectionEditor` | Form/UserControl (System.Data.Common.ConnectionStringDialog.ConnectionEditorBase) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-124 | `ConnectionStringDialog.dll` | `OleDBConnectionEditor` | Form/UserControl (System.Data.Common.ConnectionStringDialog.ConnectionEditorBase) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | METADATA_VERIFIED |
| SCR-125 | `ConnectionStringDialog.dll` | `OracleConnectionEditor` | Form/UserControl (System.Data.Common.ConnectionStringDialog.ConnectionEditorBase) | - | 1 1 1 1 1 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-126 | `ConnectionStringDialog.dll` | `DBConnectionDialogForm` | Form/UserControl (System.Windows.Forms.Form) | CnnStrDialog | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| REP-025 | `All_waradFinl.exe` | `CrystalReport1` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | RUNTIME_CRASH (DotNetBar2 mismatch) |
| SCR-127 | `All_waradFinl.exe` | `Form1` | Form/UserControl (System.Windows.Forms.Form) | تقرير سجل المعاملات الواردة | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | RUNTIME_CRASH (DotNetBar2 mismatch) |
| SCR-128 | `All_waradFinl.exe` | `Form2` | Form/UserControl (System.Windows.Forms.Form) | Form2 | 1 1 | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | RUNTIME_CRASH (DotNetBar2 mismatch) |
| SCR-129 | `All_waradFinl.exe` | `frmSqlServerSetting` | Form/UserControl (System.Windows.Forms.Form) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | RUNTIME_CRASH (DotNetBar2 mismatch) |
| SCR-130 | `All_waradFinl.exe` | `F_RprtSh` | Form/UserControl (System.Windows.Forms.Form) | - | 1 1 1 1 1 | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | RUNTIME_CRASH (DotNetBar2 mismatch) |
| REP-026 | `All_waradFinl.exe` | `eng` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | RUNTIME_CRASH (DotNetBar2 mismatch) |
| REP-027 | `All_waradFinl.exe` | `ReportGraduates_sngail` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | RUNTIME_CRASH (DotNetBar2 mismatch) |
| REP-028 | `All_waradFinl.exe` | `report_ahala2` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | RUNTIME_CRASH (DotNetBar2 mismatch) |
| REP-029 | `All_waradFinl.exe` | `Rqst_sum` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | RUNTIME_CRASH (DotNetBar2 mismatch) |
| SCR-131 | `cover2021.exe` | `Form1` | Form/UserControl (System.Windows.Forms.Form) | استمارة التغطية | 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-132 | `cover2021.exe` | `Form2` | Form/UserControl (System.Windows.Forms.Form) | Form2 | 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-133 | `cover2021.exe` | `frmSqlServerSetting` | Form/UserControl (System.Windows.Forms.Form) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | METADATA_VERIFIED |
| SCR-134 | `cover2021.exe` | `F_RprtSh` | Form/UserControl (System.Windows.Forms.Form) | F_RprtSh | 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| REP-030 | `cover2021.exe` | `sanad` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-135 | `ConnectionStringDialogTest.exe` | `FireBirdCnnStrEditor` | Form/UserControl (System.Data.Common.ConnectionStringDialog.ConnectionEditorBase) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-136 | `ConnectionStringDialogTest.exe` | `MySQLCnnStrEditor` | Form/UserControl (System.Data.Common.ConnectionStringDialog.ConnectionEditorBase) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-137 | `ConnectionStringDialogTest.exe` | `MainForm` | Form/UserControl (System.Windows.Forms.Form) | الربط بقاعة البيانات واختبار الاتصال : | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-138 | `Cover2022.exe` | `Form1` | Form/UserControl (System.Windows.Forms.Form) | استمارة التغطية | 1 1 1 1 1 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-139 | `Cover2022.exe` | `Form2` | Form/UserControl (System.Windows.Forms.Form) | Form2 | 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-140 | `Cover2022.exe` | `frmSqlServerSetting` | Form/UserControl (System.Windows.Forms.Form) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | METADATA_VERIFIED |
| SCR-141 | `Cover2022.exe` | `F_RprtSh` | Form/UserControl (System.Windows.Forms.Form) | F_RprtSh | 1 1 | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| REP-031 | `Cover2022.exe` | `InOutfrmRep01_02` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| REP-032 | `Cover2022.exe` | `saand` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| REP-033 | `Cover2022.exe` | `sanad` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | METADATA_VERIFIED |
| SCR-142 | `cover2021_3.exe` | `Form1` | Form/UserControl (System.Windows.Forms.Form) | استمارة التغطية | 1 1 1 1 1 1 1 | نسخة احتياطية قديمة لطباعة الأغلفة | METADATA_VERIFIED (Backup EXE) |
| SCR-143 | `cover2021_3.exe` | `Form2` | Form/UserControl (System.Windows.Forms.Form) | Form2 | 1 1 | نسخة احتياطية قديمة لطباعة الأغلفة | METADATA_VERIFIED (Backup EXE) |
| SCR-144 | `cover2021_3.exe` | `frmSqlServerSetting` | Form/UserControl (System.Windows.Forms.Form) | - | 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | METADATA_VERIFIED (Backup EXE) |
| SCR-145 | `cover2021_3.exe` | `F_RprtSh` | Form/UserControl (System.Windows.Forms.Form) | F_RprtSh | 1 1 | نسخة احتياطية قديمة لطباعة الأغلفة | METADATA_VERIFIED (Backup EXE) |
| REP-034 | `cover2021_3.exe` | `InOutfrmRep01_02` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | نسخة احتياطية قديمة لطباعة الأغلفة | METADATA_VERIFIED (Backup EXE) |
| REP-035 | `cover2021_3.exe` | `sanad` | Report (CrystalDecisions.CrystalReports.Engine.ReportClass) | - |  | نسخة احتياطية قديمة لطباعة الأغلفة | METADATA_VERIFIED (Backup EXE) |

---

## القسم الثالث: البرامج التنفيذية المفقودة المستدعاة برمجياً (8 ملفات)

| ID | الملف المفقود | الوصف المستنتج من الاستدعاء | الشاشات المستدعية | الحالة | التوصية الهندسية |
| --- | --- | --- | --- | --- | --- |
| SCR-146 | `\Scanner.exe` | وحدة الماسح الضوئي | wared, sader, tamem, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchiveIn | NOT_ACCESSIBLE (MISSING) | التحقق من توفر النسخ في أجهزة الموظفين أو استبدالها في النظام الجديد |
| SCR-147 | `\Wared_Move.exe` | وحدة نقل/حركة الوارد | wared (Button5: الحركة) | NOT_ACCESSIBLE (MISSING) | التحقق من توفر النسخ في أجهزة الموظفين أو استبدالها في النظام الجديد |
| SCR-148 | `\tamem.exe` | وحدة خارجية للمعاملات | tamem | NOT_ACCESSIBLE (MISSING) | التحقق من توفر النسخ في أجهزة الموظفين أو استبدالها في النظام الجديد |
| SCR-149 | `\Doc.exe` | وحدة المستندات وإشعار الوثائق | g_mainform, all_tamem | NOT_ACCESSIBLE (MISSING) | التحقق من توفر النسخ في أجهزة الموظفين أو استبدالها في النظام الجديد |
| SCR-150 | `\Eng.exe` | وحدة النزول الميداني للمهندسين | tamem_inbox (RadioButton10: النزول الميداني) | NOT_ACCESSIBLE (MISSING) | التحقق من توفر النسخ في أجهزة الموظفين أو استبدالها في النظام الجديد |
| SCR-151 | `\RepSajal.exe` | تقارير معاملات السجل العقاري | contorolform (Button21 في TabN7) | NOT_ACCESSIBLE (MISSING) | التحقق من توفر النسخ في أجهزة الموظفين أو استبدالها في النظام الجديد |
| SCR-152 | `\Rep.exe` | تقارير المراسلات العامة | contorolform (Button4 في TabN7) | NOT_ACCESSIBLE (MISSING) | التحقق من توفر النسخ في أجهزة الموظفين أو استبدالها في النظام الجديد |
| SCR-153 | `\TeamViewerQS.exe` | أداة الدعم الفني عن بعد | intro, suport | NOT_ACCESSIBLE (MISSING - بديله AnyDesk.exe) | التحقق من توفر النسخ في أجهزة الموظفين أو استبدالها في النظام الجديد |
