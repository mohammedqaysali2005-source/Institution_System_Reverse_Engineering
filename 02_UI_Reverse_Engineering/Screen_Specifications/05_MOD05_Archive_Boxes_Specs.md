# مواصفات شاشات الوحدة MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق

**المرحلة:** PH-02 | **عدد الشاشات في هذا المستند:** 15 | **العودة للفهرس:** [00_INDEX.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Specifications/00_INDEX.md)

## جدول المحتويات السريع
- **SCR-063** — `frm_attchmentsMange_2`: الأرشفة المنفصلة للمستندات (Archive Manager)
- **SCR-064** — `arch_search`: البحث في الأرشيف (Search & Viewer)
- **SCR-065** — `arch_attention`: تنبيهات المستندات (Alert & Viewer)
- **SCR-066** — `arch_folder`: تحميل مجلد كامل للأرشيف (Batch Dialog)
- **SCR-067** — `ins_file`: نسخ مستند إلى مجلد (Picker Dialog)
- **SCR-068** — `ins_folder`: اختيار مجلد الحفظ (Picker Dialog)
- **SCR-069** — `arc_atten`: ضبط تنبيه انتهاء المستند (Dialog)
- **SCR-070** — `arc_atten2`: تعديل تنبيه انتهاء المستند (Dialog)
- **SCR-071** — `add_u_arch`: صلاحيات المستخدمين للمستند (Permissions Dialog)
- **SCR-072** — `files_out`: تفريغ المستندات المخزنة (Batch Export)
- **SCR-073** — `print_arch`: طباعة باركود الأرشفة (Print Dialog)
- **SCR-074** — `frm_faw`: الأرشفة الخاصة (الصناديق) (Archive Manager)
- **SCR-075** — `arch_search_faw`: بحث في الأرشيف الخاص (Search & Viewer)
- **SCR-076** — `frm_faw_det`: تفاصيل المستند (الأرشيف الخاص) (Detail Dialog)
- **SCR-077** — `GornalArchive`: أرشفة القيود المحاسبية (Search & Viewer)

---

## SCR-063: الأرشفة المنفصلة للمستندات (`frm_attchmentsMange_2`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-063` |
| **2. الاسم العربي / الإنجليزي** | الأرشفة المنفصلة للمستندات / Standalone Electronic Archive (عنوان النافذة الأصلي: `الأرشفة المنفصلة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> frm_attchmentsMange_2` |
| **5. الغرض الوظيفي (Purpose)** | أرشفة المستندات في شجرة مجلدات w_s_kind ومعاينتها (PDF/صور) وإدارة صلاحياتها وتنبيهاتها |
| **6. نوع الشاشة (Screen Type)** | Archive Manager |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: بيانات المرفق] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: إضافة مستندات أرشيف لهذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 19: _txt_FileName، _txt_autoId، _txt_Descriptions، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _txt_FileNameUniques، _Extenstionss، _id، _w_s، _p_name، _msg، _inout، _atten [CheckBox1]، _atten_dys، _atten_date، _atten_date_h، _date_add |
| **9. أنواع الحقول (Field Types)** | TextEdit، MemoEdit، ComboBoxEdit، CheckBox، TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | يتضمن تحققاً برمجياً من حقول محددة كما يظهر في رسائل التحقق (IL)؛ باقي الحقول اختيارية أو بدون قيد قاعدة بيانات |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_autoId (ReadOnly)، _txt_FileNameUnique (ReadOnly)، _doc_id2 (ReadOnly)، _tbl_kind (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _Extenstionss (ReadOnly)، _inout (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 20: _btn_clear: مستند جديد &#124; _btn_save: حفظ &#124; _btn_Delete: حذف &#124; _btn_Attach: ارفاق ملف موجود &#124; _btn_scannner: سحب الملفات &#124; _btn_ok: إغلاق &#124; _btn_Editattachments: معاينه خارجية &#124; _SimpleButton1: ارفاق ملف موجود &#124; _SimpleButton2: محتويات المجلد &#124; _SimpleButton3: تدوير &#124; _zoom: تكبير &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _ToolStripMenuItem1: إضافة مستندات أرشيف لهذا المجلد &#124; _SimpleButton4: إضافة صلاحيات... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridControl1 (GridControl)، _GridView1 (GridView)، _TreeList1 (TreeList)] &#124; الأعمدة (13): GridColumn3 (autoId)، توضيح (Descriptions)، تاريخ الإضافة (Date_Add)، تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId، المجلد الأب (folder3)، اسم المجلد (folder2)، رقم المجلد (folder1)، دليل المجلدات ابحث عن مجلد في ... (w_s)، مصدر ا... |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _lvl، _atten (CheckBox1) |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_arch, arc_atten, arch_folder, g_mainform, msgbox_3, print_arch, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe) &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | error &#124;&#124; يجب اختيار مجلد لعرض بياناته |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (5): _SimpleButton1، _lvl، _SimpleButton4، _PdfViewer1، _ProgBar |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and u_nom = ', '); DLookup(ef_sal, props); DLookup(folders_prem, id =', '); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u_arch_03; GlobalVariables2.u_arch_04; GlobalVariables2.u_arch_05; GlobalVariables2.u_arch_06; GlobalVariables2.u_arch_07; GlobalVariables2.u_arch_kind; GlobalVariables2.u_arch_path_g; GlobalVariabl... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: arch_folder, contorolform, g_mainform, t_outlook &#124; تفتح: add_u_arch, arc_atten, arch_folder, g_mainform, msgbox_3, print_arch, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe) &#124; جداول DB: arch_user، fill_tree، kesm، Tb_Files، w_s_kind، w_s_kind_perm &#124; برامج خارجية/عمليات: Process.Start(\Scanner.exe); Process.Start(\); Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (19 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_FileName` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_txt_autoId` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_txt_Descriptions` | `MemoEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_txt_FileNameUnique` | `MemoEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_doc_id2` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_tbl_kind` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_lvl` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_Extenstionss` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_id` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_w_s` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_p_name` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_msg` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_inout` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_atten` | `CheckBox` | - | CheckBox1 | RW/Enabled/Visible | `_GroupControl1` |
| `_atten_dys` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_atten_date` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_atten_date_h` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_date_add` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (20 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_clear` | `SimpleButton` | مستند جديد | Enabled / Visible | `_GroupControl1` |
| `_btn_save` | `SimpleButton` | حفظ | Disabled / Visible | `_GroupControl1` |
| `_btn_Delete` | `SimpleButton` | حذف | Disabled / Visible | `_GroupControl1` |
| `_btn_Attach` | `SimpleButton` | ارفاق ملف موجود | Disabled / Visible | `_GroupControl1` |
| `_btn_scannner` | `SimpleButton` | سحب الملفات | Disabled / Visible | `_GroupControl1` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_btn_Editattachments` | `SimpleButton` | معاينه خارجية | Disabled / Visible | `_GroupControl1` |
| `_SimpleButton1` | `SimpleButton` | ارفاق ملف موجود | Enabled / Hidden | `_GroupControl1` |
| `_SimpleButton2` | `SimpleButton` | محتويات المجلد | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_Panel2` |
| `_zoom` | `SimpleButton` | تكبير | Enabled / Visible | `_SimpleButton3` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | إضافة مستندات أرشيف لهذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_SimpleButton4` | `SimpleButton` | إضافة صلاحيات مستخدمين لهذا للمستند | Enabled / Hidden | `_GroupControl1` |
| `_Button1` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton5` | `SimpleButton` | تحميل مجلد | Disabled / Visible | `_GroupControl1` |
| `_btn_clok` | `SimpleButton` | - | Disabled / Visible | `_GroupControl1` |
| `_SimpleButton6` | `SimpleButton` | باركود | Disabled / Visible | `_GroupControl1` |
| `_Button44` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button45` | `Button` | - | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (13 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn3` | `GridColumn` | GridColumn3 | `autoId` | Visible / Default |
| `_GridColumn4` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_GridColumn5` | `GridColumn` | تاريخ الإضافة | `Date_Add` | Visible / Default |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |
| `_Colfolder2` | `GridColumn` | المجلد الأب | `folder3` | Visible / Default |
| `_Colfolder1` | `GridColumn` | اسم المجلد | `folder2` | Visible / Default |
| `_Colfolder3` | `GridColumn` | رقم المجلد | `folder1` | Visible / Default |
| `_TreeListColumn1` | `TreeListColumn` | دليل المجلدات ابحث عن مجلد في المربع التالي | `w_s` | Visible / Default |
| `_GridColumn6` | `GridColumn` | مصدر الحفظ | `tbl_kind2` | Visible / Default |
| `_atten_date0` | `GridColumn` | تاريخ الإنتهاء | `atten_date` | Visible / Default |
| `_atten_date_h0` | `GridColumn` | تاريخ الانتهاء هـ | `atten_date_h` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 18 استعلاماً)
- `INSERT INTO [Tb_Files]`
- `UPDATE [Tb_Files]`
- `INSERT INTO arch_user (FileNameUnique,edara,nam,u_name) values (@FileNameUnique,@edara,@nam,@u_name)`
- `INSERT INTO arch_user (FileNameUnique,edara,nam,u_name) SELECT'`
- `',edara,nam,u_name FROM kesm where nam='`
- `',edara,nam,u_name FROM kesm where edara='`
- `',edara,nam,u_name FROM kesm`
- `select * from Tb_Files where autoId=`

---

## SCR-064: البحث في الأرشيف (`arch_search`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-064` |
| **2. الاسم العربي / الإنجليزي** | البحث في الأرشيف / Archive Search (عنوان النافذة الأصلي: `بحث في الأرشيف`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> arch_search` |
| **5. الغرض الوظيفي (Purpose)** | البحث بالوسوم والباركود والمجلد في Tb_Files ومعاينة وتحديث ونسخ المستندات |
| **6. نوع الشاشة (Screen Type)** | Search & Viewer |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: بيانات المرفق] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: فلترة البحث بهذا الملجد] &#124; _اختيارهذاالملجدToolStripMenuItem [ToolStripMenuItem: اختيار هذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 27: _txt_FileName، _txt_autoId، _txt_Descriptions، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _tb_kind، _inout، _txt_FileNameUniques، _Extenstionss، _folder1، _folder2، _folder3، _t_w_s، _t_id، _s_damg، _atten_date، _atten [CheckBox1]، _atten_dys، _conter، _ad_img_kind |
| **9. أنواع الحقول (Field Types)** | TextEdit، MemoEdit، ComboBoxEdit، TextBox، CheckBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_autoId (ReadOnly)، _txt_FileNameUnique (ReadOnly)، _doc_id2 (ReadOnly)، _tbl_kind (ReadOnly)، _inout (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _Extenstionss (ReadOnly)، _t_w_s (ReadOnly)، _t_id (ReadOnly)، _s_damg (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 20: _btn_save: تحديث &#124; _btn_Delete: حذف المستند &#124; _btn_ok: إغلاق &#124; _btn_Editattachments: معاينة خارجية &#124; _SimpleButton3: تدوير &#124; _zoom: طبيعي &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _SimpleButton4: صلاحيات المستند &#124; _ToolStripMenuItem1: فلترة البحث بهذا الملجد &#124; _Button1 &#124; _اختيارهذاالملجدToolStripMenuItem: اختيار هذا المجلد &#124; _SimpleButton6: طباعة باركود &#124; _btn_clok: تنبيه على المستند &#124; _Button44 &#124; ... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_TreeList1 (TreeList)، _ListView1 (ListView)] &#124; الأعمدة (4): تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId، دليل المجلدات (w_s) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _lvl، _tb_kind، _atten (CheckBox1) |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_arch, arc_atten, FaxColl, ins_file, msgbox_3, print_arch, Process.Start() &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | يرجى اختيار الوثيقه أولاً |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (21): _txt_FileName، _txt_autoId، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and u_nom = ', '); DLookup(folders_prem, id =', '); DLookup(w_s_kind_perm, w_s_id=', '); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u_arch_03; GlobalVariables2.u_arch_04; GlobalVariables2.u_arch_05; GlobalVariables2.u_arch_06; GlobalVariables2.u_arch_path_g; GlobalVariables2.u_date_kind; GlobalVariables2.u_level; Gl... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, FaxColl, g_mainform, tawgih_sader, tawgih_tamem, tawgih_wared &#124; تفتح: add_u_arch, arc_atten, FaxColl, ins_file, msgbox_3, print_arch, Process.Start() &#124; جداول DB: fill_tree، Tb_Files، w_s_kind، w_s_kind_perm &#124; برامج خارجية/عمليات: Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (27 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_FileName` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_autoId` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_txt_Descriptions` | `MemoEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_txt_FileNameUnique` | `MemoEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_doc_id2` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_tbl_kind` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_lvl` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_tb_kind` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_inout` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_Extenstionss` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_folder1` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_folder2` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_folder3` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_t_w_s` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_t_id` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_s_damg` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_atten_date` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_atten` | `CheckBox` | - | CheckBox1 | RW/Enabled/Visible | `_GroupControl1` |
| `_atten_dys` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_conter` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_ad_img_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_atten_date_h` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_date_add` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_s_autoId` | `TextBox` | - | - | RW/Enabled/Visible | `_g_all` |
| `_s_Descriptions` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |
| `_s_folder2` | `TextBox` | - | - | RW/Enabled/Visible | `_Label1` |

### ج) الأزرار وقوائم الإجراءات (20 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_save` | `SimpleButton` | تحديث | Enabled / Visible | `_GroupControl1` |
| `_btn_Delete` | `SimpleButton` | حذف المستند | Disabled / Visible | `_GroupControl1` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_btn_Editattachments` | `SimpleButton` | معاينة خارجية | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_ListView1` |
| `_zoom` | `SimpleButton` | طبيعي | Enabled / Visible | `_SimpleButton3` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_SimpleButton4` | `SimpleButton` | صلاحيات المستند | Enabled / Visible | `_GroupControl1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | فلترة البحث بهذا الملجد | Enabled / Visible | `_ContextMenuStrip2` |
| `_Button1` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_اختيارهذاالملجدToolStripMenuItem` | `ToolStripMenuItem` | اختيار هذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_SimpleButton6` | `SimpleButton` | طباعة باركود | Disabled / Visible | `_GroupControl1` |
| `_btn_clok` | `SimpleButton` | تنبيه على المستند | Disabled / Visible | `_GroupControl1` |
| `_Button44` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button45` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button5` | `Button` | - | Enabled / Visible | `_coo1` |
| `_Button3` | `Button` | - | Enabled / Visible | `_Button9` |
| `_Button2` | `Button` | - | Enabled / Visible | `_Button3` |
| `_Button9` | `Button` | فلترة البحث | Enabled / Visible | `_Label3` |
| `_Button6` | `Button` | نسخ إلى | Enabled / Visible | `__SELF__` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |
| `_TreeListColumn1` | `TreeListColumn` | دليل المجلدات | `w_s` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 8 استعلاماً)
- `select * from Tb_Files where autoId=`
- `SELECT Tb_Files.*,Date_Add AS Expr2 FROM Tb_Files`
- `SELECT id from w_s_kind`
- `SELECT id, p_id, w_s from (`
- `Select id, p_id, w_s from fill_tree where u_nom='`
- `union all SELECT w_s_kind.id, w_s_kind.p_id, w_s_kind.w_s`
- `From w_s_kind LEFT OUTER JOIN w_s_kind_perm ON w_s_kind.id = w_s_kind_perm.w_s_id WHERE (w_s_kind_perm.w_s_id IS NULL)) AS derivedtbl_1`
- `select * from w_s_kind WHERE dell='False'`

---

## SCR-065: تنبيهات المستندات (`arch_attention`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-065` |
| **2. الاسم العربي / الإنجليزي** | تنبيهات المستندات / Document Expiry Alerts (عنوان النافذة الأصلي: `تنبيهات المستندات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> arch_attention` |
| **5. الغرض الوظيفي (Purpose)** | عرض المستندات التي اقترب تاريخ انتهائها (atten_date) وتعديل تنبيهاتها |
| **6. نوع الشاشة (Screen Type)** | Alert & Viewer |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: المجلدات] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: فلترة البحث بهذا الملجد] &#124; _اختيارهذاالملجدToolStripMenuItem [ToolStripMenuItem: اختيار هذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 21: _txt_FileName، _txt_autoId، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _tb_kind، _inout، _txt_FileNameUniques، _Extenstionss، _folder1، _folder2، _folder3، _t_w_s، _t_id، _s_damg، _atten_date، _atten [CheckBox1]، _atten_dys، _conter، _atten_date_h |
| **9. أنواع الحقول (Field Types)** | TextEdit، MemoEdit، ComboBoxEdit، TextBox، CheckBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_autoId (ReadOnly)، _txt_FileNameUnique (ReadOnly)، _doc_id2 (ReadOnly)، _tbl_kind (ReadOnly)، _inout (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _Extenstionss (ReadOnly)، _t_w_s (ReadOnly)، _t_id (ReadOnly)، _s_damg (ReadOnly)، _atten_date_h (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 12: _btn_ok: إغلاق &#124; _btn_Editattachments: معاينة خارجية &#124; _SimpleButton3: تدوير &#124; _zoom: تكبير &#124; _SimpleButton2: عرض المستندات &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _ToolStripMenuItem1: فلترة البحث بهذا الملجد &#124; _Button1 &#124; _اختيارهذاالملجدToolStripMenuItem: اختيار هذا المجلد &#124; _btn_clok: تعديل التنبيه &#124; _Button44 &#124; _Button45 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_TreeList1 (TreeList)، _ListView1 (ListView)] &#124; الأعمدة (4): تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId، دليل المجلدات (w_s) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _lvl، _tb_kind، _atten (CheckBox1) |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_arch, arc_atten2, msgbox_3, Process.Start(), Process.Start(\) |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (18): _txt_FileName، _txt_autoId، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and u_nom = ', '); DLookup(folders_prem, id =', '); DLookup(w_s_kind_perm, w_s_id=', '); GlobalVariables2.emplo_id; GlobalVariables2.u_arch_05; GlobalVariables2.u_arch_path_g; GlobalVariables2.u_level; Mod_General.recSetting; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform &#124; تفتح: add_u_arch, arc_atten2, msgbox_3, Process.Start(), Process.Start(\) &#124; جداول DB: fill_tree، Tb_Files، w_s_kind، w_s_kind_perm &#124; برامج خارجية/عمليات: Process.Start(\); Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (21 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_FileName` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_autoId` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUnique` | `MemoEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_doc_id2` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_tbl_kind` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_lvl` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_tb_kind` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_inout` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_Extenstionss` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_folder1` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_folder2` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_folder3` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_t_w_s` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_t_id` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_s_damg` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_atten_date` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_atten` | `CheckBox` | - | CheckBox1 | RW/Enabled/Visible | `_GroupControl1` |
| `_atten_dys` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_conter` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_atten_date_h` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (12 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_btn_Editattachments` | `SimpleButton` | معاينة خارجية | Enabled / Visible | `_btn_ok` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_ListView1` |
| `_zoom` | `SimpleButton` | تكبير | Enabled / Visible | `_SimpleButton3` |
| `_SimpleButton2` | `SimpleButton` | عرض المستندات | Enabled / Visible | `_GroupControl1` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | فلترة البحث بهذا الملجد | Enabled / Visible | `_ContextMenuStrip2` |
| `_Button1` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_اختيارهذاالملجدToolStripMenuItem` | `ToolStripMenuItem` | اختيار هذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_btn_clok` | `SimpleButton` | تعديل التنبيه | Disabled / Visible | `_GroupControl1` |
| `_Button44` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button45` | `Button` | - | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |
| `_TreeListColumn1` | `TreeListColumn` | دليل المجلدات | `w_s` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 8 استعلاماً)
- `select * from Tb_Files where autoId=`
- `SELECT autoId,Descriptions,folder2,folder3,atten_date,atten_date_h,atten_dys,DATEADD(Day, -[atten_dys], atten_date) AS DateAdd FROM Tb_Files WHERE folder1 In (`
- `SELECT id from w_s_kind`
- `SELECT id, p_id, w_s from (`
- `Select id, p_id, w_s from fill_tree where u_nom='`
- `union all SELECT w_s_kind.id, w_s_kind.p_id, w_s_kind.w_s`
- `From w_s_kind LEFT OUTER JOIN w_s_kind_perm ON w_s_kind.id = w_s_kind_perm.w_s_id WHERE (w_s_kind_perm.w_s_id IS NULL)) AS derivedtbl_1`
- `select * from w_s_kind WHERE dell='False'`

---

## SCR-066: تحميل مجلد كامل للأرشيف (`arch_folder`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-066` |
| **2. الاسم العربي / الإنجليزي** | تحميل مجلد كامل للأرشيف / Bulk Folder Import (عنوان النافذة الأصلي: `تحميل مجلد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> frm_attchmentsMange_2 -> arch_folder` |
| **5. الغرض الوظيفي (Purpose)** | استيراد مجلد من القرص بكامل مجلداته الفرعية وملفاته إلى w_s_kind و Tb_Files |
| **6. نوع الشاشة (Screen Type)** | Batch Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: arch_folder) |
| **8. ملخص الحقول (Fields)** | الإجمالي 6: _mainfolder، _Chk1 [تكويد المجلدات الفرعية وأرشفة ما بد...]، _id، _p_id، _w_s، _Chk2 [تخصيص صلاحيات المجلد للمستخدم الحال...] |
| **9. أنواع الحقول (Field Types)** | TextBox، CheckBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button1: إغلاق &#124; _Button2: بدء التحميل &#124; _Button33: ...... |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _Chk1 (تكويد المجلدات الفرعية وأرشف...)، _Chk2 (تخصيص صلاحيات المجلد للمستخد...) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: frm_attchmentsMange_2 |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _id، _p_id، _w_s |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and emplo_id=', '); DLookup(w_s_kind, id=', '); frm_attchmentsMange_2.AddIngNew; frm_attchmentsMange_2.ScreneStatus; GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.p_id_1; GlobalVariables2.prog_i; GlobalVariables2.u_arch_kind; GlobalVariables2.u_arch_path_g; GlobalVariables2.user_edara; GlobalVariables2.user_kesm; mod_m... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchiveIn &#124; تفتح: frm_attchmentsMange_2 &#124; جداول DB: w_s_kind، w_s_kind_perm |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (6 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_mainfolder` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_Chk1` | `CheckBox` | - | تكويد المجلدات الفرعية وأرشفة ما بداخلها | RW/Disabled/Visible | `_Label2` |
| `_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_p_id` |
| `_p_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_w_s` |
| `_w_s` | `TextBox` | - | - | RW/Enabled/Hidden | `_Chk2` |
| `_Chk2` | `CheckBox` | - | تخصيص صلاحيات المجلد للمستخدم الحالي فقط | RW/Disabled/Visible | `_namee` |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | بدء التحميل | Enabled / Visible | `_mainfolder` |
| `_Button33` | `Button` | ...... | Enabled / Visible | `_ProgBar` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `UPDATE w_s_kind SET full_path=@full_path WHERE emplo_id=@emplo_id`
- `INSERT INTO w_s_kind (w_s,id,p_id,full_path,emplo_id,DateCreated,dell) values (@w_s,@id,@p_id,@full_path,@emplo_id,@DateCreated,@dell)`
- `INSERT INTO w_s_kind_perm (w_s_id,U_username,u_nom,edara,kesm_name,emplo_name,perm_kind) values (@w_s_id,@U_username,@u_nom,@edara,@kesm_name,@emplo_name,@perm_kind)`

---

## SCR-067: نسخ مستند إلى مجلد (`ins_file`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-067` |
| **2. الاسم العربي / الإنجليزي** | نسخ مستند إلى مجلد / Copy Document to Folder (عنوان النافذة الأصلي: `بحث في الأرشيف`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> arch_search -> ins_file` |
| **5. الغرض الوظيفي (Purpose)** | اختيار مجلد من الشجرة لنسخ مستند مؤرشف إليه |
| **6. نوع الشاشة (Screen Type)** | Picker Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: بيانات المرفق] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _اختيارهذاالملجدToolStripMenuItem [ToolStripMenuItem: اختيار هذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 9: _t_id، _t_w_s، _t_p_name، _txt_Descriptions، _txt_autoId، _filesave، _txt_FileName، _txt_exctenseions، _txt_FileNameUniques |
| **9. أنواع الحقول (Field Types)** | TextEdit، TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _t_w_s (ReadOnly)، _txt_FileNameUniques (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 5: _btn_ok: إغلاق &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _Button1 &#124; _اختيارهذاالملجدToolStripMenuItem: اختيار هذا المجلد &#124; _Button4: حفظ النسخة |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_TreeList1 (TreeList)] &#124; الأعمدة (4): تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId، دليل المجلدات (w_s) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (8): _t_id، _t_p_name، _txt_Descriptions، _txt_autoId، _filesave، _txt_FileName |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and u_nom = ', '); DLookup(folders_prem, id =', '); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u_arch_kind; GlobalVariables2.u_arch_path_g; GlobalVariables2.u_level; GlobalVariables2.user_edara; GlobalVariables2.user_kesm; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: arch_search, sader_inbox &#124; جداول DB: fill_tree، Tb_Files، w_s_kind، w_s_kind_perm |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (9 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_t_id` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_t_w_s` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_t_p_name` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_Descriptions` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_autoId` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_filesave` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileName` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_exctenseions` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (5 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_Button1` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_اختيارهذاالملجدToolStripMenuItem` | `ToolStripMenuItem` | اختيار هذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_Button4` | `Button` | حفظ النسخة | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |
| `_TreeListColumn1` | `TreeListColumn` | دليل المجلدات | `w_s` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 7 استعلاماً)
- `SELECT id from w_s_kind`
- `INSERT INTO [Tb_Files]`
- `SELECT id, p_id, w_s from (`
- `Select id, p_id, w_s from fill_tree where u_nom='`
- `union all SELECT w_s_kind.id, w_s_kind.p_id, w_s_kind.w_s`
- `From w_s_kind LEFT OUTER JOIN w_s_kind_perm ON w_s_kind.id = w_s_kind_perm.w_s_id WHERE (w_s_kind_perm.w_s_id IS NULL)) AS derivedtbl_1`
- `select * from w_s_kind WHERE dell='False'`

---

## SCR-068: اختيار مجلد الحفظ (`ins_folder`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-068` |
| **2. الاسم العربي / الإنجليزي** | اختيار مجلد الحفظ / Archive Folder Picker (عنوان النافذة الأصلي: `بحث في الأرشيف`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> ins_folder` |
| **5. الغرض الوظيفي (Purpose)** | اختيار مجلد من شجرة w_s_kind لحفظ مرفقات المعاملة أو تعيين الافتراضي |
| **6. نوع الشاشة (Screen Type)** | Picker Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: بيانات المرفق] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _اختيارهذاالملجدToolStripMenuItem [ToolStripMenuItem: اختيار هذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _t_id، _t_w_s، _t_p_name |
| **9. أنواع الحقول (Field Types)** | TextEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _t_w_s (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 5: _btn_ok: إغلاق &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _Button1 &#124; _اختيارهذاالملجدToolStripMenuItem: اختيار هذا المجلد &#124; _Button4: اختيار |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_TreeList1 (TreeList)] &#124; الأعمدة (4): تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId، دليل المجلدات (w_s) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _t_id، _t_p_name |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and u_nom = ', '); DLookup(folders_prem, id =', '); GlobalVariables2.emplo_id; GlobalVariables2.u_level; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props, sader, tamem, tawgih_sader, tawgih_tamem, tawgih_wared, wared &#124; جداول DB: fill_tree، w_s_kind، w_s_kind_perm |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_t_id` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_t_w_s` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_t_p_name` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (5 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_Button1` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_اختيارهذاالملجدToolStripMenuItem` | `ToolStripMenuItem` | اختيار هذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_Button4` | `Button` | اختيار | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |
| `_TreeListColumn1` | `TreeListColumn` | دليل المجلدات | `w_s` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 6 استعلاماً)
- `SELECT id from w_s_kind`
- `SELECT id, p_id, w_s from (`
- `Select id, p_id, w_s from fill_tree where u_nom='`
- `union all SELECT w_s_kind.id, w_s_kind.p_id, w_s_kind.w_s`
- `From w_s_kind LEFT OUTER JOIN w_s_kind_perm ON w_s_kind.id = w_s_kind_perm.w_s_id WHERE (w_s_kind_perm.w_s_id IS NULL)) AS derivedtbl_1`
- `select * from w_s_kind`

---

## SCR-069: ضبط تنبيه انتهاء المستند (`arc_atten`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-069` |
| **2. الاسم العربي / الإنجليزي** | ضبط تنبيه انتهاء المستند / Set Document Expiry Alert (عنوان النافذة الأصلي: `تنبيه`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> frm_attchmentsMange_2 -> arc_atten` |
| **5. الغرض الوظيفي (Purpose)** | تحديد تاريخ الانتهاء وعدد أيام التنبيه المسبق أثناء الأرشفة |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: arc_atten) |
| **8. ملخص الحقول (Fields)** | الإجمالي 5: _atten [تفعيل التنبيه]، _atten_dys، _DTP1، _atten_date_h، _atten_date |
| **9. أنواع الحقول (Field Types)** | CheckBox، TextBox، DateTimePicker، MaskedTextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button4: موافق |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _atten (تفعيل التنبيه)، _DTP1، _atten_date_h، _atten_date |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: arch_search, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchiveIn |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (5 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_atten` | `CheckBox` | - | تفعيل التنبيه | RW/Enabled/Visible | `_atten_dys` |
| `_atten_dys` | `TextBox` | - | - | RW/Enabled/Visible | `_Label1` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Panel2` |
| `_atten_date_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `__SELF__` |
| `_atten_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_atten_date_h` |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button4` | `Button` | موافق | Enabled / Visible | `_DTP1` |

---

## SCR-070: تعديل تنبيه انتهاء المستند (`arc_atten2`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-070` |
| **2. الاسم العربي / الإنجليزي** | تعديل تنبيه انتهاء المستند / Update Document Expiry Alert (عنوان النافذة الأصلي: `تنبيه`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> arch_attention -> arc_atten2` |
| **5. الغرض الوظيفي (Purpose)** | تحديث حقول التنبيه مباشرة في Tb_Files من شاشة التنبيهات |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: arc_atten2) |
| **8. ملخص الحقول (Fields)** | الإجمالي 6: _atten [تفعيل التنبيه]، _atten_dys، _DTP1، _autoId، _atten_date_h، _atten_date |
| **9. أنواع الحقول (Field Types)** | CheckBox، TextBox، DateTimePicker، MaskedTextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button4: إلغاء الأمر &#124; _Button1: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _atten (تفعيل التنبيه)، _DTP1، _atten_date_h، _atten_date |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (1): _autoId |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: arch_attention &#124; جداول DB: Tb_Files |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (6 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_atten` | `CheckBox` | - | تفعيل التنبيه | RW/Enabled/Visible | `_atten_dys` |
| `_atten_dys` | `TextBox` | - | - | RW/Enabled/Visible | `_Label1` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Panel2` |
| `_autoId` | `TextBox` | - | - | RW/Enabled/Hidden | `_Button1` |
| `_atten_date_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_atten_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_atten_date_h` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button4` | `Button` | إلغاء الأمر | Enabled / Visible | `_DTP1` |
| `_Button1` | `Button` | حفظ | Enabled / Visible | `_Label2` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `UPDATE Tb_Files SET atten=@atten,atten_date=@atten_date,atten_dys=@atten_dys,atten_date_h=@atten_date_h WHERE autoId=@autoId`

---

## SCR-071: صلاحيات المستخدمين للمستند (`add_u_arch`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-071` |
| **2. الاسم العربي / الإنجليزي** | صلاحيات المستخدمين للمستند / Document User Permissions (عنوان النافذة الأصلي: `إضافة مستخدمين`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> frm_attchmentsMange_2 -> add_u_arch` |
| **5. الغرض الوظيفي (Purpose)** | تخصيص مستخدمي المستند (معطوب برمجياً: يعتمد جدولي kesm و arch_user المفقودين) |
| **6. نوع الشاشة (Screen Type)** | Permissions Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: -] &#124; _GroupControl2 [GroupControl: الهيكل الإداري] &#124; _GroupControl3 [GroupControl: طريقة التخصيص] |
| **8. ملخص الحقول (Fields)** | الإجمالي 2: _txt_FileNameUniques، _comb1 |
| **9. أنواع الحقول (Field Types)** | TextEdit، ComboBoxEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | تحديد المستخدم والمجلد لمنح صلاحية الأرشفة |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _GridView2 (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _SimpleButton1: إضافة جميع الإدارات &#124; _Btsave: حفظ التخصيص &#124; _btn_ok: إغلاق |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)، _ListView1 (ListView)، _giall (GridControl)، _GridView2 (GridView)] &#124; الأعمدة (5): الموظف (u_name)، القسم (nam)، الإدارة (edara)، القسم (nam)، الإدارة (edara) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _comb1 |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة &#124; حوارات تنبيه/تأكيد (4 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | لا يمكن ترك الصلاحيات فارغة &#124;&#124; تم تخصيص الصلاحيات بنجاح.. &#124;&#124; تخصيص لعدة جهات &#124;&#124; تصدير لعدة جهات |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; رابط مكسور: يستعلم ويدرج في جدولي kesm و arch_user غير الموجودين في قاعدة البيانات Amran &#124; عناصر مخفية افتراضياً (1): _GridView1 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: arch_attention, arch_search, arch_search_faw, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchive, GornalArchiveIn &#124; جداول DB: arch_user، kesm |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (2 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_comb1` | `ComboBoxEdit` | - | - | RW/Enabled/Visible | `_GroupControl3` |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton1` | `SimpleButton` | إضافة جميع الإدارات | Enabled / Visible | `_GroupControl1` |
| `_Btsave` | `Button` | حفظ التخصيص | Enabled / Visible | `_GroupControl1` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (5 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_colengaz` | `GridColumn` | الموظف | `u_name` | Visible / Default |
| `_coledara` | `GridColumn` | القسم | `nam` | Visible / Default |
| `_colkesm_s` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_GridColumn2` | `GridColumn` | القسم | `nam` | Visible / Default |
| `_GridColumn3` | `GridColumn` | الإدارة | `edara` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 8 استعلاماً)
- `select * from kesm`
- `SELECT edara, nam FROM kesm GROUP BY edara, nam`
- `SELECT * from arch_user where FileNameUnique='`
- `DELETE from arch_user where FileNameUnique='`
- `INSERT INTO arch_user (FileNameUnique,edara,nam,u_name) values (@FileNameUnique,@edara,@nam,@u_name)`
- `SELECT edara, nam, u_name FROM kesm WHERE nam='`
- `SELECT edara, nam, u_name FROM kesm WHERE edara='`
- `SELECT edara, nam, u_name FROM kesm`

---

## SCR-072: تفريغ المستندات المخزنة (`files_out`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-072` |
| **2. الاسم العربي / الإنجليزي** | تفريغ المستندات المخزنة / Export DB Files to Disk (عنوان النافذة الأصلي: `تحميل مجلد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> files_out` |
| **5. الغرض الوظيفي (Purpose)** | تصدير الملفات الثنائية من القاعدة إلى مجلد خارجي (معيب عند الانتهاء بسبب Process.Start لنص رسالة) |
| **6. نوع الشاشة (Screen Type)** | Batch Export |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: files_out) |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _mainfolder |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | تحديد مسار وجهة التصدير قبل بدء التحميل |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button1: إغلاق &#124; _Button2: بدء التحميل &#124; _Button33: ...... |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: Process.Start(تم الإنتهاء من تحميل الملفات) |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; خطأ وقت التشغيل مؤكد: يستدعي Process.Start('تم الإنتهاء من تحميل الملفات') بدلاً من MsgBox مما يسبب انهيار Win32Exception |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.emplo_id; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, tools &#124; تفتح: Process.Start(تم الإنتهاء من تحميل الملفات) &#124; جداول DB: out_sader، out_wared، w_s_kind &#124; برامج خارجية/عمليات: Process.Start(تم الإنتهاء من تحميل الملفات) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_mainfolder` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | بدء التحميل | Enabled / Visible | `_mainfolder` |
| `_Button33` | `Button` | ...... | Enabled / Visible | `_ProgBar` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `select * from out_wared`
- `select * from out_sader`
- `UPDATE w_s_kind Set full_path=@full_path WHERE emplo_id=@emplo_id`

---

## SCR-073: طباعة باركود الأرشفة (`print_arch`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-073` |
| **2. الاسم العربي / الإنجليزي** | طباعة باركود الأرشفة / Print Archive Barcode (عنوان النافذة الأصلي: `طباعة باركود`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> frm_attchmentsMange_2 -> print_arch` |
| **5. الغرض الوظيفي (Purpose)** | اختيار الطابعة وطباعة ملصق باركود لوثيقة مؤرشفة عبر تقرير arch_par |
| **6. نوع الشاشة (Screen Type)** | Print Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: print_arch) |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _printer_list |
| **9. أنواع الحقول (Field Types)** | ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button17: طباعة ملصق |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _printer_list |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: arch_par |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(printer_list, barcode); GlobalVariables2.mli_to_pixl; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: arch_search, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchiveIn &#124; تفتح: arch_par &#124; جداول DB: barcode |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_printer_list` | `ComboBox` | - | - | RW/Enabled/Visible | `_Button17` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `-` |
| `_Button17` | `Button` | طباعة ملصق | Enabled / Visible | `_Panel1` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT * FROM barcode`

---

## SCR-074: الأرشفة الخاصة (الصناديق) (`frm_faw`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-074` |
| **2. الاسم العربي / الإنجليزي** | الأرشفة الخاصة (الصناديق) / Special Box Archiving (عنوان النافذة الأصلي: `الأرشفة الخاصة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> frm_faw` |
| **5. الغرض الوظيفي (Purpose)** | أرشفة مخصصة بصناديق وملفات ومشاريع (tbl_kind='fawzan'، ظهورها مشروط بـ prop.faw) |
| **6. نوع الشاشة (Screen Type)** | Archive Manager |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: بيانات المرفق] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: إضافة مستندات أرشيف لهذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 28: _txt_FileName، _txt_autoId، _txt_Descriptions، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _txt_FileNameUniques، _Extenstionss، _id، _w_s، _p_name، _msg، _inout، _atten [CheckBox1]، _atten_dys، _atten_date، _atten_date_h، _date_add، _ketab_nom، _project، _hala |
| **9. أنواع الحقول (Field Types)** | TextEdit، MemoEdit، ComboBoxEdit، CheckBox، TextBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | يتضمن تحققاً برمجياً من حقول محددة كما يظهر في رسائل التحقق (IL)؛ باقي الحقول اختيارية أو بدون قيد قاعدة بيانات |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_autoId (ReadOnly)، _txt_FileNameUnique (ReadOnly)، _doc_id2 (ReadOnly)، _tbl_kind (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _Extenstionss (ReadOnly)، _inout (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 16: _btn_save: حفظ &#124; _btn_Delete: حذف &#124; _btn_Attach: ارفاق مستند موجود &#124; _btn_scannner: سحب مستند &#124; _btn_ok: إغلاق &#124; _btn_Editattachments: معاينه خارجية &#124; _SimpleButton2: محتويات الملف الحالي &#124; _SimpleButton3: تدوير &#124; _zoom: تكبير &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _ToolStripMenuItem1: إضافة مستندات أرشيف لهذا المجلد &#124; _SimpleButton4: إضافة صلاحيات مستخدمين لهذا للمستند &#124; _btn_clok &#124; _SimpleButton6: ... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridControl1 (GridControl)، _GridView1 (GridView)] &#124; الأعمدة (10): GridColumn3 (autoId)، الحالة (hala)، تاريخ الإضافة (Date_Add)، تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId، النوع (kind)، الموضوع (mawdoo)، رقم الخطاب (ketab_nom)، ملاحظات (memo) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _lvl، _atten (CheckBox1)، _project، _hala، _kind، _mlf، _foldr، _box |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_arch, arc_atten, arch_folder, g_mainform, mash_in, msgbox_3, print_arch, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe) &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | error &#124;&#124; يجب اختيار مجلد لعرض بياناته |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (22): _txt_FileName، _txt_autoId، _txt_Descriptions، _txt_FileNameUnique، _doc_id2، _tbl_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_sal, props); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u_arch_03; GlobalVariables2.u_arch_04; GlobalVariables2.u_arch_05; GlobalVariables2.u_arch_06; GlobalVariables2.u_arch_kind; GlobalVariables2.u_arch_path_g; GlobalVariables2.u_date_kind; GlobalVariables2.u_faw_03; GlobalVariables2.u_faw_04; GlobalVariables2.u_... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform &#124; تفتح: add_u_arch, arc_atten, arch_folder, g_mainform, mash_in, msgbox_3, print_arch, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe) &#124; جداول DB: arch_user، kesm، Tb_Files &#124; برامج خارجية/عمليات: Process.Start(\Scanner.exe); Process.Start(\); Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (28 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_FileName` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_autoId` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_txt_Descriptions` | `MemoEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUnique` | `MemoEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_doc_id2` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_tbl_kind` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_lvl` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_Extenstionss` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_id` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_w_s` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_p_name` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_msg` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_inout` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_atten` | `CheckBox` | - | CheckBox1 | RW/Enabled/Hidden | `_GroupControl1` |
| `_atten_dys` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_atten_date` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_atten_date_h` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_date_add` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_ketab_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_mlf` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_foldr` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_box` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_memo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_mawdoo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (16 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_save` | `SimpleButton` | حفظ | Disabled / Visible | `_GroupControl1` |
| `_btn_Delete` | `SimpleButton` | حذف | Disabled / Visible | `_GroupControl1` |
| `_btn_Attach` | `SimpleButton` | ارفاق مستند موجود | Enabled / Visible | `_GroupControl1` |
| `_btn_scannner` | `SimpleButton` | سحب مستند | Enabled / Visible | `_GroupControl1` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_btn_Editattachments` | `SimpleButton` | معاينه خارجية | Disabled / Visible | `_GroupControl1` |
| `_SimpleButton2` | `SimpleButton` | محتويات الملف الحالي | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_Panel2` |
| `_zoom` | `SimpleButton` | تكبير | Enabled / Visible | `_SimpleButton3` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | إضافة مستندات أرشيف لهذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_SimpleButton4` | `SimpleButton` | إضافة صلاحيات مستخدمين لهذا للمستند | Enabled / Hidden | `_GroupControl1` |
| `_btn_clok` | `SimpleButton` | - | Disabled / Visible | `_GroupControl1` |
| `_SimpleButton6` | `SimpleButton` | باركود | Disabled / Visible | `_GroupControl1` |
| `_Button30` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button27` | `Button` | - | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (10 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn3` | `GridColumn` | GridColumn3 | `autoId` | Visible / Default |
| `_halag` | `GridColumn` | الحالة | `hala` | Visible / Default |
| `_GridColumn5` | `GridColumn` | تاريخ الإضافة | `Date_Add` | Visible / Default |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |
| `_kindg` | `GridColumn` | النوع | `kind` | Visible / Default |
| `_mawdoog` | `GridColumn` | الموضوع | `mawdoo` | Visible / Default |
| `_ketab_nomg` | `GridColumn` | رقم الخطاب | `ketab_nom` | Visible / Default |
| `_memog` | `GridColumn` | ملاحظات | `memo` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 11 استعلاماً)
- `INSERT INTO [Tb_Files]`
- `UPDATE [Tb_Files]`
- `INSERT INTO arch_user (FileNameUnique,edara,nam,u_name) values (@FileNameUnique,@edara,@nam,@u_name)`
- `INSERT INTO arch_user (FileNameUnique,edara,nam,u_name) SELECT'`
- `',edara,nam,u_name FROM kesm where nam='`
- `',edara,nam,u_name FROM kesm where edara='`
- `',edara,nam,u_name FROM kesm`
- `select * from Tb_Files where autoId=`

---

## SCR-075: بحث في الأرشيف الخاص (`arch_search_faw`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-075` |
| **2. الاسم العربي / الإنجليزي** | بحث في الأرشيف الخاص / Special Archive Search (عنوان النافذة الأصلي: `بحث في الأرشيف الخاص`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> arch_search_faw` |
| **5. الغرض الوظيفي (Purpose)** | بحث في وثائق الأرشفة الخاصة برقم الخطاب والصندوق والملف والمشروع |
| **6. نوع الشاشة (Screen Type)** | Search & Viewer |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: معايير البحث] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: فلترة البحث بهذا الملجد] &#124; _اختيارهذاالملجدToolStripMenuItem [ToolStripMenuItem: اختيار هذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 20: _txt_autoId، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _tb_kind، _inout، _Extenstionss، _ad_img_kind، _mawdoo، _hala، _kind، _mlf، _foldr، _box، _project، _ketab_nom، _memo، _txt_FileNameUniques، _s_autoId |
| **9. أنواع الحقول (Field Types)** | TextEdit، MemoEdit، ComboBoxEdit، TextBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_autoId (ReadOnly)، _txt_FileNameUnique (ReadOnly)، _doc_id2 (ReadOnly)، _tbl_kind (ReadOnly)، _inout (ReadOnly)، _Extenstionss (ReadOnly)، _txt_FileNameUniques (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 18: _btn_ok: إغلاق &#124; _SimpleButton3: تدوير &#124; _zoom: طبيعي &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _ToolStripMenuItem1: فلترة البحث بهذا الملجد &#124; _اختيارهذاالملجدToolStripMenuItem: اختيار هذا المجلد &#124; _Button9: عرض البحث &#124; _Button6: نسخ إلى &#124; _Button13 &#124; _Button12 &#124; _Button11 &#124; _Button10 &#124; _Button8 &#124; _Button7 &#124; _Button4 &#124; _Button1 &#124; _SimpleButton1: عرض التفاصيل &#124; _Button2 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)] &#124; الأعمدة (3): تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId |
| **15. الفلاتر (Filters)** | _lvl، _tb_kind، _hala، _kind، _mlf، _foldr، _box، _project |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_arch, frm_faw_det, Process.Start() |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (11): _txt_autoId، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _tb_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.u_arch_path_g; Mod_General.recSetting; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform &#124; تفتح: add_u_arch, frm_faw_det, Process.Start() &#124; جداول DB: Tb_Files &#124; برامج خارجية/عمليات: Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (20 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_autoId` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUnique` | `MemoEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_doc_id2` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_tbl_kind` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_lvl` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_tb_kind` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_inout` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_Extenstionss` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_ad_img_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_mawdoo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_mlf` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_foldr` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_box` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_ketab_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_memo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_s_autoId` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (18 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_ListView1` |
| `_zoom` | `SimpleButton` | طبيعي | Enabled / Visible | `_SimpleButton3` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | فلترة البحث بهذا الملجد | Enabled / Visible | `_ContextMenuStrip2` |
| `_اختيارهذاالملجدToolStripMenuItem` | `ToolStripMenuItem` | اختيار هذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_Button9` | `Button` | عرض البحث | Enabled / Visible | `_GroupControl1` |
| `_Button6` | `Button` | نسخ إلى | Enabled / Visible | `_SimpleButton1` |
| `_Button13` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button12` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button11` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button10` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button8` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button7` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button4` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button1` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton1` | `SimpleButton` | عرض التفاصيل | Enabled / Visible | `__SELF__` |
| `_Button2` | `Button` | - | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (3 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `select * from Tb_Files where autoId=`
- `SELECT * FROM Tb_Files`

---

## SCR-076: تفاصيل المستند (الأرشيف الخاص) (`frm_faw_det`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-076` |
| **2. الاسم العربي / الإنجليزي** | تفاصيل المستند (الأرشيف الخاص) / Special Document Details (عنوان النافذة الأصلي: `تفاصيل المستند`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> GornalArchive -> frm_faw_det` |
| **5. الغرض الوظيفي (Purpose)** | عرض وتعديل وحذف مستند من الأرشيف الخاص |
| **6. نوع الشاشة (Screen Type)** | Detail Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: تفاصيل المستند] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: إضافة مستندات أرشيف لهذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 28: _txt_FileName، _txt_autoId، _txt_Descriptions، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _txt_FileNameUniques، _Extenstionss، _id، _w_s، _p_name، _msg، _inout، _atten [CheckBox1]، _atten_dys، _atten_date، _atten_date_h، _date_add، _ketab_nom، _project، _hala |
| **9. أنواع الحقول (Field Types)** | TextEdit، MemoEdit، ComboBoxEdit، CheckBox، TextBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_autoId (ReadOnly)، _txt_FileNameUnique (ReadOnly)، _doc_id2 (ReadOnly)، _tbl_kind (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _Extenstionss (ReadOnly)، _inout (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 11: _btn_save: تحديث &#124; _btn_Delete: حذف &#124; _btn_ok: إغلاق &#124; _btn_Editattachments: معاينه خارجية &#124; _SimpleButton3: تدوير &#124; _zoom: تكبير &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _ToolStripMenuItem1: إضافة مستندات أرشيف لهذا المجلد &#124; _SimpleButton4: إضافة صلاحيات مستخدمين لهذا للمستند &#124; _btn_clok &#124; _SimpleButton6: باركود |
| **14. الجداول والشبكات (Tables & Grids)** | الأعمدة (3): تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId |
| **15. الفلاتر (Filters)** | _lvl، _atten (CheckBox1)، _project، _hala، _kind، _mlf، _foldr، _box |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_arch, arc_atten, arch_folder, msgbox_3, print_arch, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe) &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | in &#124;&#124; error |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (22): _txt_FileName، _txt_autoId، _txt_Descriptions، _txt_FileNameUnique، _doc_id2، _tbl_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_sal, props); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u_arch_03; GlobalVariables2.u_arch_04; GlobalVariables2.u_arch_05; GlobalVariables2.u_arch_06; GlobalVariables2.u_arch_kind; GlobalVariables2.u_arch_path_g; GlobalVariables2.u_date_kind; GlobalVariables2.u_faw_03; GlobalVariables2.u_faw_04; GlobalVariables2.u_... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: arch_search_faw, GornalArchive &#124; تفتح: add_u_arch, arc_atten, arch_folder, msgbox_3, print_arch, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe) &#124; جداول DB: arch_user، kesm، Tb_Files &#124; برامج خارجية/عمليات: Process.Start(\Scanner.exe); Process.Start(\); Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (28 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_FileName` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_autoId` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_txt_Descriptions` | `MemoEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUnique` | `MemoEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_doc_id2` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_tbl_kind` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_lvl` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_Extenstionss` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_id` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_w_s` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_p_name` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_msg` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_inout` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_atten` | `CheckBox` | - | CheckBox1 | RW/Enabled/Hidden | `_GroupControl1` |
| `_atten_dys` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_atten_date` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_atten_date_h` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_date_add` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_ketab_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_mlf` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_foldr` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_box` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_memo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_mawdoo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (11 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_save` | `SimpleButton` | تحديث | Disabled / Visible | `_GroupControl1` |
| `_btn_Delete` | `SimpleButton` | حذف | Disabled / Visible | `_GroupControl1` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_btn_Editattachments` | `SimpleButton` | معاينه خارجية | Disabled / Visible | `_GroupControl1` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_Panel2` |
| `_zoom` | `SimpleButton` | تكبير | Enabled / Visible | `_SimpleButton3` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | إضافة مستندات أرشيف لهذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_SimpleButton4` | `SimpleButton` | إضافة صلاحيات مستخدمين لهذا للمستند | Enabled / Hidden | `_GroupControl1` |
| `_btn_clok` | `SimpleButton` | - | Disabled / Visible | `_GroupControl1` |
| `_SimpleButton6` | `SimpleButton` | باركود | Disabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (3 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 8 استعلاماً)
- `UPDATE [Tb_Files]`
- `INSERT INTO arch_user (FileNameUnique,edara,nam,u_name) values (@FileNameUnique,@edara,@nam,@u_name)`
- `INSERT INTO arch_user (FileNameUnique,edara,nam,u_name) SELECT'`
- `',edara,nam,u_name FROM kesm where nam='`
- `',edara,nam,u_name FROM kesm where edara='`
- `',edara,nam,u_name FROM kesm`
- `select * from Tb_Files where autoId=`
- `INSERT INTO [Tb_Files]`

---

## SCR-077: أرشفة القيود المحاسبية (`GornalArchive`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-077` |
| **2. الاسم العربي / الإنجليزي** | أرشفة القيود المحاسبية / Journal Entries Archive (عنوان النافذة الأصلي: `أرشفة القيود المحاسبية`) |
| **3. الوحدة الوظيفية (Module)** | MOD-05: الأرشفة الإلكترونية وأرشيف الصناديق |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> GornalArchive` |
| **5. الغرض الوظيفي (Purpose)** | شاشة بحث في مستندات القيود (في قائمة مخفية من بقايا النظام المحاسبي) |
| **6. نوع الشاشة (Screen Type)** | Search & Viewer |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: معايير البحث] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: فلترة البحث بهذا الملجد] &#124; _اختيارهذاالملجدToolStripMenuItem [ToolStripMenuItem: اختيار هذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 15: _txt_autoId، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _tb_kind، _inout، _Extenstionss، _ad_img_kind، _txt_FileNameUniques، _GornalID، _GornalYear، _GornalMovment، _GornalMemo، _txt_FileName |
| **9. أنواع الحقول (Field Types)** | TextEdit، MemoEdit، ComboBoxEdit، TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_autoId (ReadOnly)، _txt_FileNameUnique (ReadOnly)، _doc_id2 (ReadOnly)، _tbl_kind (ReadOnly)، _inout (ReadOnly)، _Extenstionss (ReadOnly)، _txt_FileNameUniques (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 13: _btn_ok: إغلاق &#124; _SimpleButton3: تدوير &#124; _zoom: طبيعي &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _ToolStripMenuItem1: فلترة البحث بهذا الملجد &#124; _اختيارهذاالملجدToolStripMenuItem: اختيار هذا المجلد &#124; _Button9: بحث &#124; _Button6: فتح خارجي &#124; _SimpleButton1: عرض التفاصيل &#124; _Button2 &#124; _Button3 &#124; _Button1 &#124; _Button4 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)] &#124; الأعمدة (3): تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId |
| **15. الفلاتر (Filters)** | _lvl، _tb_kind |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_arch, frm_faw_det, Process.Start() |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (12): _txt_autoId، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _tb_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.u_arch_path_g; Mod_General.recSetting; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: g_mainform &#124; تفتح: add_u_arch, frm_faw_det, Process.Start() &#124; جداول DB: Tb_Files &#124; برامج خارجية/عمليات: Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (15 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_autoId` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUnique` | `MemoEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_doc_id2` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_tbl_kind` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_lvl` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_tb_kind` | `ComboBoxEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_inout` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_Extenstionss` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_ad_img_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_GornalID` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_GornalYear` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_GornalMovment` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_GornalMemo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_txt_FileName` | `TextEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (13 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_ListView1` |
| `_zoom` | `SimpleButton` | طبيعي | Enabled / Visible | `_SimpleButton3` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | فلترة البحث بهذا الملجد | Enabled / Visible | `_ContextMenuStrip2` |
| `_اختيارهذاالملجدToolStripMenuItem` | `ToolStripMenuItem` | اختيار هذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_Button9` | `Button` | بحث | Enabled / Visible | `_GroupControl1` |
| `_Button6` | `Button` | فتح خارجي | Enabled / Visible | `__SELF__` |
| `_SimpleButton1` | `SimpleButton` | عرض التفاصيل | Enabled / Visible | `_GroupControl1` |
| `_Button2` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button3` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button1` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button4` | `Button` | - | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (3 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `SELECT * FROM Tb_Files`
- `select * from Tb_Files where autoId=`

---

