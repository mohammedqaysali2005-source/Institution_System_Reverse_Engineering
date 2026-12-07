# جرد قوالب المستندات والملفات المولَّدة (Document Templates Inventory — PH-08)

**المرحلة:** PH-08 | **ملف Excel:** [Document_Templates_Inventory.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/08_Reports_Documents_Integrations_Operations/Document_Templates_Inventory.xlsx)

| المعرف | القالب / المكون | الحجم | النوع والغرض | المتغيرات / الحقول | المصدر / المستدعي | الملاحظات والمخاطر | الدليل |
|---|---|---|---|---|---|---|---|
| TPL-001 | Letter.docx | 15,669 B | قالب Word للخطابات/الملصقات | [Bar1] (رقم القيد), [Bar2] (تاريخ القيد), [Bar3] (المرفقات), [ Bar4 ] (مكرر مرتين) | مجلد التطبيق الرئيسي | يُرجَّح استخدامه عبر \Doc.exe المفقود أو أتمتة Word | VERIFIED (XML Inspect) |
| TPL-002 | Letter01.docx | 19,369 B | قالب Word بديل (معدل) | [Bar1], [Bar2], [Bar3], [ Bar 4 ] — جميعها موسومة "رقم القيد" (خطأ نسخ!) | مجلد التطبيق الرئيسي | نسخة متكررة من Letter.docx تحتوي عيباً نصياً في تسمية الحقول | VERIFIED (XML Inspect) |
| TPL-003 | LetterCop.docx | 15,727 B | مستند Word مولَّد كعينة فعلية | معبأ مسبقاً ببيانات: 2023 &#124; 28/01/2023-06/07/1444 11:15 ص &#124; 4 &#124; 2023-1-2023-1444 | مجلد التطبيق الرئيسي | يثبت التوليد العملي للخطابات المرقمة حتى عام 2023 | VERIFIED (XML Inspect) |
| TPL-004 | LetterCop0.docx | 12,422 B | قالب Word فارغ | محتوى نصي فارغ (0 محارف في document.xml) | مجلد التطبيق الرئيسي | قالب أولي فارغ غير مخصص | VERIFIED (XML Inspect) |
| TPL-005 | bar_p2.repx | 6,489 B | ملف تصميم XtraReport XML للباركود المتعدد | XRPictureBox (Pic2), enw_1..enw_7, XRBarCode (Code128) &#124; مقاس A4 (2100×2970) | مجلد التطبيق الرئيسي | متسلسل بإصدار قديم DevExpress v16.2.3.0 ويحوي نص اختبار "رقم الوارد : 56/IT" | VERIFIED (XML Read) |
| TPL-006 | InOutfrmRep01-02.rpt | 3,031,040 B | تقرير Crystal Reports للوارد/الصادر 01-02 | ملف .rpt محفوظ بالحجم القياسي نفسه (3.03 MB) — بيانات مخزنة محتملة | مجلد التطبيق الرئيسي | لم يُربط باستدعاء صريح في EXE الرئيسي؛ يُحتمل ارتباطه بـ All_waradFinl أو \Rep.exe | VERIFIED (File Size/Type) |
| TPL-007 | InOutfrmRepALL01.rpt | 3,031,040 B | تقرير Crystal Reports الكلي ALL01 | ملف .rpt مطابق بالحجم (3,031,040 بايت) | مجلد التطبيق الرئيسي | نفس الحجم الدقيق للبقية؛ قد يكون مكرراً أو مضمناً لقطة بيانات | VERIFIED (File Size/Type) |
| TPL-008 | InOutfrmRepTot01-05.rpt | 3,031,040 B | تقرير Crystal Reports إجمالي 01-05 | ملف .rpt مطابق بالحجم (3,031,040 بايت) | مجلد التطبيق الرئيسي | مرشح للارتباط بـ \Rep.exe / \RepSajal.exe المفقودة | VERIFIED (File Size/Type) |
| TPL-009 | InOutfrmRepTot01-07_2.rpt | 3,031,040 B | تقرير Crystal Reports إجمالي 01-07_2 | ملف .rpt مطابق بالحجم (3,031,040 بايت) | مجلد التطبيق الرئيسي | مرشح للارتباط بـ \Rep.exe / \RepSajal.exe المفقودة | VERIFIED (File Size/Type) |
| TPL-010 | Add_WaterMarkandStamp (Code Generator) | — (مولّد برمجي) | دمج العلامة المائية والختم على وثائق الصناديق | شعار/ختم مدمج ديناميكياً فوق الصور وملفات PDF في MOD-05 | داخل كود frm_faw / GornalArchive | يُطبّق عند العرض أو الحفظ لأرشيف الصناديق | VERIFIED (IL) |
| TPL-011 | Cover Sheet Generator (D:\cover.txt -> Cover2022) | متغير (نصي) | توليد غلاف وسند المعاملة الواردة | بيانات المعاملة الواردة عبر ملف D:\cover.txt وتقرير sanad | wared.Button10/12 -> Cover2022.exe | معرض للفشل إذا لم يوجد المسار D:\ أو لتوجيه config إلى Trasal | VERIFIED (IL) |
| TPL-012 | Table: docx_Files | 0 صفوف | مستودع مستندات Word في قاعدة البيانات | autoId, id (UQ), [عمود ثنائي] | Amran.dbo.docx_Files | لا يستعلم عنه EXE الرئيسي؛ يُرجَّح ارتباطه بـ \Doc.exe المفقود | VERIFIED (Schema) |
| TPL-013 | Table: sms_temp | 2 صفان | قوالب الرسائل النصية الجاهزة للـ SMS | قوالب نصوص مختصرة لإشعارات المراجعين/الموظفين | Amran.dbo.sms_temp (شاشة sendsms / sms_temp) | جاهزة للدمج لكنها لم تُرسل أي رسالة في Amran (sms_out = 0) | VERIFIED (DB/IL) |
