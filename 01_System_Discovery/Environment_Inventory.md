# جرد البيئة التشغيلية والأصول التقنية (Environment & Asset Inventory)

**المعرف:** `PH-01-DLV-02` | **المرحلة:** PH-01 | **ملف Excel التفصيلي:** [Environment_Inventory.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/Environment_Inventory.xlsx)

## 1. توصيف بيئة التشغيل المضيفة (Verified Live Inspection)

| البند | القيمة الموثقة | ملاحظات |
|---|---|---|
| **نظام التشغيل** (`OS Platform`) | Microsoft Windows 10 Pro 64-bit (Build 19045, Ver 10.0.19045) | بيئة استضافة النظام |
| **بيئة التشغيل (.NET)** (`Installed CLR Runtime`) | .NET Framework 4.8.09037 (Release 533325) | يدعم `.NET 4.0 / 4.6 / 4.7.2` للتجميعات |
| **الإعدادات الإقليمية** (`Windows Locale / Date`) | `Locale=ar-YE` • `Lang=ARY` • `sShortDate=dd/MM/yyyy` • `iCalendarType=1` | يطابق شرط التطبيق `dd/MM/yyyy` |
| **محرك قواعد البيانات المحلي** (`SQL Server LocalDB`) | Instances: `MSSQLLocalDB`, `ProjectModels` • القاعدة المستعادة: `Amran` | بديل التحليل المعزول عن الإنتاج |
| **خدمات قواعد البيانات** (`Windows DB Services`) | `postgresql-x64-18` (`Running/Automatic`) • `SQLWriter` (`Running/Automatic`) | `PostgreSQL` خدمة محلية غير مرتبطة بتراسل |
| **قاعدة البيانات الاحتياطية** (`SQL Backup File (db.bak)`) | `db.bak` (`21,019,136` bytes) يحوي: `Amran` + `BETASYSDB` | `BETASYSDB` لم تُسترجع (`OQ-007`) |
| **الطابعات المتاحة بالبيئة** (`Configured Printers`) | OneNote، Microsoft XPS Document Writer، Microsoft Print to PDF، Fax | طابعات افتراضية فقط؛ لا توجد طابعات ورقية/باركود متصلة |
| **الماسحات الضوئية** (`TWAIN / WIA Imaging Devices`) | `0` أجهزة متصلة (`PnpDevice Class=Image` فارغ) | فحص أجهزة المسح الفيزيائية غير ممكن محلياً |
| **إعدادات المستخدم المحلية** (`AppData Local user.config`) | نسختا مجلد: `11نظام_تراسل_2022.exe_Url_csnz...` و `...oy1n...` | يحمل إعداد `ConnectionStringDialogTest.contodb` |
| **مجلد التشغيل ومختبر التحليل** (`Application & Lab Paths`) | الأصل: `TRASOL111 - Copy` (`336` ملفاً) • المختبر: `D:\trasol_lab` (موجود) • `D:\mlafat` و `D:\cover.txt` غير موجودين | معمل `D:\trasol_lab` أُنشئ للمراقبة الآمنة مسبقاً |

## 2. البرامج التنفيذية في مجلد النظام (`11` ملف `.exe`)

| الملف | الحجم (بايت) | الإصدار | ProductName | الدور الموثق |
|---|---:|---|---|---|
| `11نظام تراسل 2022.exe` | 12873216 | 1.0.0.0 | WindowsApplication1 | التطبيق الرئيسي للنظام |
| `afdal.vshost.exe` | 22688 | 14.0.23107.0 | Microsoft® Visual Studio® 2015 | مضيف تصحيح أخطاء Visual Studio |
| `All_waradFinl.exe` | 7689216 | 1.0.0.0 | Eng | وحدة تقارير مكسورة (`DotNetBar2` crash) |
| `All_waradFinl.vshost.exe` | 11592 | 10.0.30319.1 | Microsoft (R) Visual Studio (R) 2010 | مضيف تصحيح أخطاء Visual Studio |
| `AnyDesk.exe` | 3153872 | 5.4.2.0 | AnyDesk | أداة دعم فني مضافة يدوياً |
| `barcode.vshost.exe` | 22688 | 14.0.23107.0 | Microsoft® Visual Studio® 2015 | مضيف تصحيح أخطاء Visual Studio |
| `ConnectionStringDialogTest.exe` | 64000 | 1.0.0.0 | ConnectionStringDialogTest | وحدة مساعدة متصلة لإعداد سلسلة الاتصال |
| `cover2021.exe` | 3071488 | 1.0.0.0 | cover2021 | وحدة مساعدة لطباعة الأغلفة |
| `cover2021.vshost.exe` | 11592 | 10.0.30319.1 | Microsoft (R) Visual Studio (R) 2010 | مضيف تصحيح أخطاء Visual Studio |
| `cover2021_3.exe` | 6476288 | 1.0.0.0 | cover2021 | وحدة مساعدة (نسخة احتياطية قديمة) |
| `Cover2022.exe` | 6825472 | 1.0.0.0 | cover2021 | وحدة مساعدة لطباعة الأغلفة (`Button10` في `wared`) |

## 3. ملخص حزم المكتبات (`103` ملف `.dll`) والأصول غير البرمجية
- **DevExpress WinForms v21.2.5.0:** `40` مكتبة رئيسية + `90` ملف موارد لغوية (`de`, `es`, `ja` — `30×3`) + بقايا `v11.2.11.0` (`5` ملفات) + ملف معطل `33333DevExpress.XtraWizard.v16.20.dll`.
- **SAP Crystal Reports 13.0.26:** `21` مكتبة + `4` قوالب `.rpt` + `log4net.dll`.
- **التقنيات الإضافية:** `LEADTOOLS v16` (`5`)، `SQL Server SMO 2012` (`4`)، `iTextSharp 5.2.1` (`2`)، `MS ReportViewer 10` (`2`)، `Office/Outlook Interop` (`2`)، `ShockwaveFlash EOL` (`4`)، `DevComponents.DotNetBar2 v10.4` (`1`)، `ConnectionStringDialog.dll`، وملف نصي متنكر بامتداد `.dll` هو `conn.dll`.
- **ملفات التصحيح والتهيئة والقوالب:** `7` ملفات `.pdb`، `11` ملف `.config`، `13` ملف `.txt`، `4` قوالب Word (`Letter*.docx`)، قالب `bar_p2.repx`، `13` خطاً عربياً ولاتينياً (`fonts\`)، صورة خلفية `back_g\galsup.jpg`، وبقايا أداة التحديث `New Update\` (`output-info.ini`, `cacheIndex.txt`).
