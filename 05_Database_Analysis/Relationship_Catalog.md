# كتالوج العلاقات المنطقية (Relationship Catalog — PH-05)

**المرحلة:** PH-05 | **ملف Excel التفصيلي:** [Relationship_Catalog.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/Relationship_Catalog.xlsx)

> **حقيقة مرجعية:** عدد قيود `FOREIGN KEY` الفيزيائية في قاعدة `Amran` هو **صفر (`0`)**؛ جميع العلاقات الـ **38** أدناه (`REL-001`..`REL-038`) علاقات منطقية مصنَّفة حسب الدليل إلى `VERIFIED` (`30`)، `INFERRED` (`3`)، و`UNKNOWN` (`5`).

| معرف | الجدول الأب | عمود الربط | الجدول التابع | عمود الربط التابع | العلاقة | قيد FK | التصنيف | ملاحظات الجودة والأيتام | الدليل |
|---|---|---|---|---|---|---|---|---|---|
| REL-001 | `tamem` | `id_ky` | `tamem_sub` | `id_ky_sub` | 1 : N | لا يوجد FK | `VERIFIED` | 3,090 يتيماً في tamem_sub (59.01%) لغياب الآباء 1..402 + 200 في tamem بلا إحالات | 6 Views (all_tamem_t, tamem_inbox*, tamemTrue/False) + IL + Mining |
| REL-002 | `tamem_sub` | `oto_sub` | `tamem_sub` | `ParentFieldName` | 1 : N (Self Tree) | لا يوجد FK | `VERIFIED` | 625 جذراً (=0)، 4,509 صلة صالحة، 102 صلة مكسورة؛ 0.33% تفرعات متوازية | IL tawgih_tamem + Mining 08_workflow |
| REL-003 | `tamem_sub` | `oto_sub` | `rodod` | `oto_sub (tbl_kind=tamem)` | 1 : N | لا يوجد FK | `VERIFIED` | 4,433 رداً مطابقاً و 391 يتيماً (تُغفلها دوال الحذف dell_sub_*) | IL all_rodod/tawgih_tamem + Mining 07_orphans |
| REL-004 | `tamem` | `id_ky` | `notes` | `id_ky (tbl_kind=tamem)` | 1 : N | لا يوجد FK | `VERIFIED` | 2,266 متطابقة + 3,564 يتيماً (99.83% منها يطابق tamem_sub)؛ و2,004 موسومة wared خطأً! | IL notes + Mining 07_orphans & 15_notes_wared_test |
| REL-005 | `wared` | `id_ky` | `wared_sub` | `id_ky_sub` | 1 : N | لا يوجد FK | `VERIFIED` | سليمة محلياً على العينة الصغيرة (4 رؤوس، 3 إحالات) | 3 Views (wared_inbox, wared_inbox2, wared_search) + IL |
| REL-006 | `wared_sub` | `oto_sub` | `wared_sub` | `ParentFieldName` | 1 : N (Self Tree) | لا يوجد FK | `VERIFIED` | تسلسل هرمي لإحالات الوارد مماثل لـ tamem_sub | IL tawgih_wared + wared |
| REL-007 | `wared_sub` | `oto_sub` | `rodod` | `oto_sub (tbl_kind=wared)` | 1 : N | لا يوجد FK | `VERIFIED` | صف يتيم 1 في rodod مصنف wared | IL tawgih_wared.rd_in + Mining 07_orphans |
| REL-008 | `wared` | `id_ky` | `notes` | `id_ky (tbl_kind=wared)` | 1 : N | لا يوجد FK | `VERIFIED` | 8 متطابقة + 5,291 يتيماً (منها 2,004 تخص tamem بالخطأ البرمجي!) | IL taked/w_note + Mining 15_notes_wared_test |
| REL-009 | `sader` | `id_ky` | `sader_sub` | `id_ky_sub` | 1 : N | لا يوجد FK | `VERIFIED` | كلا الجدولين 0 صف في Amran | View sader_inbox + IL sader/tawgih_sader |
| REL-010 | `sader_sub` | `oto_sub` | `sader_sub` | `ParentFieldName` | 1 : N (Self Tree) | لا يوجد FK | `VERIFIED` | كلا الجدولين 0 صف في Amran | IL tawgih_sader |
| REL-011 | `sader_sub` | `oto_sub` | `rodod` | `oto_sub (tbl_kind=sader)` | 1 : N | لا يوجد FK | `INFERRED` | استدلال من تناظر rd_in في tawgih_sader؛ 0 صفوف | IL tawgih_sader.rd_in |
| REL-012 | `sader` | `id_ky` | `notes` | `id_ky (tbl_kind=sader)` | 1 : N | لا يوجد FK | `VERIFIED` | 0 صف في Amran | IL taked_s/sader_inbox/sader |
| REL-013 | `wared` | `w_link_sader_id / id_ky` | `sader` | `s_link_wared_id / id_ky` | 1 : 1 / N : M | لا يوجد FK | `VERIFIED` | ربط ثنائي متبادل عبر sader.update_wared و wared.update_sader | IL sader.update_wared & wared.update_sader |
| REL-014 | `tamem / wared / sader` | `id_ky` | `Tb_Files` | `id_ky (tbl_kind)` | 1 : N (Polymorphic) | لا يوجد FK | `VERIFIED` | يحتاج COLLATE Arabic_CI_AS في Views (out, out_sader, out_wared) | 3 Views (out, out_sader, out_wared) + IL |
| REL-015 | `tamem / wared / sader` | `id_ky` | `mail_out` | `id_ky (tabel_kind)` | 1 : N (Polymorphic) | لا يوجد FK | `VERIFIED` | 0 صف في Amran؛ لاحظ اختلاف التهجئة tabel_kind مقابل tbl_kind! | 3 Views (*_ibox_mail) + IL SendEMail1 |
| REL-016 | `hikal` | `u_nom` | `mail_out` | `from_u_nom` | 1 : N | لا يوجد FK | `VERIFIED` | 0 صف في Amran | 3 Views (*_ibox_mail) |
| REL-017 | `users` | `U_username` | `tamem / wared / sader` | `UserCreated` | 1 : N | لا يوجد FK | `VERIFIED` | ربط نصي بالاسم؛ يفرض COLLATE Arabic_CI_AS في wared_stic و wared_w_rd | 6 Views (*_stic, *_w_rd, all_tamem_t, wared_search) |
| REL-018 | `hikal` | `u_nom` | `users` | `emplo_id` | 1 : 1 / 1 : N | لا يوجد FK | `VERIFIED` | ارتباط حساب الدخول بالموظف في الهيكل (تمنع props حذف الموظف المرتبط) | 4 Views (all_tamem_t, *_stic, wared_search) + props.Button10 |
| REL-019 | `users` | `U_username` | `user_year_h` | `U_username` | 1 : N | لا يوجد FK | `VERIFIED` | تحكم السنوات؛ 12 مستخدماً بلا سجل في user_year_h | IL userscontrol (yropen, Button4/11/13) |
| REL-020 | `hikal` | `u_nom` | `sub_sender` | `main_u_nom / u_nom` | 1 : N | لا يوجد FK | `VERIFIED` | 0 صف في Amran؛ ربط التفويض بالموظفين وحسابات users | IL add_u_sender |
| REL-021 | `hikal` | `u_nom` | `tamem_sub` | `from_u_nom / to_u_nom` | 1 : N | لا يوجد FK | `VERIFIED` | تآكل 62.47% (3,271) في from_u_nom لحذف 11 معرفاً من hikal؛ 99.27% مطابقة في to_u_nom | Mining 09_routing & 12_people_perms + IL |
| REL-022 | `aksam` | `k_nom / k_name` | `tamem / wared / sader / hikal` | `k_nom / kesm_name / to_kesm_name` | 1 : N | لا يوجد FK | `VERIFIED` | ربط مختلط بالرمز k_nom (في المعاملات) وبالنص k_name (في View_1 و hikal) | View_1 + IL aksam/tamem/wared |
| REL-023 | `edarat` | `e_name / e_nom` | `hikal / hikal_flow / tamem_sub` | `edara / to_edara / from_edara` | 1 : N | لا يوجد FK | `VERIFIED` | تشويه المسافات في 17/29 من edarat يهدد الربط النصي بالاسم | Mining 11_lookups + IL |
| REL-024 | `hikal_flow` | `to_edara / to_kasm -> edara / kesm_name` | `tamem_sub` | `from_edara / to_edara` | Logical Template | لا يوجد FK | `VERIFIED` | مسار قالب معكوس دلالياً بنسبة 83.29%؛ بلا علاقة PK-FK مباشرة | View/IL tawgih_tamem.aksam_Load + EVD-014 |
| REL-025 | `gehat` | `g_nom / g_nam` | `wared / sader` | `w_geha_nom / s_geha_nom` | 1 : N | لا يوجد FK | `VERIFIED` | مربوط برمجياً في الوارد والصادر ومهمل نصياً في tamem.geha | IL multi_sader/geha_in/wared/sader |
| REL-026 | `mashro` | `mash_name?` | `tamem / wared / sader / Tb_Files / Prop` | `project / ser` | 1 : N (Text) | لا يوجد FK | `VERIFIED` | ربط نصي باسم المشروع العقاري (تسجيل أولي / قبل 2019 / بعد 2019) | IL mash_in/tamem/sader/wared + Mining 11_lookups |
| REL-027 | `halat` | `hala_name` | `tamem / wared / sader` | `w_m_hala` | 1 : N (Text) | لا يوجد PK في halat | `VERIFIED` | 10 قيم مستخدمة فعلياً في tamem من 21 قيمة في halat؛ 8 غير مستخدمة | IL halat/props + Mining 08_workflow |
| REL-028 | `w_s_kind` | `id` | `w_s_kind` | `p_id` | 1 : N (Self Tree) | لا يوجد FK | `VERIFIED` | بناء شجرة المجلدات الهرمية في fill_tree | View fill_tree + IL arch_folder/ins_file |
| REL-029 | `w_s_kind` | `id` | `w_s_kind_perm` | `w_s_id` | 1 : N | لا يوجد FK | `VERIFIED` | تحديد صلاحيات الوصول لكل مجلد | Views fill_tree, folders_prem, w_s_kind_perm2 |
| REL-030 | `hikal` | `u_nom` | `w_s_kind_perm` | `u_nom` | 1 : N | لا يوجد FK | `VERIFIED` | ربط صلاحية المجلد بالموظف في folders_prem | View folders_prem + IL add_u_folder |
| REL-031 | `users` | `U_username` | `logs` | `user_name` | 1 : N | لا يوجد FK | `INFERRED` | تطابق اسم الدخول نصياً في سجل الدخول (6 صفوف) | IL pass.pass2 + userscontrol.fill_logs |
| REL-032 | `PropRequest` | `RequestID` | `PropRequestSub` | `RequestID` | 1 : N | لا يوجد FK | `INFERRED` | تطابق منطقي بين 133 طلباً و 653 خطوة فرعية في الجداول المعزولة | تطابق أعمدة Schema (133 -> 653) |
| REL-033 | `PropStructure` | `PositionID` | `PropRequestSub` | `PositionID` | 1 : N | لا يوجد FK | `INFERRED` | ربط الهيكل العقاري المعزول (31 منصباً) بخطوات PropRequestSub | تطابق أعمدة Schema |
| REL-034 | `tamem / wared / sader` | `id_ky` | `docx_Files` | `(id / code)` | غير محدد | لا يوجد FK | `UNKNOWN` | 0 صف في docx_Files؛ يُرجَّح ارتباطه بـ \Doc.exe المفقود | غياب الشاشة والبيانات |
| REL-035 | `aksamSajal` | `edaraName / kasmName` | `tamem_sub / edarat` | `to_edara / to_kesm_name` | غير محدد | لا يوجد PK/FK | `UNKNOWN` | 19 صفاً لأقسام السجل دون استعلام في EXE الرئيسي؛ يُرجَّح استخدامها في RepSajal.exe | غياب الشاشة (OQ-001/003) |
| REL-036 | `w_eng` | `(ميداني)` | `tamem / wared?` | `غير محدد` | غير محدد | لا يوجد PK/FK | `UNKNOWN` | 0 صف؛ يُرجَّح ارتباطه بالملف التنفيذي المفقود \Eng.exe | غياب الملف والبيانات (OQ-003) |
| REL-037 | `Visitors` | `(الزوار)` | `tamem / hikal?` | `غير محدد` | غير محدد | لا يوجد PK/FK | `UNKNOWN` | 0 صف؛ بلا شاشة في EXE الرئيسي | غياب الواجهة والبيانات (OQ-004) |
| REL-038 | `QRCode` | `qr (image)` | `tamem / sader / wared?` | `غير محدد` | غير محدد | لا يوجد PK/FK | `UNKNOWN` | صف وحيد غير مقروء في EXE الرئيسي | غياب المرجع البرمجي في IL |
