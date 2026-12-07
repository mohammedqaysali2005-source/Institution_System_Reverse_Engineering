# تقييم جودة البيانات وسلامتها (Data Quality Assessment — PH-05)

**المرحلة:** PH-05 | **ملف Excel التفصيلي:** [Data_Quality_Assessment.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/Data_Quality_Assessment.xlsx)

> **سياسة الخصوصية:** تم إجراء كافة فحوص الجودة عبر استعلامات تجميعية محدودة النطاق (`COUNT`, `MIN`, `MAX`, `SUM`) دون طباعة أي بيانات شخصية لمواطنين أو أرقام هواتف أو كلمات مرور.

## 1. مصفوفة نتائج جودة البيانات (`DQ-001`..`DQ-009`)

| معرف | البُعد | الملخص الكمي | الجداول المتأثرة | الخطورة | التفاصيل والأسباب الجذرية |
|---|---|---|---|---|---|
| DQ-001 | سلامة مرجعية (Orphans) | 10,333 سجلاً يتيماً في الجداول التابعة + 102 رابط أب مكسور | `tamem_sub, notes, rodod` | حرجة | 3,090 في tamem_sub، 3,564 في notes(tamem)، 5,291 في notes(wared)، 392 في rodod نتيجة حذف أول 402 معاملة وبلا FK + إغفال rodod في دوال dell_* |
| DQ-002 | تلوث دلالي (Mislabeling) | 2,004 ملاحظة في notes موسومة كـ wared وهي لـ tamem | `notes, tamem` | حرجة | تطابق 99.80% مع موظفي tamem_sub و 97.36% داخل النافذة الزمنية واقتران بالثواني (94.66%)؛ خلل وسم برمجي يسبق ملاحظة tamem بثوانٍ |
| DQ-003 | تكامل الترقيم (Collisions) | تصادم t_id = 596 وتكرار t_id=1 عبر السنوات 2022/2024 | `tamem, tamem_sub` | عالية | خطأ إدخال في oto_sub=2244 وتثبيت h_yr=1447؛ بدء tamem.oto من 2560 وتصفر الترقيم سنة 1446هـ |
| DQ-004 | نصوص حرة وتلوث مدخلات | 53.95% (287/532) من tamem.geha فارغ أو 0 أو نقطة؛ وتكرار مسافات الإدارات والأقسام | `tamem, edarat, aksam, hikal` | عالية | geha نص حر غير مقيد بـ gehat؛ aksam فيها 4 صفوف بمسافات طرفية و21 بمسافات متكررة؛ edarat فيها 17/29 بتشويه مسافات؛ وnyaba فارغ 99.8% |
| DQ-005 | أعمدة ميتة (100% NULL) | أعمدة فارغة 100% في الجداول المعبأة (edit_hala, Files, ... ) | `tamem, wared, Tb_Files, prop, users` | متوسطة | tamem.edit_hala (532/532)، Tb_Files.Files image (0/3 مقابل files2 3/3)، prop (8 أعمدة)، users (5 أعمدة بريد/تدقيق) |
| DQ-006 | أنواع بيانات مهجورة (Legacy Types) | 28 عموداً بأنواع مهجورة (18 datetime، 5 image، 5 text) | `14 جدولاً مختلفاً` | متوسطة | استمرار استخدام image و text المهجورين منذ SQL 2005 و datetime المحدود الدقة بدلاً من varbinary(max)/nvarchar(max)/datetime2 |
| DQ-007 | شذوذ التواريخ والمدد السالبة | 78 إحالة بمدة سالبة (حتى -37 يوماً) و325 تعارضاً بين UmAlQura و SQL | `tamem_sub, notes, tamem` | عالية | تعديل يدوي أو اختلاف ساعات العميل مع اعتماد UmAlQuraCalendar بديلاً عن SQL CONVERT 131 |
| DQ-008 | ازدواجية وتفكك الحالات | 83 تعليقاً في tamem لا تنعكس على tamem_sub و225 عالقة عند SureDone=1 | `tamem, tamem_sub, halat` | عالية | عدم انعكاس التعليق على التفاصيل و10 معاملات منتهيه تنتهي بأصفار؛ 8 قيم في halat مهملة |
| DQ-009 | انقطاع زمني وبيانات اختبارية | فجوة tamem من منتصف 2023 ثم سجل 1446، مقابل تفاعلات wared/logs حتى 2026-11-29 | `tamem, wared, logs` | عالية | أحدث تاريخ في tamem_sub هو 2023-02-13 بينما wared و logs تحوي سجلات محلية حتى 2026-11-29 |

## 2. مؤشرات القياس المجمعة من القاعدة الحية

| المؤشر التحليلي | القيمة المقاسة |
|---|---|
| `users_total` | `13` |
| `users_plaintext_pwd_nonempty` | `13` |
| `users_stopped` | `0` |
| `hikal_total` | `16` |
| `hikal_distinct_u_nom` | `16` |
| `edarat_trailing_ws` | `0` |
| `aksam_trailing_ws` | `4` |
| `tamem_geha_bad_vals` | `287` |
| `tamem_edit_hala_nonnull` | `0` |
| `tamem_nyaba_nonempty` | `1` |
| `tamem_date_range_min_max` | `2022-12-20 .. 2024-10-07` |
| `tamem_sub_date_range_min_max` | `2022-10-22 .. 2023-02-13` |
| `wared_date_range_min_max` | `2023-06-12 .. 2026-11-29` |
| `logs_total` | `6` |
| `logs_date_range` | `2024-10-07 .. 2026-11-29` |
| `Tb_Files_total` | `3` |
| `Tb_Files_with_Files_image` | `0` |
| `Tb_Files_with_files2_varbinary` | `3` |
| `PropRequest_total` | `133` |
| `PropRequestSub_total` | `653` |
| `PropStructure_total` | `31` |

## 3. الأعمدة المهجورة الأنواع (`28` عموداً: `image` / `text` / `datetime`)
- **`datetime` (18 عموداً):** `Visitors.invdate, e_mail.Sent_m, e_mail.Received_m, wared.DateCreated, wared.DateModified, w_s_kind.DateCreated, sms_out.send_date, Tb_Files.Date_Add, Tb_Files.Update_date, notes.n_datetime, sader.DateCreated, sader.DateModified, logs.date_time, sader_sub.t_open_date, tamem.DateCreated, tamem.DateModified, tamem_sub.t_open_date, wared_sub.t_open_date`
- **`image` (5 عموداً):** `Tb_Files.Files, prop.logo_img, QRCode.qr, multi_barcode.br_img, barcode.br_img`
- **`text` (5 عموداً):** `sms_out.numbersall, sader_sub.cc, tamem_sub.cc, wared_sub.cc, tamem.t_subject`
