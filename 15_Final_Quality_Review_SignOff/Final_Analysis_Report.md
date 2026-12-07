# التقرير التحليلي النهائي الشامل لنظام تراسل — الهيئة العامة للأراضي
**(Final Comprehensive Analysis & Modernization Blueprint Report — PH-15)**

**الحالة النهائية للمشروع:** **`ANALYSIS_COMPLETE_WITH_LIMITATIONS`**  
**الجهة المالكة:** الهيئة العامة للأراضي والمساحة والتخطيط العمراني — الجمهورية اليمنية  
**النطاق الزمني للتحليل:** 2026-11-29 ← 2026-12-01 (`PH-00` .. `PH-15`) | **الإصدار:** 1.0  
**مجلد الحزمة الختامية:** `c:\Users\lenovo\Desktop\Institution_System_Reverse_Engineering\15_Final_Quality_Review_SignOff\`  
**ملف Excel المرافق:** [Final_Analysis_Report.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/15_Final_Quality_Review_SignOff/Final_Analysis_Report.xlsx)

---

## جدول المحتويات (`Table of Contents — Navigable Sections`)

1. [الملخص التنفيذي (`Executive Summary`)](#1-الملخص-التنفيذي-executive-summary)
2. [نطاق المشروع (`Project Scope`)](#2-نطاق-المشروع-project-scope)
3. [المنهجية (`Methodology`)](#3-المنهجية-methodology)
4. [نظرة عامة على النظام (`System Overview`)](#4-نظرة-عامة-على-النظام-system-overview)
5. [البيئة والاعتماديات (`Environment & Dependencies`)](#5-البيئة-والاعتماديات-environment--dependencies)
6. [وحدات النظام الحالية (`System Modules`)](#6-وحدات-النظام-الحالية-system-modules)
7. [ملخص جرد الشاشات (`Screen Inventory Summary`)](#7-ملخص-جرد-الشاشات-screen-inventory-summary)
8. [التحليل الوظيفي (`Functional Analysis`)](#8-التحليل-الوظيفي-functional-analysis)
9. [العمليات التجارية (`Business Processes`)](#9-العمليات-التجارية-business-processes)
10. [قواعد العمل (`Business Rules`)](#10-قواعد-العمل-business-rules)
11. [معمارية قاعدة البيانات (`Database Architecture`)](#11-معمارية-قاعدة-البيانات-database-architecture)
12. [ملخص قاموس البيانات (`Data Dictionary Summary`)](#12-ملخص-قاموس-البيانات-data-dictionary-summary)
13. [العلاقات البيانية (`Data Relationships`)](#13-العلاقات-البيانية-data-relationships)
14. [نتائج جودة البيانات (`Data Quality Findings`)](#14-نتائج-جودة-البيانات-data-quality-findings)
15. [تحليل الأمان والوصول (`Security & Access Analysis`)](#15-تحليل-الأمان-والوصول-security--access-analysis)
16. [التقارير والمستندات (`Reports & Documents`)](#16-التقارير-والمستندات-reports--documents)
17. [التكاملات والاعتماديات (`Integrations & Dependencies`)](#17-التكاملات-والاعتماديات-integrations--dependencies)
18. [التقييم غير الوظيفي (`Non-Functional Assessment`)](#18-التقييم-غير-الوظيفي-non-functional-assessment)
19. [العيوب المؤكدة (`Verified Defects`)](#19-العيوب-المؤكدة-verified-defects)
20. [الفجوات الوظيفية (`Functional Gaps`)](#20-الفجوات-الوظيفية-functional-gaps)
21. [الديون التقنية (`Technical Debt`)](#21-الديون-التقنية-technical-debt)
22. [المخاطر (`Risks`)](#22-المخاطر-risks)
23. [تحليل الأسباب الجذرية (`Root Cause Analysis`)](#23-تحليل-الأسباب-الجذرية-root-cause-analysis)
24. [المقارنة بين الوضع الحالي والمقترح (`Current vs Proposed Comparison`)](#24-المقارنة-بين-الوضع-الحالي-والمقترح-current-vs-proposed-comparison)
25. [التحسينات الموصى بها (`Recommended Improvements`)](#25-التحسينات-الموصى-بها-recommended-improvements)
26. [المزايا الجديدة المقترحة (`Proposed New Features`)](#26-المزايا-الجديدة-المقترحة-proposed-new-features)
27. [متطلبات النظام الجديد (`New System Requirements`)](#27-متطلبات-النظام-الجديد-new-system-requirements)
28. [الوحدات المقترحة (`Proposed Modules`)](#28-الوحدات-المقترحة-proposed-modules)
29. [الخيارات المعمارية (`Architecture Options`)](#29-الخيارات-المعمارية-architecture-options)
30. [استراتيجية الترحيل (`Migration Strategy`)](#30-استراتيجية-الترحيل-migration-strategy)
31. [خارطة طريق التطوير (`Development Roadmap`)](#31-خارطة-طريق-التطوير-development-roadmap)
32. [قرارات الإدارة المطلوبة (`Manager Decisions Required`)](#32-قرارات-الإدارة-المطلوبة-manager-decisions-required)
33. [الأسئلة المفتوحة (`Open Questions`)](#33-الأسئلة-المفتوحة-open-questions)
34. [القيود والحدود (`Limitations`)](#34-القيود-والحدود-limitations)
35. [تقييم التغطية والاكتمال (`Analysis Coverage & Completion Assessment`)](#35-تقييم-التغطية-والاكتمال-analysis-coverage--completion-assessment)
36. [الملاحق ومراجع الأدلة (`Appendices and Evidence References`)](#36-الملاحق-ومراجع-الأدلة-appendices-and-evidence-references)

---

## 1. الملخص التنفيذي (`Executive Summary`)

أُنجز فحص وهندسة عكسية شاملة وغير تدخلية لحزمة التشغيل **`TRASOL111 - Copy`** (`11نظام تراسل 2022.exe` وملحقاته) وقاعدة بيانات **`Amran`** المحلية عبر **16 مرحلة** (`PH-00` .. `PH-15`). أثبتت النتائج أن المنظومة الحالية تنفذ إجراءات حيوية حقيقية للهيئة — في مقدمتها **دورة معاملات التسجيل العقاري والجمهور (`tamem`)** و**المراسلات الإدارية والأرشفة** — غير أنها ترتكز على عميل سميك (`VB.NET WinForms`) متصل مباشرة بقاعدة البيانات مع ثغرات أمنية حرجة (`ISS-032..035`, `049`)، وانعدام تام للنسخ الاحتياطي والتحقق (`ISS-047/048`)، وقنبلة توقف زمني عند حلول عام **`1448هـ`** (`h_yr='1447'`)، وفقدان كامل للمفاتيح الأجنبية ما خلَّف **`10,333` سجلاً يتيماً** (`ISS-025/026`). خلصت الدراسة إلى خطة معمارية وتنفيذية محايدة الخيارات (`OPT-A/B/C`) عبر `4` موجات، تضع على رأس الأولويات **حزمة الطوارئ `Wave 0`** لحماية خادم الإنتاج `Aldiwan` فوراً ثم إعادة البناء المنضبط.

---

## 2. نطاق المشروع (`Project Scope`)

- **داخل النطاق المُنفَّذ:** التحليل الساكن وغير التدخلي لـ `11 EXE` و`103+ DLL` وقوالب `.rpt/.repx/.docx`، واستطلاع بيئة ويندوز للقراءة فقط، واستخلاص مواصفات الواجهات (`180` عنصراً) والوظائف (`2,152` دالة بالبرنامج الرئيسي) وقاعدة بيانات `Amran` (`40` جدولاً، `766` عموداً، `30 View`، `1 Trigger`)، وصولاً لإعداد `BRD`، `SRS`، `Module Blueprint`، `Architecture Options`، `Data Migration Strategy`، `Roadmap & Estimation`، و`Management Decision Pack`.
- **خارج النطاق والمحظور (`Scope Boundaries`):** تعديل ملفات أو بيانات الأصل (`DEC-001`)، اختبارات الحمل على الإنتاج، كشف أي بيانات شخصية لمواطنين أو كلمات مرور (`DEC-002`)، وكتابة الشيفرة البرمجية للنظام الجديد.

---

## 3. المنهجية (`Methodology`)

اعتمد فريق التحليل منهجية صارمة متعددة الطبقات موثَّقة في [SOP.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/SOP.md):
1. **الفحص الساكن الآمن (`Read-Only Static Inspection`):** استخدام `ReflectionOnlyLoadFrom` وتفكيك `IL Disassembly` (بدون تشغيل النماذج المحجوبة) لاستخراج جميع الشاشات والأزرار واستعلامات SQL والصلاحيات والتقارير (`XtraReport.InitializeComponent`).
2. **استطلاع SQL للقراءة فقط (`Amran Metadata & Aggregate Mining`):** استعلام جداول النظام `sys.*`/`INFORMATION_SCHEMA` ومؤشرات الجودة التجميعية فقط دون طباعة PII.
3. **حوكمة صارمة للأدلة والثقة:** تصنيف كل حقيقة (`VERIFIED`, `PARTIALLY_VERIFIED`, `INFERRED`, `UNVERIFIED`, `NOT_ACCESSIBLE`) وربطها بسجل الأدلة (`EVD-001..061`) والأسئلة المفتوحة (`OQ-001..028`).

---

## 4. نظرة عامة على النظام (`System Overview`)

- **التطبيق الرئيسي:** `11نظام تراسل 2022.exe` (`12.57 MB`، `VB.NET WinForms`، `DevExpress v21.2`) مستضاف بمجلد `TRASOL111 - Copy`.
- **المحتوى الهيكلي:** يجمع بين مسارين مؤسسيين تحت نفس الواجهة: معاملات الأراضي/السجل العقاري والجمهور (`tamem`: `532` معاملة، `5,236` إحالة) والمراسلات الإدارية الواردة والصادرة (`wared`: `4`، `sader`: `0` محلياً) والأرشفة (`Tb_Files`, `w_s_kind`).
- **حجم المستخدمين والهيكل في `Amran`:** `13` مستخدماً نشطاً، `16` موظفاً حالياً في `hikal` (مع `26` موظفاً سابقاً محذوفاً)، `29` إدارة، `71` قسماً، `48` جهة، بإجمالي `22,867` صفاً عبر `40` جدولاً.

---

## 5. البيئة والاعتماديات (`Environment & Dependencies`)

- **المضيف المفحوص:** `Windows 10 Pro x64`، `.NET Framework 4.8`، ثقافة `ar-YE`، مع `SQL Server 2019 Express LocalDB (15.0.4153.1)` لقاعدة `Amran` (و`Beta_Test / BETASYSDB` و`PostgreSQL 18` غير مستخدم).
- **الإنتاج المرصود من التهيئة:** يشير `conn.txt.bak` إلى خادم الإنتاج الفعلي `Aldiwan` على `192.168.150.150,1433` (غير متاح حالياً).
- **التبعيات المعيبة والقديمة:** `DevExpress v21.2`، `Crystal Reports 13.0 (X86)`، `DotNetBar2`، `Adobe Flash 2020`، غياب `PdfSharp.dll`، غياب `.config` للتطبيق الرئيسي، بقايا `7 .pdb` و`4 .vshost.exe`، و`0/11` وسم `dpiAware`.

---

## 6. وحدات النظام الحالية (`System Modules`)

وثَّق `PH-01` في [System_Module_Catalog.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/System_Module_Catalog.md) **`10` وحدات (`MOD-01..MOD-10`)**:
`MOD-01` (التشغيل والدخول والحاوية) • `MOD-02` (التسجيل العقاري والتعاميم `tamem`) • `MOD-03` (البريد الوارد `wared`) • `MOD-04` (البريد الصادر `sader`) • `MOD-05` (الأرشفة والصناديق) • `MOD-06` (الإدارة والهيكل والمرجعيات) • `MOD-07` (الباركود والنسخ الاحتياطي) • `MOD-08` (البريد وSMS) • `MOD-09` (التوابع والمساعدات الـ 4 المفقودة/الخطرة) • `MOD-10` (الشاشات الميتة الـ `9` وبقايا المبيعات/المحاسبة).

---

## 7. ملخص جرد الشاشات (`Screen Inventory Summary`)

- **إجمالي العناصر الموثَّقة في [Screen_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Register.md):** **`180` عنصراً** بنسبة تصنيف `100%` (صفر غير مصنف): **`110`** شاشات في التطبيق الرئيسي + **`24`** `XtraReport` + **`38`** عنصراً مساعداً عبر البرامج الفرعية (`Cover2022`, `cover2021`, `All_waradFinl`, `barcode`, `afdal`) + **`8`** ملفات `.exe` مفقودة.
- تم توثيق المواصفات التفصيلية (`27` خاصية) لجميع الشاشات في `02_UI_Reverse_Engineering/Screen_Specifications/`، وحالات الواجهة في `UI_States_Catalog.md`، ولقطتين منقّاتين ما قبل الدخول (`SplScr`, `pass`).

---

## 8. التحليل الوظيفي (`Functional Analysis`)

وثَّق `PH-03` في `03_Functional_Analysis/` مخرجات التفكيك البرمجي على مستوى `124` نوعاً و`2,152` دالة في التطبيق الرئيسي:
- **`35` وظيفة عمل (`FUN-001..FUN-035`)** بـ `22` خاصية ومصفوفة `CRUD` كاملة عبر الجداول الـ `40` + الـ `10` مفقودة.
- **`26` متطلباً وظيفياً (`FR-001..FR-026`)**، **`18` حالة استخدام (`UC-001..UC-018`)**، **`22` قاعدة تحقق (`VR-001..VR-022`)**، و**`20` مسار استثناء (`EF-001..EF-020`)**.

---

## 9. العمليات التجارية (`Business Processes`)

أعاد `PH-04` بناء **`12` عملية مؤسسية (`PROC-001..PROC-012`)** في [Business_Process_Catalog.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/Business_Process_Catalog.md) مع رسوم `As-Is`, `Activity Swimlane`, `State Transition`, و`Sequence`؛ مفصّلةً الدورة العقارية الكاملة ذات الـ `15` محطة (`الإدخال الآلي ← الفحص القانوني ← الإسقاط ← لجنة الفرز ← الإعلان [20.25d] ← التوقيع ← التحصيل ← الختم`) وتداول الوارد والصادر والأرشفة.

---

## 10. قواعد العمل (`Business Rules`)

استخلص `PH-04` **`45` قاعدة عمل (`BR-001..BR-045`)** مع التمييز الصارم بين **السياسات المؤسسية الحقيقية** (التقويم الهجري `UmAlQura`، نطاقات الرؤية الـ `4`، الختم المائي، مدة الإعلان) و**العيوب البرمجية المدمجة** (مفتاح `"123"`، تثبيت `1447`، `"هاني نواس"`، انقلاب `hikal_flow`، و`mobily.ws +966`). وأضافت `PH-12` **`7` قواعد حوكمة جديدة (`BR-046..BR-052`)**.

---

## 11. معمارية قاعدة البيانات (`Database Architecture`)

تعمل `Amran` على `SQL Server 2019 Express LocalDB (Compat=120)` بترتيب `Arabic_CS_AI` ونمط `SIMPLE` (`MDF=200 MB`, `LDF=136 MB`). تضم **`40` جدولاً** (`22,867` صفاً) منها **`5` جداول `HEAP` بلا `PK`** (`halat, aksamSajal, QRCode, Visitors, w_eng`) و`11` جدولاً فارغاً، و**`30` View** (`30/30` صالحة الترجمة)، و**`1` Trigger معيب (`update_delt`)**، و**`0` إجراءات مخزنة / دوال / تسلسلات / `Foreign Keys`**. كما يشير الكود لـ **`10` جداول مفقودة (`MTBL-01..10`)**.

---

## 12. ملخص قاموس البيانات (`Data Dictionary Summary`)

وثَّق `Data_Dictionary.md/.xlsx` كافة الأعمدة الـ **`766`** عبر الجداول الـ `40`: تتركز المرفقات في `Tb_Files` (`3` صفوف تشغل `13.02 MB` في `files2 varbinary` دون `Files image`)؛ وتضم القاعدة **`28` عموداً بأنواع مهجورة** (`18 datetime`, `5 image`, `5 text`) و`116` عمود `bit` في `users` و`70` عموداً متفرعاً في `prop` (منها `8` فارغة و`ef_1..7ap`).

---

## 13. العلاقات البيانية (`Data Relationships`)

رُسم المخطط المنطقي (`ERD.svg`) وحُصرت **`38` علاقة (`REL-001..REL-038`)** دون أي دعم من قاعدة البيانات (`0 FKs`)؛ والربط الفعلي يتم برمجياً عبر `id_ky` أو `oto_sub` أو الاسم النصي للموظف في `hikal`، مع ربط معزول وموقوف لثلاثية `PropRequest*` (`817` صفاً).

---

## 14. نتائج جودة البيانات (`Data Quality Findings`)

كشفت الفحوص الكمية المقيدة في [Data_Quality_Assessment.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/Data_Quality_Assessment.md) (`DQ-001..DQ-009`):
- **`10,333` صفاً يتيماً حقيقياً** (`3,090 tamem_sub` + `3,564 notes(tamem)` + `3,287 notes(wared)` + `392 rodod`) — ويبلغ `12,337` قبل إعادة تصنيف **`2,004` ملاحظة** موسومة خطأً كـ `wared` رغم انتمائها لـ `tamem` (`99.80%` تطابق).
- تصادم `t_id=596` (`oto_sub=2244`) وتكرار `t_id=1` عبر `2022/2024`؛ وتشوه `tamem.geha` (`53.95%` فارغ/0/نقطة/`sldkmnv`)؛ ومسافات في `edarat/aksam`؛ وفقدان `26` موظفاً من `hikal` (`62.47%` من الإحالات)؛ و`325+` تاريخاً شاذاً؛ و`78` إحالة بمدة سالبة (`-37d`).

---

## 15. تحليل الأمان والوصول (`Security & Access Analysis`)

- كشف `PH-07` **تخزين كلمات المرور كنص صريح (`13/13`)**، وعرض `_uname` قبل الدخول، و`SQL Injection` في `pass.pass2()` و`DLookup`، وأسرار `Aldiwan` مكشوفة عبر مفتاح `TripleDES("123")` وداخل مصمم `Cover2022` وأخواتها، وغياب فصل المهام في `ROLE-01/02`، وتناقض نطاق `USR-12`.
- يقتصر سجل `dbo.logs` على **`6` صفوف دخول ناجح فقط** (`2024-10..2026-11`) مع انعدام تدقيق الفشل أو التعديل أو الحذف. وُضعت **`18` ثغرة (`SEC-001..018`)** و**`20` متطلباً أمنياً (`SR-001..020`)**.

---

## 16. التقارير والمستندات (`Reports & Documents`)

حُصر **`30` تقريراً (`REP-001..REP-030`)**: `24` `XtraReport` (`2` ميتان: `bar1`, `print_k`) + `6` تقارير `Crystal X86` (`Cover2022`, `All_waradFinl`)، مع أعطال مؤكدة في ترويسة `p_tamem` واستدعاء `all_tamem_t` لتقرير الصادر `REP-018`؛ إضافةً إلى **`13` قالباً مستندياً (`TPL-001..013`)** تشمل `4 .docx`, `4 .rpt`, و`bar_p2.repx`.

---

## 17. التكاملات والاعتماديات (`Integrations & Dependencies`)

وُثِّقت **`18` نقطة تكامل (`INT-001..INT-018`)**: ربط SQL المباشر، `8 EXEs` مفقودة (`\Scanner.exe`, `\Eng.exe`, إلخ)، `Cover2022/D:\cover.txt`، `13` ملف `.txt` لتمرير الحالة، `\View.txt` المفقود، `mobily.ws (+966)`، `Outlook COM/SMTP`، `D:\mlafat`، و`D:\Backup\`، والريغستري الإقليمي `HKCU`.

---

## 18. التقييم غير الوظيفي (`Non-Functional Assessment`)

رصد القياس السلبي في `PH-09`: `0` دوال `Async`، `196 SELECT *`، `841 LIKE '%`، `0 Pagination`، `0 TX_CALLERS`، تغطية أخطاء `2.3%` (`382/16,365` و`8` ابتلاعات صامتة)، `0 AccessibleName`، `3/109 KeyPreview`، تباين `X86/MSIL`، عدم تفعيل `RCSI`، ونمط `SIMPLE` بلا نسخ احتياطية مكتملة في `msdb`. وأُسِّست **`28` متطلباً غير وظيفي (`NFR-001..028`)** عبر `14` خاصية جودة.

---

## 19. العيوب المؤكدة (`Verified Defects`)

ضمن السجل الموحد الـ `56` قضية (`PH-10`)، يضم التصنيف الدقيق **`11` عيباً برمجياً مؤكداً (`Confirmed Defect`)**: أبرزها `ISS-001` (`w_m_hala=@etaha`)، `ISS-002` (انهيار `files_out`)، `ISS-003` (منع `admin`)، `ISS-004` (`taked_s` دون `SureDone=1`)، `ISS-005` (`wared_inbox3` من `tamem`)، `ISS-008` (عيب `update_delt`)، `ISS-010` (استعلامات `kesm/arch_user/files`)، و`ISS-011` (`all_tamem_t -> REP-018`).

---

## 20. الفجوات الوظيفية (`Functional Gaps`)

**`5` فجوات مصنفة `Functional Gap`** (و`13` في سجل الفجوات الشامل): فقدان الـ `8 EXEs` (`\Scanner.exe`)، انعدام واجهة صيانة `hikal_flow`، غياب آليات التصدير الآمنة و`Pagination`، اختفاء `\View.txt`، وفراغ `sader` و`11` جدولاً محلياً (`OQ-003..007`).

---

## 21. الديون التقنية (`Technical Debt`)

**`5` ديون تقنية رئيسية (`7` في السجل)**: التكرار الثلاثي الهائل للجداول والشاشات (`tamem/wared/sader`)، تراكم `116` بت في `users` و`70` عموداً في `prop`، تشتت `5 EXEs` و`Crystal X86`/`Flash`/`.vshost.exe`، تثبيت `h_yr='1447'` والريغستري و`+966`، وبقاء `9` شاشات ميتة وبقايا مبيعات (`MOD-10`).

---

## 22. المخاطر (`Risks`)

وثَّق المشروع **`25` خطراً رسمياً (`RSK-001..025`)** في `PH-00/09` (`28` في سجل مخاطر `PH-10`) و**`14` خطراً تنفيذياً (`IMP-RSK-001..014`)** و**`10` مخاطر ترحيل (`MIG-RSK-001..010`)**، في مقدمتها (الدرجة `12` الحرجة): فقدان البيانات بلا نسخ `3-2-1`، اختراق أسرار الإنتاج، توقف `1448هـ`، وفجوة `Aldiwan` والأيتام.

---

## 23. تحليل الأسباب الجذرية (`Root Cause Analysis`)

خلصت تحليلات **`5 Whys` (`RCA-001..RCA-010`)** في `PH-10` إلى تمركز الأعطال في **ثلاثة جذور**: (1) معمارية العميل السميك والاتصال المباشر بـ SQL دون API أو Transactions؛ (2) استنساخ ثلاثي فوق قالب مبيعات/محاسبة قديم؛ و(3) انعدام حوكمة البيانات (`0 FKs`) والنسخ والتدقيق. ووثّقت **`RCA-011..012`** حدود غياب الكود المصدري و`Aldiwan`.

---

## 24. المقارنة بين الوضع الحالي والمقترح (`Current vs Proposed Comparison`)

أجرت `PH-11` مقارنة شاملة عبر **`18` مجالاً** (`UI/UX`، `Workflow`، `Automation`، `Reporting`، `Search`، `Data quality`، `Security`، `Permissions`، `Audit`، `Performance`، `Backup`، `Recovery`، `Integration`، `Maintainability`، `Administration`، `Analytics`، `Notifications`، `Operational efficiency`) في [Current_vs_Proposed_Comparison.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/11_Gap_Analysis_Modernization/Current_vs_Proposed_Comparison.md).

---

## 25. التحسينات الموصى بها (`Recommended Improvements`)

قدمت `PH-11` **`36` مبادرة تحسين مبرَّرة (`IMP-M-001..036`)** في `4` موجات: `Wave 0` (`9` مبادرات فورية للأمان والنسخ والأسرار)، `Wave 1` (`12` للنواة والكيان الموحد و`ETL` والأداء)، `Wave 2` (`14` للتقارير والواجهات والماسح الضوئي و`SLA` و`SignalR`)، و`Wave 3` (`1` لتطهير `MOD-10` و`CI/CD`).

---

## 26. المزايا الجديدة المقترحة (`Proposed New Features`)

تم إقرار **`10` مزايا جديدة مبررة (`NFP-001..010`)** (التدقيق الشامل، محرر المسارات وقائمة تدقيق التحصيل، إشعارات `SignalR`، البحث المتقدم، `QR` الذكي، لوحة `SLA`، المسح الضوئي المدمج، تدوير السنة الآلي، `Outbox` يمني `+967`، وأتمتة `3-2-1`)، مع **رفض صريح للمبالغات التقنية** (البلوكشين، الذكاء الاصطناعي، وتطبيق الجوال العام للمواطنين).

---

## 27. متطلبات النظام الجديد (`New System Requirements`)

وُثِّقت بالكامل في `PH-12` (`BRD`, `SRS`, `NSR`): **`30` متطلب أعمال (`BREQ-001..030`)**، **`45` متطلباً وظيفياً تفصيلياً (`SRS-FR-001..045`)**، **`30` حالة استخدام (`UC-001..030`)**، **`28 NFR`**، **`20 SR`**، **`8 DR`**، **`11 IR`**، و**`11` معيار قبول (`AC-001..011`)** قابلة للاختبار والترسية.

---

## 28. الوحدات المقترحة (`Proposed Modules`)

فُصِّلت **`8` وحدات مستهدفة (`MOD-TGT-01..MOD-TGT-08`)** بجميع خصائصها الـ `12` (`Module ID` ← `Migration Requirements`)، تضم **`40` شاشة مستهدفة (`< 25` حقلاً في العرض الواحد)**، مع عزل مشروط لبوابة `PropRequest*` (`DEC-009`) وخطة إسقاط `MOD-09/10`.

---

## 29. الخيارات المعمارية (`Architecture Options`)

قُدِّمت ثلاثة بدائل متوازنة في [Architecture_Options_Analysis.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/12_New_System_Requirements_Architecture/Architecture_Options_Analysis.md) دون اختيار مسبق من الفريق (`DEC-014`):
- **`OPT-A`:** ويب متكامل أبسط (`ASP.NET Core 8 MVC/Razor + SQL + File Share`) — الأقل كلفة وصيانة.
- **`OPT-B`:** معمارية معيارية (`Modular Monolith API + React/Blazor SPA + MinIO/Storage`) — الأعلى مرونة وتوسعاً لربط البوابات المستقبلية.
- **`OPT-C`:** سطح مكتب حديث (`.NET 8 WPF/WinForms RTL`) يتصل حصرياً بـ `HTTPS REST API` — الأفضل للعتاد الطرفي (`USB TWAIN/الحرارية`) مع إغلاق منفذ `1433` كلياً.

---

## 30. استراتيجية الترحيل (`Migration Strategy`)

غطت [Data_Migration_Strategy.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/12_New_System_Requirements_Architecture/Data_Migration_Strategy.md) خرائط التحويل الكاملة للجداول الـ `40` + `MTBL-01..10`، `12` قاعدة تطهير (`CLN-001..012` أبرزها تصحيح `2,004` ملاحظة قبل فرز الأيتام الـ `10,333`)، `10` بوابات تحقق آلية (`VAL-001..010`)، بروفات `Amran` و`Aldiwan`، معادلات المطابقة الحسابية `100%`، القطع في نهاية الأسبوع، وخطة التراجع.

---

## 31. خارطة طريق التطوير (`Development Roadmap`)

أُعدت الخطة الواقعية في `PH-13` عبر بوابة `MS-00` (`2–4` أسابيع قبل `T0`) و`11` مرحلة (`MS-01..MS-11`: Foundation ← Support) مقسمة إلى **`36` حزمة عمل (`PBI-001..036`)** بنطاقات جهد ثلاثية (`OPT-A: 182–279–404 PD` / `18–26` أسبوعاً؛ `OPT-B: 215–505 PD` / `22–32` أسبوعاً؛ `OPT-C: 205–470 PD` / `21–30` أسبوعاً) دون وعود تقويمية وهمية.

---

## 32. قرارات الإدارة المطلوبة (`Manager Decisions Required`)

تحتوي [Decision_Pack.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/14_Management_Decision_Pack/Decision_Pack.md) و`.xlsx` على **`15` بند قرار (`MGT-DEC-01..15`)** بـ `16` عموداً تغطي `DEC-007..014`، وتفويض طوارئ `Wave 0`، و`RPO/RTO`، وقائمة تدقيق التحصيل، ومسح العتاد، وإزالة `MOD-10` — مع ترك قرار المدير مفتوحاً للتوقيع في الاجتماع (`Agenda 90–120m` و`14` شريحة عرض).

---

## 33. الأسئلة المفتوحة (`Open Questions`)

لا يزال **`28` سؤالاً مفتوحاً (`OQ-001..OQ-028`)** في [Open_Questions_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/Open_Questions_Register.md) (`9` حرج، `9` عالٍ، `9` متوسط، `1` منخفض) تخص `Aldiwan` (`OQ-001/009/021/026/027`)، النطاق (`OQ-002..007`)، البيانات والعمليات (`OQ-008..024`)، والـ `RPO/RTO` والعتاد (`OQ-025/028`).

---

## 34. القيود والحدود (`Limitations`)

وُثِّقت بالتفصيل **`10` قيود وحدود (`LIM-001..LIM-010`)** في [Limitations_Report.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/15_Final_Quality_Review_SignOff/Limitations_Report.md) المرتبطة بـ `B-001..B-005`، أبرزها عدم إتاحة خادم `Aldiwan` (`192.168.150.150`)، غياب مصدر WinForms، فقدان `8 EXEs`، انهيار `All_waradFinl`، وحجب ما بعد الدخول حياً (`OQ-023`).

---

## 35. تقييم التغطية والاكتمال (`Analysis Coverage & Completion Assessment`)

تبلغ التغطية التحليلية الثابتة لملفات النسخة وقاعدة `Amran` **`100%`** في جرد الوحدات (`10/10`) والواجهات بالتصنيف (`180/180`) وجداول `Amran` (`40/40`) والعروض (`30/30`) والتكاملات والضوابط؛ بينما تبلغ تغطية حقول التقارير **`25/30` (`83.3%`)** والملفات التنفيذية المتوفرة **`5/13` (`38.5%`)** وقواعد البيانات المفحوصة **`1/2` (`50%`)** والتشغيل الحي للشاشات **`2/110` (`1.8%`)** للأسباب الموثَّقة في [Coverage_Report.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/15_Final_Quality_Review_SignOff/Coverage_Report.md). وبناءً عليه فالحالة الختامية هي **`ANALYSIS_COMPLETE_WITH_LIMITATIONS`**.

| مجال التغطية | العدد المقاس الكلي | التغطية الثابتة / التصميمية | التغطية الحية / الإنتاجية | المرجع والسبب |
|---|---:|---:|---:|---|
| الوحدات الحالية / المستهدفة | `10` / `8` | `100%` | مقيد (`MOD-09`) | غياب `8 EXEs` |
| عناصر الواجهة والتوابع | `180` | `180/180` تصنيفاً (`100%`) | `2/110` حياً (`1.8%`) | حجب ما بعد الدخول (`B-005`) |
| جداول قاعدة البيانات | `40` + `10 MTBL` | `40/40` في `Amran` (`100%`) | `1/2` قواعد (`50%`) | حجب `Aldiwan` (`B-001`) |
| التقارير والقوالب | `30` + `13` قالباً | `25/30` تفصيلياً (`83.3%`) | `0/30` طباعة حية | انهيار `All_waradFinl` (`OQ-003`) |
| الجودة والأمان والعيوب | `28 NFR`, `20 SR`, `56 ISS` | `100%` (قياس سلبي) | `0%` اختبار ضغط | سياسة القراءة فقط |
| المواصفات والقرارات والخطط | `30 BREQ`, `36 PBI`, `15 DEC` | `100%` جاهزية | بانتظار توقيع الإدارة | `MS-00` (`DEC-007..014`) |

---

## 36. الملاحق ومراجع الأدلة (`Appendices and Evidence References`)

- **سجل الأدلة المرجعي:** [00_Project_Control/Evidence_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/Evidence_Register.md) (`EVD-001` .. `EVD-062`).
- **الفهرس الكامل للمخرجات (`225+` ملفاً):** [Final_Manifest.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/15_Final_Quality_Review_SignOff/Final_Manifest.md).
- **مصفوفة التتبع النهائية:** [Requirements_Traceability_Matrix.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/15_Final_Quality_Review_SignOff/Requirements_Traceability_Matrix.md).
- **حزمة عرض الإدارة والتوقيع:** [14_Management_Decision_Pack/Decision_Pack.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/14_Management_Decision_Pack/Decision_Pack.xlsx) و[14_Management_Decision_Pack/Management_Presentation.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/14_Management_Decision_Pack/Management_Presentation.md).
