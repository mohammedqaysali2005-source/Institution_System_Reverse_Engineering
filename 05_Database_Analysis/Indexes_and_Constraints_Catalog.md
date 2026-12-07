# كتالوج الفهارس والقيود (Indexes and Constraints Catalog — PH-05)

**المرحلة:** PH-05 | **ملف Excel التفصيلي:** [Indexes_and_Constraints_Catalog.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/Indexes_and_Constraints_Catalog.xlsx)

## 1. الملخص الكمي للفهارس (`42` صفاً في `sys.indexes`)
- **فهارس المفاتيح الأساسية (`CLUSTERED PK`):** **35** فهرساً.
- **جداول بلا فهرس تجميعي أو مفتاح أساسي (`HEAP`):** **5** جداول (`aksamSajal`, `halat`, `QRCode`, `Visitors`, `w_eng`).
- **فهارس ثانوية غير تجميعية (`NONCLUSTERED UNIQUE`):** **2** فقط (`Tb_Files.id` و`docx_Files.id`)؛ ولا يوجد **أي فهرس استعلامي** (`0` Non-unique Indexes) على مفاتيح الربط والبحث الساخنة (`id_ky`, `id_ky_sub`, `ParentFieldName`, `b_date`, `to_u_nom`, `oto_sub` في `rodod`, `tbl_kind`)!

## 2. الملخص الكمي للقيود (`74` قيداً في `sys.objects`)
- **`PRIMARY_KEY_CONSTRAINT`:** **35** قيداً (5 جداول بلا PK).
- **`DEFAULT_CONSTRAINT`:** **37** قيداً (`18` منها تخص ثلاثي `PropRequest*` المعزول، و`19` لبقية النظام؛ مع ملاحظة القيد التاريخي `DF_tamem_nashat` على عمود `tamem.etaha`).
- **`UNIQUE_CONSTRAINT`:** **2** فقط (على أعمدة `uniqueidentifier id` في `Tb_Files` و`docx_Files`).
- **`FOREIGN_KEY_CONSTRAINT`:** **0** | **`CHECK_CONSTRAINT`:** **0**.

## 3. أبرز توصيات الفهرسة المفقودة للنظام الحديث
1. إنشاء فهارس على مفاتيح الربط وتاريخ المعاملة: `(id_ky)`, `(id_ky_sub)`, `(ParentFieldName)`, `(oto_sub, tbl_kind)`, `(b_date)`.
2. فرض `PRIMARY KEY` و`FOREIGN KEY` على كافة الجداول المرجعية والتشغيلية وتفادي جداول `HEAP`.
