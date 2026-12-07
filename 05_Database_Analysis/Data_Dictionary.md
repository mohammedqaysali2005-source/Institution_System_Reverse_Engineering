# قاموس البيانات ومواصفات الجداول الشاملة (Data Dictionary — PH-05)

**المرحلة:** PH-05 | **قاموس الأعمدة الـ 766 الكامل:** [Data_Dictionary.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/Data_Dictionary.xlsx)

> يغطي هذا المستند الخصائص الـ 21 الكاملة لكل جدول من جداول قاعدة `Amran` الـ **40** (TBL-001..TBL-040)، بينما يحوي ملف Excel المرفق مصفوفة الأعمدة الـ **766** التفصيلية عموداً بعمود.

## TBL-001: `dbo.aksam` (مرجعي أقسام (Reference))
- **الغرض:** دليل الأقسام والوحدات الإدارية الفرعية
- **المفتاح الأساسي (PK):** k_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 71
- **الأعمدة والأنواع:** k_oto, k_nom, k_name, ext — *توزيع الأنواع:* int(1), nvarchar(3) — *القيم الخالية:* Nullable: 3 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_aksam [CLUSTERED] (k_oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `aksam, koko, props`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 71 صفاً؛ 4 صفوف بمسافات طرفية و21 بمسافات متكررة؛ تقرأه الشاشة المكررة koko
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-002: `dbo.aksamSajal` (مرجعي معزول (Orphan/Legacy Lookup))
- **الغرض:** قائمة إدارات وأقسام مخصصة لوحدة السجل أو RepSajal.exe المفقود
- **المفتاح الأساسي (PK):** لا يوجد (HEAP) | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 19
- **الأعمدة والأنواع:** id, edaraName, kasmName — *توزيع الأنواع:* int(1), nvarchar(2) — *القيم الخالية:* Nullable: 2 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: لا توجد قيود
- **الفهارس:** (HEAP) [HEAP] ()
- **الوحدات والشاشات المرتبطة:** MOD-07/Unwired -> `لا يوجد في EXE الرئيسي`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 19 صفاً؛ بدون Primary Key (HEAP) وبلا أي استعلام في EXE الرئيسي
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `PARTIALLY_VERIFIED`

## TBL-003: `dbo.barcode` (تهيئة باركود (Config/Printing))
- **الغرض:** إعدادات أبعاد وخطوط وتصميم ملصق الباركود الافتراضي (73 عموداً)
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 1
- **الأعمدة والأنواع:** oto, descr, top_marg, left_marg, r_marg, par_wide, par_hight, printer_list, Check1, Check2, Check3, Check4 (+61 أعمدة) — *توزيع الأنواع:* int(40), nvarchar(14), bit(18), image(1) — *القيم الخالية:* Nullable: 72 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_barcode [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-09 -> `barcode, Form1, hawel, print_arch, print_barcode, sader, userscontrol`
- **حساسية البيانات:** عام تقني | **ملاحظات الجودة:** صف وحيد؛ br_img من نوع image؛ توابع دوال بمسميات أصناف مبيعات (CreateArtikelBarcodePrintJob)
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-004: `dbo.docx_Files` (أرشفة/قوالب Word (Legacy/Archival))
- **الغرض:** حفظ مستندات Word لقالب Doc.exe المفقود
- **المفتاح الأساسي (PK):** autoId | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** autoId, id, tbl_kind, id_ky, files2 — *توزيع الأنواع:* int(1), uniqueidentifier(1), nvarchar(2), varbinary(1) — *القيم الخالية:* Nullable: 3 | NOT NULL: 2
- **القيم الافتراضية والقيود:** Defaults: id=(newid()) | Constraints: DEFAULT_CONSTRAINT: 1, PRIMARY_KEY_CONSTRAINT: 1, UNIQUE_CONSTRAINT: 1
- **الفهارس:** PK_docx_Files [CLUSTERED] (autoId) • UQ__docx_Files__3213E83EEC658F2F [NONCLUSTERED] (id)
- **الوحدات والشاشات المرتبطة:** MOD-07 (Doc.exe) -> `لا يوجد في EXE الرئيسي`
- **حساسية البيانات:** سرية محتملة | **ملاحظات الجودة:** 0 صف في Amran؛ غير مربوط بأي شاشة داخل EXE الرئيسي؛ يملك قيد Unique على id
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-005: `dbo.e_mail` (تهيئة وبريد Outlook (Communication))
- **الغرض:** قراءة أو تخزين تهيئة البريد أو رسائل Outlook المستوردة
- **المفتاح الأساسي (PK):** nom | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** nom, id_m, Priority_m, Attachment_m, Read_m, Flag_m, Subject_m, From_m, to_m, Sent_m, Received_m, tag_m (+3 أعمدة) — *توزيع الأنواع:* int(5), nvarchar(8), datetime(2) — *القيم الخالية:* Nullable: 14 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_e_mail [CLUSTERED] (nom)
- **الوحدات والشاشات المرتبطة:** MOD-08 -> `t_outlook`
- **حساسية البيانات:** سرية عالية (اعتمادات/بريد) | **ملاحظات الجودة:** 0 صف في Amran؛ استعلام يتيم في t_outlook
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-006: `dbo.edarat` (مرجعي إدارات (Reference))
- **الغرض:** دليل الإدارات العامة بالهيئة
- **المفتاح الأساسي (PK):** e_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 29
- **الأعمدة والأنواع:** e_oto, e_nom, e_name — *توزيع الأنواع:* int(1), nvarchar(2) — *القيم الخالية:* Nullable: 2 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_edarat [CLUSTERED] (e_oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `edarat, props`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 29 صفاً؛ تشويه نصي بمسافات داخلية في 17 صفاً
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-007: `dbo.gehat` (مرجعي جهات ومواضع (Reference))
- **الغرض:** دليل الجهات الخارجية/الداخلية أو المناطق المربوطة بالمراسلات
- **المفتاح الأساسي (PK):** g_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 48
- **الأعمدة والأنواع:** g_oto, g_nom, g_nam, g_mobile, g_tel, g_fax, g_adress, g_email, rass — *توزيع الأنواع:* int(1), nvarchar(8) — *القيم الخالية:* Nullable: 8 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_gehat [CLUSTERED] (g_oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `geha_in, gehat, multi_sader, props`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 48 صفاً؛ لا يُفرض اختياره في tamem مما ترك 53.95% من tamem.geha فارغاً أو 0 أو نقطة
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-008: `dbo.halat` (مرجعي حالات (Reference))
- **الغرض:** قائمة حالات الإيقاف والتعليق والإنهاء للمعاملات
- **المفتاح الأساسي (PK):** لا يوجد (HEAP) | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 21
- **الأعمدة والأنواع:** oto, hala — *توزيع الأنواع:* int(1), nvarchar(1) — *القيم الخالية:* Nullable: 1 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: لا توجد قيود
- **الفهارس:** (HEAP) [HEAP] ()
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `halat, props`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 21 صفاً؛ بدون PK (HEAP)؛ 8 حالات غير مستخدمة وتكرارات دلالية لأسباب التوقف
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-009: `dbo.hikal` (هيكل وموظفين (Org/Directory))
- **الغرض:** دليل الموظفين ومواقعهم في الإدارات والأقسام وصلاحية المدير (moder)
- **المفتاح الأساسي (PK):** k_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 16
- **الأعمدة والأنواع:** k_oto, u_nom, edara, kesm_name, emplo_name, ext, e_email, rass, jawal, ppar, moder, k_nom — *توزيع الأنواع:* int(1), nvarchar(10), bit(1) — *القيم الخالية:* Nullable: 11 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_hikal [CLUSTERED] (k_oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `add_u_folder, add_u_sender, all_sader, all_sader_t, all_tamem, all_tamem_t, all_wared, all_wared_t, emplo, haikal_in, k_taslem, k_taslem_w, maillist, pass, props, sader, sader_rd_atention, tawgih_sader, tawgih_tamem, tawgih_wared, wared, wared_rd_atention`
- **حساسية البيانات:** داخلي تشغيلي (أسماء ومناصب) | **ملاحظات الجودة:** 16 صفاً حالياً؛ تم حذف 11+ معرفاً تاريخياً مما أفقد 62.47% من tamem_sub مرجعيتها
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-010: `dbo.hikal_flow` (محرك مسارات (Workflow Config))
- **الغرض:** مصفوفة خط السير القياسي (3 مشاريع × 56 خطوة) لتوجيه معاملات السجل العقاري
- **المفتاح الأساسي (PK):** k_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 56
- **الأعمدة والأنواع:** k_oto, u_nom, edara, kesm_name, emplo_name, ext, e_email, rass, jawal, ppar, moder, flow (+4 أعمدة) — *توزيع الأنواع:* int(1), nvarchar(12), bit(3) — *القيم الخالية:* Nullable: 15 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_hikal_flow [CLUSTERED] (k_oto)
- **الوحدات والشاشات المرتبطة:** MOD-02 / MOD-06 -> `tawgih_tamem`
- **حساسية البيانات:** داخلي تشغيلي | **ملاحظات الجودة:** 56 صفاً؛ الحقول معكوسة دلالياً (to_edara/to_kasm المرسل و edara/kesm المستلم)؛ بلا IDENTITY وبلا واجهة صيانة
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-011: `dbo.logs` (تدقيق دخول (Audit Log))
- **الغرض:** توثيق محاولات الدخول عبر الشبكة وعنوان IP واسم الجهاز والوقت
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 6
- **الأعمدة والأنواع:** oto, ip, user_name, m_name, date_time, msg, apr, loc — *توزيع الأنواع:* int(1), nvarchar(4), datetime(1), bit(2) — *القيم الخالية:* Nullable: 7 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_logs [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-01 / MOD-06 -> `userscontrol`
- **حساسية البيانات:** داخلي أمني (عناوين IP وأسماء أجهزة ومستخدمين) | **ملاحظات الجودة:** 6 صفوف فقط من 2024-10-07 إلى 2026-11-29؛ date_time من نوع datetime
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-012: `dbo.mail_out` (سجل تواصل خارجي (Communication Log))
- **الغرض:** توثيق رسائل البريد الإلكتروني الصادرة وربطها بالمعاملة id_ky
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** oto, tabel_kind, id_ky, from_u_nom, to_u_nom, to_edara, to_kesm_name, to_emplo_name, Attachment, ReseverEmail, MailSubject, MessageBody (+3 أعمدة) — *توزيع الأنواع:* int(1), nvarchar(12), date(1), time(1) — *القيم الخالية:* Nullable: 14 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_mail_out [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-08 -> `all_sader, all_tamem, all_wared, all_wared_t, sader, sader_inbox, SendEMail1, tamem, tamem_inbox, wared, wared_inbox, wared_rd_atention`
- **حساسية البيانات:** حساسة (عناوين بريد ومحتوى رسائل) | **ملاحظات الجودة:** 0 صف في Amran؛ تحاول دوال الحذف مسحه عند حذف المعاملة
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-013: `dbo.malfat` (مرجعي ملفات (Reference))
- **الغرض:** قائمة تصنيفات الملفات والمستندات
- **المفتاح الأساسي (PK):** m_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 6
- **الأعمدة والأنواع:** m_oto, m_nom, m_name — *توزيع الأنواع:* int(1), nvarchar(2) — *القيم الخالية:* Nullable: 2 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_malfat [CLUSTERED] (m_oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `malafat, props`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 6 صفوف؛ مستقر
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-014: `dbo.mashro` (مرجعي مشاريع (Reference))
- **الغرض:** قائمة أنواع مشاريع التسجيل العقاري الثلاثة (أولي، قبل 2019، بعد 2019)
- **المفتاح الأساسي (PK):** msh_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 3
- **الأعمدة والأنواع:** msh_oto, msh_nom, msh_name — *توزيع الأنواع:* int(2), nvarchar(1) — *القيم الخالية:* Nullable: 2 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_mashro [CLUSTERED] (msh_oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `mash_in, mashroo, props`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 3 صفوف؛ متطابق مع مسارات hikal_flow و tamem.project
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-015: `dbo.momlah` (مرجعي أنواع معاملات (Reference))
- **الغرض:** دليل مسميات وأنواع المعاملات الإدارية/العقارية
- **المفتاح الأساسي (PK):** mo_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 9
- **الأعمدة والأنواع:** mo_oto, mo_nom, mo_name — *توزيع الأنواع:* int(1), nvarchar(2) — *القيم الخالية:* Nullable: 2 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_momlah [CLUSTERED] (mo_oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `momlah, props`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 9 صفوف؛ مستقر
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-016: `dbo.morfakat` (قائمة مرفقات البريد (Mail/Archival))
- **الغرض:** قائمة المرفقات الجاهزة للإرسال في شاشة البريد الإلكتروني SendEMail1
- **المفتاح الأساسي (PK):** nom | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** nom, k_nom, w_s_kind, namee, bayan, memo2 — *توزيع الأنواع:* int(1), nvarchar(5) — *القيم الخالية:* Nullable: 5 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_morfakat [CLUSTERED] (nom)
- **الوحدات والشاشات المرتبطة:** MOD-08 -> `SendEMail1`
- **حساسية البيانات:** داخلي | **ملاحظات الجودة:** 0 صف في Amran؛ جدول مهمل أو غير مستخدم محلياً
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-017: `dbo.multi_barcode` (تهيئة باركود متعدد (Config/Printing))
- **الغرض:** قوالب طباعة الباركود المتعددة المخصصة
- **المفتاح الأساسي (PK):** br_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 2
- **الأعمدة والأنواع:** br_oto, br_id, br_rass, br_rass2, br_img_path, br_size, br_img — *توزيع الأنواع:* int(1), nvarchar(5), image(1) — *القيم الخالية:* Nullable: 6 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_multi_barcode [CLUSTERED] (br_oto)
- **الوحدات والشاشات المرتبطة:** MOD-09 -> `barcode, print_barcode`
- **حساسية البيانات:** عام تقني | **ملاحظات الجودة:** صفان فقط؛ br_img من نوع image
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-018: `dbo.notes` (تفاصيل ملاحظات (Detail/Audit))
- **الغرض:** جدول الملاحظات المشترك للمعاملات (tamem/wared/sader) عبر المعرف النصي id_ky و tbl_kind
- **المفتاح الأساسي (PK):** n_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 11129
- **الأعمدة والأنواع:** n_oto, tbl_kind, id_ky, n_datetime, h_date, nots, emplo_name, yr — *توزيع الأنواع:* int(2), nvarchar(5), datetime(1) — *القيم الخالية:* Nullable: 7 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_notes [CLUSTERED] (n_oto)
- **الوحدات والشاشات المرتبطة:** MOD-02/03/04 -> `all_sader, all_tamem, all_wared, all_wared_t, edit_atten, edit_atten_s, sader, sader_inbox, taked, taked_s, taked_t, tamem, tamem_inbox, tawgih_sader, tawgih_tamem, tawgih_wared, w_note, wared, wared_inbox, wared_rd_atention`
- **حساسية البيانات:** داخلي تشغيلي (ملاحظات وتأكيدات استلام) | **ملاحظات الجودة:** 3,564 يتيماً لـ tamem + 5,291 يتيماً لـ wared؛ تلوث 2,004 صفاً موسومة wared وهي لـ tamem بنسبة 99.8%
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-019: `dbo.prop` (تهيئة عامة (System Config))
- **الغرض:** جدول الإعدادات المركزية للنظام (70 عموداً)؛ يتحكم في share_on و faw والمسارات
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 1
- **الأعمدة والأنواع:** oto, copmpany_a, copmpany_e, eta, ete, logo, v_hed_1, v_hed_2, taz, mobile_sender, mobile_name, mobile_pass (+58 أعمدة) — *توزيع الأنواع:* int(8), nvarchar(37), bit(24), image(1) — *القيم الخالية:* Nullable: 69 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_prop [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-01 / MOD-06 -> `contorolform, props`
- **حساسية البيانات:** حساسة جداً (مسارات شبكة، بريد SMTP، إعدادات SMS، شعار الهيئة) | **ملاحظات الجودة:** صف وحيد؛ 8 أعمدة NULL 100%؛ عمود logo_img من نوع image؛ أسماء بقايا أرشفة قديمة | أعمدة فارغة 100%: taz, mobile_sender, mobile_name, mobile_pass, arch_path1, arch_path2, arch_path3, taksem_kind
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-020: `dbo.PropRequest` (بوابة عقار معزولة (Unwired Subsystem))
- **الغرض:** رؤوس طلبات عقارية لبوابة أو وحدة مستقلة غير متصلة بـ 11نظام تراسل 2022.exe
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 133
- **الأعمدة والأنواع:** oto, RequestID, RequestType, RequestLink, RequestName, RequestMemo, RequestLinkTable, RequestTemplata, RequestTemplataLok — *توزيع الأنواع:* int(1), nvarchar(7), bit(1) — *القيم الخالية:* Nullable: 8 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: RequestID=((0)) • RequestLink=('') • RequestLinkTable=('') • RequestMemo=('') • RequestName=('') • RequestTemplata=('') • RequestTemplataLok=((0)) • RequestType=('') | Constraints: DEFAULT_CONSTRAINT: 8, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_PropRequest [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** Unwired -> `لا يوجد في EXE الرئيسي`
- **حساسية البيانات:** حساسة محتملة (طلبات عقارية) | **ملاحظات الجودة:** 133 صفاً؛ 8 قيود DEFAULT مدمجة؛ لا توجد شاشة تستعلمه في النظام الرئيسي (OQ-001)
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `PARTIALLY_VERIFIED`

## TBL-021: `dbo.PropRequestSub` (بوابة عقار معزولة (Unwired Detail))
- **الغرض:** خطوات ومواقع الموافقة وإشعارات SMS/Email لطلبات PropRequest
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 653
- **الأعمدة والأنواع:** oto, RequestSubID, RequestID, RequestStep, PositionID, PositionName, PositionPerID, SMSToMe, SMSToNext, EmailToNext — *توزيع الأنواع:* int(5), nvarchar(2), bit(3) — *القيم الخالية:* Nullable: 9 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: EmailToNext=((0)) • PositionID=((0)) • PositionName=('') • PositionPerID=((0)) • RequestID=((0)) • RequestStep=((0)) • RequestSubID=((0)) • SMSToMe=((0)) • SMSToNext=((0)) | Constraints: DEFAULT_CONSTRAINT: 9, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_PropRequestSub [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** Unwired -> `لا يوجد في EXE الرئيسي`
- **حساسية البيانات:** داخلي تشغيلي (إعدادات تنبيه وتوقيع) | **ملاحظات الجودة:** 653 صفاً؛ 9 قيود DEFAULT؛ غير مستخدم في EXE الرئيسي
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `PARTIALLY_VERIFIED`

## TBL-022: `dbo.PropStructure` (بوابة عقار معزولة (Unwired Lookup))
- **الغرض:** تعريف الهيكل التنظيمي والمراتب الخاص بنظام PropRequest
- **المفتاح الأساسي (PK):** ST_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 31
- **الأعمدة والأنواع:** ST_oto, PositionID, PositionPerID, PositionName, Degree — *توزيع الأنواع:* int(4), nvarchar(1) — *القيم الخالية:* Nullable: 4 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: PositionID=((0)) • PositionName=('') • PositionPerID=((0)) | Constraints: DEFAULT_CONSTRAINT: 3, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_PropStructure [CLUSTERED] (ST_oto)
- **الوحدات والشاشات المرتبطة:** Unwired -> `لا يوجد في EXE الرئيسي`
- **حساسية البيانات:** عام مؤسسي | **ملاحظات الجودة:** 31 صفاً؛ 3 قيود DEFAULT؛ معزول عن hikal الرئيسي
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `PARTIALLY_VERIFIED`

## TBL-023: `dbo.QRCode` (وسائط QR (Config/BLOB))
- **الغرض:** تخزين صور رموز الاستجابة السريعة QR ثنائياً
- **المفتاح الأساسي (PK):** لا يوجد (HEAP) | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 1
- **الأعمدة والأنواع:** tt_id, qr — *توزيع الأنواع:* nvarchar(1), image(1) — *القيم الخالية:* Nullable: 2 | NOT NULL: 0
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: لا توجد قيود
- **الفهارس:** (HEAP) [HEAP] ()
- **الوحدات والشاشات المرتبطة:** MOD-09 (Unwired) -> `لا يوجد في EXE الرئيسي`
- **حساسية البيانات:** عام تقني | **ملاحظات الجودة:** صف وحيد؛ بدون Primary Key (HEAP)؛ العمود qr من نوع image؛ بلا واجهة قراءة في EXE الرئيسي
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `PARTIALLY_VERIFIED`

## TBL-024: `dbo.rodod` (تفاصيل ردود (Detail/Audit))
- **الغرض:** جدول الردود الميدانية والقانونية المربوطة برقم الإحالة oto_sub ونوع الجدول tbl_kind
- **المفتاح الأساسي (PK):** rd_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 4825
- **الأعمدة والأنواع:** rd_oto, tbl_kind, oto_sub, rd_nom, date_rd, time_out, emplo_name — *توزيع الأنواع:* int(3), nvarchar(2), date(1), time(1) — *القيم الخالية:* Nullable: 6 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_rodod [CLUSTERED] (rd_oto)
- **الوحدات والشاشات المرتبطة:** MOD-02/03/04 -> `all_rodod, tawgih_sader, tawgih_tamem, tawgih_wared`
- **حساسية البيانات:** حساسة جزئياً (نصوص ردود إدارية وقانونية) | **ملاحظات الجودة:** 391 يتيماً عن tamem_sub + 1 عن wared_sub؛ تغفل دوال الحذف dell_* حذفه بالكامل
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-025: `dbo.sader` (معاملة رئيسية (Core Header))
- **الغرض:** رأس المراسلات الصادرة الفردية والمتعددة والربط الثنائي بالوارد
- **المفتاح الأساسي (PK):** s_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** s_oto, s_general_kind, s_place_kind, s_id, s_tak, id_ky, s_b_date, s_m_date, s_time, s_kind, s_geha, s_geha_nom (+34 أعمدة) — *توزيع الأنواع:* int(7), nvarchar(31), date(4), time(1), bit(1), datetime(2) — *القيم الخالية:* Nullable: 45 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: DateCreated=(getdate()) • project=('') | Constraints: DEFAULT_CONSTRAINT: 2, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_sader [CLUSTERED] (s_oto)
- **الوحدات والشاشات المرتبطة:** MOD-04 -> `all_sader, all_sader_t, edit_atten_s, k_taslem, multi_sader, new_sader, regest, sader, sader_inbox, sader_rd_atention, tawgih_sader, wared`
- **حساسية البيانات:** حساسة محتملة (موضوعات ومستلمين) | **ملاحظات الجودة:** 0 صف في Amran؛ خطأ برمجي يقرأ u_wared_sms_1 داخل شاشة sader
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-026: `dbo.sader_sub` (تفاصيل إحالة (Detail/Workflow))
- **الغرض:** خطوات مراجعة واعتماد المراسلات الصادرة داخلياً
- **المفتاح الأساسي (PK):** oto_sub | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** oto_sub, id_ky_sub, t_id, b_date, m_date, t_time, from_u_nom, from_edara, from_kesm_name, from_emplo_name, to_u_nom, to_edara (+22 أعمدة) — *توزيع الأنواع:* int(5), nvarchar(16), date(3), time(1), bit(5), datetime(1), smalldatetime(2), text(1) — *القيم الخالية:* Nullable: 33 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: tanbeh=((0)) | Constraints: DEFAULT_CONSTRAINT: 1, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_sader_sub [CLUSTERED] (oto_sub)
- **الوحدات والشاشات المرتبطة:** MOD-04 -> `all_sader, all_sader_t, k_taslem, sader, sader_inbox, t_op_rd_s, taked_s, tawgih_sader`
- **حساسية البيانات:** داخلي تشغيلي | **ملاحظات الجودة:** 0 صف في Amran؛ خلل taked_s يغفل SureDone=1 و tawgih_sader يغفل enjaz
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-027: `dbo.sms_out` (سجل تواصل خارجي (Communication Log))
- **الغرض:** سجل رسائل الجوال النصية SMS المرسلة عبر بوابة mobily.ws
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** oto, emplo_name, U_username, sms, to_emplo_name, numbers, send_date, numbersall, txtMessage — *توزيع الأنواع:* int(1), nvarchar(6), datetime(1), text(1) — *القيم الخالية:* Nullable: 8 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_sms_out [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-08 -> `sendsms`
- **حساسية البيانات:** حساسة (أرقام جوالات ونصوص إشعار) | **ملاحظات الجودة:** 0 صف في Amran؛ حقل numbersall من نوع text مهجور
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-028: `dbo.sms_temp` (قوالب رسائل (Reference/Config))
- **الغرض:** قوالب النصوص الجاهزة للرسائل القصيرة SMS
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 2
- **الأعمدة والأنواع:** oto, temp_id, temp_desc — *توزيع الأنواع:* int(1), nvarchar(2) — *القيم الخالية:* Nullable: 2 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_sms_temp [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-08 -> `sms_temp`
- **حساسية البيانات:** عام داخلي | **ملاحظات الجودة:** صفان فقط؛ يُدار الحذف فقط من شاشة sms_temp
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-029: `dbo.sub_sender` (تفويض مرسلين (Security/Delegation))
- **الغرض:** تخزين صلاحيات التوجيه/الإرسال بالنيابة بين الموظفين
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** oto, main_u_nom, U_username, u_nom, edara, kesm_name, emplo_name — *توزيع الأنواع:* int(1), nvarchar(6) — *القيم الخالية:* Nullable: 6 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_sub_sender [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `add_u_sender`
- **حساسية البيانات:** حساسة أمنياً | **ملاحظات الجودة:** 0 صف محلياً؛ تعتمد عليه شاشة add_u_sender
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-030: `dbo.tamem` (معاملة رئيسية (Core Header))
- **الغرض:** رأس معاملات السجل العقاري والتعاميم (مستخدم فعلياً لطلبات الجمهور العقارية)
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 532
- **الأعمدة والأنواع:** oto, t_id, id_ky, t_taksem, b_date, m_date, t_time, title, t_subject, notes, geha_id, geha (+16 أعمدة) — *توزيع الأنواع:* int(6), nvarchar(17), date(1), time(1), text(1), datetime(2) — *القيم الخالية:* Nullable: 26 | NOT NULL: 2
- **القيم الافتراضية والقيود:** Defaults: DateCreated=(getdate()) • etaha=('') | Constraints: DEFAULT_CONSTRAINT: 2, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_tamem [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-02 -> `all_tamem, all_tamem_t, tamem, tamem_inbox, tawgih_tamem`
- **حساسية البيانات:** حساسة (PII: أسماء مواطنين، هويات، جوالات) | **ملاحظات الجودة:** تلوث geha 53.95%؛ edit_hala فارغ 100%؛ تقف عند 1444هـ باستثناء صف 1446هـ؛ 200 بلا إحالات؛ عمود text مهجور | أعمدة فارغة 100%: branch_id, edit_hala
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-031: `dbo.tamem_sub` (تفاصيل إحالة (Detail/Workflow))
- **الغرض:** خطوات الإحالة والتوجيه والتداول المتسلسل لمعاملات tamem مع شجرة ParentFieldName
- **المفتاح الأساسي (PK):** oto_sub | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 5236
- **الأعمدة والأنواع:** oto_sub, id_ky_sub, t_id, b_date, m_date, t_time, from_u_nom, from_edara, from_kesm_name, from_emplo_name, to_u_nom, to_edara (+24 أعمدة) — *توزيع الأنواع:* int(7), nvarchar(16), date(3), time(1), bit(5), datetime(1), smalldatetime(2), text(1) — *القيم الخالية:* Nullable: 34 | NOT NULL: 2
- **القيم الافتراضية والقيود:** Defaults: enjaz=((0)) • SureDone=((0)) • tanbeh=((0)) | Constraints: DEFAULT_CONSTRAINT: 3, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_tamem_sub [CLUSTERED] (oto_sub)
- **الوحدات والشاشات المرتبطة:** MOD-02 -> `all_tamem, all_tamem_t, t_op_rd, taked_t, tamem, tamem_inbox, tawgih_tamem`
- **حساسية البيانات:** داخلي تشغيلي (حساسة جزئياً للمحتوى) | **ملاحظات الجودة:** 3,090 يتيماً بلا رأس في tamem؛ 102 رابط أب مكسور؛ 3,271 بموظف محذوف من hikal؛ 78 مدة سالبة؛ 10 بأصفار عند منتهيه | أعمدة فارغة 100%: datein
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-032: `dbo.Tb_Files` (أرشفة ومرفقات (Archival/BLOB))
- **الغرض:** مستودع المرفقات والوثائق المؤرشفة (محتوى BLOB + مسارات قرصية + تواريخ انتهاء)
- **المفتاح الأساسي (PK):** autoId | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 3
- **الأعمدة والأنواع:** autoId, id, doc_Id, id_ky, Files, FileName, FileNameUnique, Descriptions, exctenseions, Date_Add, edara, kesm (+26 أعمدة) — *توزيع الأنواع:* int(3), uniqueidentifier(1), nvarchar(28), image(1), datetime(2), varbinary(1), bit(1), date(1) — *القيم الخالية:* Nullable: 36 | NOT NULL: 2
- **القيم الافتراضية والقيود:** Defaults: id=(newid()) | Constraints: DEFAULT_CONSTRAINT: 1, PRIMARY_KEY_CONSTRAINT: 1, UNIQUE_CONSTRAINT: 1
- **الفهارس:** PK_Tb_Files [CLUSTERED] (autoId) • UQ__Tb_Files__3213E83EEC658F2F [NONCLUSTERED] (id)
- **الوحدات والشاشات المرتبطة:** MOD-05 -> `all_sader, all_tamem, all_wared, all_wared_t, arc_atten2, arch_attention, arch_search, arch_search_faw, cls_Tb_Files, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchive, GornalArchiveIn, ins_file, mailfiles, props, sader, sader_inbox, tamem, tamem_inbox, tawgih_sader, tawgih_tamem, tawgih_wared, wared, wared_inbox, wared_rd_atention`
- **حساسية البيانات:** سرية عالية (صور وثائق وعقود رسمية) | **ملاحظات الجودة:** 3 صفوف فقط تشغل 13.02MB؛ Files(image)=0/3 مقابل files2(varbinary)=3/3؛ تكرار حقلَي تخزين؛ 16+ عموداً مهملة | أعمدة فارغة 100%: Update_User, Update_date, atten_date, full_path, atten_date_h
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-033: `dbo.user_year_h` (صلاحيات سنوات (Security/Scope))
- **الغرض:** تحديد السنوات المالية/الهجرية المسموح لكل مستخدم العمل عليها
- **المفتاح الأساسي (PK):** oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 1
- **الأعمدة والأنواع:** oto, U_username, yr, hr — *توزيع الأنواع:* int(3), nvarchar(1) — *القيم الخالية:* Nullable: 3 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_user_year_h [CLUSTERED] (oto)
- **الوحدات والشاشات المرتبطة:** MOD-06 -> `userscontrol`
- **حساسية البيانات:** حساسة أمنياً | **ملاحظات الجودة:** صف وحيد محلياً؛ 12 من 13 مستخدماً بدون سجل صريح
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-034: `dbo.users` (هوية وصلاحيات (Security/IAM))
- **الغرض:** حسابات المستخدمين وكلمات المرور ومصفوفة الصلاحيات الـ 116 وبريد الموظف
- **المفتاح الأساسي (PK):** id | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 13
- **الأعمدة والأنواع:** id, U_username, U_pasward, u_level, u_level2, emplo_id, emplo_edara, emplo_kesm, emplo_name, stop, u_mobile, u_email (+121 أعمدة) — *توزيع الأنواع:* int(1), nvarchar(13), bit(117), datetime2(2) — *القيم الخالية:* Nullable: 132 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: new_op1=((0)) • new_op2=((0)) | Constraints: DEFAULT_CONSTRAINT: 2, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_users [CLUSTERED] (id)
- **الوحدات والشاشات المرتبطة:** MOD-01 / MOD-06 -> `all_sader, all_sader_t, all_tamem, all_tamem_t, all_wared, all_wared_t, k_taslem, k_taslem_w, pass, props, sader, sader_rd_atention, user_edit, users_2, userscontrol, wared, wared_rd_atention`
- **حساسية البيانات:** سرية حرجة (أسماء دخول + كلمات مرور نصية + 116 صلاحية) | **ملاحظات الجودة:** 13 مستخدماً؛ كلمات مرور Plaintext بالكامل؛ 116 عمود bit غير مطبعة؛ 5 أعمدة تدقيق/بريد NULL 100% | أعمدة فارغة 100%: u_email_pass, user_name_in, user_date_in, user_name_mod, user_date_mod
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-035: `dbo.Visitors` (مهمل / غير مستخدم (Legacy Empty))
- **الغرض:** سجل الزوار والاستقبال (هيكل مخصص فارغ بالكامل)
- **المفتاح الأساسي (PK):** لا يوجد (HEAP) | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** SideNo, AutoNo, YearNo, invdate, TimeIn, TimeOut, VistorName, VistorName2, IdentityType, IdentityNo, SideIssue, PlaceIssue (+11 أعمدة) — *توزيع الأنواع:* int(2), nvarchar(20), datetime(1) — *القيم الخالية:* Nullable: 23 | NOT NULL: 0
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: لا توجد قيود
- **الفهارس:** (HEAP) [HEAP] ()
- **الوحدات والشاشات المرتبطة:** None -> `لا يوجد في EXE الرئيسي`
- **حساسية البيانات:** حساسة محتملة لو فُعل (زيارات) | **ملاحظات الجودة:** 0 صف؛ بدون PK (HEAP)؛ بلا أي استخدام بالنسخة (OQ-004)
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `PARTIALLY_VERIFIED`

## TBL-036: `dbo.w_eng` (مهمل / ميداني مفقود (Legacy Empty))
- **الغرض:** جدول يُرجَّح ارتباطه بالوحدة المفقودة \Eng.exe (أعمال المهندسين الميدانية)
- **المفتاح الأساسي (PK):** لا يوجد (HEAP) | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** id, w_id, w_name, w_en, w_date, w_day, tam — *توزيع الأنواع:* int(1), nvarchar(5), bit(1) — *القيم الخالية:* Nullable: 7 | NOT NULL: 0
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: لا توجد قيود
- **الفهارس:** (HEAP) [HEAP] ()
- **الوحدات والشاشات المرتبطة:** MOD-07 (Eng.exe?) -> `لا يوجد في EXE الرئيسي`
- **حساسية البيانات:** داخلي تشغيلي | **ملاحظات الجودة:** 0 صف؛ بدون PK (HEAP)؛ غياب الملف التنفيذي \Eng.exe (OQ-003/004)
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `PARTIALLY_VERIFIED`

## TBL-037: `dbo.w_s_kind` (أرشفة وهيكلية (Reference/Hierarchy))
- **الغرض:** شجرة مجلدات الأرشفة الإلكترونية وتحديد الحذف المنطقي dell
- **المفتاح الأساسي (PK):** nom | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 13
- **الأعمدة والأنواع:** nom, id, p_id, w_s, full_path, emplo_id, DateCreated, dell — *توزيع الأنواع:* int(3), nvarchar(3), datetime(1), bit(1) — *القيم الخالية:* Nullable: 7 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: DateCreated=(getdate()) • dell=('False') | Constraints: DEFAULT_CONSTRAINT: 2, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_w_s_kinds [CLUSTERED] (nom)
- **الوحدات والشاشات المرتبطة:** MOD-05 -> `arch_attention, arch_folder, arch_search, files_out, frm_attchmentsMange_2, ins_file, ins_folder, props, SendEMail1`
- **حساسية البيانات:** داخلي | **ملاحظات الجودة:** 13 صفاً؛ اسم PK شاذ PK_w_s_kinds بالجمع؛ DateCreated من نوع datetime
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-038: `dbo.w_s_kind_perm` (صلاحيات أرشفة (Access Control))
- **الغرض:** صلاحيات وصول الموظفين لمجلدات الشجرة w_s_kind
- **المفتاح الأساسي (PK):** ioto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 0
- **الأعمدة والأنواع:** ioto, w_s_id, U_username, u_nom, edara, kesm_name, emplo_name, perm_kind — *توزيع الأنواع:* int(1), nvarchar(7) — *القيم الخالية:* Nullable: 7 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: لا يوجد | Constraints: PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_w_s_kind_perm [CLUSTERED] (ioto)
- **الوحدات والشاشات المرتبطة:** MOD-05 -> `add_u_folder, add_u_sender, arch_folder, props`
- **حساسية البيانات:** حساسة أمنياً (صلاحيات مجلدات) | **ملاحظات الجودة:** 0 صف محلياً؛ تُقرأ خطأً من add_u_sender؛ لا توجد قيود FK
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-039: `dbo.wared` (معاملة رئيسية (Core Header))
- **الغرض:** رأس المراسلات الواردة (عام / سري / مخصص) ومتابعة الوجوب بالرد عبر الصادر
- **المفتاح الأساسي (PK):** w_oto | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 4
- **الأعمدة والأنواع:** w_oto, w_general_kind, w_place_kind, w_id, w_tak, id_ky, w_b_date, w_m_date, w_time, w_kind, w_geha, w_geha_nom (+36 أعمدة) — *توزيع الأنواع:* int(8), nvarchar(34), date(2), time(1), bit(1), datetime(2) — *القيم الخالية:* Nullable: 47 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: DateCreated=(getdate()) | Constraints: DEFAULT_CONSTRAINT: 1, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_wared [CLUSTERED] (w_oto)
- **الوحدات والشاشات المرتبطة:** MOD-03 -> `all_wared, all_wared_t, edit_atten, k_taslem_w, new_wared, sader, tawgih_wared, wared, wared_inbox, wared_rd_atention`
- **حساسية البيانات:** حساسة محتملة (موضوع وجوالات وبريد جهات) | **ملاحظات الجودة:** 4 صفوف فقط في Amran؛ خلل wared_inbox.Button10 يلوث w_m_hala بـ @etaha؛ edit_hala فارغ 100% | أعمدة فارغة 100%: edit_hala
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

## TBL-040: `dbo.wared_sub` (تفاصيل إحالة (Detail/Workflow))
- **الغرض:** مسار التداول والإحالات الداخلية للمراسلات الواردة
- **المفتاح الأساسي (PK):** oto_sub | **المفاتيح الأجنبية (FK):** 0 Physical FKs (روابط منطقية فقط) | **عدد الصفوف:** 3
- **الأعمدة والأنواع:** oto_sub, id_ky_sub, t_id, b_date, m_date, t_time, from_u_nom, from_edara, from_kesm_name, from_emplo_name, to_u_nom, to_edara (+24 أعمدة) — *توزيع الأنواع:* int(7), nvarchar(16), date(3), time(1), bit(5), datetime(1), smalldatetime(2), text(1) — *القيم الخالية:* Nullable: 35 | NOT NULL: 1
- **القيم الافتراضية والقيود:** Defaults: SureDone=((0)) • tanbeh=((0)) | Constraints: DEFAULT_CONSTRAINT: 2, PRIMARY_KEY_CONSTRAINT: 1
- **الفهارس:** PK_wared_sub [CLUSTERED] (oto_sub)
- **الوحدات والشاشات المرتبطة:** MOD-03 -> `all_wared, all_wared_t, k_taslem_w, t_op_rd_w, taked, tawgih_wared, wared, wared_inbox, wared_rd_atention`
- **حساسية البيانات:** داخلي تشغيلي | **ملاحظات الجودة:** 3 صفوف محلياً؛ 5 أعلام حالة منفصلة؛ عمود cc من نوع text مهجور | أعمدة فارغة 100%: t_open_date, estlam, date_rd, datein, estlam_emplo_name
- **الدليل ومستوى الثقة:** SQL sys.columns + IL + Mining | `VERIFIED`

