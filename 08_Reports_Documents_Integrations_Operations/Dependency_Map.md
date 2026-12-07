# خريطة الاعتماديات للمخرجات والتكاملات والعمليات (Dependency Map — PH-08)

**المرحلة:** PH-08 | **المخطط البصري:** [Dependency_Map.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Dependency_Map.svg) | **المصدر النصي:** [Dependency_Map.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Dependency_Map.mmd)

---

## 1. المخطط البصري للاعتماديات والتكاملات والأجهزة

![خريطة اعتماديات المخرجات والتكاملات](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Dependency_Map.svg)

---

## 2. جرد الأجهزة الطرفية والملفات الخارجية وملفات `.txt` المحلية

### أ) الأجهزة الطرفية (Hardware & Devices — Verified Live)
| الجهاز / الواجهة | الحالة في بيئة التحليل | الاستدعاء البرمجي الموثَّق | الأثر والملاحظة |
|---|---|---|---|
| **الطابعات (`InstalledPrinters`)** | طابعات افتراضية فقط (`Microsoft Print to PDF`, `OneNote`, إلخ) دون طابعات حرارية أو ليزر فيزيائية | `PrinterSettings.InstalledPrinters`, `ReportOnStartPrint`, `barcode` | تدعم طباعة A4 وملصقات الباركود؛ غياب الطابعة الحرارية الفعلي يمنع اختبار المعايرة الفيزيائية |
| **الماسح الضوئي (`Scanner`)** | **0** أجهزة تصوير (`Get-PnpDevice -Class Image = 0`) | استدعاءات `Process.Start(\Scanner.exe)` في `7` شاشات | منقطع تماماً لغياب العتاد وغياب الملف التنفيذي `\Scanner.exe` |
| **شاشة لمس (`Touch`)** | غير متوفرة؛ واجهة افتراضية فقط | النموذج `tch` (لوحة أرقام شاشة الدخول) | عنصر إدخال اختياري مهجور في الأغلب |

### ب) الملفات الوسيطة والتهيئة في مجلد التطبيق (`TRASOL111 - Copy`)
- **ملفات التهيئة والاتصال والترخيص:** `conn.txt` (`120 B`, مشفر `TripleDES("123")`)، `conn.dll` (`نصي صريح` — ثغرة)، `lic.txt` (`140 B`)، `afdal.exe.config`, `All_waradFinl.exe.config`, `Cover2022.exe.config` (يشير لـ `Trasal`)، `cover2021.exe.config`, `barcode.exe.config`, `user.config` في AppData المحلي.
- **ملفات تبادل الحالة والمؤقتات النصية (`13 .txt`):** `doc_id2.txt` (`6 B`), `ef_sal.txt` (`0 B`), `emplo_name_in.txt` (`6 B`), `File.txt` (`2 B`), `filesave.txt` (`8 B`), `fpath.txt` (`14 B`), `id.txt` (`6 B`), `id_ky.txt` (`4 B`), `lok_net0.txt` (`133 B`), `lok_net00.txt` (`133 B`), `lvl.txt` (`18 B`).
- **مسارات الأقراص الصلبة المفروضة بالكود:** `D:\cover.txt` (لتبادل بيانات الغلاف مع `Cover2022.exe`)، `D:\Backup\` (مجلد النسخ الاحتياطي الإلزامي)، `D:\mlafat` و`D:\ارشيف الشركة` (مسارات `prop` / `fpath.txt`)، `\View.txt` (تخصيص اللوحة — مفقود).
- **مجلدات الموارد والتعريب والمخلفات:** `ar-SA/`, `de/`, `es/`, `ja/`, `fonts/`, `back_g/`, `mail/`, و`New Update\نظام تراسل-cache\` (`Advanced Installer`).
