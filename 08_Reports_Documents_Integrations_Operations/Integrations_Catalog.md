# كتالوج التكاملات والأجهزة والملفات الخارجية (Integrations Catalog — PH-08)

**المرحلة:** PH-08 | **إجمالي التكاملات والموارد:** 18 (INT-001..INT-018) | **ملف Excel:** [Integrations_Catalog.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Integrations_Catalog.xlsx)

| المعرف | المكون / التكامل | التصنيف | المسار / الوجهة | الشاشات المستخدمة | الحالة | المخاطر وأثر التحديث |
|---|---|---|---|---|---|---|
| INT-001 | قاعدة بيانات SQL Server المحلية | Database (LocalDB 15.0) | (localdb)\MSSQLLocalDB -> Amran | conn.txt (TripleDES MD5 123) + user.config | نشط ومقروء | بطء user.config عند الإقلاع + اتصال مباشر بلا API |
| INT-002 | خادم الإنتاج المنقطع (Aldiwan) | Database (SQL Server) | 192.168.150.150,1433 -> Aldiwan | conn.txt.bak (وأسرار مدمجة بالمساعدات) | غير متاح (Offline) | تضمين كلمة مرور [REDACTED] في 4 أدوات مساعدة |
| INT-003 | بوابة الرسائل النصية mobily.ws | External HTTP API | http://www.mobily.ws/api/msgSend.php و balance.php | sendsms + prop (mobile_sender/name/pass) | مشفرة بالكود — 0 رسالة في Amran | بروتوكول HTTP غير مشفر + بوابة سعودية +966 غير ملائمة لليمن |
| INT-004 | خادم البريد الإلكتروني (SMTP) | Mail Protocol (SmtpClient) | إعدادات SMTP مخزنة في جدول prop | SendEMail1 -> mail_out | مقيد التجهيز — 0 رسالة في Amran | بيانات اعتماد البريد مخزنة دون Vault حديث |
| INT-005 | عميل Microsoft Outlook المحلي | COM Interop | Outlook Object Model / MAPI | t_outlook -> جلب رسائل وتحويلها لأرشفة/وارد | يتطلب Outlook مثبتاً ومفعلاً | اعتماد هش على بيئة سطح المكتب الخاصة بالموظف |
| INT-006 | تطبيق واتساب ويب (WhatsApp Web) | Browser / URL Launch | Process.Start -> رابط WhatsApp Web | أزرار مساعدة في المراسلات | رابط خارجي يدوي فقط | لا يوجد ربط WhatsApp Business API رسمي |
| INT-007 | تطبيق طباعة الأغلفة Cover2022 / cover2021 | Local IPC (.txt) + EXE | D:\cover.txt + Cover2022.exe (Config: Trasal / 192.168.30.1) | wared.Button10/12_Click | متاح الملف التنفيذي مع خلل الإعداد | تناقض قاعدة Trasal + اعتمادية قاسية على D:\cover.txt |
| INT-008 | أداة تقارير Crystal المساعدة All_waradFinl | Local EXE (DotNetBar2) | All_waradFinl.exe (5 تقارير REP-025..029) | تشغيل مستقل | ينهار فورياً (RUNTIME_CRASH) | تعارض DevComponents.DotNetBar2 يمنع التشغيل |
| INT-009 | أدوات الدعم الفني عن بعد | Local / Missing EXE | AnyDesk.exe (موجود 3.15MB) مقابل \TeamViewerQS.exe (مفقود) | intro, suport | متاح جزئياً (AnyDesk) | فشل زر TeamViewerQS.exe عند النقر لغيابه |
| INT-010 | وحدة الماسح الضوئي (\Scanner.exe + Hardware) | Hardware + Missing EXE | \Scanner.exe + أجهزة تصوير Image PnP | 7 شاشات (wared, sader, tamem, frm_faw...) | منقطع 100% (0 أجهزة + EXE مفقود) | توقف المسح المباشر والاعتماد على إرفاق ملفات قرصية |
| INT-011 | وحدة النزول الميداني للمهندسين (\Eng.exe) | Missing EXE | \Eng.exe (مرشح: w_eng) | tamem_inbox (الزر الميداني) | مفقود 100% | فقدان حلقة الهندسة الميدانية في دورة العقار |
| INT-012 | وحدة نقل الوارد والمستندات والتقارير المفقودة | Missing EXEs (5 ملفات) | \Wared_Move.exe, \tamem.exe, \Doc.exe, \Rep.exe, \RepSajal.exe | wared, tamem, all_tamem, contorolform | مفقود 100% | أعطال صامتة أو رسائل فقدان ملف عند النقر في اللوحة |
| INT-013 | بوابة طلبات العقار المعزولة (PropRequest*) | Unknown External App | تغذية مباشرة لـ PropRequest/Sub/Structure (817 صفاً) | لا يوجد استعلام في 11نظام تراسل 2022.exe | مجهول المصدر (OQ-001) | تدفق بيانات عقارية موازٍ دون واجهة أو مصادقة ظاهرة |
| INT-014 | الطابعات المعرفة بالنظام (Printers) | OS Hardware / Spooler | PrinterSettings.InstalledPrinters (A4 + Barcode) | barcode, print_barcode, print_arch, كل XtraReports | طابعات افتراضية فقط محلياً | غياب طابعة الملصقات الحرارية الفعلية عن بيئة التحليل |
| INT-015 | مجلدات الشبكة والقرص الصلب الثابتة | File System I/O | D:\Backup\, D:\mlafat, D:\ارشيف الشركة, \View.txt | backup, restor, Tb_Files, contorolform | مسارات صلبة غير موجودة محلياً | فشل النسخ أو استعراض الأرشيف الخارجي إذا غابت الأقراص |
| INT-016 | سجل نظام التشغيل Windows Registry | OS Registry Hook | HKCU\Control Panel\International (sShortDate=dd/MM/yyyy) | pass_Load, fix_date | نشط ومقيد بالإقلاع | يرفض التشغيل ما لم تتغير إعدادات الإقليم للويندوز |
| INT-017 | ملفات تبادل الحالة النصية (13 .txt) | Local File IPC | doc_id2, emplo_name_in, File, filesave, fpath, id, id_ky, lok_net0/00, lvl... | تمريرات بين النماذج والعمليات المساعدة | موجودة بالمجلد (0–133 بايت) | آلية بدائية هشة لتخزين الحالة خارج الذاكرة أو القاعدة |
| INT-018 | بقايا حزمة التثبيت والتقارير المنسوخة | Installer Cache / Resources | New Update\نظام تراسل-cache, تجميعات تاجر.resources.dll, 7 .pdb, 4 vshost | مجلد التوزيع TRASOL111 - Copy | بقايا تطوير وتوزيع | يكشف بنية الكود ويدل على أصل قالب تجاري معدل |
