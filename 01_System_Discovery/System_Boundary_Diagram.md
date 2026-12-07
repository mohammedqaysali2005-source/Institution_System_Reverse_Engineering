# مخطط حدود النظام والبيئة التشغيلية (System Boundary Diagram)

**المعرف:** `PH-01-DLV-04` | **المرحلة:** PH-01 — استكشاف النظام والاستطلاع البيئي  
**تاريخ الإنشاء:** 2026-11-30  
**الملفات المرفقة:** [System_Boundary_Diagram.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/System_Boundary_Diagram.svg) | [System_Boundary_Diagram.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/System_Boundary_Diagram.mmd)

---

## 1. العرض البصري لحدود النظام

![مخطط حدود النظام](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/System_Boundary_Diagram.svg)

---

## 2. تحليل مناطق الحدود والتقاطع (`Boundary Zones Analysis`)

| المنطقة / الحد | المكونات الداخلة ضمن الحد | نقطة العبور / البروتوكول | حالة التحقق والوصول |
|---|---|---|---|
| **1. حدود التطبيق التنفيذي** | `11نظام تراسل 2022.exe` (`110` شاشة + `24` تقريراً)، الوحدات المساعدة العاملة (`Cover2022.exe`, `cover2021.exe`, `ConnectionStringDialogTest.exe`)، وقوالب Word/Crystal/XtraReports. | واجهات WinForms / تشغيل فرعي via `Process.Start` وتبادل نصي عبر `D:\cover.txt`. | `VERIFIED` (باستثناء انهيار `All_waradFinl.exe` وغياب `PdfSharp.dll`) |
| **2. الحدود المحلية للنظام (`Local Host Context`)** | `conn.txt`، `user.config` (في `LocalAppData`)، ملفات `*.txt` المحلية، خطوط `fonts/`، سجل ويندوز `HKCU\Control Panel\International` (`ar-YE` / `dd/MM/yyyy`). | قراءة/كتابة ملفات نصية مشفرة/صريحة وقراءة/تعديل سجل ويندوز. | `VERIFIED` (`\View.txt` و`D:\mlafat` غير موجودين في بيئة التحليل) |
| **3. حدود طبقة البيانات المحلية** | قاعدة البيانات `Amran` المستعادة على `(localdb)\MSSQLLocalDB` (`40` جدولاً، `30` View، `1` Trigger). | `ADO.NET SqlClient` اتصال مباشر **ثنائي الطبقات (2-Tier)** بدون API وسيطة. | `VERIFIED` (قاعدة `BETASYSDB` الثانية داخل `db.bak` لم تُسترجع بعد) |
| **4. حدود الأنظمة المحجوبة والخارجية** | سيرفر الإنتاج `192.168.150.150,1433` (`Aldiwan`)، خوادم تاريخية (`192.168.30.1`, `192.168.100.161`, `site4now.net`)، وبوابة/نظام مجهول يغذي `PropRequest*` (`817` صفاً). | TCP/IP SQL Server (`1433`/`1477`). | `NOT_ACCESSIBLE` (خارج بيئة التحليل وغير متاح شبكياً) |
| **5. حدود البرامج المفقودة والخدمات السحابية** | 8 ملفات `.exe` مفقودة (`\Scanner.exe`, `\Doc.exe`, `\RepSajal.exe`, إلخ)، خدمات ويب (`mobily.ws`, `web.whatsapp.com`, `kwidesoft.com`, `YouTube`)، تكامل Office (`Word`/`Outlook`), و`AnyDesk.exe`. | `Process.Start` / HTTP / COM Automation. | 8 EXEs = `NOT_ACCESSIBLE (MISSING)`<br>الروابط والخدمات = `VERIFIED` في الكود (أغلب جداول البريد/SMS فارغة `0` صف) |
| **6. حدود الأجهزة الطرفية** | ماسحات ضوئية `TWAIN` عبر `LEADTOOLS v16` وطابعات ورقية/ملصقات باركود. | TWAIN / Windows Spooler. | غير متصلة في بيئة التحليل (طابعات افتراضية فقط: PDF, XPS, OneNote, Fax) |
