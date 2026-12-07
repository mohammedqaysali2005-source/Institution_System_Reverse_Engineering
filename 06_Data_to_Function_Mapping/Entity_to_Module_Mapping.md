# خريطة ربط الكيانات والعروض بالوحدات (Entity-to-Module Mapping — PH-06)

**المرحلة:** PH-06 | **ملف Excel:** [Entity_to_Module_Mapping.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/06_Data_to_Function_Mapping/Entity_to_Module_Mapping.xlsx)

## 1. مصفوفة الكيانات الـ 50 (40 جدولاً في Amran + 10 مفقودة) مقابل الوحدات

| المعرف | الكيان | الصفوف | الوحدة المالكة | الوحدات المستهلكة | CRUD | درجة الترابط | النطاق المقترح بالنظام الجديد |
|---|---|---:|---|---|---|---|---|
| TBL-001 | aksam | 71 | MOD-06 | MOD-06 | C-D-R-U | محلي (3 شاشة) | الهيكل الإداري (Org Directory) |
| TBL-002 | aksamSajal | 19 | Unwired | — (غير مستهلك بالواجهة الرئيسية) | NO_UI_CRUD | معزول (0 شاشات) | الدمج مع Org Directory أو الإلغاء |
| TBL-003 | barcode | 1 | MOD-07/09 | MOD-04, MOD-05, MOD-07, MOD-10 | R | ترابط حرج (4 وحدات / 5 شاشة) | محرك الطباعة والباركود (Printing Service) |
| TBL-004 | docx_Files | 0 | MOD-07/Unwired | — (غير مستهلك بالواجهة الرئيسية) | NO_UI_CRUD | معزول (0 شاشات) | تقييم الإلغاء أو الدمج مع DMS |
| TBL-005 | e_mail | 0 | MOD-08 | MOD-08 | R | محلي (1 شاشة) | التواصل الخارجي (Messaging Gateway) |
| TBL-006 | edarat | 29 | MOD-06 | MOD-06 | C-D-R-U | محلي (2 شاشة) | الهيكل الإداري (Org Directory) |
| TBL-007 | gehat | 48 | MOD-06 | MOD-04, MOD-06 | C-D-R-U | مشترك (2 وحدات / 4 شاشة) | دليل الجهات والمواقع (Master Reference) |
| TBL-008 | halat | 21 | MOD-06 | MOD-06 | C-D-R-U | محلي (2 شاشة) | حالات العمل المعيارية (Workflow Statuses) |
| TBL-009 | hikal | 16 | MOD-06 | MOD-01, MOD-02, MOD-03, MOD-04, MOD-06, MOD-08 | C-D-R-U | ترابط حرج (6 وحدات / 10 شاشة) | الهيكل الإداري والموظفون (Org Directory) |
| TBL-010 | hikal_flow | 56 | MOD-02/06 | MOD-02 | R | محلي (1 شاشة) | محرك قوالب المسارات (Workflow Engine) |
| TBL-011 | logs | 6 | MOD-01/06 | MOD-06 | R | محلي (1 شاشة) | سجل التدقيق الأمني (Security Audit Log) |
| TBL-012 | mail_out | 0 | MOD-08 | MOD-02, MOD-03, MOD-04, MOD-08 | C-D-R | ترابط حرج (4 وحدات / 12 شاشة) | التواصل الخارجي (Messaging Gateway) |
| TBL-013 | malfat | 6 | MOD-06 | MOD-06 | C-D-R-U | محلي (2 شاشة) | التصنيفات المرجعية (Master Reference) |
| TBL-014 | mashro | 3 | MOD-06 | MOD-06 | C-D-R-U | محلي (3 شاشة) | مسارات التسجيل العقاري (Registry Config) |
| TBL-015 | momlah | 9 | MOD-06 | MOD-06 | C-D-R-U | محلي (2 شاشة) | أنواع المعاملات (Master Reference) |
| TBL-016 | morfakat | 0 | MOD-08 | MOD-08 | R | محلي (1 شاشة) | التواصل الخارجي (Messaging Gateway) |
| TBL-017 | multi_barcode | 2 | MOD-07/09 | MOD-07 | C-D-R-U | محلي (2 شاشة) | محرك الطباعة والباركود (Printing Service) |
| TBL-018 | notes | 11129 | MOD-02/03/04 | MOD-02, MOD-03, MOD-04 | C-D-R-U | ترابط حرج (3 وحدات / 20 شاشة) | التعليقات والتدقيق الموحد (Core Audit) |
| TBL-019 | prop | 1 | MOD-01/06 | MOD-01, MOD-06 | R | مشترك (2 وحدات / 2 شاشة) | إعدادات المنصة المركزية (Platform Config) |
| TBL-020 | PropRequest | 133 | Unwired | — (غير مستهلك بالواجهة الرئيسية) | NO_UI_CRUD | معزول (0 شاشات) | حسم التكامل أو الترحيل (OQ-001) |
| TBL-021 | PropRequestSub | 653 | Unwired | — (غير مستهلك بالواجهة الرئيسية) | NO_UI_CRUD | معزول (0 شاشات) | حسم التكامل أو الترحيل (OQ-001) |
| TBL-022 | PropStructure | 31 | Unwired | — (غير مستهلك بالواجهة الرئيسية) | NO_UI_CRUD | معزول (0 شاشات) | حسم التكامل أو الترحيل (OQ-001) |
| TBL-023 | QRCode | 1 | Unwired | — (غير مستهلك بالواجهة الرئيسية) | NO_UI_CRUD | معزول (0 شاشات) | محرك الطباعة أو الإلغاء |
| TBL-024 | rodod | 4825 | MOD-02/03/04 | MOD-02, MOD-03, MOD-04 | C-R | مشترك (3 وحدات / 4 شاشة) | الردود والإحالات الموحدة (Workflow Domain) |
| TBL-025 | sader | 0 | MOD-04 | MOD-03, MOD-04, MOD-10 | C-D-R-U | مشترك (3 وحدات / 11 شاشة) | المراسلات الإدارية (Correspondence Domain) |
| TBL-026 | sader_sub | 0 | MOD-04 | MOD-04 | C-D-R-U | محلي (7 شاشة) | محرك سير العمل (Workflow Domain) |
| TBL-027 | sms_out | 0 | MOD-08 | MOD-08 | C | محلي (1 شاشة) | التواصل الخارجي (Messaging Gateway) |
| TBL-028 | sms_temp | 2 | MOD-08 | MOD-08 | D | محلي (1 شاشة) | التواصل الخارجي (Messaging Gateway) |
| TBL-029 | sub_sender | 0 | MOD-06 | MOD-06 | C-D-R | محلي (1 شاشة) | الهوية والتفويضات (IAM Delegation) |
| TBL-030 | tamem | 532 | MOD-02 | MOD-02 | C-R-U | محلي (5 شاشة) | السجل العقاري (Registry Domain) |
| TBL-031 | tamem_sub | 5236 | MOD-02 | MOD-02 | C-D-R-U | محلي (6 شاشة) | محرك سير العمل (Workflow Domain) |
| TBL-032 | Tb_Files | 3 | MOD-05 | MOD-02, MOD-03, MOD-04, MOD-05, MOD-06, MOD-08, MOD-10 | C-D-R-U | ترابط حرج (7 وحدات / 27 شاشة) | مستودع الوثائق الموحد (Document Management) |
| TBL-033 | user_year_h | 1 | MOD-06 | MOD-06 | C-D-R | محلي (1 شاشة) | الفترات والتهيئة (IAM / Settings) |
| TBL-034 | users | 13 | MOD-01/06 | MOD-01, MOD-06 | C-D-R-U | مشترك (2 وحدات / 5 شاشة) | الهوية والصلاحيات (IAM / RBAC) |
| TBL-035 | Visitors | 0 | Unwired | — (غير مستهلك بالواجهة الرئيسية) | NO_UI_CRUD | معزول (0 شاشات) | إسقاط أو بناء وحدة استقبال مستقلة (OQ-004) |
| TBL-036 | w_eng | 0 | MOD-09/Unwired | — (غير مستهلك بالواجهة الرئيسية) | NO_UI_CRUD | معزول (0 شاشات) | وحدة المعاينة الميدانية (Field Survey) |
| TBL-037 | w_s_kind | 13 | MOD-05 | MOD-05, MOD-06 | C-D-R-U | مشترك (2 وحدات / 8 شاشة) | مستودع الوثائق الموحد (Document Management) |
| TBL-038 | w_s_kind_perm | 0 | MOD-05/06 | MOD-05, MOD-06 | C-D-R | مشترك (2 وحدات / 4 شاشة) | الهوية والصلاحيات (IAM / DMS ACL) |
| TBL-039 | wared | 4 | MOD-03 | MOD-03, MOD-04 | C-D-R-U | مشترك (2 وحدات / 9 شاشة) | المراسلات الإدارية (Correspondence Domain) |
| TBL-040 | wared_sub | 3 | MOD-03 | MOD-03 | C-D-R-U | محلي (9 شاشة) | محرك سير العمل (Workflow Domain) |
| MTBL-01 | arch_user [MISSING] | 0 (غير منشأ) | MOD-05 | MOD-05 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-02 | kesm [MISSING] | 0 (غير منشأ) | MOD-05 | MOD-05 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-03 | files [MISSING] | 0 (غير منشأ) | MOD-10 | MOD-10 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-04 | kinds_frist_r [MISSING] | 0 (غير منشأ) | MOD-06 | MOD-06 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-05 | Tb_Users [MISSING] | 0 (غير منشأ) | MOD-10 | MOD-10 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-06 | Tb_Setting [MISSING] | 0 (غير منشأ) | MOD-10 | MOD-10 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-07 | AppUserSkins [MISSING] | 0 (غير منشأ) | MOD-01 | MOD-01 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-08 | AppUserBackGrounds [MISSING] | 0 (غير منشأ) | MOD-01 | MOD-01 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-09 | ids [MISSING] | 0 (غير منشأ) | MOD-01 | MOD-01 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |
| MTBL-10 | sub_gornal [MISSING] | 0 (غير منشأ) | MOD-05 | MOD-05 | CODE_SQL_ONLY | مكسور (ينهار أو يلتف بـ Try..Catch) | تنظيف وحذف الاستدعاءات الميتة بالنظام الجديد |

## 2. ربط العروض الـ 30 بالوحدات (Views-to-Modules)

| المعرف | العرض (View) | الأعمدة | الوحدات المستهلكة | الشاشات المستهلكة | الملاحظة |
|---|---|---:|---|---|---|
| VW-001 | all_tamem_t | 61 | MOD-02 | SCR-023:all_tamem_t, REP-004:all_tam_01_t | فعال ومستهلك بالواجهة |
| VW-002 | fill_tree | 10 | MOD-05 | SCR-063:frm_attchmentsMange_2, SCR-064:arch_search, SCR-065:arch_attention, SCR-067:ins_file, SCR-068:ins_folder | فعال ومستهلك بالواجهة |
| VW-003 | folders_prem | 9 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-004 | out | 12 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-005 | out_sader | 12 | MOD-05 | SCR-072:files_out | فعال ومستهلك بالواجهة |
| VW-006 | out_wared | 12 | MOD-05 | SCR-072:files_out | فعال ومستهلك بالواجهة |
| VW-007 | sader_ibox_mail | 61 | MOD-04 | SCR-051:sader_inbox | فعال ومستهلك بالواجهة |
| VW-008 | sader_inbox | 77 | MOD-04 | SCR-051:sader_inbox, SCR-053:s_op_rd, SCR-055:t_op_rd_s, SCR-056:all_rd_memo_s, REP-017:all_sader_01_t2_s | فعال ومستهلك بالواجهة |
| VW-009 | sader_stic | 45 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-010 | sader_w_rd | 6 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-011 | sum_Sajal | 3 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-012 | tamem_ibox_mail | 42 | MOD-02 | SCR-021:tamem_inbox | فعال ومستهلك بالواجهة |
| VW-013 | tamem_inbox | 59 | MOD-02 | SCR-021:tamem_inbox, SCR-025:t_op_rd, SCR-027:all_rd_memo, REP-005:all_tam_01_t2 | فعال ومستهلك بالواجهة |
| VW-014 | tamem_inbox2 | 61 | MOD-02 | SCR-021:tamem_inbox | فعال ومستهلك بالواجهة |
| VW-015 | tamem_inbox3 | 62 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-016 | tamem_stic | 31 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-017 | tamemFalse | 61 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-018 | tamemFalseCount | 2 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-019 | tamemTrue | 61 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-020 | tamemtrueCount | 2 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-021 | un_id | 8 | MOD-03, MOD-04 | SCR-032:new_wared, SCR-033:wared, SCR-047:new_sader, SCR-048:sader, SCR-060:multi_sader | فعال ومستهلك بالواجهة |
| VW-022 | View_1 | 3 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-023 | w_s_kind_perm2 | 7 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-024 | wared_ibox_mail | 61 | MOD-03 | SCR-036:wared_inbox | فعال ومستهلك بالواجهة |
| VW-025 | wared_inbox | 78 | MOD-03, MOD-10 | SCR-036:wared_inbox, SCR-038:w_op_rd, SCR-040:t_op_rd_w, SCR-041:all_rd_memo_w, SCR-115:Form2, REP-010:all_wared_01_t2_w | فعال ومستهلك بالواجهة |
| VW-026 | wared_inbox2 | 78 | MOD-03 | SCR-036:wared_inbox | فعال ومستهلك بالواجهة |
| VW-027 | wared_inbox3 | 62 | — (غير مقروء في EXE الرئيسي) | — | خلل نسخ: يقرأ من tamem! |
| VW-028 | wared_search | 76 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-029 | wared_stic | 45 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
| VW-030 | wared_w_rd | 6 | — (غير مقروء في EXE الرئيسي) | — | مرشح للإهمال أو خاص بـ \Rep*.exe |
