# مخططات التسلسل التفاعلي (Sequence Diagrams — PH-04)

**المرحلة:** PH-04 | **المصدر النصي الموحد:** [Sequence_Diagrams.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/Sequence_Diagrams.mmd)

يوضح هذا المستند التفاعلات المتزامنة بين المستخدم، واجهات التطبيق، نظام التشغيل المحلي، قاعدة البيانات `Amran`، والبرامج الفرعية عبر **3 سيناريوهات تشغيلية حرجة**.

---

## 1. تسلسل الإقلاع، فحص البيئة والمصادقة (`PROC-001`)

```mermaid
sequenceDiagram
    autonumber
    actor User as الموظف
    participant App as 11نظام تراسل 2022.exe
    participant Sys as Windows Registry / Disk
    participant DB as قاعدة Amran

    User->>App: تشغيل التطبيق (SplScr)
    App->>Sys: قراءة user.config ثم conn.txt المشفر بـ TripleDES المفتاح 123
    App->>DB: اختبار الاتصال وجلب إعدادات prop (share_on, faw)
    alt الاتصال منقطع
        App-->>User: فتح شاشة intro لإعادة ضبط الاتصال
    else الاتصال متاح
        App->>Sys: فحص تنسيق التاريخ ShortDate == dd/MM/yyyy
        opt التاريخ مختلف و prop.share_on = False
            App-->>User: إجبار شاشة fix_date وتوقف التشغيل
        end
        App->>DB: جلب أسماء المستخدمين النشطين من users
        User->>App: إدخال بيانات الدخول
        App->>DB: تنفيذ pass2() والتحقق من كلمة المرور النصية
        opt اسم المستخدم = admin
            App-->>User: رسالة منع admin مع خلل نسيان Exit Sub (يُكمل مسار التحقق)
        end
        App->>DB: توثيق الدخول في logs وتحميل 116 عمود صلاحية للذاكرة
        App-->>User: تشغيل g_mainform و contorolform ومؤقت timer_noti_Tick
    end
```

---

## 2. تسلسل قيد المعاملة، التوجيه، التداول، والتنبيه (`PROC-002`, `PROC-003`, `PROC-004`)

```mermaid
sequenceDiagram
    autonumber
    actor Emp1 as موظف الخدمات / الإدخال
    participant UI as بطاقة tamem و tawgih_tamem
    participant DB as قاعدة Amran
    participant Timer as timer_noti_Tick
    actor Emp2 as موظف القسم المستلم

    Emp1->>UI: فتح بطاقة tamem الجديدة
    UI->>DB: استعلام maxid_tamem (مقيد ثابت h_yr='1447')
    Emp1->>UI: اختيار المشروع وتعيين nyaba_id (37 / 4 / 2) والمرفقات
    Emp1->>UI: ضغط حفظ (Button4)
    UI->>UI: التحقق من u_project وصلاحية التاريخ ومجلد folder_w_s
    UI->>DB: إدراج tamem بحالة 'جاري العمل عليها' + حفظ Tb_Files (BLOB أو قرص)
    Emp1->>UI: فتح tawgih_tamem لتوجيه الخطوة التالية
    alt التوجيه القياسي
        UI->>DB: استعلام hikal_flow المعكوس (19/20/17 محطة حسب المشروع)
    else زر التوجيه الحر _SimpleButton2
        UI->>UI: السماح فقط للموظف 'هاني نواس' بتجاوز القالب
    end
    UI->>DB: إنشاء صف tamem_sub (t_open0=0, wageb=1) مع إغفال عمود enjaz
    Timer->>DB: فحص دوري للإحالات غير المفتوحة والمتأخرة عن date_b_rd
    Timer-->>Emp2: عرض تنبيه *_noti وتلوين المتأخر (34.76% متأخر)
    Emp2->>UI: فتح الإحالة في *_inbox (تحديث t_open0=1)
    Emp2->>UI: تأكيد الاستلام via taked (ضبط SureDone=1 + ملاحظة)
    Emp2->>UI: إدخال الرد عبر rd_in -> rodod وإقفال الإحالة (tam=1)
    opt وجود مانع فني أو نواقص
        Emp2->>DB: تحديث tamem.w_m_hala إلى تعليق (83 حالة) مع بقاء tamem_sub جارية
    end
```

---

## 3. تسلسل الوارد، طباعة الأغلفة عبر القرص، والربط بالصادر (`PROC-005`, `PROC-006`)

```mermaid
sequenceDiagram
    autonumber
    actor W_User as موظف الوارد
    participant App as شاشات الوارد والصادر
    participant Disk as القرص الصلب D:\
    participant Cov as Cover2022.exe
    participant DB as قاعدة Amran
    actor S_User as موظف الصادر

    W_User->>App: قيد وارد via new_wared -> بطاقة wared
    App->>DB: حفظ wared ومهلة w_rd_khlal ومرفقات Tb_Files + tawgih_wared (يضبط enjaz)
    opt طباعة غلاف المعاملة الواردة
        W_User->>App: ضغط زر طباعة الغلاف
        App->>Disk: كتابة ملف التبادل الوسيط D:\cover.txt
        App->>Cov: استدعاء تنفيذ Cover2022.exe
        Cov->>Disk: قراءة D:\cover.txt
        Cov->>DB: استعلام بيانات الغلاف (ملاحظة: Config يشير لقاعدة Trasal التاريخية)
        Cov-->>W_User: عرض وتصدير الغلاف للطباعة
    end
    S_User->>App: إنشاء خطاب جوابي عبر new_sader أو multi_sader
    App->>DB: حفظ sader ثم تنفيذ update_wared و update_sader للربط الثنائي
    App->>DB: توجيه داخلي via tawgih_sader (يغفل enjaz) و taked_s (يغفل SureDone)
    S_User->>App: طباعة الباركود print_barcode وكشوف التسليم k_taslem
```
