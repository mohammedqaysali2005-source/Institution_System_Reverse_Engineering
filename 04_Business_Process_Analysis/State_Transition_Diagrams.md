# مخططات انتقال الحالات (State Transition Diagrams — PH-04)

**المرحلة:** PH-04 | **المخطط البصري:** [State_Transition_Diagrams.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/State_Transition_Diagrams.svg) | **المصدر النصي:** [State_Transition_Diagrams.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/State_Transition_Diagrams.mmd)

---

## 1. المخطط البصري الموحد لحالات المعاملة والإحالة (`532` معاملة و `5,236` إحالة)

![مخططات انتقال الحالات](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/State_Transition_Diagrams.svg)

---

## 2. آلة حالات رأس المعاملة (`tamem.w_m_hala` و `etaha`)

```mermaid
stateDiagram-v2
    direction RL
    [*] --> Active : "قيد جديد في tamem"
    Active : "جاري العمل عليها\n216 معاملة (40.60%)"
    Suspended : "معلق أو موقوف\n83 معاملة (15.60%)\n74 موقف + 9 إيقاف"
    Completed : "منتهيه\n227 معاملة (42.67%)"
    Rejected : "مرفوضه\n6 معاملات (1.13%)"

    Active --> Suspended : "تسجيل أحد أسباب التعليق العشرة"
    Suspended --> Active : "استيفاء النواقص واستئناف العمل"
    Active --> Completed : "ختم وإقفال الوثيقة"
    Suspended --> Rejected : "رفض نهائي"
    Active --> Rejected : "رفض مباشر"
    Completed --> [*]
    Rejected --> [*]
```

### ملاحظات سلوكية محققة على رأس المعاملة:
- **ثغرة التزامن بين الرأس والتفاصيل:** عندما تتحول `tamem.w_m_hala` إلى إحدى حالات التعليق (`83` معاملة)، تبقى `tamem_sub.hala` في السجلات الفرعية بقيمة `'جاري العمل عليها'` دون إشعار القسم المنفذ بتجميد المعاملة.
- **حقل `edit_hala` ميت بالكامل:** يحمل قيمة `NULL` في `532` من `532` صفاً في `tamem`.
- **تلوث الحالة عبر `Button10_Click`:** في شاشة `wared_inbox` يُمرر المعامل `@etaha` إلى العمود `w_m_hala` بدلاً من عمود الإتاحة `etaha`، ما يطمس حالة الوارد.
- **جدول `halat` المرجعي (`21` صفاً):** يفتقر إلى المفتاح الأساسي `PK`، ويحوي `8` قيم غير مستخدمة وتكرارات دلالية لأسباب التوقف.

---

## 3. آلة حالات خطوة الإحالة الفردية (`tamem_sub` / `wared_sub` / `sader_sub`)

```mermaid
stateDiagram-v2
    direction RL
    [*] --> Unread : "إنشاء إحالة (t_open0=0, wageb=1)"
    Unread : "مُرسلة غير مقروءة\n202 صف (3.86%)"
    Opened : "مفتوحة قيد المعالجة\n257 صفاً (4.91%) | t_open0=1"
    Confirmed : "مؤكدة الاستلام عالقة\n225 صفاً (4.30%) | SureDone=1"
    Done : "منجزة ومقفلة قياسياً\n4,526 صفاً (86.44%) | tam=1, enjaz=1"

    Unread --> Opened : "فتح البطاقة في *_inbox"
    Opened --> Confirmed : "تنفيذ taked / taked_t"
    Confirmed --> Done : "تسجيل الرد في rodod والإقفال"
    Opened --> Done : "إغلاق مباشر أو عبر taked_s (يغفل SureDone)"
    Done --> [*]
```

### مصفوفة تركيبات الأعلام والحالات الشاذة (`5,236` إحالة):
| الحالة / التركيبة | الأعلام (`t_open0`, `SureDone`, `tam`, `enjaz`, `wageb`) | العدد الفعلي | النسبة | التفسير والتنبيه الهندسي |
| :--- | :--- | :---: | :---: | :--- |
| **مقفلة ومكتملة قياسياً** | `1, 1, 1, 1, 1` | `4,526` | `86.44%` | الدورة السليمة الكاملة (تطابق `tam` و`enjaz` بنسبة `99.96%`). |
| **مفتوحة دون إنجاز** | `1, 0, 0, 0, 1` | `257` | `4.91%` | اطّلع الموظف على الإحالة ولم يؤكد استلامها أو يغلقها بعد. |
| **مؤكدة الاستلام وعالقة** | `1, 1, 0, 0, 1` | `225` | `4.30%` | استُلمت رسمياً via `taked` لكنها بقيت معلقة دون إقفال `tam/enjaz`. |
| **مُرسلة غير مقروءة** | `0, 0, 0, 0, 1` | `202` | `3.86%` | لم تُفتح في صندوق الوحدة المستلمة بعد (`t_open0=0`). |
| **للعلم فقط (غير واجبة الرد)** | `wageb=0` (مختلطة) | `9` | `0.17%` | استثناء لا يخضع لالتزامات الرد. |
| **إقفال شاذ بأعلام صفرية** | `0, 0, 0, 0` (نهاية معاملة `'منتهيه'`) | `10` معاملات | شاذ | معاملات منتهية إجمالاً رغم انتهائها بإحالة آخر حالة فيها `'منتهيه'` وبأعلام أصفار بالكامل! |
