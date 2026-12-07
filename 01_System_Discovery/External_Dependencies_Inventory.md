# جرد الاعتماديات الخارجية والخدمات والأجهزة (External Dependencies Inventory)

**المعرف:** `PH-01-DLV-05` | **المرحلة:** PH-01 | **ملف Excel التفصيلي:** [External_Dependencies_Inventory.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/01_System_Discovery/External_Dependencies_Inventory.xlsx)

> **سياسة الأمان:** تم حجب جميع كلمات المرور التاريخية والافتراضية بالرمز [REDACTED].

| المعرف | الفئة | المكون / الخدمة | المرجع والأدلة | الحالة | الأثر |
|---|---|---|---|---|---|
| **DEP-01** | قاعدة بيانات محلية | (localdb)\MSSQLLocalDB — قاعدة Amran | conn.txt (مشفر TripleDES بمفتاح '123') و user.config | `Localhost Active` | البيئة التشغيلية النشطة للتحليل حالياً |
| **DEP-02** | قاعدة بيانات إنتاجية | 192.168.150.150,1433 — قاعدة Aldiwan | conn.txt.bak (User: sa / Pwd: [REDACTED]) | `NOT_ACCESSIBLE` | خادم الإنتاج البعيد معزول عن شبكة التحليل |
| **DEP-03** | قواعد بيانات تاريخية | `Trasal` (192.168.30.1:1477) • `DB_A2DB0F_barcode` (192.168.100.161) • `stor2` (sql7003.site4now.net) | Cover2022/cover2021.exe.config + conn.dll (نص صريح `[REDACTED]`) | `INACTIVE / HISTORICAL` | تكشف عن بيئات استضافة وسيرفرات سابقة متعددة |
| **DEP-04** | مكتبات واجهة وتقارير | DevExpress WinForms & XtraReports v21.2.5.0 (+ بقايا v11.2, v16.2) | 40 ملف DLL + 90 ملف موارد لغوية (de/es/ja) | `Present (Commercial)` | يتطلب ترخيص مطور لإعادة البناء؛ بقايا قديمة غير مستخدمة |
| **DEP-05** | مكتبات تقارير إضافية | SAP Crystal Reports v13.0.26 + MS ReportViewer v10 | 21 ملف DLL + 4 قوالب .rpt | `Present (Commercial/Runtime)` | مستخدمة داخل الوحدات المساعدة Cover* و All_waradFinl |
| **DEP-06** | مكتبة المسح والصور | LEADTOOLS v16 (Twain, Codecs, WinForms) | 5 ملفات DLL | `Present (Commercial - Unverified Hardware)` | مرتبطة بالماسح الضوئي غير المتوفر في بيئة التحليل |
| **DEP-07** | معالجة PDF | iTextSharp v5.2.1.0 + PdfSharp v1.0.898.0 (MISSING) | 2 ملف DLL موجود + مرجع PdfSharp مفقود في Manifest | `PARTIAL (PdfSharp Missing)` | iTextSharp v5 خاضع لرخصة AGPL؛ فقدان PdfSharp يهدد دوال PDF |
| **DEP-08** | مكتبات منتهية أو مكسورة | Adobe ShockwaveFlash (4 DLLs) + DotNetBar2 v10.4.0.1 | مجلد النظام + All_waradFinl يطلب DotNetBar2 v11.0.0.0 | `OBSOLETE / BROKEN` | Flash ميت أمنياً؛ وتعارض DotNetBar يسقط All_waradFinl عند التشغيل |
| **DEP-09** | برامج تنفيذية مفقودة | \Scanner.exe, \Wared_Move.exe, \tamem.exe, \Doc.exe, \Eng.exe, \RepSajal.exe, \Rep.exe, \TeamViewerQS.exe | Process.Start داخل 11نظام تراسل 2022.exe | `MISSING FROM DISK` | 8 أزرار ومسارات تفشل بسبب غياب الملفات التنفيذية من القرص |
| **DEP-10** | تكامل Office والبريد | Microsoft.Office.Interop.Word (v15) + Interop.Outlook (v9.2) + SMTP | قوالب Letter*.docx + شاشات SendEMail1, t_outlook | `Requires Local MS Office` | يتطلب تثبيت Word/Outlook على جهاز المستخدم |
| **DEP-11** | بوابة رسائل وروابط ويب | `mobily.ws/ar/` • `web.whatsapp.com` • `youtube.com` • `kwidesoft.com` | Process.Start من sendsms, tamem/wared, gawla, hawel, regest | `External Web Services` | اعتماد على بوابة SMS سعودية mobily.ws رغم أن الهيئة يمنية |
| **DEP-12** | أداة دعم عن بعد | AnyDesk.exe v5.4.2.0 | مجلد TRASOL111 - Copy | `Present (Unreferenced)` | موضوع يدوياً كبديل لـ \TeamViewerQS.exe المفقود |
| **DEP-13** | نظام التشغيل والريجستري | HKCU\Control Panel\International (sShortDate, iCalendarType) + D:\cover.txt + D:\mlafat + \View.txt | pass_Load, wared, contorolform, fpath.txt | `OS Coupling / Missing Files` | يفرض تعديل صيغة تاريخ ويندوز، ويقرأ D:\cover.txt و\View.txt المفقودين |
