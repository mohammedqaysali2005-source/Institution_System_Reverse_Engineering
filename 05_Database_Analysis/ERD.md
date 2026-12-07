# مخطط العلاقات المنطقي للكيانات (Logical ERD — PH-05)

**المرحلة:** PH-05 | **المخطط البصري الشامل (40 + 10 جداول):** [ERD.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/ERD.svg) | **المصدر النصي Mermaid:** [ERD.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/ERD.mmd) | **تفاصيل العلاقات الـ 38:** [Relationship_Catalog.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/Relationship_Catalog.md)

---

## 1. المخطط البصري الشامل لقاعدة البيانات (`Amran`)

![المخطط العلائقي لقاعدة بيانات Amran](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/ERD.svg)

---

## 2. المخطط العلائقي لنواة التراسل والسجل والهيكل (`Mermaid erDiagram`)

```mermaid
erDiagram
    tamem ||..o{ tamem_sub : "id_ky=id_ky_sub (VERIFIED)"
    tamem_sub ||..o{ tamem_sub : "ParentFieldName (VERIFIED)"
    tamem_sub ||..o{ rodod : "oto_sub+tbl_kind (VERIFIED)"
    tamem ||..o{ notes : "id_ky+tbl_kind (VERIFIED)"
    wared ||..o{ wared_sub : "id_ky=id_ky_sub (VERIFIED)"
    sader ||..o{ sader_sub : "id_ky=id_ky_sub (VERIFIED)"
    wared o{..o{ sader : "w_link_sader / s_link_wared (VERIFIED)"
    tamem ||..o{ Tb_Files : "id_ky+tbl_kind (VERIFIED)"
    users ||..o{ tamem : "UserCreated (VERIFIED)"
    hikal ||..o{ users : "emplo_id=u_nom (VERIFIED)"
    hikal ||..o{ tamem_sub : "from_u_nom/to_u_nom (VERIFIED)"
    w_s_kind ||..o{ w_s_kind_perm : "id=w_s_id (VERIFIED)"
    PropRequest ||..o{ PropRequestSub : "RequestID (INFERRED)"
    PropStructure ||..o{ PropRequestSub : "PositionID (INFERRED)"
```

---

## 3. الملاحظات المعمارية الجوهرية على نموذج البيانات
1. **انعدام قيود الربط (`0` Foreign Keys):** جميع الخطوط المرسومة تعبّر عن **روابط منطقية فقط** مفككة في طبقة التطبيق والـ 30 View، وليس عن قيود سلامة مرجعية محمية في SQL Server.
2. **نمط التعدد الشكلي المشترك (Polymorphic Pattern):** الجداول `notes` و`rodod` و`Tb_Files` و`mail_out` تخدم الثلاثي `tamem` و`wared` و`sader` عبر عمود مميز (`tbl_kind` أو `tabel_kind`) دون قيود تحقق، مما سمح بتسرب `2,004` ملاحظة باسم `'wared'` لمعاملات `tamem`.
3. **جزر معزولة:** وجود **3** جداول لبوابة عقار منفصلة (`PropRequest*`) و**5** جداول `HEAP` بلا مفتاح أساسي (`halat`, `aksamSajal`, `QRCode`, `Visitors`, `w_eng`) و**10** جداول مفقودة من `Amran` يطلبها كود IL.
