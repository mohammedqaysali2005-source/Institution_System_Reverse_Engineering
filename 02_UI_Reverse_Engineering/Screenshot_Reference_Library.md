# مكتبة مراجع لقطات الشاشة (Screenshot Reference Library)

**المرحلة:** PH-02 — استكشاف التطبيق وجرد الشاشات  
**تاريخ التحديث:** 2026-11-30  
**النظام محل التحليل:** نظام التراسل والأرشفة (`11نظام تراسل 2022.exe`) — الهيئة العامة للأراضي والمساحة والتخطيط العمراني  

---

## 1. ملخص حالة الالتقاط والضبط الأمني

التزاماً بسياسة **عدم التعديل وعدم تجاوز الصلاحيات أو كشف البيانات الشخصية (Strict Safety, Authorization & Non-Mutation Policy)**:
- تم التقاط وحفظ اللقطات المتاحة من الواجهة التشغيلية **ما قبل تسجيل الدخول فقط**، مع إخفاء قائمة أسماء المستخدمين (`_uname` ListBox) بالكامل لحماية الخصوصية.
- **حجب الشاشات ما بعد المصادقة:** نظراً لأن الدخول الفعلي يتطلب مصادقة مستخدم صالحة ويكتب سجلات دخول في جدول `logs` (وهو محظور وفق سياسة عدم الإدراج وعدم التحايل على المصادقة)، فقد تم توثيق جميع الشاشات الداخلية عبر **تحليل البيانات الوصفية وتفكيك تعليمات IL للقراءة فقط (`ReflectionOnlyLoadFrom` + IL Disassembly)**، وتم تصنيف لقطاتها بـ:
  `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE`.

| التصنيف | العدد | الحالة المرجعية للّقطات | مستوى التوثيق البديل |
| --- | ---: | --- | --- |
| شاشات مَلتقطة ومُنقّاة (Sanitized Captures) | 2 | متوفرة في مجلد `screenshots/` | `OBSERVED_LIVE_AND_METADATA` |
| شاشات شرطية ما قبل الدخول (Connection/Date Errors) | 2 | لم تتحقق شروط خطئها أثناء العرض القياسي | `METADATA_VERIFIED` |
| شاشات ما بعد تسجيل الدخول (Main EXEs Reachable) | 97 | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` | `METADATA_VERIFIED` (100% عناصر/أزرار/أعمدة) |
| تقارير مدمجة قابلة للوصول (`REP-001`..`REP-022`) | 22 | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` | `METADATA_VERIFIED` |
| شاشات وتقارير ميتة / غير مربوطة (`MOD-10`) | 11 | `NOT_ACCESSIBLE (UNREACHABLE)` | `METADATA_VERIFIED` |
| برامج مساعدة (`Helper EXEs/DLLs`) | 38 | غير منفذة حياً (`All_waradFinl.exe` ينهار حياً عند التشغيل) | `METADATA_VERIFIED` |
| وحدات تنفيذية خارجية مفقودة (`Missing EXEs`) | 8 | `NOT_ACCESSIBLE (MISSING FROM DISK)` | موثقة عبر نداءاتها في الكود |

---

## 2. سجل اللقطات المتوفرة والمُنقّاة (Verified Sanitized Screenshots)

| مرجع اللقطة | رقم الشاشة | اسم الشاشة | الأبعاد | ملف الصورة | إجراءات التنقية وإخفاء البيانات (Sanitization / Masking) | حالة التحقق |
| --- | --- | --- | --- | --- | --- | --- |
| `SHOT-001` | [`SCR-001`](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) | شاشة البداية والتحميل (`SplScr`) | `563 × 400` px | [SCR-001_SplScr_sanitized.png](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/screenshots/SCR-001_SplScr_sanitized.png) | لا تحتوي أي بيانات شخصية أو معرفات حساسة (تعرض شعار النظام وشريط التحميل المبدئي فقط). | `VERIFIED` |
| `SHOT-002` | [`SCR-002`](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) | شاشة تسجيل الدخول (`pass`) | `703 × 513` px | [SCR-002_pass_sanitized.png](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/screenshots/SCR-002_pass_sanitized.png) | تم إخفاء مستطيل قائمة المستخدمين `_uname ListBox` عند الإحداثيات `[273, 160, 275, 80]` وتغطيته بنص `[User List Redacted / Sanitized]`، مع إبقاء عناوين الواجهة والأزرار واضحة للتحليل. | `VERIFIED` |

---

## 3. تفاصيل الشاشات غير الملتقطة ومسببات عدم الإتاحة الحية

### أ) الشاشات الشرطية قبل المصادقة (`CONDITIONAL_UNTRIGGERED`)
1. **`SCR-003` (`intro`) — شاشة إعداد الاتصال المبدئي:** لا تظهر إلا عند فشل قراءة ملف `conn.txt` أو فشل الاتصال بالخادم عند إقلاع `SplScr`.
2. **`SCR-006` (`fix_date`) — نافذة تعديل صيغة التاريخ والوقت:** لا تظهر إلا إذا كان تنسيق التاريخ القصير في نظام ويندوز لا يطابق `dd/MM/yyyy`؛ وتحتوي فقط على تعليمات مصورة وزر `إغلاق`.

### ب) الشاشات الداخلية ما بعد تسجيل الدخول (97 شاشة + 22 تقريراً)
- جميع الشاشات من [`SCR-004` (`years`)](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) و[`SCR-005` (`tch`)](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) و[`SCR-007` (`g_mainform`)](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) و[`SCR-008` (`contorolform`)](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) وحتى `SCR-109` (`sms_temp`)، إضافة إلى التقارير `REP-001`..`REP-022`:
  - **حالة اللقطة:** `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE`
  - **متطلب الالتقاط المستقبلي:** توفير حساب اختباري معزول (`Test User`) مُرخَّص به صراحةً في بيئة اختبار معزولة غير إنتاجية (`Amran_Test`)، أو استعراض مباشر من قبل فريق الجهة أثناء جلسة العمل الرسمية.

### ج) الشاشات المهجورة والملفات المفقودة (`NOT_ACCESSIBLE`)
- **9 شاشات ميتة في الملف التنفيذي الرئيسي (`SCR-110`..`SCR-118`):** `Admin`، `regest`، `GornalArchiveIn`، `koyod`، `Form1`، `Form2`، `msgbox_f`، `msgbox_save`، `msgbox_save2` + **تقريران مهجوران (`REP-023` `bar1`، `REP-024` `print_k`):** لا يمكن الوصول إليها من أي زر أو قائمة في واجهة التطبيق الحالية (`UNREACHABLE`).
- **8 برامج تنفيذية مفقودة (`SCR-146`..`SCR-153`):** `\Scanner.exe`، `\Wared_Move.exe`، `\tamem.exe`، `\Doc.exe`، `\Eng.exe`، `\RepSajal.exe`، `\Rep.exe`، `\TeamViewerQS.exe` — غير موجودة في مجلد التشغيل على القرص (`MISSING`).
- **أداة مساعدة منهارة حياً:** `All_waradFinl.exe` — تنهار عند الإقلاع قبل عرض أي شاشة بسبب تعارض إصدار مكتبة `DevComponents.DotNetBar2`.

---

## 4. الروابط المرجعية ذات الصلة
- [سجل الشاشات الشامل (`Screen_Register.md`)](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Register.md)
- [خريطة التنقل (`Navigation_Map.md`)](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Navigation_Map.md)
- [فهرس مواصفات الشاشات (`Screen_Specifications/00_INDEX.md`)](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Specifications/00_INDEX.md)
