# النظرة العامة للنظام واستكشاف الهوية (System Overview)

**المعرف:** `PH-01-DLV-01` | **المرحلة:** PH-01 — استكشاف النظام والاستطلاع البيئي  
**تاريخ الإنشاء:** 2026-11-30  
**الحالة:** مُوثَّق بالأدلة (`VERIFIED`)  

---

## 1. الهوية المرئية والتقنية للنظام (Observable Application Identity)

| الخاصية | القيمة الموثقة | مصدر الدليل |
|---|---|---|
| **اسم التطبيق الرئيسي** | `11نظام تراسل 2022.exe` | فحص المجلد `TRASOL111 - Copy` |
| **عنوان الواجهة المعلن** | `برنامج تــــراســـل .. للمــراســلات الإدارية` | `g_mainform.Text` و`SplScr` |
| **الاسم التجميعي الداخلي (Assembly / Original)** | `afdal` / `WindowsApplication1` / `باركود.exe` (`Copyright © Microsoft 2016`) | `FileVersionInfo` + `.pdb` + PE Manifest |
| **ملفات الموارد المحلية (`ar-SA`)** | `afdal.resources.dll`, `barcode.resources.dll`, `باركود.resources.dll`, `تاجر.resources.dll` | مجلد `TRASOL111 - Copy\ar-SA` |
| **نقطة الدخول التنفيذية (EntryPoint)** | `afdal.My.MyApplication.Main` | تحليل تجميعة .NET (`ReflectionOnly`) |
| **المؤسسة المستنتجة من البيانات والواجهات** | **الهيئة العامة للأراضي والمساحة والتخطيط العمراني** (الجمهورية اليمنية — نطاق `Amran` والإقليم `ar-YE`) | شاشة `pass` + قاعدة `Amran` + صورة `back_g\galsup.jpg` |
| **تاريخ البناء/الأصول المرصود** | نسخة 2021–2022؛ آخر تحديث ملفات قواعد في `PropRequest*`: `2022-12-18` | `analysis/01_files_inventory.md` + تواريخ الملفات |

---

## 2. نوع التطبيق والتقنية المبنية بالأدلة (App Type & Evidence-Backed Stack)

بناءً على فحص الملفات التنفيذية (`EXEs`) والمكتبات المرافقة (`103 DLLs`) وملفات الرموز (`7 PDBs`) وخصائص التجميعة:
- **نوع التطبيق:** تطبيق سطح مكتب تقليدي لنظام Windows (**Desktop Client-Server Application**) بنمط الواجهة متعددة المستندات (**MDI — Multiple Document Interface**) ذات معمارية **ثنائية الطبقات (2-Tier Fat Client)** يتصل مباشرة بخادم قواعد بيانات SQL Server عبر `System.Data.SqlClient` (دون طبقة API وسيطة).
- **الإطار البرمجي ولغة التطوير:**
  - **لغة التطوير:** Visual Basic .NET (`VB.NET` — بفضل وجود `afdal.My.MyApplication`، وملفات `.vb` المولدة للتقارير، واستخدام `Microsoft.VisualBasic` داخل IL).
  - **منصة التشغيل:** `.NET Framework 4.6` للتطبيق الرئيسي `11نظام تراسل 2022.exe` (`AnyCPU / MSIL`)، و`.NET Framework 4.0` لوحدات الأغلفة المساعدة (`x86`) و`All_waradFinl.exe`، و`.NET Framework 4.7.2` لأداة `ConnectionStringDialogTest.exe`؛ يعمل على بيئة التشغيل المثبتة **`.NET Framework 4.8.09037`** على **`Windows 10 Pro (64-bit, Build 19045)`**.
- **طبقات العرض والتقارير الموثقة:**
  - **مكونات الواجهة الرئيسية:** `DevExpress WinForms v21.2.5.0` (40 مكتبة في المجلد + بقايا `v11.2.11.0` وملف معطل `v16.2.3.0`).
  - **التقارير المدمجة والمنفصلة:** `DevExpress.XtraReports v21.2` (24 تقريراً/ملصقاً في الرئيسي) + `SAP Crystal Reports v13.0.26` (4 قوالب `.rpt` ووحدات `Cover2022`, `cover2021`, `All_waradFinl`) + `Microsoft ReportViewer 10.0`.
  - **المسح والصور والملفات:** `LEADTOOLS v16` (`Twain`, `Codecs`), `iTextSharp v5.2.1`, `Microsoft.Office.Interop.Word v15`, `Interop.Outlook v9.2`, إضافة إلى مكتبات قديمة مهجورة (`Adobe ShockwaveFlash`, `DevComponents.DotNetBar2 v10.4`).

> [!IMPORTANT]
> **أثر الأصل التاريخي للقالب البرمجي (`VERIFIED`):** تكشف الموارد (`تاجر.resources.dll`, `باركود.exe`) وأسماء القوائم والنماذج الميتة أن النظام طُوِّر أصلاً فوق قالب **نقاط بيع/مخازن ومحاسبة (`stor1` / `kwidesoft.com`)** ثم عُدِّل ليصبح نظام تراسل وأرشفة مؤسسي.

---

## 3. آلية الإقلاع والولوج الأولى (`Startup & Entry Points`)

تمت مراقبة بدء تشغيل التطبيق بصورة آمنة ودون تجاوز للمصادقة:
1. **الإطلاق:** عند تشغيل `11نظام تراسل 2022.exe` تبدأ وحدة `afdal.My.MyApplication` بعرض شاشة البداية **`SplScr`** (`563 × 400` px) الموثقة باللقطة المنقّاة [SCR-001_SplScr_sanitized.png](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/screenshots/SCR-001_SplScr_sanitized.png).
2. **التحقق البيئي المبدئي:** يقرأ التطبيق سلسلة الاتصال المخزنة أولاً في `user.config` ثم من الملف المشفر `conn.txt`، كما يتحقق من إعدادات الإقليم والتاريخ في سجل الويندوز (`HKCU\Control Panel\International`: يجب توافق `sShortDate = dd/MM/yyyy` عند تعطيل `prop.share_on`).
3. **نوافذ التوجيه المشروطة:**
   - إذا فشل الاتصال بقاعدة البيانات ← تفتح نافذة `intro` التي تتيح تشغيل أداة الربط `ConnectionStringDialogTest.exe` أو الدعم الفني.
   - إذا تعارضت صيغة التاريخ ← تظهر نافذة `fix_date`.
4. **شاشة تسجيل الدخول (`pass`):** في الوضع الطبيعي تفتح شاشة `pass` (`703 × 513` px) الموثقة باللقطة المنقّاة [SCR-002_pass_sanitized.png](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/screenshots/SCR-002_pass_sanitized.png)، وتستعلم جدول `users` لتعبئة قائمة الحسابات `_uname` وتتحقق من كلمة المرور ومصفوفة الصلاحيات (`116` عموداً).
5. **ما بعد المصادقة:** لم يُنفَّذ تسجيل دخول حي التزاماً بسياسة عدم استخدام حسابات الإنتاج وعدم الكتابة في جدول `logs`؛ وتم استكمال جرد الهيكل الملاحي عبر فحص البيانات الوصفية وتفكيك IL (`g_mainform` MDI Shell ← `contorolform` ذات التبويبات الـ 7 والصناديق السريعة الـ 6).

---

## 4. الوحدات الوظيفية الرئيسية المُكتشَفة (High-Level Modules Overview)

ينقسم النظام عبر الواجهة وقاعدة البيانات (`Amran` — `40` جدولاً و`30` View) إلى **10 مجالات/وحدات وظيفية**:
1. **`MOD-01`:** بدء التشغيل، المصادقة، والحاوية الرئيسية ولوحة التحكم (`13` شاشة).
2. **`MOD-02`:** معاملات السجل العقاري والتعاميم (`tamem`, `tamem_sub`, `rodod`, `notes` — `12` شاشة + `5` تقارير) — يُستخدم فعلياً في البيانات لتتبع معاملات المواطنين والأراضي.
3. **`MOD-03`:** إدارة البريد الوارد (`wared`, `wared_sub` — `15` شاشة + `7` تقارير).
4. **`MOD-04`:** إدارة البريد الصادر (`sader`, `sader_sub` — `16` شاشة + `7` تقارير، جدولاه فارغان في النسخة المحلية).
5. **`MOD-05`:** الأرشفة الإلكترونية المستقلة وأرشيف الصناديق (`Tb_Files`, `w_s_kind` — `15` شاشة + `1` تقرير).
6. **`MOD-06`:** الإدارة والتهيئة والبيانات المرجعية (`users`, `edarat`, `aksam`, `hikal`, `hikal_flow`, `gehat`, `prop` — `18` شاشة).
7. **`MOD-07`:** الباركود، النسخ الاحتياطي SQL SMO، والأدوات الإدارية (`6` شاشات + `2` تقرير).
8. **`MOD-08`:** البريد الإلكتروني (Outlook/SMTP) والرسائل القصيرة SMS (`6` شاشات).
9. **`MOD-09`:** الوحدات التنفيذية المساعدة (`Cover2022`, `cover2021`, `All_waradFinl`, `ConnectionStringDialogTest` + `38` عنصراً) والوحدات الخارجية المفقودة (`8 EXEs`).
10. **`MOD-10`:** شاشات وتقارير ميتة وبقايا قالب المبيعات والمحاسبة (`9` شاشات + `2` تقرير)، وجداول بيانات معزولة (`PropRequest*` بـ 817 صفاً لا يقرؤها EXE الرئيسي).

---

## 5. نطاق الوصول، المحدوديات، والمناطق غير المتاحة (`Limitations & Inaccessible Areas`)

| العنصر / المنطقة | التصنيف | التوضيح والأثر على الاستكشاف |
|---|---|---|
| **الكود المصدري الأصلي (`.sln` / `.vb`)** | `NOT_ACCESSIBLE` | غير متوفر؛ اعتمدنا على فحص البيانات، التوصيف البنيوي، ملفات `.pdb` والبيانات الوصفية وIL للقراءة فقط. |
| **خادم الإنتاج `192.168.150.150,1433` (`Aldiwan`)** | `NOT_ACCESSIBLE` | معزول شبكةً عن بيئة التحليل؛ التحليل تم على نسخة قاعدة `Amran` المستعادة من `db.bak` على LocalDB. |
| **قاعدة `BETASYSDB` داخل `db.bak`** | `REQUIRES AUTHORIZATION` | ملف النسخة الاحتياطية يحوي قاعدتين؛ محتوى `BETASYSDB` لم يُسترجع في هذا الفحص (سؤال مفتوح `OQ-007`). |
| **التفاعل الحي بعد شاشة الدخول (`pass`)** | `REQUIRES AUTHORIZATION` | محجوب لعدم توفر حساب اختباري مرخص ولأن الدخول يكتب في `logs` (تجنب الإدراج). |
| **8 ملفات `.exe` ومكتبة `PdfSharp.dll`** | `NOT_ACCESSIBLE (MISSING)` | مستدعاة من الكود ولكنها غير موجودة في `TRASOL111 - Copy`: `\Scanner.exe`, `\Wared_Move.exe`, `\tamem.exe`, `\Doc.exe`, `\Eng.exe`, `\RepSajal.exe`, `\Rep.exe`, `\TeamViewerQS.exe`. |
| **تشغيل `All_waradFinl.exe`** | `RUNTIME_CRASH` | ينهار فور الإقلاع لتعارض إصدار `DevComponents.DotNetBar2` (`11.0.0.0` مطلوب مقابل `10.4.0.1` متوفر). |
| **الأجهزة الملحقة (الماسح الضوئي والطابعات الفيزيائية)** | `NOT_ACCESSIBLE` | لا توجد ماسحات ضوئية (`Image PnP Devices`) أو طابعات ورقية متصلة ببيئة التحليل؛ تتوفر طابعات افتراضية فقط (`Print to PDF`, `XPS`, `OneNote`, `Fax`). |
| **بيانات المواطنين والموظفين الحساسة** | `PROHIBITED` | مُنع عرض أي أسماء حقيقية أو أرقام هواتف أو كلمات مرور في كافة الوثائق والتقارير. |

---

## 6. وثائق المرحلة الأولى المرافقة
- [جرد البيئة والأصول (`Environment_Inventory.xlsx` & `.md`)](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/Environment_Inventory.md)
- [كتالوج وحدات النظام (`System_Module_Catalog.xlsx` & `.md`)](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/System_Module_Catalog.md)
- [مخطط حدود النظام (`System_Boundary_Diagram.md` & `.svg` & `.mmd`)](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/System_Boundary_Diagram.md)
- [جرد الاعتماديات الخارجية (`External_Dependencies_Inventory.xlsx` & `.md`)](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/External_Dependencies_Inventory.md)
- [نتائج الاستكشاف (`Discovery_Findings.xlsx` & `.md`)](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/Discovery_Findings.md)
