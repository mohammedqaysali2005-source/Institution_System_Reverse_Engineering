# مصفوفة ربط الشاشات والتقارير بالوظائف (Screen-to-Function Mapping — PH-03)

**المرحلة:** PH-03 | **إجمالي العناصر المربوطة:** 180 عنصراً (100% تغطية) | **ملف Excel:** [Screen_to_Function_Mapping.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/03_Functional_Analysis/Screen_to_Function_Mapping.xlsx)

| ID | الكلاس | الاسم العربي | الوحدة | الوظائف المرتبطة | عمليات SQL | قابلية الاختبار الآمن | الثقة |
|---|---|---|---|---|---|---|---|
| SCR-001 | `SplScr` | شاشة البداية والتحميل | MOD-01 | `FUN-001` | UI / قراءة | رصد ما قبل الدخول آمن (Safe Pre-Login Observed) — تنفيذ الدخول محظور | VERIFIED |
| SCR-002 | `pass` | تسجيل الدخول | MOD-01 | `FUN-003` | SELECT users &#124; SELECT hikal | رصد ما قبل الدخول آمن (Safe Pre-Login Observed) — تنفيذ الدخول محظور | VERIFIED |
| SCR-003 | `intro` | إعداد الاتصال المبدئي | MOD-01 | `FUN-002` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-004 | `years` | اختيار السنة المالية | MOD-01 | `FUN-003` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-005 | `tch` | لوحة الأرقام اللمسية | MOD-01 | `FUN-003` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-006 | `fix_date` | تعديل صيغة التاريخ والوقت | MOD-01 | `FUN-001` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-007 | `g_mainform` | النافذة الأم (القوائم العلوية) | MOD-01 | `FUN-004` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-008 | `contorolform` | الشاشة الرئيسية ولوحة التحكم | MOD-01 | `FUN-004, FUN-005` | SELECT prop | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-009 | `suport` | الدعم الفني عن بعد | MOD-01 | `FUN-006` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-010 | `hawel` | حول البرنامج | MOD-01 | `FUN-006` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-011 | `gawla` | جولة شرح للبرنامج | MOD-01 | `FUN-006` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-012 | `loc` | نافذة حالة مساعدة (Form2) | MOD-01 | `FUN-006` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-013 | `msgbox_3` | رسالة تأكيد مخصصة | MOD-01 | `FUN-006` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-020 | `tamem` | بطاقة المعاملة (التسجيل العقاري) | MOD-02 | `FUN-007, FUN-032, FUN-035` | INSERT INTO tamem &#124; UPDATE tamem &#124; SELECT tamem &#124; SELECT tamem_sub &#124; SELECT mail_out &#124; DELETE FROM tamem_sub &#124; INSERT INTO Tb_Files &#124; DELETE FROM Tb_Files &#124; SELECT Tb_Files &#124; SELECT notes &#124; DELETE FROM notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-021 | `tamem_inbox` | صندوق معاملات السجل العقاري | MOD-02 | `FUN-010` | SELECT Tb_Files &#124; SELECT tamem_inbox &#124; UPDATE tamem_sub &#124; SELECT tamem_ibox_mail &#124; SELECT tamem_inbox2 &#124; SELECT  &#124; SELECT tamem_sub &#124; SELECT mail_out &#124; UPDATE tamem &#124; INSERT INTO notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-022 | `all_tamem` | سجل معاملات السجل | MOD-02 | `FUN-008, FUN-035` | SELECT  &#124; SELECT tamem_sub &#124; SELECT tamem &#124; DELETE FROM tamem_sub &#124; DELETE FROM notes &#124; DELETE FROM mail_out &#124; DELETE FROM Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-023 | `all_tamem_t` | البحث في إحالات معاملات السجل | MOD-02 | `FUN-008, FUN-035` | SELECT tamem &#124; SELECT  &#124; SELECT all_tamem_t | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-024 | `tawgih_tamem` | توجيه المعاملة واختيار المرسل إليهم | MOD-02 | `FUN-009` | SELECT hikal_flow &#124; INSERT INTO tamem_sub &#124; SELECT tamem_sub &#124; INSERT INTO notes &#124; UPDATE tamem &#124; UPDATE tamem_sub &#124; INSERT INTO rodod &#124; INSERT INTO Tb_Files &#124; SELECT hikal | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-025 | `t_op_rd` | بيانات الرد على الإحالة | MOD-02 | `FUN-010` | SELECT tamem_inbox &#124; UPDATE tamem_sub | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-026 | `taked_t` | تأكيد استلام المعاملة | MOD-02 | `FUN-010` | UPDATE tamem_sub &#124; INSERT INTO notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-027 | `all_rd_memo` | جميع الإحالات والملاحظات | MOD-02 | `FUN-010, FUN-035` | SELECT tamem_inbox | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-028 | `w_note` | إضافة ملاحظة | MOD-02 | `FUN-010` | INSERT INTO notes &#124; UPDATE notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-029 | `all_rodod` | جميع الردود المباشرة على الرسالة | MOD-02 | `FUN-010` | SELECT rodod | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-030 | `tamem_noti` | تنبيه معاملات جديدة واردة | MOD-02 | `FUN-005` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-031 | `FaxColl` | تجهيز المستندات للتوجيه | MOD-02 | `FUN-011` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-032 | `new_wared` | وارد جديد (تحديد النوع والمصدر) | MOD-03 | `FUN-012` | SELECT un_id &#124; SELECT wared | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-033 | `wared` | بطاقة المعاملة الواردة | MOD-03 | `FUN-013, FUN-035` | SELECT notes &#124; DELETE FROM notes &#124; SELECT wared &#124; SELECT sader &#124; SELECT  &#124; INSERT INTO wared &#124; UPDATE wared &#124; UPDATE sader &#124; SELECT un_id &#124; SELECT wared_sub &#124; SELECT mail_out &#124; DELETE FROM wared_sub &#124; INSERT INTO Tb_Files &#124; DELETE FROM Tb_Files &#124; SELECT Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-034 | `all_wared` | سجل الوارد | MOD-03 | `FUN-014, FUN-035` | SELECT wared_sub &#124; SELECT wared &#124; DELETE FROM wared_sub &#124; DELETE FROM notes &#124; DELETE FROM mail_out &#124; DELETE FROM Tb_Files &#124; DELETE FROM wared &#124; SELECT | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-035 | `all_wared_t` | البحث في الإحالات للوارد | MOD-03 | `FUN-014, FUN-035` | SELECT  &#124; DELETE FROM wared_sub &#124; DELETE FROM notes &#124; DELETE FROM mail_out &#124; DELETE FROM Tb_Files &#124; DELETE FROM wared &#124; SELECT wared | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-036 | `wared_inbox` | صندوق الوارد المحال | MOD-03 | `FUN-015` | SELECT Tb_Files &#124; SELECT wared_inbox &#124; UPDATE wared_sub &#124; SELECT wared_ibox_mail &#124; SELECT wared_inbox2 &#124; SELECT  &#124; SELECT wared_sub &#124; SELECT mail_out &#124; UPDATE wared &#124; INSERT INTO notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-037 | `tawgih_wared` | توجيه الوارد (اختيار المرسل إليهم) | MOD-03 | `FUN-015` | SELECT hikal &#124; INSERT INTO wared_sub &#124; SELECT wared_sub &#124; INSERT INTO notes &#124; UPDATE wared &#124; UPDATE wared_sub &#124; INSERT INTO rodod &#124; INSERT INTO Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-038 | `w_op_rd` | بيانات الرد على الوارد | MOD-03 | `FUN-015` | SELECT wared_inbox | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-039 | `taked` | تأكيد استلام الوارد | MOD-03 | `FUN-015` | UPDATE wared_sub &#124; INSERT INTO notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-040 | `t_op_rd_w` | بيانات الرد للوارد (نسخة XtraForm) | MOD-03 | `FUN-015` | SELECT wared_inbox &#124; UPDATE wared_sub | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-041 | `all_rd_memo_w` | جميع الإحالات والملاحظات (وارد) | MOD-03 | `FUN-015, FUN-035` | SELECT wared_inbox | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-042 | `wared_rd_atention` | وارد واجب الرد عليه | MOD-03 | `FUN-014` | SELECT  &#124; SELECT wared &#124; DELETE FROM wared_sub &#124; DELETE FROM notes &#124; DELETE FROM mail_out &#124; DELETE FROM Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-043 | `edit_atten` | تعديل تنبيه وجوب الرد (وارد) | MOD-03 | `FUN-014` | UPDATE wared &#124; INSERT INTO notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-044 | `k_taslem_w` | كشف تسليم إحالات الوارد | MOD-03 | `FUN-014, FUN-035` | SELECT wared_sub &#124; SELECT | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-045 | `wared_noti` | تنبيه وارد محال جديد | MOD-03 | `FUN-005` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-046 | `wared_noti_rd` | تنبيه وارد واجب الرد عليه | MOD-03 | `FUN-005` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-047 | `new_sader` | صادر جديد (تحديد النوع والوجهة) | MOD-04 | `FUN-016` | SELECT un_id &#124; SELECT sader | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-048 | `sader` | بطاقة المعاملة الصادرة | MOD-04 | `FUN-017, FUN-035` | SELECT notes &#124; DELETE FROM notes &#124; SELECT sader &#124; SELECT wared &#124; SELECT  &#124; SELECT barcode &#124; SELECT Tb_Files &#124; UPDATE Tb_Files &#124; INSERT INTO Tb_Files &#124; INSERT INTO sader &#124; UPDATE sader &#124; UPDATE wared &#124; SELECT un_id &#124; SELECT sader_sub &#124; SELECT mail_out &#124; DELETE FROM sader_sub &#124; DELETE FROM Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-049 | `all_sader` | سجل الصادر | MOD-04 | `FUN-018, FUN-035` | SELECT sader_sub &#124; SELECT sader &#124; DELETE FROM sader_sub &#124; DELETE FROM notes &#124; DELETE FROM mail_out &#124; DELETE FROM Tb_Files &#124; DELETE FROM sader &#124; SELECT | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-050 | `all_sader_t` | البحث في الإحالات للصادر | MOD-04 | `FUN-018, FUN-035` | SELECT  &#124; SELECT sader | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-051 | `sader_inbox` | صندوق الصادر المحال | MOD-04 | `FUN-019` | SELECT Tb_Files &#124; UPDATE Tb_Files &#124; SELECT sader_inbox &#124; UPDATE sader_sub &#124; SELECT sader_ibox_mail &#124; SELECT  &#124; SELECT mail_out &#124; UPDATE sader &#124; INSERT INTO notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-052 | `tawgih_sader` | توجيه الصادر (اختيار المرسل إليهم) | MOD-04 | `FUN-019` | SELECT hikal &#124; INSERT INTO sader_sub &#124; SELECT sader_sub &#124; INSERT INTO notes &#124; UPDATE sader &#124; UPDATE sader_sub &#124; INSERT INTO rodod &#124; INSERT INTO Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-053 | `s_op_rd` | بيانات الرد على الصادر | MOD-04 | `FUN-019` | SELECT sader_inbox | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-054 | `taked_s` | تأكيد استلام الصادر | MOD-04 | `FUN-019` | UPDATE sader_sub &#124; INSERT INTO notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-055 | `t_op_rd_s` | بيانات الرد للصادر (نسخة XtraForm) | MOD-04 | `FUN-019` | SELECT sader_inbox &#124; UPDATE sader_sub | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-056 | `all_rd_memo_s` | جميع الإحالات والملاحظات (صادر) | MOD-04 | `FUN-019, FUN-035` | SELECT sader_inbox | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-057 | `sader_rd_atention` | صادر واجب الرد عليه | MOD-04 | `FUN-018` | SELECT  &#124; SELECT sader | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-058 | `edit_atten_s` | تعديل تنبيه وجوب الرد (صادر) | MOD-04 | `FUN-018` | UPDATE sader &#124; INSERT INTO notes | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-059 | `k_taslem` | كشف تسليم إحالات الصادر | MOD-04 | `FUN-018, FUN-035` | SELECT sader_sub &#124; SELECT | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-060 | `multi_sader` | نسخ صادر لجهات متعددة | MOD-04 | `FUN-016` | SELECT gehat &#124; INSERT INTO sader &#124; SELECT  &#124; SELECT un_id &#124; SELECT sader | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-061 | `sader_noti` | تنبيه صادر محال جديد | MOD-04 | `FUN-005` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-062 | `sader_noti_rd` | تنبيه صادر واجب الرد عليه | MOD-04 | `FUN-005` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-063 | `frm_attchmentsMange_2` | الأرشفة المنفصلة للمستندات | MOD-05 | `FUN-020` | SELECT  &#124; SELECT fill_tree &#124; SELECT w_s_kind &#124; INSERT INTO Tb_Files &#124; UPDATE Tb_Files &#124; INSERT INTO arch_user &#124; SELECT Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-064 | `arch_search` | البحث في الأرشيف | MOD-05 | `FUN-021` | SELECT Tb_Files &#124; SELECT w_s_kind &#124; SELECT  &#124; SELECT fill_tree | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-065 | `arch_attention` | تنبيهات المستندات | MOD-05 | `FUN-021` | SELECT Tb_Files &#124; SELECT w_s_kind &#124; SELECT  &#124; SELECT fill_tree | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-066 | `arch_folder` | تحميل مجلد كامل للأرشيف | MOD-05 | `FUN-022` | UPDATE w_s_kind &#124; INSERT INTO w_s_kind &#124; INSERT INTO w_s_kind_perm | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-067 | `ins_file` | نسخ مستند إلى مجلد | MOD-05 | `FUN-020` | SELECT w_s_kind &#124; INSERT INTO Tb_Files &#124; SELECT  &#124; SELECT fill_tree | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-068 | `ins_folder` | اختيار مجلد الحفظ | MOD-05 | `FUN-020` | SELECT w_s_kind &#124; SELECT  &#124; SELECT fill_tree | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-069 | `arc_atten` | ضبط تنبيه انتهاء المستند | MOD-05 | `FUN-021` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-070 | `arc_atten2` | تعديل تنبيه انتهاء المستند | MOD-05 | `FUN-021` | UPDATE Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-071 | `add_u_arch` | صلاحيات المستخدمين للمستند | MOD-05 | `FUN-022` | SELECT kesm &#124; SELECT arch_user &#124; DELETE FROM arch_user &#124; INSERT INTO arch_user | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-072 | `files_out` | تفريغ المستندات المخزنة | MOD-05 | `FUN-021` | SELECT out_wared &#124; SELECT out_sader &#124; UPDATE w_s_kind | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-073 | `print_arch` | طباعة باركود الأرشفة | MOD-05 | `FUN-022, FUN-035` | SELECT barcode | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-074 | `frm_faw` | الأرشفة الخاصة (الصناديق) | MOD-05 | `FUN-023` | INSERT INTO Tb_Files &#124; INSERT INTO arch_user &#124; SELECT Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-075 | `arch_search_faw` | بحث في الأرشيف الخاص | MOD-05 | `FUN-023` | SELECT Tb_Files | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-076 | `frm_faw_det` | تفاصيل المستند (الأرشيف الخاص) | MOD-05 | `FUN-023` | UPDATE Tb_Files &#124; INSERT INTO arch_user &#124; SELECT Tb_Files &#124; INSERT INTO Tb_Files | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-077 | `GornalArchive` | أرشفة القيود المحاسبية | MOD-05 | `FUN-023` | SELECT Tb_Files | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-080 | `props` | إعدادات البرنامج (11 تبويباً) | MOD-06 | `FUN-024` | SELECT aksam &#124; SELECT edarat &#124; SELECT hikal &#124; SELECT gehat &#124; SELECT malfat &#124; SELECT momlah &#124; SELECT halat &#124; SELECT mashro &#124; SELECT prop &#124; SELECT w_s_kind &#124; DELETE FROM hikal &#124; SELECT kinds_units &#124; INSERT INTO kinds_frist_r &#124; DELETE FROM gehat &#124; DELETE FROM momlah &#124; DELETE FROM malfat &#124; INSERT INTO w_s_kind &#124; UPDATE w_s_kind &#124; SELECT users &#124; DELETE FROM users &#124; DELETE FROM Tb_Files &#124; DELETE FROM w_s_kind_perm &#124; DELETE FROM w_s_kind &#124; DELETE FROM halat &#124; DELETE FROM mashro &#124; DELETE FROM edarat &#124; DELETE FROM aksam | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-081 | `userscontrol` | إدارة المستخدمين والصلاحيات | MOD-06 | `FUN-025` | INSERT INTO users &#124; INSERT INTO user_year_h &#124; SELECT user_year_h &#124; DELETE FROM user_year_h &#124; SELECT logs &#124; SELECT users | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-082 | `users_2` | خيارات المستخدم | MOD-06 | `FUN-025` | SELECT users | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-083 | `user_edit` | تعديل بيانات مستخدم (كلمة المرور) | MOD-06 | `FUN-025` | UPDATE users | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-084 | `add_u_sender` | تخصيص المرسلين المسموح لهم | MOD-06 | `FUN-025` | SELECT hikal &#124; SELECT sub_sender &#124; DELETE FROM sub_sender &#124; INSERT INTO sub_sender &#124; SELECT w_s_kind_perm | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-085 | `add_u_folder` | صلاحيات مجلدات الأرشيف | MOD-06 | `FUN-022` | SELECT hikal &#124; SELECT w_s_kind_perm &#124; DELETE FROM w_s_kind_perm &#124; INSERT INTO w_s_kind_perm | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-086 | `edarat` | تكويد الإدارات | MOD-06 | `FUN-026` | SELECT edarat &#124; INSERT INTO edarat &#124; UPDATE edarat | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-087 | `aksam` | تكويد الأقسام | MOD-06 | `FUN-026` | SELECT aksam &#124; INSERT INTO aksam &#124; UPDATE aksam | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-088 | `koko` | الأقسام (نسخة مكررة معطوبة) | MOD-06 | `FUN-026` | SELECT aksam &#124; SELECT files | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-089 | `emplo` | تكويد الهيكل الإداري والموظفين | MOD-06 | `FUN-026` | SELECT hikal &#124; INSERT INTO hikal &#124; UPDATE hikal | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-090 | `haikal_in` | استعراض الهيكل الإداري | MOD-06 | `FUN-026` | SELECT hikal | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-091 | `gehat` | الجهات الخارجية | MOD-06 | `FUN-026` | SELECT gehat &#124; INSERT INTO gehat &#124; UPDATE gehat | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-092 | `geha_in` | اختيار الجهة | MOD-06 | `FUN-026` | SELECT gehat | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-093 | `halat` | حالات المعاملات | MOD-06 | `FUN-026` | INSERT INTO halat &#124; UPDATE halat | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-094 | `malafat` | ملفات الحفظ المكتبية | MOD-06 | `FUN-026` | SELECT malfat &#124; INSERT INTO malfat &#124; UPDATE malfat | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-095 | `mashroo` | المشاريع والخدمات | MOD-06 | `FUN-026` | SELECT mashro &#124; INSERT INTO mashro &#124; UPDATE mashro | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-096 | `mash_in` | قائمة المشاريع | MOD-06 | `FUN-026` | SELECT mashro | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-097 | `momlah` | أنواع المعاملات | MOD-06 | `FUN-026` | SELECT momlah &#124; INSERT INTO momlah &#124; UPDATE momlah | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-098 | `barcode` | إعدادات وتصميم ملصقات الباركود | MOD-07 | `FUN-027` | SELECT multi_barcode &#124; SELECT barcode &#124; INSERT INTO multi_barcode &#124; UPDATE multi_barcode &#124; DELETE FROM multi_barcode | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-099 | `print_barcode` | طباعة ملصق الباركود | MOD-07 | `FUN-027, FUN-035` | SELECT barcode &#124; SELECT multi_barcode | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-100 | `tools` | أدوات إدارية | MOD-07 | `FUN-028` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-101 | `backup` | النسخ الاحتياطي لقاعدة البيانات | MOD-07 | `FUN-028` | SELECT sys | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-102 | `restor` | استعادة النسخة الاحتياطية | MOD-07 | `FUN-028` | SELECT sys | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-103 | `counter_01` | لوحة الإحصائيات | MOD-07 | `FUN-028` | UI / قراءة | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-104 | `SendEMail1` | إرسال بريد إلكتروني | MOD-08 | `FUN-029` | SELECT morfakat &#124; INSERT INTO mail_out | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-105 | `maillist` | اختيار المرسل إليهم (بريد) | MOD-08 | `FUN-029` | SELECT hikal | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-106 | `mailfiles` | إضافة مرفقات البريد | MOD-08 | `FUN-029` | SELECT Tb_Files | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-107 | `t_outlook` | رسائل البريد الإلكتروني الواردة | MOD-08 | `FUN-029` | SELECT e_mail | قراءة آمنة بالتحليل البنيوي (يتطلب دخولاً حياً للعرض الكامل) | VERIFIED |
| SCR-108 | `sendsms` | إرسال رسائل الجوال SMS | MOD-08 | `FUN-030` | INSERT INTO sms_out | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-109 | `sms_temp` | قوالب رسائل الجوال | MOD-08 | `FUN-030` | DELETE FROM sms_temp | متاح للتحليل من IL فقط (يتضمن عمليات كتابة — يتطلب اعتماداً اختبارياً) | VERIFIED |
| SCR-110 | `Admin` | شاشة دخول قديمة (Admin) | MOD-10 | `FUN-033` | SELECT Tb_Users &#124; SELECT Tb_Setting | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| SCR-111 | `regest` | تفعيل البرنامج (غير مربوط) | MOD-10 | `FUN-033` | SELECT sader | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| SCR-112 | `GornalArchiveIn` | الأرشفة الخاصة (نسخة مهجورة) | MOD-10 | `FUN-033` | INSERT INTO Tb_Files &#124; INSERT INTO arch_user &#124; SELECT Tb_Files | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| SCR-113 | `koyod` | بحث في القيود المحاسبية | MOD-10 | `FUN-033` | UI / قراءة | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| SCR-114 | `Form1` | نموذج تطوير يتيم (Form1) | MOD-10 | `FUN-033` | SELECT barcode | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| SCR-115 | `Form2` | نموذج تطوير يتيم (Form2) | MOD-10 | `FUN-033` | SELECT wared_inbox | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| SCR-116 | `msgbox_f` | صندوق رسالة مهجور (F) | MOD-10 | `FUN-033` | UI / قراءة | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| SCR-117 | `msgbox_save` | صندوق رسالة حفظ مهجور | MOD-10 | `FUN-033` | UI / قراءة | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| SCR-118 | `msgbox_save2` | صندوق رسالة حفظ2 مهجور | MOD-10 | `FUN-033` | UI / قراءة | غير قابل للوصول (Dead/Unreachable) | VERIFIED |
| REP-001 | `p_tamem` | بيان معاملة سجل مع خط السير | MOD-02 | `FUN-035` | SELECT / Report Binding (tamem JOIN tamem_sub) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-002 | `p_tamem_memo` | بيان معاملة سجل مع الملاحظات | MOD-02 | `FUN-035` | SELECT / Report Binding (tamem JOIN notes) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-003 | `all_tamem_01` | تقرير كشف المعاملات خلال فترة | MOD-02 | `FUN-035` | SELECT / Report Binding (all_tamem search results) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-004 | `all_tam_01_t` | تقرير كشف المعاملات المحولة | MOD-02 | `FUN-035` | SELECT / Report Binding (all_tamem_t search results) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-005 | `all_tam_01_t2` | تقرير جميع الإحالات والملاحظات (سجل) | MOD-02 | `FUN-035` | SELECT / Report Binding (tamem_inbox by id_ky_sub) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-006 | `p_wared` | بيان وارد مع خط السير | MOD-03 | `FUN-035` | SELECT / Report Binding (wared JOIN wared_sub) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-007 | `p_wared_memo` | بيان وارد مع الملاحظات | MOD-03 | `FUN-035` | SELECT / Report Binding (wared JOIN notes) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-008 | `all_wared_01` | تقرير كشف المعاملات الواردة | MOD-03 | `FUN-035` | SELECT / Report Binding (all_wared search results) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-009 | `all_wared_01_t` | تقرير كشف الوارد المحال | MOD-03 | `FUN-035` | SELECT / Report Binding (all_wared_t search results) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-010 | `all_wared_01_t2_w` | تقرير جميع الإحالات والملاحظات (وارد) | MOD-03 | `FUN-035` | SELECT / Report Binding (wared_inbox by id_ky_sub) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-011 | `all_wared_01_tas` | كشف تسليم معاملات واردة محالة | MOD-03 | `FUN-035` | SELECT / Report Binding (wared_sub JOIN wared) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-012 | `all_wared_01_tas_s` | كشف تسليم معاملات واردة | MOD-03 | `FUN-035` | SELECT / Report Binding (all_wared search results) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-013 | `p_sader` | بيان صادر مع خط السير | MOD-04 | `FUN-035` | SELECT / Report Binding (sader JOIN sader_sub) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-014 | `p_sader_memo` | بيان صادر مع الملاحظات | MOD-04 | `FUN-035` | SELECT / Report Binding (sader JOIN notes) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-015 | `all_sader_01` | تقرير كشف المعاملات الصادرة | MOD-04 | `FUN-035` | SELECT / Report Binding (all_sader search results) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-016 | `all_sader_01_t` | تقرير كشف الصادر المحال | MOD-04 | `FUN-035` | SELECT / Report Binding (all_sader_t search results) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-017 | `all_sader_01_t2_s` | تقرير جميع الإحالات والملاحظات (صادر) | MOD-04 | `FUN-035` | SELECT / Report Binding (sader_inbox by id_ky_sub) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-018 | `all_sader_01_tas` | كشف تسليم معاملات صادرة محالة | MOD-04 | `FUN-035` | SELECT / Report Binding (sader_sub JOIN sader) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-019 | `all_sader_01_tasout` | كشف تسليم معاملات صادرة | MOD-04 | `FUN-035` | SELECT / Report Binding (all_sader search results) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-020 | `bar_p` | ملصق باركود قياسي | MOD-07 | `FUN-035` | SELECT / Report Binding (barcode + transaction) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-021 | `bar_p2` | ملصق باركود متعدد النماذج | MOD-07 | `FUN-035` | SELECT / Report Binding (barcode / multi_barcode) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-022 | `arch_par` | ملصق باركود الأرشفة | MOD-05 | `FUN-035` | SELECT / Report Binding (Tb_Files + barcode) | توليد تقارير للقراءة فقط (يُستدعى بعد المصادقة) | VERIFIED |
| REP-023 | `bar1` | ملصق باركود أصناف قديم (غير مربوط) | MOD-10 | `FUN-033` | SELECT / Report Binding (Legacy POS) | تقرير مهجور غير مربوط بالواجهة (UNREACHABLE) | VERIFIED |
| REP-024 | `print_k` | طباعة مستند قيد محاسبي (غير مربوط) | MOD-10 | `FUN-033` | SELECT / Report Binding (Legacy Accounting) | تقرير مهجور غير مربوط بالواجهة (UNREACHABLE) | VERIFIED |
| SCR-119 | `ConnectionStringDialog.dll::AdvancedPropertiesDialog` | Advanced Properties | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-120 | `ConnectionStringDialog.dll::ConnectionEditorBase` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-121 | `ConnectionStringDialog.dll::MSAccessConnectionEditor` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-122 | `ConnectionStringDialog.dll::MSSQLConnectionEditor` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-123 | `ConnectionStringDialog.dll::ODBCConnectionEditor` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-124 | `ConnectionStringDialog.dll::OleDBConnectionEditor` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | VERIFIED |
| SCR-125 | `ConnectionStringDialog.dll::OracleConnectionEditor` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-126 | `ConnectionStringDialog.dll::DBConnectionDialogForm` | CnnStrDialog | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| REP-025 | `All_waradFinl.exe::CrystalReport1` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | VERIFIED |
| SCR-127 | `All_waradFinl.exe::Form1` | تقرير سجل المعاملات الواردة | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | VERIFIED |
| SCR-128 | `All_waradFinl.exe::Form2` | Form2 | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | VERIFIED |
| SCR-129 | `All_waradFinl.exe::frmSqlServerSetting` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | VERIFIED |
| SCR-130 | `All_waradFinl.exe::F_RprtSh` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | VERIFIED |
| REP-026 | `All_waradFinl.exe::eng` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | VERIFIED |
| REP-027 | `All_waradFinl.exe::ReportGraduates_sngail` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | VERIFIED |
| REP-028 | `All_waradFinl.exe::report_ahala2` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | VERIFIED |
| REP-029 | `All_waradFinl.exe::Rqst_sum` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | يفشل التشغيل الحي فوراً (RUNTIME_CRASH) بسبب تعارض DevComponents.DotNetBar2 | VERIFIED |
| SCR-131 | `cover2021.exe::Form1` | استمارة التغطية | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-132 | `cover2021.exe::Form2` | Form2 | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-133 | `cover2021.exe::frmSqlServerSetting` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | VERIFIED |
| SCR-134 | `cover2021.exe::F_RprtSh` | F_RprtSh | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| REP-030 | `cover2021.exe::sanad` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-135 | `ConnectionStringDialogTest.exe::FireBirdCnnStrEditor` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-136 | `ConnectionStringDialogTest.exe::MySQLCnnStrEditor` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-137 | `ConnectionStringDialogTest.exe::MainForm` | الربط بقاعة البيانات واختبار الاتصال : | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-138 | `Cover2022.exe::Form1` | استمارة التغطية | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-139 | `Cover2022.exe::Form2` | Form2 | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-140 | `Cover2022.exe::frmSqlServerSetting` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | VERIFIED |
| SCR-141 | `Cover2022.exe::F_RprtSh` | F_RprtSh | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| REP-031 | `Cover2022.exe::InOutfrmRep01_02` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| REP-032 | `Cover2022.exe::saand` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| REP-033 | `Cover2022.exe::sanad` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | وحدة مساعدة متصلة بسلاسل الاتصال أو الطباعة | VERIFIED |
| SCR-142 | `cover2021_3.exe::Form1` | استمارة التغطية | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | نسخة احتياطية قديمة لطباعة الأغلفة | VERIFIED |
| SCR-143 | `cover2021_3.exe::Form2` | Form2 | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | نسخة احتياطية قديمة لطباعة الأغلفة | VERIFIED |
| SCR-144 | `cover2021_3.exe::frmSqlServerSetting` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | خطورة أمنية حرجة: مصمم الشاشة يتضمن كلمة مرور اتصال قاعدة بيانات مدمجة افتراضياً [REDACTED] | VERIFIED |
| SCR-145 | `cover2021_3.exe::F_RprtSh` | F_RprtSh | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | نسخة احتياطية قديمة لطباعة الأغلفة | VERIFIED |
| REP-034 | `cover2021_3.exe::InOutfrmRep01_02` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | نسخة احتياطية قديمة لطباعة الأغلفة | VERIFIED |
| REP-035 | `cover2021_3.exe::sanad` | - | MOD-09 | `FUN-031` | Helper Print / Conn / Crash | نسخة احتياطية قديمة لطباعة الأغلفة | VERIFIED |
| SCR-146 | `\Scanner.exe` | وحدة الماسح الضوئي | MOD-09 | `FUN-032` | غير معروف (EXE مفقود) | لا يمكن اختباره أو تحليله لغياب الملف التنفيذي | NOT_ACCESSIBLE |
| SCR-147 | `\Wared_Move.exe` | وحدة نقل/حركة الوارد | MOD-09 | `FUN-032` | غير معروف (EXE مفقود) | لا يمكن اختباره أو تحليله لغياب الملف التنفيذي | NOT_ACCESSIBLE |
| SCR-148 | `\tamem.exe` | وحدة خارجية للمعاملات | MOD-09 | `FUN-032` | غير معروف (EXE مفقود) | لا يمكن اختباره أو تحليله لغياب الملف التنفيذي | NOT_ACCESSIBLE |
| SCR-149 | `\Doc.exe` | وحدة المستندات وإشعار الوثائق | MOD-09 | `FUN-032` | غير معروف (EXE مفقود) | لا يمكن اختباره أو تحليله لغياب الملف التنفيذي | NOT_ACCESSIBLE |
| SCR-150 | `\Eng.exe` | وحدة النزول الميداني للمهندسين | MOD-09 | `FUN-032` | غير معروف (EXE مفقود) | لا يمكن اختباره أو تحليله لغياب الملف التنفيذي | NOT_ACCESSIBLE |
| SCR-151 | `\RepSajal.exe` | تقارير معاملات السجل العقاري | MOD-09 | `FUN-032` | غير معروف (EXE مفقود) | لا يمكن اختباره أو تحليله لغياب الملف التنفيذي | NOT_ACCESSIBLE |
| SCR-152 | `\Rep.exe` | تقارير المراسلات العامة | MOD-09 | `FUN-032` | غير معروف (EXE مفقود) | لا يمكن اختباره أو تحليله لغياب الملف التنفيذي | NOT_ACCESSIBLE |
| SCR-153 | `\TeamViewerQS.exe` | أداة الدعم الفني عن بعد | MOD-09 | `FUN-032` | غير معروف (EXE مفقود) | لا يمكن اختباره أو تحليله لغياب الملف التنفيذي | NOT_ACCESSIBLE |
