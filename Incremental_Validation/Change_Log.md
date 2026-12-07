# سجل التغييرات التفصيلي — المراجعة التكاملية بدليل المستخدم (`Incremental Validation`)

**المشروع:** التحليل العكسي لنظام تراسل — الهيئة العامة للأراضي  
**تاريخ التنفيذ:** 2026-12-01 | **المرجع الأساسي:** [Manual_vs_Existing_Analysis_Report.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/Incremental_Validation/Manual_vs_Existing_Analysis_Report.md)  
**ضمان الحفظ:** أُخذت نسخ احتياطية مطابقة للأصل حرفياً قبل أي تعديل في مجلد [_Original_Backups](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/Incremental_Validation/_Original_Backups)، واقتصر التحديث على **الوثائق الـ `6` المتأثرة فعلياً** دون إعادة تنفيذ `PH-00`–`PH-15` ودون إنشاء نسخ مكررة.

---

## ملخص الوثائق المحدَّثة (`6` وثائق + مزامنة `5` ملفات `.xlsx` مرافقة لها)

| # | الوثيقة المحدثة | النسخة الاحتياطية الأصلية | نوع التعديل | المبرر والأدلة المصدرية |
| :--- | :--- | :--- | :--- | :--- |
| **1** | [Open_Questions_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/Open_Questions_Register.md) (+ `.xlsx`) | `_Original_Backups/00_Project_Control__Open_Questions_Register.md` | تفسير `OQ-012` وإثراء `OQ-003` و`OQ-016` وتحديث الإحصائيات | تفسير مدد الخدمة `37 (7+30), 4, 2` من مخططات الدليل ص45–47 + `Amran.dbo.tamem` (`147`/`356`/`28`)؛ وتوثيق استعادة واجهة `Scanner` (ص9/26/37) وحقل الكود/النيابة (ص48/50) |
| **2** | [Business_Rules_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/Business_Rules_Register.md) (+ `.xlsx`) | `_Original_Backups/04_Business_Process_Analysis__Business_Rules_Register.md` | إثراء القواعد `BR-013`, `BR-017`, `BR-026` بالأدلة التحققية | تأكيد أساس مدد التسجيل (`BR-013`)، توثيق التعارض بين `hikal_flow` (`20/19/17` خطوة تنتهي بالإقفال) ومخططات الدليل المختصرة (`BR-017`)، وتأكيد أثر `etaha` في إيقاف إعادة التوجيه (`BR-026`، ص12) |
| **3** | [Reports_Catalog.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Reports_Catalog.md) (+ `.xlsx`) | `_Original_Backups/08_Reports_Documents_Integrations_Operations__Reports_Catalog.md` | إضافة قسم `"الملاحظات التحققية المضافة من دليل المستخدم (2022-12-16 — EVD-063)"` | توثيق أعمدة `4` تقارير Crystal مصوَّرة (ص55–58، بما فيها نافذة `SAP CRYSTAL REPORTS` ص57) وسرد المخرجات الـ `18` في فهرس الدليل ص3 تحت `Needs Live Verification` |
| **4** | [Software_Requirements_Specification.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/12_New_System_Requirements_Architecture/Software_Requirements_Specification.md) (+ `.xlsx`) | `_Original_Backups/12_New_System_Requirements_Architecture__Software_Requirements_Specification.md` | إثراء المتطلبات `SRS-FR-015`, `SRS-FR-029`, `SRS-FR-037` بتفاصيل الدليل الموثقة | إضافة التوجيه `أساسي`/`نسخة` و`استبعاد من صناديق المراسلات` وقفل `etaha=مغلق` (`SRS-FR-015`)، وخيارات الحفظ الثلاثة ووسوم البحث في الماسح (`SRS-FR-029`)، وخط أساس `37/4/2` SLA (`SRS-FR-037`) |
| **5** | [Evidence_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/Evidence_Register.md) (+ `.xlsx`) | `_Original_Backups/00_Project_Control__Evidence_Register.md` | إضافة الدليل الجديد **`EVD-063`** (مع الحفاظ على `EVD-001..062`) | توثيق فحص الدليل (`58` صفحة، `2022-12-16`) ومقاطعته مع `Amran` (`mashro`, `hikal_flow`, `tamem`, `halat`) و`IL` |
| **6** | [Agent_Execution_Log.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/Agent_Execution_Log.md) | `_Original_Backups/00_Project_Control__Agent_Execution_Log.md` | إضافة القيد **`039`** وتحديث سطر التذييل الزمني | تسجيل جلسة التحقق التكاملي وتوثيق استخدام القراءة فقط وعدم توفر MCP للتطبيق الحي |

---

## تفاصيل التغييرات الدقيقة (`Before -> After`)

### 1. [Open_Questions_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/Open_Questions_Register.md)
- **`OQ-012`:**
  - **قبل:** الوضع `⏳ مفتوح` | الملاحظات: `غير مذكورة بدقة في الدليل السابق` (أو تعليق فتح التحقق).
  - **بعد:** الوضع `✅ مُفسَّر بالدليل (تأكيد الاستمرار)` | الملاحظات: إثبات أنها مدد الخدمة الرسمية (`37` يوماً = `7+30` إعلان للتسجيل الأولي، `4` أيام قبل 2019، `2` يومان بعد 2019) من ص45–47 و`mashro` مع بقاء تكرار الرقم في `nyaba_id` شاذاً برمجياً.
- **`OQ-003`:** إثراء حقل الملاحظات بكشف واجهة `Scanner.exe` (`3` خيارات حفظ + وسوم، ص9/26/37) و`4` تقارير Crystal مصورة (ص55–58) مع الإبقاء على `⏳ مفتوح` للتحقق الحي.
- **`OQ-016`:** إثراء حقل الملاحظات برصد مربع رقم صغير (`19`/`23`) بجانب `اسم الموضع` وحقل `بالنيابة عن` في ص48/50.
- **إحصائيات السجل (الأسطر 98–99):** تحديث الإحصاء من `0` مُجاب عليها إلى `مُجاب عليها / مُفسَّر بالدليل: 1` و`مفتوحة: 27`.

### 2. [Business_Rules_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/Business_Rules_Register.md)
- **`BR-013`:** إضافة إحصائيات التوزيع (`147` / `356` / `28` صفاً في `Amran`) وشرح `37 = 7 + 30` يوماً وتحديث الإحالة إلى `OQ-012 (مؤكد بالدليل)` و`EVD-063`.
- **`BR-017`:** توثيق قفل قائمة الاختيار في الواجهة على الخطوة المصرحة فقط (ص51/54) ورصد التعارض التفصيلي بين `hikal_flow` (`20/19/17` خطوة بما فيها لجنة الفرز والمتابعة وانتهاءً بالختم والإقفال) ورسوم الدليل (ص45–47 التي تختم عند حفظ الوثائق).
- **`BR-026`:** توثيق السلوك التنظيمي المؤكد في ص12 بأن `etaha` (`متاح`/`مغلق`) يوقف قدرة المستلم على إعادة الإحالة ويضبط معيار الإظهار بالصندوق، مما يبرهن أثر الخلل الفعلي في `w_m_hala` مع ربط `EVD-063`.

### 3. [Reports_Catalog.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Reports_Catalog.md)
- الإبقاء على كامل جدول `REP-001`..`REP-030` و`REP-EXT-01`..`REP-EXT-02` كما هو، وإلحاق قسم **`الملاحظات التحققية المضافة من دليل المستخدم (2022-12-16 — EVD-063)`** الذي يوثق أعمدة تقارير ص55–58 والـ `18` مخرجاً المذكورة في فهرس ص3.

### 4. [Software_Requirements_Specification.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/12_New_System_Requirements_Architecture/Software_Requirements_Specification.md)
- **`SRS-FR-015`:** تضمين التوجيه **`أساسي (الأصل)`** و**`نسخة`** وخيار **`استبعاد من صناديق المراسلات`** وقفل إعادة التوجيه (`etaha=مغلق`) مع ربط `EVD-063`.
- **`SRS-FR-029`:** تضمين خيارات حفظ الماسح الضوئي الثلاثة (`صور فقط` / `كل صورة PDF` / `دمج الكل في PDF واحد`) ووسوم البحث ودوران/تكبير المعاينة (`EVD-063`).
- **`SRS-FR-037`:** تضمين خط الأساس الرسمي لمدد `SLA` (`37` للأولي [`7+30` إعلان]، `4` لما قبل 2019، `2` لما بعد 2019 رهن التأكيد الإداري) وربط `EVD-063`.

### 5. [Evidence_Register.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/Evidence_Register.md) و[Agent_Execution_Log.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/00_Project_Control/Agent_Execution_Log.md)
- إضافة السجل **`EVD-063`** والقيد التنفيذي **`039`** لتوثيق سلسلة الأدلة والتحقق دون المساس بالسجلات السابقة (`EVD-001..062`, `001..038`).

---

*جميع التغييرات السابقة مقيدة بنطاق التحديث التراكمي للتحليل الحالي ولا تتضمن أي تعديل في بنية المراحل أو ملفات النظام الجديد التصميمية.*
