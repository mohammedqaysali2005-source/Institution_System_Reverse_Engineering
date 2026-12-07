# دليل الإجراءات التشغيلية والجدولة والصيانة (Operational Procedures — PH-08)

**المرحلة:** PH-08 | **ملف Excel:** [Operational_Procedures.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Operational_Procedures.xlsx)

| المعرف | الإجراء التشغيلي | النمط والتوقيت | الشاشات والروتين | الخطوات والمخرجات | الفجوات واحتياج التحديث |
|---|---|---|---|---|---|
| OPS-001 | استطلاع التنبيهات الآلي في الخلفية | مجدول داخل الجلسة (Timer) | timer_noti_Tick في contorolform (كل 10,000 ms = 10 ثوانٍ) | حساب غير المقروء t_open0=False والمتأخر وإطلاق النوافذ الخمس *_noti | لا يوجد مجدول خادم (Windows Service/Cron) — يتوقف الإشعار بإغلاق الجلسة |
| OPS-002 | تهيئة بدء التشغيل الصباحي والمصادقة | روتين بدء التشغيل | SplScr -> pass -> years / fix_date | فحص الاتصال والريجستري dd/MM/yyyy، اختيار السنة، وتسجيل الدخول في logs | تعطل عند اختلاف تاريخ ويندوز أو بطء user.config |
| OPS-003 | الروتين اليومي لقيد واستقبال المعاملات | روتين يومي (Front Office) | tamem, new_wared -> wared, new_sader -> multi_sader, FaxColl | توليد maxid_* (بقيد 1447 في tamem)، حفظ المرفقات بـ Tb_Files، وطباعة الباركود | تكرار تدوين Geha نصياً وغياب قيد FK أو مسح ضوئي |
| OPS-004 | الفرز والتداول اليومي في الصناديق | روتين يومي (Back Office) | *_inbox -> taked* -> rd_in -> tawgih* | فتح الإحالات (t_open0=1)، تأكيد الاستلام (SureDone=1)، الرد في rodod، والإحالة التالية | انحراف 16.71% عن hikal_flow وخلل Button10 و taked_s |
| OPS-005 | إصدار كشوف التسليم الورقية وأغلفة الملفات | روتين يومي (طباعة وتوزيع) | k_taslem_w, k_taslem, wared.Button10/12 -> Cover2022 | طباعة تقارير REP-011/018 للمراسل الميداني وكتابة D:\cover.txt للغلاف | خلل استدعاء all_tamem_t لـ REP-018 وخطأ إعداد Trasal |
| OPS-006 | مراقبة المهل المتأخرة وتمديدها | روتين متابعة يومي/أسبوعي | wared_rd_atention, sader_rd_atention, edit_atten, edit_atten_s | متابعة واجبات الرد غير المربوطة وتمديد المهلة مع إدراج ملاحظة إجبارية بـ notes | تأخر 34.76% في tamem_sub وبقاء 673 مفتوحة بلا إغلاق |
| OPS-007 | مراقبة انتهاء صلاحية الوثائق المؤرشفة | روتين متابعة دوري | arch_attention, arc_atten, arc_atten2 | فحص تواريخ انتهاء المستندات (atten_date) وتجديدها عبر arc_atten2 | يعتمد على الفحص اليدوي للشاشة دون تنبيه بريد/SMS آلي |
| OPS-008 | النسخ الاحتياطي التلقائي عند نهاية اليوم/الجلسة | إغلاق اليوم / الجلسة (Period Close) | g_mainform_FormClosing (عند u_bak_ok=True) -> backup | إظهار رسالة تأكيد النسخ الاحتياطي قبل الإغلاق وحفظ .bak في D:\Backup\ | يتطلب ضغط المستخدم وفشل مؤكد إذا غاب قرص D:\Backup\ |
| OPS-009 | النسخ الاحتياطي والاستعادة اليدوية للطوارئ | صيانة إدارية / طوارئ | backup.Button1_Click, restor | استعلام sys.databases وتنفيذ BACKUP/RESTORE DATABASE لـ SQL Server | يمتلكها USR-13 فقط (copydb=True) وتخزن محلياً على D:\Backup\ |
| OPS-010 | التبديل والإغلاق السنوي (السنة الهجرية/المالية) | إغلاق سنوي (Period Close) | years, user_year_h, userscontrol | فتح سنة جديدة وتفويض المستخدمين لها في user_year_h | معطل في tamem بسبب تثبيت h_yr=1447 برمجياً + تصفير t_id=1 سبب تصادماً |
| OPS-011 | استيراد مجلدات الأرشيف وتصديرها جماعياً | صيانة أرشفة (Batch Ops) | arch_folder.ProcessDirectory, files_out | بناء شجرة w_s_kind من القرص وتصدير المرفقات via out_wared/out_sader | تصدير files_out ينهار دوماً بـ Win32Exception! |
| OPS-012 | صيانة الحسابات والصلاحيات والهيكل والمرجعيات | صيانة إدارية دورية | props, userscontrol, add_u_folder, add_u_sender, emplo, *_in | إدارة الـ 116 عموداً وتفويض المرسلين وصيانة الإدارات/الأقسام والجهات والحالات | غياب شاشة صيانة hikal_flow (تعديل SQL يدوي)؛ عطل add_u_arch لغياب الجدولين |
| OPS-013 | تدوير البيانات وإعادة ضبط كلمة المرور | صيانة مستخدم | user_edit, userscontrol | تغيير كلمة مرور المستخدم أو إيقاف حسابه (stop=1) | تخزين كلمات المرور نصاً صريحاً دون سياسة تعقيد أو انتهاء |
| OPS-014 | التعامل مع تعطل الاتصال وإصلاح التاريخ | صيانة دعم فني | intro, fix_date, ConnectionStringDialogTest | إعادة توليد conn.txt المشفر بـ MD5("123") وتعديل تنسيق تاريخ ويندوز | اعتماد أدوات مساعدة تكشف كلمة مرور الخادم في مصممها |
