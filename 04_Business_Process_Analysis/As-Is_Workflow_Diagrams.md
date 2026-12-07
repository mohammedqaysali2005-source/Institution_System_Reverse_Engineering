# مخططات سير العمل الحالية (As-Is Workflow Diagrams — PH-04)

**المرحلة:** PH-04 | **المخطط البصري المرفق:** [As-Is_RealEstate_Workflow.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/As-Is_RealEstate_Workflow.svg) | [As-Is_Workflow_Diagrams.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/As-Is_Workflow_Diagrams.mmd)

---

## 1. مخطط تدفق العمل الفعلي للسجل العقاري (`PROC-003` — 5,236 إحالة فعلية)

![مخطط تدفق السجل العقاري As-Is](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/04_Business_Process_Analysis/As-Is_RealEstate_Workflow.svg)

---

## 2. مخطط المراسلات الإدارية الواردة والصادرة وترابطهما (`PROC-005`, `PROC-006`)

```mermaid
flowchart LR
    EXT(["جهة خارجية / مواطن / Outlook"]) -->|"خطاب وارد"| NW["new_wared<br/>(عام/سري/مخصص + رقم أقصى)"]
    NW --> WC["wared Card<br/>(قيد + مهلة w_rd_khlal + مرفقات Tb_Files)"]
    WC -->|"Button10 + D:\cover.txt"| COV["Cover2022.exe<br/>(طباعة الغلاف والسند)"]
    WC -->|"tawgih_wared (يضبط enjaz)"| WI["wared_inbox -> taked<br/>(SureDone=1 + ملاحظة)"]
    WC -.->|"متابعة المتأخر (wared_rd_atention)"| EA["edit_atten<br/>(تمديد المهلة + notes)"]
    WI -->|"يتطلب رداً رسمياً بصادر؟"| NS["new_sader / multi_sader<br/>(قيد صادر فردي أو لجهات متعددة)"]
    NS --> SC["sader Card<br/>(ربط ثنائي sader.update_wared / wared.update_sader)"]
    SC -->|"tawgih_sader (يغفل enjaz)"| SI["sader_inbox -> taked_s<br/>(خلل: يغفل SureDone=1)"]
    SC -->|"k_taslem / all_sader"| OUT(["تسليم / طباعة باركود و XtraReport"])
```

## 3. مخطط دورة الأرشفة الإلكترونية المستقلة والصناديق (`PROC-007`, `PROC-008`)

```mermaid
flowchart TD
    SRC["ملف من القرص / مجلد متكامل (arch_folder) / [ماسح ضوئي Scanner.exe مفقود]"]
    SRC --> TREE["ربط بشجرة w_s_kind + صلاحيات w_s_kind_perm (add_u_folder)"]
    TREE --> SAVE{"خيار الحفظ u_arch_kind"}
    SAVE -->|"داخل القاعدة"| DB[("Tb_Files (BLOB / varbinary)")]
    SAVE -->|"خارج القاعدة"| DSK["u_arch_path_g (نسخ قرصي + وصف)"]
    DB & DSK --> EXP["تنبيهات الانتهاء (arch_attention -> arc_atten2)"]
    DB & DSK --> BOX["أرشيف الصناديق (frm_faw / GornalArchive) + ختم مائي"]
    DB & DSK --> OUT["files_out تصدير جماعي -> [عطل Win32Exception]"]
```
