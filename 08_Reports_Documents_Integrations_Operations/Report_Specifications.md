# مواصفات التقارير التفصيلية (Report Specifications — PH-08)

**المرحلة:** PH-08 | **ملف Excel الكامل (الحقول والعناوين كاملة):** [Report_Specifications.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Report_Specifications.xlsx)

> تم استخراج أسماء الحقول المرتبطة وعناوين الأعمدة العربية واتجاه الصفحة ودوال التجميع (XRSummary) مباشرةً من تعليمات IL لدالة InitializeComponent في جميع التقارير الـ 24.

## REP-001: p_tamem (بيان معاملة سجل مع خط السير)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية (u_level2)، تاريخان (من/إلى)، الإدارة/القسم، الحالة، رقم القيد id_ky، نص الموضوع/المواطن (LIKE)
- **الحقول المرتبطة (Bound Fields):** hala, b_date, to_edara, to_kesm_name, to_emplo_name, DateModified, UserModified, DateCreated, UserCreated, id_ky, s_general_kind, s_takt, copmpany_e, ete, eta, copmpany_a, Pic, geha, t_subject, g1, w_m_hala, s_b_date, t_id
- **العناوين العربية الظاهرة:** اسم المستلم : | التاريخ : | التوقيع : | الجهة : | : تاريخ وقت التعديل | : بواسطة | ........................................ : يعتمد | الصفحة{0} من {1} | : تاريخ وقت الإعداد | بيان رسالة داخليه | سيرب | حالة المعاملة | التاريخ | : الإحالات والتوجيهات | : جهة التحرير الإدارة | : عنوان الرسالة | : الموضوع | : حالة المعاملة | : التاريخ | : رقم القيد | الإدارة | الموظف | القسم
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | تنبيه: العنوان الداخلي "بيان رسالة داخليه" وليس سجل عقاري
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-002: p_tamem_memo (بيان معاملة سجل مع الملاحظات)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية (u_level2)، تاريخان (من/إلى)، الإدارة/القسم، الحالة، رقم القيد id_ky، نص الموضوع/المواطن (LIKE)
- **الحقول المرتبطة (Bound Fields):** n_datetime, nots, emplo_name, DateModified, UserModified, DateCreated, UserCreated, id_ky, s_general_kind, s_takt, copmpany_e, ete, eta, copmpany_a, Pic, geha, t_subject, g1, w_m_hala, s_b_date, t_id
- **العناوين العربية الظاهرة:** اسم المستلم : | التاريخ : | التوقيع : | الجهة : | : تاريخ وقت التعديل | : بواسطة | ........................................ : يعتمد | الصفحة{0} من {1} | : تاريخ وقت الإعداد | بيان رسالة داخليه | سيرب | : ملاحظات | : جهة التحرير الإدارة | : عنوان الرسالة | : الموضوع | : حالة المعاملة | : التاريخ | : رقم القيد | التاريخ | الموظف | ملاحظة
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | تنبيه: العنوان الداخلي "بيان رسالة داخليه" وليس سجل عقاري
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-003: all_tamem_01 (تقرير كشف المعاملات خلال فترة)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية (u_level2)، تاريخان (من/إلى)، الإدارة/القسم، الحالة، رقم القيد id_ky، نص الموضوع/المواطن (LIKE)
- **الحقول المرتبطة (Bound Fields):** t_id, t_taksem, b_date, m_date, t_title, t_subject, Pic, copmpany_a, eta, ete, copmpany_e, countt
- **العناوين العربية الظاهرة:** رقم المعاملة | رقم الملف | التاريخ | الموافق | اسم صاحب المعاملة | رقم البطاقة       ملاحظات | الصفحة{0} من {1} | تقرير كشف المعاملات خلال فترة | عدد المعاملات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-004: all_tam_01_t (تقرير كشف المعاملات المحولة)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية (u_level2)، تاريخان (من/إلى)، الإدارة/القسم، الحالة، رقم القيد id_ky، نص الموضوع/المواطن (LIKE)
- **الحقول المرتبطة (Bound Fields):** tam, wageb, to_emplo_name, s_b_date, t_id, t_taksem, b_date, t_title, t_subject, w_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt
- **العناوين العربية الظاهرة:** رقم القيد | تقسيم | التاريخ | واجب الرد | صاحب المعاملة | رقم البطاقة | الصفحة{0} من {1} | تقرير كشف الرسايل المحوله | تم الرد | محال إلى | تاريخ الإحالة | عدد المـعامـلات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-005: all_tam_01_t2 (تقرير جميع الإحالات والملاحظات (سجل))
- **فلاتر الشاشة المستدعية:** نطاق الرؤية (u_level2)، تاريخان (من/إلى)، الإدارة/القسم، الحالة، رقم القيد id_ky، نص الموضوع/المواطن (LIKE)
- **الحقول المرتبطة (Bound Fields):** tam, wageb, from_emplo_name, s_b_date, to_emplo_name, egraa, t_id, t_taksem, b_date, t_title, t_subject, w_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt, x6
- **العناوين العربية الظاهرة:** واجب الرد | الصفحة{0} من {1} | رسالة | ملاحظات | محال إلى | الموضوع : | عنوان الرساله : | التاريخ : | تقسيم : | رقم القيد : | تم الرد | محال من | تاريخ الإحالة | طبع بواسطة | عدد الاحالات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-006: p_wared (بيان وارد مع خط السير)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الوارد (عام/سري/مخصص)، تاريخان، الجهة، وجوب الرد، رقم الوارد/id_ky
- **الحقول المرتبطة (Bound Fields):** hala, b_date, to_edara, to_kesm_name, to_emplo_name, DateModified, UserModified, DateCreated, UserCreated, id_ky, w_general_kind, w_tak, copmpany_e, ete, eta, copmpany_a, Pic, w_date, g_estlam, w_edara, w_kind, w_geha, w_link_sader_date, w_link_sader_id, w_morfk, w_nom, w_madoo, g1, w_m_date, w_m_hala, w_b_date, w_id
- **العناوين العربية الظاهرة:** اسم المستلم : | التاريخ : | التوقيع : | الجهة : | : تاريخ وقت التعديل | : بواسطة | ........................................ : يعتمد | الصفحة{0} من {1} | : تاريخ وقت الإعداد | بيان وارد | ا | حالة المعاملة | التاريخ | : الإحالات والتوجيهات | : القسم | : الإدارة المستلمة | : نوع المعاملة | : جهة الورود | : وتاريخ | : الرد بصادر رقم | : مرفقات المعاملة | : رقم المعاملة | : الموضوع | : حالة المعاملة | : التاريخ | : رقم القيد | الإدارة | الموظف | القسم | توقيع | : تاريخ وقت الطباعة
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-007: p_wared_memo (بيان وارد مع الملاحظات)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الوارد (عام/سري/مخصص)، تاريخان، الجهة، وجوب الرد، رقم الوارد/id_ky
- **الحقول المرتبطة (Bound Fields):** n_datetime, nots, emplo_name, DateModified, UserModified, DateCreated, UserCreated, id_ky, w_general_kind, w_tak, copmpany_e, ete, eta, copmpany_a, Pic, w_date, g_estlam, w_edara, w_kind, w_geha, w_link_sader_date, w_link_sader_id, w_morfk, w_nom, w_madoo, g1, w_m_date, w_m_hala, w_b_date, w_id
- **العناوين العربية الظاهرة:** اسم المستلم : | التاريخ : | التوقيع : | الجهة : | : تاريخ وقت التعديل | : بواسطة | ........................................ : يعتمد | الصفحة{0} من {1} | : تاريخ وقت الإعداد | بيان وارد | ا | : الإحالات والتوجيهات | : القسم | : الإدارة المستلمة | : نوع المعاملة | : جهة الورود | : وتاريخ | : الرد بصادر رقم | : مرفقات المعاملة | : رقم المعاملة | : الموضوع | : حالة المعاملة | : التاريخ | : رقم القيد | التاريخ | الموظف | الملاحظة
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-008: all_wared_01 (تقرير كشف المعاملات الواردة)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الوارد (عام/سري/مخصص)، تاريخان، الجهة، وجوب الرد، رقم الوارد/id_ky
- **الحقول المرتبطة (Bound Fields):** w_date, w_id, w_tak, w_b_date, w_m_date, w_nom, w_rd_set, w_geha, w_kind, w_madoo, Pic, copmpany_a, eta, ete, copmpany_e, countt, w_general_kind
- **العناوين العربية الظاهرة:** رقم القيد | تقسيم | التاريخ | الموافق | رقم المعاملة | واجب الرد | جهة الورورد | نوع المعاملة | الموضوع | الصفحة{0} من {1} | تقرير كشف المعاملات الوارده | تاريخها | عدد المـعامـلات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) + ExportToImage صريح — *مدمج (مقيد بتسجيل الدخول)*

## REP-009: all_wared_01_t (تقرير كشف الوارد المحال)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الوارد (عام/سري/مخصص)، تاريخان، الجهة، وجوب الرد، رقم الوارد/id_ky
- **الحقول المرتبطة (Bound Fields):** wageb, to_emplo_name, b_date, w_id, w_tak, w_b_date, w_geha, w_madoo, w_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt, tam
- **العناوين العربية الظاهرة:** رقم القيد | تقسيم | التاريخ | واجب الرد | جهة الورورد | الموضوع | الصفحة{0} من {1} | تقرير كشف المعاملات الوارده المحالة | تم الرد | محال إلى | تاريخ الإحالة | عدد المـعامـلات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-010: all_wared_01_t2_w (تقرير جميع الإحالات والملاحظات (وارد))
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الوارد (عام/سري/مخصص)، تاريخان، الجهة، وجوب الرد، رقم الوارد/id_ky
- **الحقول المرتبطة (Bound Fields):** tam, wageb, from_emplo_name, s_b_date, to_emplo_name, egraa, t_id, t_taksem, b_date, w_geha, t_subject, Pic, w_general_kind, eta, ete, copmpany_e, copmpany_a, countt, x6
- **العناوين العربية الظاهرة:** واجب الرد | الصفحة{0} من {1} | وارد | وارد من : | ملاحظات | تقسيم : | محال إلى | محال من | رقم القيد : | تاريخ الإحالة | الموضوع : | تم الرد | التاريخ : | طبع بواسطة | عدد الاحالات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-011: all_wared_01_tas (كشف تسليم معاملات واردة محالة)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الوارد (عام/سري/مخصص)، تاريخان، الجهة، وجوب الرد، رقم الوارد/id_ky
- **الحقول المرتبطة (Bound Fields):** w_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt, w_madoo, w_geha, w_b_date, w_tak, w_id, b_date, to_emplo_name, w_m_date, m_date
- **العناوين العربية الظاهرة:** الصفحة{0} من {1} | كشف تسليم معاملات وارده محاله | عدد الإحالات | الموضوع | تقسيم | التاريخ | التوقيع | وارد من | رقم القيد | تاريخ الإحالة | محال إلى | التاريخ هـ | الموافق
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-012: all_wared_01_tas_s (كشف تسليم معاملات واردة)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الوارد (عام/سري/مخصص)، تاريخان، الجهة، وجوب الرد، رقم الوارد/id_ky
- **الحقول المرتبطة (Bound Fields):** w_morfk, w_geha, w_b_date, w_tak, w_id, tas_dir, w_m_date, w_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt, w_nom, w_date, w_kind, w_madoo
- **العناوين العربية الظاهرة:** الصفحة{0} من {1} | كشف تسليم معاملات وارده | المرفقات | تقسيم | التاريخ | التوقيع | وارد من | رقم القيد | جهة الاستلام | التاريخ هـ | عدد المعاملات | رقم المعاملة | تاريخها | نوعها
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-013: p_sader (بيان صادر مع خط السير)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الصادر، تاريخان، الجهة المستلمة، وجوب الرد، رقم الصادر/id_ky
- **الحقول المرتبطة (Bound Fields):** hala, b_date, to_edara, to_kesm_name, to_emplo_name, DateModified, UserModified, DateCreated, UserCreated, id_ky, s_general_kind, s_tak, copmpany_e, ete, eta, copmpany_a, Pic, s_date, g_tahrer, s_edara, s_kind, s_geha, s_link_sader_date, s_link_sader_id, s_morfk, s_nom, s_madoo, g1, s_m_date, s_m_hala, s_b_date, s_id
- **العناوين العربية الظاهرة:** اسم المستلم : | التاريخ : | التوقيع : | الجهة : | : تاريخ وقت التعديل | : بواسطة | ........................................ : يعتمد | الصفحة{0} من {1} | : تاريخ وقت الإعداد | بيان صادر | سيرب | حالة المعاملة | التاريخ | : الإحالات والتوجيهات | : القسم | : جهة التحرير الإدارة | : نوع المعاملة | : صادر إلى | : وتاريخ | : الرد بوارد رقم | : مرفقات المعاملة | : رقم المعاملة | : الموضوع | : حالة المعاملة | : التاريخ | : رقم القيد | الإدارة | الموظف | القسم | توقيع | : تاريخ وقت الطباعة
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-014: p_sader_memo (بيان صادر مع الملاحظات)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الصادر، تاريخان، الجهة المستلمة، وجوب الرد، رقم الصادر/id_ky
- **الحقول المرتبطة (Bound Fields):** n_datetime, nots, emplo_name, DateModified, UserModified, DateCreated, UserCreated, id_ky, s_general_kind, s_tak, copmpany_e, ete, eta, copmpany_a, Pic, s_date, g_tahrer, s_edara, s_kind, s_geha, s_link_sader_date, s_link_sader_id, s_morfk, s_nom, s_madoo, g1, s_m_date, s_m_hala, s_b_date, s_id
- **العناوين العربية الظاهرة:** اسم المستلم : | التاريخ : | التوقيع : | الجهة : | : تاريخ وقت التعديل | : بواسطة | ........................................ : يعتمد | الصفحة{0} من {1} | : تاريخ وقت الإعداد | بيان صادر | سيرب | : الملاحظات | : القسم | : جهة التحرير الإدارة | : نوع المعاملة | : صادر إلى | : وتاريخ | : الرد بوارد رقم | : مرفقات المعاملة | : رقم المعاملة | : الموضوع | : حالة المعاملة | : التاريخ | : رقم القيد | التاريخ | بواسطة | الملاحظة
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-015: all_sader_01 (تقرير كشف المعاملات الصادرة)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الصادر، تاريخان، الجهة المستلمة، وجوب الرد، رقم الصادر/id_ky
- **الحقول المرتبطة (Bound Fields):** s_date, s_id, s_tak, s_b_date, s_m_date, s_nom, s_rd_set, s_geha, s_kind, s_madoo, s_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt
- **العناوين العربية الظاهرة:** رقم القيد | تقسيم | التاريخ | الموافق | رقم المعاملة | واجب الرد | صادر إلى | نوع المعاملة | الموضوع | الصفحة{0} من {1} | تقرير كشف المعاملات الصادرة | تاريخها | عدد المـعامـلات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-016: all_sader_01_t (تقرير كشف الصادر المحال)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الصادر، تاريخان، الجهة المستلمة، وجوب الرد، رقم الصادر/id_ky
- **الحقول المرتبطة (Bound Fields):** tam, wageb, to_emplo_name, b_date, s_id, s_tak, s_b_date, s_geha, s_madoo, w_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt
- **العناوين العربية الظاهرة:** رقم القيد | تقسيم | التاريخ | واجب الرد | صادر إلى | الموضوع | الصفحة{0} من {1} | تقرير كشف المعاملات الصادره المحالة | تم الرد | محال إلى | تاريخ الإحالة | عدد المـعامـلات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-017: all_sader_01_t2_s (تقرير جميع الإحالات والملاحظات (صادر))
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الصادر، تاريخان، الجهة المستلمة، وجوب الرد، رقم الصادر/id_ky
- **الحقول المرتبطة (Bound Fields):** tam, wageb, from_emplo_name, s_b_date, to_emplo_name, egraa, t_id, t_taksem, b_date, s_geha, t_subject, Pic, w_general_kind, eta, ete, copmpany_e, copmpany_a, countt, x6
- **العناوين العربية الظاهرة:** واجب الرد | الصفحة{0} من {1} | صادر | الجهة الصادر إليها : | ملاحظات | تقسيم : | محال إلى | محال من | رقم القيد : | تاريخ الإحالة | الموضوع : | تم الرد | التاريخ : | طبع بواسطة | عدد الاحالات
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-018: all_sader_01_tas (كشف تسليم معاملات صادرة محالة)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الصادر، تاريخان، الجهة المستلمة، وجوب الرد، رقم الصادر/id_ky
- **الحقول المرتبطة (Bound Fields):** to_emplo_name, b_date, s_id, s_tak, s_b_date, s_geha, s_madoo, w_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt, s_m_date, m_date
- **العناوين العربية الظاهرة:** رقم القيد | تقسيم | التاريخ | التوقيع | صادر إلى | الموضوع | الصفحة{0} من {1} | كشف تسليم معاملات صادرة محاله | محال إلى | تاريخ الإحالة | عدد الإحالات | التاريخ هـ | الموافق
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *نشط + خلل استدعاء من all_tamem_t!*

## REP-019: all_sader_01_tasout (كشف تسليم معاملات صادرة)
- **فلاتر الشاشة المستدعية:** نطاق الرؤية، تصنيف الصادر، تاريخان، الجهة المستلمة، وجوب الرد، رقم الصادر/id_ky
- **الحقول المرتبطة (Bound Fields):** s_id, s_tak, s_b_date, s_geha, s_madoo, w_general_kind, Pic, copmpany_a, eta, ete, copmpany_e, countt, s_m_date
- **العناوين العربية الظاهرة:** رقم القيد | تقسيم | التاريخ | التوقيع | صادر إلى | الموضوع | الصفحة{0} من {1} | كشف تسليم معاملات صادرة | الاسم | عدد المـعامـلات | الموافق
- **الإجماليات والحسابات:** نعم (XRSummary Count / إجمالي السجلات) | **التخطيط والطباعة:** أفقي (Landscape) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-020: bar_p (ملصق باركود قياسي)
- **فلاتر الشاشة المستدعية:** معاملات أبعاد الملصق من جدول barcode / multi_barcode ورقم المعاملة
- **الحقول المرتبطة (Bound Fields):** Pic2, enw_4, enw_5, enw_3, enw_2, enw_7, enw_1, Bar, enw_6
- **العناوين العربية الظاهرة:** رقم الوارد : 56/IT | =   عنوان فرعي
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-021: bar_p2 (ملصق باركود متعدد النماذج)
- **فلاتر الشاشة المستدعية:** معاملات أبعاد الملصق من جدول barcode / multi_barcode ورقم المعاملة
- **الحقول المرتبطة (Bound Fields):** Pic2, enw_4, enw_5, enw_3, enw_2, enw_7, enw_1, Bar, enw_6
- **العناوين العربية الظاهرة:** رقم الوارد : 56/IT | =  عنوان 
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-022: arch_par (ملصق باركود الأرشفة)
- **فلاتر الشاشة المستدعية:** معرف الوثيقة أو تصنيف الشجرة w_s_kind والباركود
- **الحقول المرتبطة (Bound Fields):** enw_1, Bar
- **العناوين العربية الظاهرة:** —
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *مدمج (مقيد بتسجيل الدخول)*

## REP-023: bar1 (ملصق باركود أصناف قديم (غير مربوط))
- **فلاتر الشاشة المستدعية:** غير مستخدم (بقايا قوالب مبيعات/محاسبة)
- **الحقول المرتبطة (Bound Fields):** k_name, k_price, k_kode, b_adress, k_b_code
- **العناوين العربية الظاهرة:** —
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: نعم (XRBarCode) | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *ميت / غير مربوط بالواجهة*

## REP-024: print_k (طباعة مستند قيد محاسبي (غير مربوط))
- **فلاتر الشاشة المستدعية:** غير مستخدم (بقايا قوالب مبيعات/محاسبة)
- **الحقول المرتبطة (Bound Fields):** Pic.Image, Pic, us, SqlDataSource1, oto, sf_sale, fs_code, sf_k_code, sf_k_name, sf_k_unit_name, sf_raseed, sf_count, sf_khasm_p, sf_khasm_c, sf_total, sf_cost, sf_reph, serials, shohna, tot, wasf, dateTimeIn, SqlDataSource1.ResultSchemaSerializable
- **العناوين العربية الظاهرة:** —
- **الإجماليات والحسابات:** لا يوجد | **التخطيط والطباعة:** عمودي (Portrait) | باركود: لا | ترويسة موحدة عبر Pic (prop.logo_img), copmpany_a/e, eta/ete + ترقيم الصفحات
- **التصدير والحالة:** ShowPreview (DevExpress Ribbon: PDF, RTF, DOCX, XLSX/XLS, CSV, HTML, MHT, Image, Print) — *ميت / غير مربوط بالواجهة*

## REP-025: All_waradFinl::CrystalReport1 (تقرير الوارد العام (Crystal))
- **فلاتر الشاشة المستدعية:** فلاتر داخل واجهة All_waradFinl / Cover2022
- **الحقول المرتبطة (Bound Fields):** بيانات الجداول من DB_A2DB0F_barcode أو D:\cover.txt
- **العناوين العربية الظاهرة:** ترويسة Crystal Report
- **الإجماليات والحسابات:** غير محدد | **التخطيط والطباعة:** غير مفحوص حياً (Crash)
- **التصدير والحالة:** Print / Crystal Export — *انهيار فوري لتعارض DotNetBar2*

## REP-026: All_waradFinl::eng (تقرير المهندسين)
- **فلاتر الشاشة المستدعية:** فلاتر داخل واجهة All_waradFinl / Cover2022
- **الحقول المرتبطة (Bound Fields):** بيانات الجداول من DB_A2DB0F_barcode أو D:\cover.txt
- **العناوين العربية الظاهرة:** ترويسة Crystal Report
- **الإجماليات والحسابات:** غير محدد | **التخطيط والطباعة:** غير مفحوص حياً (Crash)
- **التصدير والحالة:** Print / Crystal Export — *انهيار فوري لتعارض DotNetBar2*

## REP-027: All_waradFinl::ReportGraduates_sngail (تقرير قالب خريجين (موروث))
- **فلاتر الشاشة المستدعية:** فلاتر داخل واجهة All_waradFinl / Cover2022
- **الحقول المرتبطة (Bound Fields):** بيانات الجداول من DB_A2DB0F_barcode أو D:\cover.txt
- **العناوين العربية الظاهرة:** ترويسة Crystal Report
- **الإجماليات والحسابات:** غير محدد | **التخطيط والطباعة:** غير مفحوص حياً (Crash)
- **التصدير والحالة:** — — *انهيار فوري + اسم من نظام جامعي*

## REP-028: All_waradFinl::report_ahala2 (تقرير الإحالات 2)
- **فلاتر الشاشة المستدعية:** فلاتر داخل واجهة All_waradFinl / Cover2022
- **الحقول المرتبطة (Bound Fields):** بيانات الجداول من DB_A2DB0F_barcode أو D:\cover.txt
- **العناوين العربية الظاهرة:** ترويسة Crystal Report
- **الإجماليات والحسابات:** غير محدد | **التخطيط والطباعة:** غير مفحوص حياً (Crash)
- **التصدير والحالة:** Print / Crystal Export — *انهيار فوري لتعارض DotNetBar2*

## REP-029: All_waradFinl::Rqst_sum (تقرير ملخص الطلبات)
- **فلاتر الشاشة المستدعية:** فلاتر داخل واجهة All_waradFinl / Cover2022
- **الحقول المرتبطة (Bound Fields):** بيانات الجداول من DB_A2DB0F_barcode أو D:\cover.txt
- **العناوين العربية الظاهرة:** ترويسة Crystal Report
- **الإجماليات والحسابات:** تجميعي مفترض | **التخطيط والطباعة:** غير مفحوص حياً (Crash)
- **التصدير والحالة:** Print / Crystal Export — *انهيار فوري لتعارض DotNetBar2*

## REP-030: cover2021 / Cover2022::sanad (غلاف وسند المعاملة الواردة)
- **فلاتر الشاشة المستدعية:** فلاتر داخل واجهة All_waradFinl / Cover2022
- **الحقول المرتبطة (Bound Fields):** بيانات الجداول من DB_A2DB0F_barcode أو D:\cover.txt
- **العناوين العربية الظاهرة:** ترويسة Crystal Report
- **الإجماليات والحسابات:** لا | **التخطيط والطباعة:** عمودي A4 (غلاف ملف)
- **التصدير والحالة:** Crystal Export / Print — *تضارب إعداد Cover2022 مع قاعدة Trasal*

