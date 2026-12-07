# جرد قاعدة البيانات الشامل (Database Inventory — PH-05)

**المرحلة:** PH-05 | **ملف Excel الشامل:** [Database_Inventory.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/Database_Inventory.xlsx)

## 1. هوية المحرك والبيئة التشغيلية (Engine & Host Metadata)

| الخاصية | القيمة الموثَّقة من القاعدة الحية |
|---|---|
| محرك قاعدة البيانات | Microsoft SQL Server 2019 Express Edition (64-bit) — LocalDB |
| رقم الإصدار الدقيق | 15.0.4153.1 (RTM) — `Compatibility Level 120` (SQL 2014 Mode) |
| المثيل واسم القاعدة | `(localdb)\MSSQLLocalDB` -> `Amran` (Database ID: 5) |
| الترتيب اللغوي (Collation) | `Arabic_CS_AI` (حساس لحالة الأحرف والهمزات: `CS_AI`) |
| نمط الاستعادة والحالة | `SIMPLE` • `ONLINE` • قراءة فقط بالنسخ المحلي: `False` |
| حجم ملفات القاعدة | ملف البيانات `DB_A2DB0F_barcode`: `200.00 MB` • ملف السجل `DB_A2DB0F_barcode_log`: `136.00 MB` |
| إحصائية الكائنات في `Amran` | **40** جدولاً (`22,867` صفاً، `766` عموداً) • **30** View • **1** Trigger • **0** SP / FN / Sequence / FK |
| قواعد مجاورة على LocalDB | `Amran` (محل الفحص) • `Beta_Test` (`BETASYSDB` من المجموعة #1 لـ `db.bak` بترتيب `Arabic_CI_AS`، جدولان فقط: `COMPANY_DATA`, `dtproperties`) • `Amran_Test` • `Amran_Diff` |
| المرجع التاريخي والنسخة الإنتاجية | ملف النسخ `db.bak` مأخوذ من `SERVER_MAIN1\DB2017`؛ اتصال الإنتاج بملف `conn.txt.bak` هو `Aldiwan` على `192.168.150.150` (غير متاح حالياً) |

## 2. جرد الجداول الفعلية الـ 40 في قاعدة بيانات `Amran` (`TBL-001`..`TBL-040`)

| معرف | الجدول | التصنيف | PK | الأعمدة | الصفوف | الحجم (MB) | الحساسية | الوحدات | أبرز ملاحظات الجودة | الثقة |
|---|---|---|---|---:|---:|---:|---|---|---|---|
| TBL-001 | `aksam` | مرجعي أقسام (Reference) | k_oto | 4 | 71 | 0.070 | عام مؤسسي | MOD-06 | 71 صفاً؛ 4 صفوف بمسافات طرفية و21 بمسافات متكررة؛ تقرأه الشاشة المكررة koko | `VERIFIED` |
| TBL-002 | `aksamSajal` | مرجعي معزول (Orphan/Legacy Lookup) | لا يوجد (HEAP) | 3 | 19 | 0.070 | عام مؤسسي | MOD-07/Unwired | 19 صفاً؛ بدون Primary Key (HEAP) وبلا أي استعلام في EXE الرئيسي | `PARTIALLY_VERIFIED` |
| TBL-003 | `barcode` | تهيئة باركود (Config/Printing) | oto | 73 | 1 | 0.141 | عام تقني | MOD-09 | صف وحيد؛ br_img من نوع image؛ توابع دوال بمسميات أصناف مبيعات (CreateArtikelBarcodePrintJob) | `VERIFIED` |
| TBL-004 | `docx_Files` | أرشفة/قوالب Word (Legacy/Archival) | autoId | 5 | 0 | 0.000 | سرية محتملة | MOD-07 (Doc.exe) | 0 صف في Amran؛ غير مربوط بأي شاشة داخل EXE الرئيسي؛ يملك قيد Unique على id | `VERIFIED` |
| TBL-005 | `e_mail` | تهيئة وبريد Outlook (Communication) | nom | 15 | 0 | 0.000 | سرية عالية (اعتمادات/بريد) | MOD-08 | 0 صف في Amran؛ استعلام يتيم في t_outlook | `VERIFIED` |
| TBL-006 | `edarat` | مرجعي إدارات (Reference) | e_oto | 3 | 29 | 0.070 | عام مؤسسي | MOD-06 | 29 صفاً؛ تشويه نصي بمسافات داخلية في 17 صفاً | `VERIFIED` |
| TBL-007 | `gehat` | مرجعي جهات ومواضع (Reference) | g_oto | 9 | 48 | 0.070 | عام مؤسسي | MOD-06 | 48 صفاً؛ لا يُفرض اختياره في tamem مما ترك 53.95% من tamem.geha فارغاً أو 0 أو نقطة | `VERIFIED` |
| TBL-008 | `halat` | مرجعي حالات (Reference) | لا يوجد (HEAP) | 2 | 21 | 0.070 | عام مؤسسي | MOD-06 | 21 صفاً؛ بدون PK (HEAP)؛ 8 حالات غير مستخدمة وتكرارات دلالية لأسباب التوقف | `VERIFIED` |
| TBL-009 | `hikal` | هيكل وموظفين (Org/Directory) | k_oto | 12 | 16 | 0.070 | داخلي تشغيلي (أسماء ومناصب) | MOD-06 | 16 صفاً حالياً؛ تم حذف 11+ معرفاً تاريخياً مما أفقد 62.47% من tamem_sub مرجعيتها | `VERIFIED` |
| TBL-010 | `hikal_flow` | محرك مسارات (Workflow Config) | k_oto | 16 | 56 | 0.070 | داخلي تشغيلي | MOD-02 / MOD-06 | 56 صفاً؛ الحقول معكوسة دلالياً (to_edara/to_kasm المرسل و edara/kesm المستلم)؛ بلا IDENTITY وبلا واجهة صيانة | `VERIFIED` |
| TBL-011 | `logs` | تدقيق دخول (Audit Log) | oto | 8 | 6 | 0.070 | داخلي أمني (عناوين IP وأسماء أجهزة ومستخدمين) | MOD-01 / MOD-06 | 6 صفوف فقط من 2024-10-07 إلى 2026-11-29؛ date_time من نوع datetime | `VERIFIED` |
| TBL-012 | `mail_out` | سجل تواصل خارجي (Communication Log) | oto | 15 | 0 | 0.000 | حساسة (عناوين بريد ومحتوى رسائل) | MOD-08 | 0 صف في Amran؛ تحاول دوال الحذف مسحه عند حذف المعاملة | `VERIFIED` |
| TBL-013 | `malfat` | مرجعي ملفات (Reference) | m_oto | 3 | 6 | 0.070 | عام مؤسسي | MOD-06 | 6 صفوف؛ مستقر | `VERIFIED` |
| TBL-014 | `mashro` | مرجعي مشاريع (Reference) | msh_oto | 3 | 3 | 0.070 | عام مؤسسي | MOD-06 | 3 صفوف؛ متطابق مع مسارات hikal_flow و tamem.project | `VERIFIED` |
| TBL-015 | `momlah` | مرجعي أنواع معاملات (Reference) | mo_oto | 3 | 9 | 0.070 | عام مؤسسي | MOD-06 | 9 صفوف؛ مستقر | `VERIFIED` |
| TBL-016 | `morfakat` | قائمة مرفقات البريد (Mail/Archival) | nom | 6 | 0 | 0.000 | داخلي | MOD-08 | 0 صف في Amran؛ جدول مهمل أو غير مستخدم محلياً | `VERIFIED` |
| TBL-017 | `multi_barcode` | تهيئة باركود متعدد (Config/Printing) | br_oto | 7 | 2 | 0.266 | عام تقني | MOD-09 | صفان فقط؛ br_img من نوع image | `VERIFIED` |
| TBL-018 | `notes` | تفاصيل ملاحظات (Detail/Audit) | n_oto | 8 | 11129 | 1.570 | داخلي تشغيلي (ملاحظات وتأكيدات استلام) | MOD-02/03/04 | 3,564 يتيماً لـ tamem + 5,291 يتيماً لـ wared؛ تلوث 2,004 صفاً موسومة wared وهي لـ tamem بنسبة 99.8% | `VERIFIED` |
| TBL-019 | `prop` | تهيئة عامة (System Config) | oto | 70 | 1 | 0.078 | حساسة جداً (مسارات شبكة، بريد SMTP، إعدادات SMS، شعار الهيئة) | MOD-01 / MOD-06 | صف وحيد؛ 8 أعمدة NULL 100%؛ عمود logo_img من نوع image؛ أسماء بقايا أرشفة قديمة | `VERIFIED` |
| TBL-020 | `PropRequest` | بوابة عقار معزولة (Unwired Subsystem) | oto | 9 | 133 | 0.070 | حساسة محتملة (طلبات عقارية) | Unwired | 133 صفاً؛ 8 قيود DEFAULT مدمجة؛ لا توجد شاشة تستعلمه في النظام الرئيسي (OQ-001) | `PARTIALLY_VERIFIED` |
| TBL-021 | `PropRequestSub` | بوابة عقار معزولة (Unwired Detail) | oto | 10 | 653 | 0.133 | داخلي تشغيلي (إعدادات تنبيه وتوقيع) | Unwired | 653 صفاً؛ 9 قيود DEFAULT؛ غير مستخدم في EXE الرئيسي | `PARTIALLY_VERIFIED` |
| TBL-022 | `PropStructure` | بوابة عقار معزولة (Unwired Lookup) | ST_oto | 5 | 31 | 0.070 | عام مؤسسي | Unwired | 31 صفاً؛ 3 قيود DEFAULT؛ معزول عن hikal الرئيسي | `PARTIALLY_VERIFIED` |
| TBL-023 | `QRCode` | وسائط QR (Config/BLOB) | لا يوجد (HEAP) | 2 | 1 | 0.141 | عام تقني | MOD-09 (Unwired) | صف وحيد؛ بدون Primary Key (HEAP)؛ العمود qr من نوع image؛ بلا واجهة قراءة في EXE الرئيسي | `PARTIALLY_VERIFIED` |
| TBL-024 | `rodod` | تفاصيل ردود (Detail/Audit) | rd_oto | 7 | 4825 | 0.445 | حساسة جزئياً (نصوص ردود إدارية وقانونية) | MOD-02/03/04 | 391 يتيماً عن tamem_sub + 1 عن wared_sub؛ تغفل دوال الحذف dell_* حذفه بالكامل | `VERIFIED` |
| TBL-025 | `sader` | معاملة رئيسية (Core Header) | s_oto | 46 | 0 | 0.070 | حساسة محتملة (موضوعات ومستلمين) | MOD-04 | 0 صف في Amran؛ خطأ برمجي يقرأ u_wared_sms_1 داخل شاشة sader | `VERIFIED` |
| TBL-026 | `sader_sub` | تفاصيل إحالة (Detail/Workflow) | oto_sub | 34 | 0 | 0.078 | داخلي تشغيلي | MOD-04 | 0 صف في Amran؛ خلل taked_s يغفل SureDone=1 و tawgih_sader يغفل enjaz | `VERIFIED` |
| TBL-027 | `sms_out` | سجل تواصل خارجي (Communication Log) | oto | 9 | 0 | 0.000 | حساسة (أرقام جوالات ونصوص إشعار) | MOD-08 | 0 صف في Amran؛ حقل numbersall من نوع text مهجور | `VERIFIED` |
| TBL-028 | `sms_temp` | قوالب رسائل (Reference/Config) | oto | 3 | 2 | 0.070 | عام داخلي | MOD-08 | صفان فقط؛ يُدار الحذف فقط من شاشة sms_temp | `VERIFIED` |
| TBL-029 | `sub_sender` | تفويض مرسلين (Security/Delegation) | oto | 7 | 0 | 0.000 | حساسة أمنياً | MOD-06 | 0 صف محلياً؛ تعتمد عليه شاشة add_u_sender | `VERIFIED` |
| TBL-030 | `tamem` | معاملة رئيسية (Core Header) | oto | 28 | 532 | 0.641 | حساسة (PII: أسماء مواطنين، هويات، جوالات) | MOD-02 | تلوث geha 53.95%؛ edit_hala فارغ 100%؛ تقف عند 1444هـ باستثناء صف 1446هـ؛ 200 بلا إحالات؛ عمود text مهجور | `VERIFIED` |
| TBL-031 | `tamem_sub` | تفاصيل إحالة (Detail/Workflow) | oto_sub | 36 | 5236 | 4.828 | داخلي تشغيلي (حساسة جزئياً للمحتوى) | MOD-02 | 3,090 يتيماً بلا رأس في tamem؛ 102 رابط أب مكسور؛ 3,271 بموظف محذوف من hikal؛ 78 مدة سالبة؛ 10 بأصفار عند منتهيه | `VERIFIED` |
| TBL-032 | `Tb_Files` | أرشفة ومرفقات (Archival/BLOB) | autoId | 38 | 3 | 13.023 | سرية عالية (صور وثائق وعقود رسمية) | MOD-05 | 3 صفوف فقط تشغل 13.02MB؛ Files(image)=0/3 مقابل files2(varbinary)=3/3؛ تكرار حقلَي تخزين؛ 16+ عموداً مهملة | `VERIFIED` |
| TBL-033 | `user_year_h` | صلاحيات سنوات (Security/Scope) | oto | 4 | 1 | 0.070 | حساسة أمنياً | MOD-06 | صف وحيد محلياً؛ 12 من 13 مستخدماً بدون سجل صريح | `VERIFIED` |
| TBL-034 | `users` | هوية وصلاحيات (Security/IAM) | id | 133 | 13 | 0.070 | سرية حرجة (أسماء دخول + كلمات مرور نصية + 116 صلاحية) | MOD-01 / MOD-06 | 13 مستخدماً؛ كلمات مرور Plaintext بالكامل؛ 116 عمود bit غير مطبعة؛ 5 أعمدة تدقيق/بريد NULL 100% | `VERIFIED` |
| TBL-035 | `Visitors` | مهمل / غير مستخدم (Legacy Empty) | لا يوجد (HEAP) | 23 | 0 | 0.000 | حساسة محتملة لو فُعل (زيارات) | None | 0 صف؛ بدون PK (HEAP)؛ بلا أي استخدام بالنسخة (OQ-004) | `PARTIALLY_VERIFIED` |
| TBL-036 | `w_eng` | مهمل / ميداني مفقود (Legacy Empty) | لا يوجد (HEAP) | 7 | 0 | 0.133 | داخلي تشغيلي | MOD-07 (Eng.exe?) | 0 صف؛ بدون PK (HEAP)؛ غياب الملف التنفيذي \Eng.exe (OQ-003/004) | `PARTIALLY_VERIFIED` |
| TBL-037 | `w_s_kind` | أرشفة وهيكلية (Reference/Hierarchy) | nom | 8 | 13 | 0.070 | داخلي | MOD-05 | 13 صفاً؛ اسم PK شاذ PK_w_s_kinds بالجمع؛ DateCreated من نوع datetime | `VERIFIED` |
| TBL-038 | `w_s_kind_perm` | صلاحيات أرشفة (Access Control) | ioto | 8 | 0 | 0.000 | حساسة أمنياً (صلاحيات مجلدات) | MOD-05 | 0 صف محلياً؛ تُقرأ خطأً من add_u_sender؛ لا توجد قيود FK | `VERIFIED` |
| TBL-039 | `wared` | معاملة رئيسية (Core Header) | w_oto | 48 | 4 | 0.070 | حساسة محتملة (موضوع وجوالات وبريد جهات) | MOD-03 | 4 صفوف فقط في Amran؛ خلل wared_inbox.Button10 يلوث w_m_hala بـ @etaha؛ edit_hala فارغ 100% | `VERIFIED` |
| TBL-040 | `wared_sub` | تفاصيل إحالة (Detail/Workflow) | oto_sub | 36 | 3 | 0.203 | داخلي تشغيلي | MOD-03 | 3 صفوف محلياً؛ 5 أعلام حالة منفصلة؛ عمود cc من نوع text مهجور | `VERIFIED` |

## 3. الجداول الـ 10 المفقودة في `Amran` والمطلوبة برمجياً في كود IL (`MTBL-01`..`MTBL-10`)

| معرف | الجدول المفقود | الوظيفة المفترضة بالكود | الوحدة والشاشات | أثر الغياب في `Amran` |
|---|---|---|---|---|
| MTBL-01 | `arch_user` | تخزين صلاحيات مستخدمي الصناديق والأرشيف من frm_faw / GornalArchiveIn / add_u_arch | MOD-05 / `add_u_arch, frm_faw, frm_faw_det, GornalArchiveIn` | استعلامات فعالة في الكود تنهار لغياب الجدول في Amran |
| MTBL-02 | `kesm` | تخزين أقسام خاصة بشاشة إدارة صلاحيات الأرشيف add_u_arch | MOD-05 / `add_u_arch` | استبدله النظام بـ aksam وبقيت قراءة مهجورة تسبب فشل add_u_arch |
| MTBL-03 | `files` | استعلام ملفات/FileTable مهجور داخل الشاشة المكررة koko | MOD-10 (Dead) / `koko` | كود منقول من قالب أو FileTable قديم غير منشأ في Amran |
| MTBL-04 | `kinds_frist_r` | ترحيل/حفظ أنواع أولية من شاشة props.add_s_to_k | MOD-06 / `props` | جدول مفقود يسبب استثناء عند استدعاء add_s_to_k |
| MTBL-05 | `Tb_Users` | بقايا نموذج إدارة مستخدمين بديل/قديم (Admin / Cls_Tb_Users) | MOD-10 (Legacy) / `Admin, Cls_Tb_Users` | موروث من قالب إدارة سابق تم استبداله بـ users |
| MTBL-06 | `Tb_Setting` | بقايا إعدادات قالب Admin / Cls_Tb_Users القديمة | MOD-10 (Legacy) / `Admin, Cls_Tb_Users` | موروث غير موجود في قاعدة البيانات |
| MTBL-07 | `AppUserSkins` | حفظ سمات مظهر DevExpress الخاصة بكل مستخدم (cls_general) | MOD-01 (cls_general) / `cls_general` | تغلفها Try..Catch؛ غير موجودة في Amran |
| MTBL-08 | `AppUserBackGrounds` | حفظ خلفيات الواجهة لكل مستخدم (cls_general) | MOD-01 (cls_general) / `cls_general` | تغلفها Try..Catch؛ غير موجودة في Amran |
| MTBL-09 | `ids` | مولد أو قارئ معرفات عامة في cls_general.get_id / put_id | MOD-01 (cls_general) / `cls_general` | دوال ترقيم قديمة مستبدلة باستعلامات maxid_* |
| MTBL-10 | `sub_gornal` | تفاصيل دفتر اليومية في Mod2.isert_sub_gor | MOD-05 / `Mod2` | دالة موروثة لإدراج تفاصيل اليومية غير منشأة في Amran |
