# مخططات النشاط (Activity Diagrams — PH-04)

**المرحلة:** PH-04 | **المخطط البصري بالسباحة:** [Activity_Diagrams.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/Activity_Diagrams.svg) | **المصدر النصي:** [Activity_Diagrams.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/Activity_Diagrams.mmd)

---

## 1. مخطط النشاط الشامل بمسارات السباحة (Cross-Functional Swimlane Activity Diagram)

يُظهر المخطط التفاعلي التالي تقاطع **5 أدوار ومسؤوليات** عبر دورة المعاملة العقارية وتداول المراسلات والأرشفة:

![مخطط النشاط بالسباحة](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/Activity_Diagrams.svg)

---

## 2. مخطط نشاط استقبال وقيد المعاملة والتحقق البرمجي (`PROC-001`, `PROC-002`)

```mermaid
flowchart TD
    S(["تشغيل 11نظام تراسل 2022.exe"]) --> CFG["قراءة user.config ثم conn.txt المشفر بـ TripleDES المفتاح 123"]
    CFG --> CHK_D{"التاريخ dd/MM/yyyy\nأو prop.share_on=True؟"}
    CHK_D -->|"لا"| FIX["فتح fix_date لإجبار تعديل الريجستري"]
    CHK_D -->|"نعم"| LGN["إدخال الاعتماد -> فحص users في pass2()"]
    LGN -->|"اسم admin"| BUG_A["فخ برمجي: عرض رسالة الحظر بلا Exit Sub (يُكمل التحقق!)"]
    LGN -->|"نجاح"| MAIN["فتح g_mainform + contorolform + تشغيل timer_noti_Tick"]
    MAIN --> REC["فتح بطاقة tamem (PROC-002) وتوليد maxid_tamem لقيد h_yr='1447'"]
    REC --> VAL{"فحص Button4: u_project\nوالملفات و nyaba_id؟"}
    VAL -->|"نقص"| ERR["إيقاف الحفظ وإظهار رسالة تحقق"]
    ERR --> REC
    VAL -->|"صالح"| SAV["حفظ tamem + Tb_Files وإطلاق tawgih_tamem"]
```

---

## 3. مخطط نشاط التداول والفحص والإرجاع والإنهاء (`PROC-003`, `PROC-004`)

```mermaid
flowchart TD
    INJ["إحالة جديدة من tawgih_tamem عبر hikal_flow المعكوس\nأو عبر زر هاني نواس الحر"] --> BOX["عرض الإحالة في *_inbox بلون مميز (t_open0=0)"]
    BOX --> OPN["فتح البطاقة -> تحديث t_open0=1"]
    OPN --> TKD{"تأكيد الاستلام؟"}
    TKD -->|"tamem / wared"| S_OK["taked_t / taked: ضبط SureDone=1 + إضافة ملاحظة"]
    TKD -->|"sader_inbox"| S_BUG["خلل taked_s: يغفل ضبط SureDone=1"]
    S_OK & S_BUG --> STEP["تنفيذ العمل الفني/القانوني + تسجيل الرد في rodod عبر rd_in"]
    STEP --> DEC{"نتيجة المرحلة؟"}
    DEC -->|"نواقص / اعتراض / إسقاط"| HLD["تحديث tamem.w_m_hala بأحد أسباب التعليق العشرة (83 صفاً)\nمع بقاء tamem_sub.hala 'جاري العمل عليها'"]
    DEC -->|"إرجاع من التحصيل"| RWK["عودة متكررة إلى قسم الإسقاط (95 مرة موثقة)"]
    RWK --> STEP
    DEC -->|"مكتملة"| CLS["ضبط tam=1 و enjaz=1 وانتقال للمحطة التالية\nحتى التوقيع والختم (0.38 يوم)"]
    CLS --> FIN(["تحول tamem.w_m_hala = 'منتهيه' (42.67%)"])
```

---

## 4. مخطط نشاط المراسلات، الأغلفة، الصناديق والأرشفة (`PROC-005..008`, `PROC-012`)

```mermaid
flowchart LR
    W1["قيد وارد (عام/سري/مخصص) via new_wared -> wared"] --> W2{"طباعة غلاف؟"}
    W2 -->|"نعم"| COV["كتابة D:\cover.txt ثم إطلاق Cover2022.exe"]
    W2 -->|"لا"| W3["توجيه wared_sub (enjaz يضبط)"]
    W3 --> RP["يتطلب جواباً؟ -> فتح sader / multi_sader + الربط الثنائي update_wared/sader"]
    W1 & RP --> ARC["الأرشفة (u_arch_kind): حفظ BLOB في Tb_Files أو نسخ لـ u_arch_path_g"]
    ARC --> FAW{"prop.faw=True؟"}
    FAW -->|"نعم"| WM["تبويب TabN6 -> frm_faw + دمج العلامة المائية والختم"]
    ARC --> OUT["تصدير files_out -> انهيار مؤكد Win32Exception"]
    ARC --> BAK["إغلاق التطبيق (u_bak_ok=True) -> نسخ احتياطي SQL إلى D:\Backup"]
```
