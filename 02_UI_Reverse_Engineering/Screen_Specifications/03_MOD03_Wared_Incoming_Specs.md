# مواصفات شاشات الوحدة MOD-03: إدارة البريد الوارد

**المرحلة:** PH-02 | **عدد الشاشات في هذا المستند:** 15 | **العودة للفهرس:** [00_INDEX.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Specifications/00_INDEX.md)

## جدول المحتويات السريع
- **SCR-032** — `new_wared`: وارد جديد (تحديد النوع والمصدر) (Wizard Dialog)
- **SCR-033** — `wared`: بطاقة المعاملة الواردة (Master-Detail Form)
- **SCR-034** — `all_wared`: سجل الوارد (Search & List)
- **SCR-035** — `all_wared_t`: البحث في الإحالات للوارد (Search & List)
- **SCR-036** — `wared_inbox`: صندوق الوارد المحال (Inbox Workspace)
- **SCR-037** — `tawgih_wared`: توجيه الوارد (اختيار المرسل إليهم) (Workflow Dialog)
- **SCR-038** — `w_op_rd`: بيانات الرد على الوارد (Detail Dialog)
- **SCR-039** — `taked`: تأكيد استلام الوارد (Action Dialog)
- **SCR-040** — `t_op_rd_w`: بيانات الرد للوارد (نسخة XtraForm) (Detail Dialog)
- **SCR-041** — `all_rd_memo_w`: جميع الإحالات والملاحظات (وارد) (List Dialog)
- **SCR-042** — `wared_rd_atention`: وارد واجب الرد عليه (Alert & Search)
- **SCR-043** — `edit_atten`: تعديل تنبيه وجوب الرد (وارد) (Action Dialog)
- **SCR-044** — `k_taslem_w`: كشف تسليم إحالات الوارد (Print Selector)
- **SCR-045** — `wared_noti`: تنبيه وارد محال جديد (Notification Popup)
- **SCR-046** — `wared_noti_rd`: تنبيه وارد واجب الرد عليه (Notification Popup)

---

## SCR-032: وارد جديد (تحديد النوع والمصدر) (`new_wared`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-032` |
| **2. الاسم العربي / الإنجليزي** | وارد جديد (تحديد النوع والمصدر) / New Incoming Wizard (عنوان النافذة الأصلي: `وارد جديد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> new_wared` |
| **5. الغرض الوظيفي (Purpose)** | اختيار تصنيف الوارد (عام/سري/مخصص) ومصدره (داخلي/خارجي) وتوليد الرقم التسلسلي والتقسيم |
| **6. نوع الشاشة (Screen Type)** | Wizard Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox1 [GroupBox] &#124; _Group01 [GroupBox] &#124; _Group03 [GroupBox] &#124; _Group02 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 17: _RadioButton2 [وارد سري]، _RadioButton1 [وارد عام]، _RadioButton3 [مخصص]، _RadioButton5 [داخلي]، _RadioButton4 [خارجي]، _w_id، _RadioButton8 [داخلي]، _RadioButton9 [خارجي]، _RadioButton6 [داخلي]، _RadioButton7 [خارجي]، _w_tak، _log، _cont [0]، _w_basic_par، _w_basic_id، _w_basic_kind، _w_madoo |
| **9. أنواع الحقول (Field Types)** | RadioButton، TextBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | _cont='0' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 13: _BarButtonItem1: BarButtonItem1 &#124; _BarButtonItem2: BarButtonItem2 &#124; _RadioButton2: وارد سري &#124; _RadioButton1: وارد عام &#124; _RadioButton3: مخصص &#124; _RadioButton5: داخلي &#124; _RadioButton4: خارجي &#124; _RadioButton8: داخلي &#124; _RadioButton9: خارجي &#124; _RadioButton6: داخلي &#124; _RadioButton7: خارجي &#124; _Button4: إنشاء جديد &#124; _Button10: إلغاء |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _RadioButton2 (وارد سري)، _RadioButton1 (وارد عام)، _RadioButton3 (مخصص)، _RadioButton5 (داخلي)، _RadioButton4 (خارجي)، _RadioButton8 (داخلي)، _RadioButton9 (خارجي)، _RadioButton6 (داخلي)، _RadioButton7 (خارجي)، _w_tak |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: FaxColl, g_mainform, t_outlook, wared |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (7): _from_lbl، _log، _cont، _w_basic_par، _w_basic_id، _w_basic_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' , tar_nom_2, prop); DLookup(', tar_nom_2, prop); DLookup(ext, w_khas, prop); DLookup(hikal, u_nom=', '); DLookup(prop, ef_4, prop); DLookup(prop, ef_4a, prop); DLookup(prop, ef_4ap, prop); DLookup(prop, ef_5, prop); DLookup(prop, ef_5a, prop); DLookup(prop, ef_5ap, prop); DLookup(prop, ef_6a, prop); DLookup(prop, ef_6ap, prop); DLookup(prop, tar_no... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_wared, all_wared_t, contorolform, FaxColl, g_mainform, sader, t_outlook, wared, wared_rd_atention &#124; تفتح: FaxColl, g_mainform, t_outlook, wared &#124; جداول DB: un_id، wared |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (17 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_RadioButton2` | `RadioButton` | - | وارد سري | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | - | وارد عام | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton3` | `RadioButton` | - | مخصص | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton5` | `RadioButton` | - | داخلي | RW/Enabled/Visible | `_Group01` |
| `_RadioButton4` | `RadioButton` | - | خارجي | RW/Enabled/Visible | `_Group01` |
| `_w_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_RadioButton8` | `RadioButton` | - | داخلي | RW/Enabled/Visible | `_Group03` |
| `_RadioButton9` | `RadioButton` | - | خارجي | RW/Enabled/Visible | `_Group03` |
| `_RadioButton6` | `RadioButton` | - | داخلي | RW/Enabled/Visible | `_Group02` |
| `_RadioButton7` | `RadioButton` | - | خارجي | RW/Enabled/Visible | `_Group02` |
| `_w_tak` | `ComboBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_log` | `TextBox` | - | - | RW/Enabled/Hidden | `_cont` |
| `_cont` | `TextBox` | - | 0 | RW/Enabled/Hidden | `_w_basic_kind` |
| `_w_basic_par` | `TextBox` | - | - | RW/Enabled/Hidden | `_w_madoo` |
| `_w_basic_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_w_basic_par` |
| `_w_basic_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_w_basic_id` |
| `_w_madoo` | `TextBox` | - | - | RW/Enabled/Hidden | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (13 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_BarButtonItem1` | `BarButtonItem` | BarButtonItem1 | Enabled / Visible | `-` |
| `_BarButtonItem2` | `BarButtonItem` | BarButtonItem2 | Enabled / Visible | `-` |
| `_RadioButton2` | `RadioButton` | وارد سري | Enabled / Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | وارد عام | Enabled / Visible | `_GroupBox1` |
| `_RadioButton3` | `RadioButton` | مخصص | Enabled / Visible | `_GroupBox1` |
| `_RadioButton5` | `RadioButton` | داخلي | Enabled / Visible | `_Group01` |
| `_RadioButton4` | `RadioButton` | خارجي | Enabled / Visible | `_Group01` |
| `_RadioButton8` | `RadioButton` | داخلي | Enabled / Visible | `_Group03` |
| `_RadioButton9` | `RadioButton` | خارجي | Enabled / Visible | `_Group03` |
| `_RadioButton6` | `RadioButton` | داخلي | Enabled / Visible | `_Group02` |
| `_RadioButton7` | `RadioButton` | خارجي | Enabled / Visible | `_Group02` |
| `_Button4` | `Button` | إنشاء جديد | Enabled / Visible | `_Button10` |
| `_Button10` | `Button` | إلغاء | Enabled / Visible | `_from_lbl` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 8 استعلاماً)
- `SELECT max(CONVERT(INT, w_id)) as id FROM un_id where yr='`
- `SELECT max(CONVERT(INT, w_id)) as id FROM wared where yr='`
- `SELECT max(CONVERT(INT, w_id)) as id FROM un_id where yr='`
- `SELECT max(CONVERT(INT, w_id)) as id FROM un_id where h_yr='`
- `SELECT max(CONVERT(INT, w_id)) as id FROM wared where h_yr='`
- `SELECT max(CONVERT(INT, w_id)) as id FROM wared where h_yr='`
- `SELECT max(CONVERT(INT, w_id)) as id FROM wared where yr='`
- `SELECT max(CONVERT(INT, w_id)) as id FROM un_id where h_yr='`

---

## SCR-033: بطاقة المعاملة الواردة (`wared`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-033` |
| **2. الاسم العربي / الإنجليزي** | بطاقة المعاملة الواردة / Incoming Correspondence Card (عنوان النافذة الأصلي: `وارد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> wared` |
| **5. الغرض الوظيفي (Purpose)** | إدارة كاملة للمعاملة الواردة: البيانات، الإحالات، المرفقات، الربط بالصادر، المتابعة، وطباعة الأغلفة |
| **6. نوع الشاشة (Screen Type)** | Master-Detail Form |
| **7. أقسام التخطيط (Layout Sections)** | _NavigationPane1 [NavigationPane: بيانات اساسية] &#124; _NavigationPage1 [NavigationPage: البيانات الأساسية] &#124; _NavigationPage4 [NavigationPage: المرسل/المسلم إليهم] &#124; _NavigationPage7 [NavigationPage: الوثائق المرفقة] &#124; _NavigationPage2 [NavigationPage: الصادر المرتبط والتسديد] &#124; _NavigationPage5 [NavigationPage: المتابعة والملاحظة] &#124; _NavigationPage6 [NavigationPage: أخرى] &#124; _GroupBox1 [GroupBox: وجو... |
| **8. ملخص الحقول (Fields)** | الإجمالي 57: _w_id، _w_tak، _w_m_date، _DTP1، _w_b_date، _hala [new]، _w_oto، _id_ky، _txt_FileNameUniques، _filesave، _txt_FileName، _txt_exctenseions، _txt_autoId، _autoId، _id_nom2، _col1، _FileName، _FileNameUnique، _exctenseions، _inout، _txt_Descriptions، _folder_w_s |
| **9. أنواع الحقول (Field Types)** | TextBox، MaskedTextBox، DateTimePicker، TextEdit، DataGridViewTextBoxColumn، ComboBox، CheckBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | إلزامي: رقم الوارد والبيانات الأساسية والموضوع والتاريخ + اختيار مجلد الحفظ الإلكتروني عند وجود مستندات مجهزة من الإيميل/FaxColl |
| **11. القيم الافتراضية (Default Values)** | _hala='new' &#124; _w_motaba[12 عناصر: Tahoma/Label20/درجة الأهمية/عادي] &#124; _w_rd_tanbeh_date='0' &#124; _w_rd_khlal='0' &#124; _w_rd_set[11 عناصر: Tahoma/Label27/تاريخ وجود الرد/Label28] &#124; _etaha[6 عناصر: ezhar/Tahoma/Label38/حالة إتاحة التراسل] &#124; _ezhar[11 عناصر: w_rd_set/المتابعة والملاحظة/NavigationPage5.Image/NavigationPage5] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_FileNameUniques (ReadOnly)، _folder_w_s (ReadOnly)، _w_geha_nom (ReadOnly)، _w_geha (ReadOnly)، _w_basic_par (ReadOnly)، _w_basic_id (ReadOnly)، _w_basic_kind (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 40: _Button10: الاستمارة &#124; _Button5: الحركة &#124; _Button4: حفظ &#124; _open_out: فتح خارجي &#124; _tad: تدوير &#124; _Button3: سحب بالماسح &#124; _Button1: إرفاق مستند موجود &#124; _Button8 &#124; _Button13 &#124; _Button9: توجيه / تسلم داخلي &#124; _Button11: إرسال بريد إلكتروني &#124; _Button14: حذف &#124; _SimpleButton1 &#124; _SimpleButton2 &#124; _dell &#124; _col4: استعراض &#124; _zoom: تكبير &#124; _Button2 &#124; _SimpleButton3 &#124; _Button6: حذف &#124; _Button15: معامل... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_DataGridView1 (DataGridView)، _List2 (ListView)، _ListView1 (ListView)، _ListView2 (ListView)، _listlogs (ListView)] &#124; الأعمدة (9): حذف، _autoId، id_nom، وصف المستند، استعراض استعراض، _FileName، _FileNameUnique، _exctenseions، _inout &#124;&#124; أعمدة القائمة المستخرجة (IL): id_ky_sub، تاريخ التوجيه، الموافق هـ، الوقت، رقم الموظف، الإدارة، القسم، اسم الموظف، البريد الإلكتروني، الموافق، تم الإطلاع، وقت الإطلاع، تاريخ الملاحظة، الملاحظة، بواسطة |
| **15. الفلاتر (Filters)** | _w_m_date، _DTP1، _w_b_date، _w_kind، _w_m_hala، _w_malaf، _w_ahmia، _w_motaba، _w_rd_tanbeh (تنبيه المستخدم)، _w_rd_set، _DateTimePicker1، _w_date |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _NavigationPage1: البيانات الأساسية &#124; _NavigationPage4: المرسل/المسلم إليهم &#124; _NavigationPage7: الوثائق المرفقة &#124; _NavigationPage2: الصادر المرتبط والتسديد &#124; _NavigationPage5: المتابعة والملاحظة &#124; _NavigationPage6: أخرى |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_wared_01_tas, contorolform, FaxColl, g_mainform, geha_in, haikal_in, ins_folder, k_taslem_w, mash_in, msgbox_3, new_sader, new_wared, p_wared, p_wared_memo, Process.Start(\cover2021.exe), Process.Start(\Cover2022.exe), Process.Start(\Scanner.exe), Process.Start(\Wared_Move.exe), sader, SendEMail1, sendsms, tawgih_wared, w_note, w_op_rd &#124; حوارات تنبيه/تأكيد (3 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | justagain Segoe UI &#124;&#124; SQL Error &#124;&#124; General Error &#124;&#124; الوارد مفتوح للعرض فقط ولا يمكن التعديل عليه &#124;&#124; يجب كتابة البيانات الأساسية للوارد &#124;&#124; إسم المنطقة حقل إجباري &#124;&#124; التاريخ الأساسي غير صالح &#124;&#124; التاريخ الموافق غير صالح |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; أوضاع جديد/تعديل/استعراض (reset_butons) &#124; قيود صلاحيات u_wared_* &#124; إطلاق Wared_Move.exe المفقود من Button5 &#124; عناصر مخفية افتراضياً (20): _PdfViewer1، _txt_FileNameUniques، _filesave، _txt_FileName، _txt_exctenseions، _txt_autoId |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup('); DLookup(', tar_nom_2, prop); DLookup(hikal, kesm_name=', '); DLookup(hikal, u_nom=', '); DLookup(prop, ef_4a, prop); DLookup(prop, ef_4ap, prop); DLookup(prop, ef_5, prop); DLookup(prop, ef_5a, prop); DLookup(prop, ef_5ap, prop); DLookup(prop, ef_6, prop); DLookup(prop, ef_6a, prop); DLookup(prop, ef_6ap, prop); DLookup(sader, s_general_kind=', '... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_wared, all_wared_t, contorolform, new_wared, sader, tawgih_tamem, wared_rd_atention &#124; تفتح: all_wared_01_tas, contorolform, FaxColl, g_mainform, geha_in, haikal_in, ins_folder, k_taslem_w, mash_in, msgbox_3, new_sader, new_wared, p_wared, p_wared_memo, Process.Start(\cover2021.exe), Process.Start(\Cover2022.exe), Process.Start(\Scanner.exe), Process.Start(\Wared_Move.exe), sader, SendEMail1, sendsms, tawgih_wared, w_note, ... |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (57 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_w_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_w_tak` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_w_m_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_Panel5` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Panel5` |
| `_w_b_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_Panel5` |
| `_hala` | `TextBox` | - | new | RW/Enabled/Visible | `_Panel1` |
| `_w_oto` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel1` |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_NavigationPage7` |
| `_filesave` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_txt_FileName` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_txt_exctenseions` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_txt_autoId` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_autoId` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_id_nom2` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_col1` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_FileName` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_FileNameUnique` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_exctenseions` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_inout` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_txt_Descriptions` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_folder_w_s` | `TextEdit` | - | - | RO/Enabled/Visible | `_NavigationPage7` |
| `_folder_p_name` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_folder_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_msg` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_w_email` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_gawal` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_geha_nom` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_w_morfk` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_madoo` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_geha` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_w_m_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_w_malaf` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_w_ahmia` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_w_motaba` | `ComboBox` | - | - [Items(12): Tahoma / Label20 / درجة الأهمية / عادي / هام / عاجل] | RW/Enabled/Visible | `_NavigationPage5` |
| `_w_rd_tanbeh` | `CheckBox` | - | تنبيه المستخدم | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_tanbeh_date` | `TextBox` | - | 0 | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_khlal` | `TextBox` | - | 0 | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_set` | `ComboBox` | - | - [Items(11): Tahoma / Label27 / تاريخ وجود الرد / Label28 / يجب الرد خلال / w_rd_khlal] | RW/Enabled/Visible | `_GroupBox1` |
| `_w_link_sader_par` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox2` |
| `_w_link_sader_id` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox2` |
| `_w_basic_par` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupBox3` |
| `_w_basic_id` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupBox3` |
| `_w_basic_kind` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupBox3` |
| `_DateTimePicker1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_rd_m_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_GroupBox1` |
| `_DateTimePicker2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_b_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_GroupBox1` |
| `_g_estlam` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_log` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_etaha` | `ComboBox` | - | - [Items(6): ezhar / Tahoma / Label38 / حالة إتاحة التراسل / متاح / مغلق] | RW/Enabled/Visible | `_NavigationPage5` |
| `_ezhar` | `ComboBox` | - | - [Items(11): w_rd_set / المتابعة والملاحظة / NavigationPage5.Image / NavigationPage5 / Tahoma...] | RW/Enabled/Visible | `_NavigationPage5` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Hidden | `_NavigationPage1` |
| `_tas_dir` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |

### ج) الأزرار وقوائم الإجراءات (40 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button10` | `Button` | الاستمارة | Enabled / Visible | `_Panel3` |
| `_Button5` | `Button` | الحركة | Disabled / Visible | `_Panel3` |
| `_Button4` | `Button` | حفظ | Enabled / Visible | `_Panel3` |
| `_open_out` | `Button` | فتح خارجي | Enabled / Visible | `_NavigationPage7` |
| `_tad` | `Button` | تدوير | Enabled / Visible | `_NavigationPage7` |
| `_Button3` | `Button` | سحب بالماسح | Disabled / Visible | `_NavigationPage7` |
| `_Button1` | `Button` | إرفاق مستند موجود | Disabled / Visible | `_NavigationPage7` |
| `_Button8` | `Button` | - | Enabled / Visible | `_Panel5` |
| `_Button13` | `Button` | - | Enabled / Visible | `_NavigationPage1` |
| `_Button9` | `Button` | توجيه / تسلم داخلي | Disabled / Visible | `_NavigationPage4` |
| `_Button11` | `Button` | إرسال بريد إلكتروني | Disabled / Visible | `_NavigationPage4` |
| `_Button14` | `Button` | حذف | Disabled / Visible | `_NavigationPage4` |
| `_SimpleButton1` | `SimpleButton` | - | Enabled / Visible | `_NavigationPage4` |
| `_SimpleButton2` | `SimpleButton` | - | Enabled / Visible | `_NavigationPage4` |
| `_dell` | `DataGridViewButtonColumn` | - | Enabled / Visible | `-` |
| `_col4` | `DataGridViewButtonColumn` | استعراض | Enabled / Visible | `-` |
| `_zoom` | `Button` | تكبير | Enabled / Visible | `_NavigationPage7` |
| `_Button2` | `Button` | - | Enabled / Visible | `_NavigationPage7` |
| `_SimpleButton3` | `SimpleButton` | - | Enabled / Visible | `_NavigationPage7` |
| `_Button6` | `Button` | حذف | Disabled / Visible | `_NavigationPage4` |
| `_Button15` | `Button` | معاملة جديد | Disabled / Visible | `_NavigationPage4` |
| `_Button7` | `Button` | SMS | Disabled / Visible | `_NavigationPage4` |
| `_BtnNote` | `Button` | إضافة ملاحظة | Disabled / Visible | `_NavigationPage5` |
| `_Button18` | `Button` | - | Enabled / Visible | `_NavigationPage1` |
| `_Button19` | `Button` | - | Enabled / Visible | `_NavigationPage5` |
| `_Button20` | `Button` | - | Enabled / Visible | `_NavigationPage5` |
| `_SimpleButton4` | `SimpleButton` | - | Enabled / Visible | `_NavigationPage5` |
| `_Button21` | `Button` | حذف | Disabled / Visible | `_NavigationPage5` |
| `_Button12` | `Button` | طباعة سند | Disabled / Visible | `_Panel3` |
| `_Button22` | `Button` | معاملة جديدة | Disabled / Visible | `_Panel3` |
| `_Button23` | `Button` | - | Enabled / Visible | `_NavigationPage1` |
| `_Button24` | `Button` | إضافة صادر لهذا الوارد بالمرجع الأساسي | Enabled / Visible | `_NavigationPage2` |
| `_Button17` | `Button` | فتح | Enabled / Visible | `_GroupBox3` |
| `_Button25` | `Button` | فتح | Enabled / Visible | `_GroupBox2` |
| `_Button26` | `Button` | معاينة | Disabled / Visible | `_NavigationPage4` |
| `_Button16` | `Button` | - | Enabled / Visible | `_NavigationPage1` |
| `_Button27` | `Button` | طباعة | Enabled / Visible | `_NavigationPage5` |
| `_Button29` | `Button` | كشف تسليم | Enabled / Visible | `_NavigationPage4` |
| `_Button30` | `Button` | - | Enabled / Visible | `_NavigationPage1` |
| `_Button28` | `Button` | - | Enabled / Visible | `_NavigationPage1` |

### د) أعمدة الشبكات المعرّفة في المصمم (9 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_dell` | `DataGridViewButtonColumn` | حذف | `-` | Visible / Default |
| `_autoId` | `DataGridViewTextBoxColumn` | - | `-` | Hidden / Default |
| `_id_nom2` | `DataGridViewTextBoxColumn` | id_nom | `-` | Hidden / Default |
| `_col1` | `DataGridViewTextBoxColumn` | وصف المستند | `-` | Visible / Default |
| `_col4` | `DataGridViewButtonColumn` | استعراض استعراض | `-` | Visible / Default |
| `_FileName` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / Default |
| `_FileNameUnique` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / Default |
| `_exctenseions` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / Default |
| `_inout` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 24 استعلاماً)
- `SELECT * FROM sader WHERE id_ky='`
- `SELECT * FROM wared WHERE id_ky='`
- `Select users.emplo_id, hikal.edara, hikal.kesm_name, hikal.emplo_name, wared_sub.*, wared_sub.to_edara + '-' + wared_sub.to_kesm_name + '_' + wared_sub.to_emplo_name as allname, wared.*`
- `From wared_sub INNER Join`
- `INSERT INTO wared (w_general_kind,w_place_kind,w_id,w_tak,w_b_date,w_m_date,w_time,w_kind,w_geha,w_geha_nom,w_nom,w_date,w_morfk,w_madoo,w_gawal,w_email,w_m_hala,w_malaf,w_motaba,w_ahmia,w_rd_set,w_rd_khlal,w_rd_b_date,w...`
- `UPDATE wared Set w_general_kind=@w_general_kind,w_place_kind=@w_place_kind,w_id=@w_id,w_tak=@w_tak,w_b_date=@w_b_date,w_m_date=@w_m_date,w_kind=@w_kind,w_geha=@w_geha,w_geha_nom=@w_geha_nom,w_nom=@w_nom,w_date=@w_date,w_...`
- `UPDATE sader Set s_link_sader_id=@s_link_sader_id,s_link_sader_par=@s_link_sader_par WHERE id_ky=@id_ky`
- `SELECT max(CONVERT(INT, maxID)) As id FROM un_id where yr='`

---

## SCR-034: سجل الوارد (`all_wared`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-034` |
| **2. الاسم العربي / الإنجليزي** | سجل الوارد / Incoming Register & Search (عنوان النافذة الأصلي: `سجل الوارد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> all_wared` |
| **5. الغرض الوظيفي (Purpose)** | البحث الشامل في المعاملات الواردة وتعديلها وحذفها وطباعة كشوفاتها |
| **6. نوع الشاشة (Screen Type)** | Search & List |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox1 [GroupBox] &#124; _GroupBox2 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 39: _reng، _DTP1، _date_from، _DTP2، _date_to، _w_id، _t_id_main، _oto_main، _id_ky، _w_nom، _w_geha، _id_ky_main، _w_madoo، _w_kind، _w_malaf، _UserCreated، _w_place_kind، _w_basic_kind، _RadioButton3 [مخصص]، _RadioButton2 [وارد سري]، _RadioButton1 [وارد عام]، _w_basic_par |
| **9. أنواع الحقول (Field Types)** | ComboBox، DateTimePicker، MaskedTextBox، TextBox، RadioButton |
| **10. الإلزامية والاختيارية (Required/Optional)** | يتضمن تحققاً برمجياً من حقول محددة كما يظهر في رسائل التحقق (IL)؛ باقي الحقول اختيارية أو بدون قيد قاعدة بيانات |
| **11. القيم الافتراضية (Default Values)** | _w_place_kind[11 عناصر: Label8/ملف الحفظ/Tahoma/w_malaf] &#124; _w_basic_kind[6 عناصر: w_place_kind/Tahoma/Label12/مرجع اساسي] &#124; _w_motaba[13 عناصر: درجة الأهمية/Tahoma/عادي/هام] &#124; _etaha[12 عناصر: atoz/Tahoma/coo2/0] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 25: _Button1: حذف &#124; _Button2: تعديل &#124; _Button3: جديد &#124; _Button6: طباعة نتيجة البحث &#124; _Button9: عرض البحث &#124; _Button10: إغلاق &#124; _Button8 &#124; _RadioButton3: مخصص &#124; _RadioButton2: وارد سري &#124; _RadioButton1: وارد عام &#124; _Button4 &#124; _Button5 &#124; _Button7 &#124; _Button11 &#124; _Button12 &#124; _Button13 &#124; _Button14 &#124; _RadioButton4: القسم &#124; _RadioButton5: الإدارة &#124; _RadioButton6: الكل &#124; _RadioButton7: أنا فقط &#124;... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)، _List2 (ListView)] &#124;&#124; أعمدة القائمة المستخرجة (IL): id_ky، رقم الوارد، الرد بصادر، تاريخ القيد، الموافق، جهة ورورد المعاملة، الموضوع، وجوب الرد، id_ky_sub، تاريخ الإرسال، الموافق هـ، الوقت، رقم الموظف، الإدارة، القسم، اسم الموظف، حالة الانجاز، تاريخ الاستلام |
| **15. الفلاتر (Filters)** | _reng، _DTP1، _date_from، _DTP2، _date_to، _w_kind، _w_malaf، _UserCreated، _w_place_kind، _w_basic_kind، _RadioButton3 (مخصص)، _RadioButton2 (وارد سري) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_wared_01, all_wared_01_tas_s, contorolform, g_mainform, msgbox_3, new_wared, Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), wared &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تاريخ غير صالح &#124;&#124; يجب كتابة رقم القيد من و إلى أو تفريغ الرقمين |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (5): _t_id_main، _oto_main، _PictureBox5، _id_ky_main، _salahia |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(msh_name, w_khas, prop); DLookup(prop, ef_4a, prop); DLookup(prop, ef_4ap, prop); DLookup(prop, ef_5, prop); DLookup(prop, ef_5a, prop); DLookup(prop, ef_5ap, prop); DLookup(prop, ef_6, prop); DLookup(prop, ef_6a, prop); DLookup(prop, ef_6ap, prop); DLookup(وارد سري, ef_4, prop); GlobalVariables2.copmpany_a_t; GlobalVariables2.copmpany_e_t; GlobalVar... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform &#124; تفتح: all_wared_01, all_wared_01_tas_s, contorolform, g_mainform, msgbox_3, new_wared, Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), wared &#124; جداول DB: hikal، mail_out، notes، Tb_Files، users، wared، wared_sub &#124; برامج خارجية/عمليات: Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (39 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_reng` | `ComboBox` | - | - | RW/Enabled/Visible | `_date_from` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_date_to` |
| `_date_from` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP1` |
| `_DTP2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Label2` |
| `_date_to` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP2` |
| `_w_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Button10` |
| `_t_id_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_oto_main` |
| `_oto_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_PictureBox5` |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_w_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label10` |
| `_w_geha` | `TextBox` | - | - | RW/Enabled/Visible | `_Label11` |
| `_id_ky_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_coo1` |
| `_w_madoo` | `TextBox` | - | - | RW/Enabled/Visible | `_Label5` |
| `_w_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label7` |
| `_w_malaf` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label8` |
| `_UserCreated` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label6` |
| `_w_place_kind` | `ComboBox` | - | - [Items(11): Label8 / ملف الحفظ / Tahoma / w_malaf / Label6 / اسم المستخدم] | RW/Enabled/Visible | `_Label9` |
| `_w_basic_kind` | `ComboBox` | - | - [Items(6): w_place_kind / Tahoma / Label12 / مرجع اساسي / وارد / صادر] | RW/Enabled/Visible | `_Label12` |
| `_RadioButton3` | `RadioButton` | - | مخصص | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | - | وارد سري | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | - | وارد عام | RW/Enabled/Visible | `_GroupBox1` |
| `_w_basic_par` | `TextBox` | - | - | RW/Enabled/Visible | `_w_basic_id` |
| `_w_basic_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Button11` |
| `_w_m_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label16` |
| `_w_ahmia` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label18` |
| `_w_motaba` | `ComboBox` | - | - [Items(13): درجة الأهمية / Tahoma / عادي / هام / عاجل / أولوية قصوى] | RW/Enabled/Visible | `_Label19` |
| `_RadioButton4` | `RadioButton` | - | القسم | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | - | الإدارة | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | - | الكل | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton7` | `RadioButton` | - | أنا فقط | RW/Enabled/Visible | `_GroupBox2` |
| `_salahia` | `TextBox` | - | - | RW/Enabled/Hidden | `_atoz` |
| `_etaha` | `ComboBox` | - | - [Items(12): atoz / Tahoma / coo2 / 0 / Label21 / عدد المرفقات] | RW/Enabled/Visible | `_Label38` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label17` |
| `_date_to_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_Label22` |
| `_date_from_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_date_to_h` |
| `_DTP1_h` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_DTP2_h` |
| `_DTP2_h` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_reng2` |
| `_reng2` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label24` |
| `_w_id_to` | `TextBox` | - | - | RW/Enabled/Visible | `_Label25` |

### ج) الأزرار وقوائم الإجراءات (25 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | حذف | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | تعديل | Enabled / Visible | `_Button3` |
| `_Button3` | `Button` | جديد | Enabled / Visible | `_Button6` |
| `_Button6` | `Button` | طباعة نتيجة البحث | Enabled / Visible | `_Panel1` |
| `_Button9` | `Button` | عرض البحث | Enabled / Visible | `_reng` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Label14` |
| `_Button8` | `Button` | - | Enabled / Visible | `_GroupBox1` |
| `_RadioButton3` | `RadioButton` | مخصص | Enabled / Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | وارد سري | Enabled / Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | وارد عام | Enabled / Visible | `_GroupBox1` |
| `_Button4` | `Button` | - | Enabled / Visible | `_Button5` |
| `_Button5` | `Button` | - | Enabled / Visible | `_Button7` |
| `_Button7` | `Button` | - | Enabled / Visible | `_w_basic_par` |
| `_Button11` | `Button` | - | Enabled / Visible | `_w_m_hala` |
| `_Button12` | `Button` | - | Enabled / Visible | `_w_ahmia` |
| `_Button13` | `Button` | - | Enabled / Visible | `_w_motaba` |
| `_Button14` | `Button` | - | Enabled / Visible | `_GroupBox2` |
| `_RadioButton4` | `RadioButton` | القسم | Enabled / Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | الإدارة | Enabled / Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | الكل | Enabled / Visible | `_GroupBox2` |
| `_RadioButton7` | `RadioButton` | أنا فقط | Enabled / Visible | `_GroupBox2` |
| `_atoz` | `Button` | - | Enabled / Visible | `_Label21` |
| `_Button15` | `Button` | - | Enabled / Visible | `_project` |
| `_Button16` | `Button` | - | Enabled / Visible | `_date_from_h` |
| `_Button17` | `Button` | كشف تسليم بسيط | Enabled / Visible | `_w_id_to` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 10 استعلاماً)
- `DELETE FROM wared_sub WHERE id_ky_sub ='`
- `DELETE FROM notes WHERE id_ky ='`
- `DELETE FROM mail_out WHERE id_ky ='`
- `DELETE FROM Tb_Files WHERE id_ky ='`
- `DELETE FROM wared WHERE w_oto='`
- `SELECT * FROM wared WHERE w_oto='`
- `Select wared.*, users.emplo_id, hikal.edara, hikal.kesm_name, hikal.emplo_name`
- `From hikal INNER Join users ON hikal.u_nom =users.emplo_id RIGHT OUTER Join`

---

## SCR-035: البحث في الإحالات للوارد (`all_wared_t`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-035` |
| **2. الاسم العربي / الإنجليزي** | البحث في الإحالات للوارد / Incoming Referrals Search (عنوان النافذة الأصلي: `البحث في الإحالات للوارد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> all_wared_t` |
| **5. الغرض الوظيفي (Purpose)** | البحث التفصيلي في إحالات الوارد حسب المرسِل والمستقبِل والمهل الزمنية وكشوفات التسليم |
| **6. نوع الشاشة (Screen Type)** | Search & List |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox1 [GroupBox] &#124; _GroupBox2 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 58: _reng، _DTP1، _date_from، _DTP2، _date_to، _w_id، _t_id_main، _oto_main، _id_ky، _w_nom، _w_geha، _id_ky_main، _w_madoo، _w_kind، _w_malaf، _UserCreated، _w_place_kind، _w_basic_kind، _RadioButton3 [مخصص]، _RadioButton2 [وارد سري]، _RadioButton1 [وارد عام]، _w_basic_par |
| **9. أنواع الحقول (Field Types)** | ComboBox، DateTimePicker، MaskedTextBox، TextBox، RadioButton |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _w_place_kind[11 عناصر: Label8/ملف الحفظ/Tahoma/w_malaf] &#124; _w_motaba[13 عناصر: درجة الأهمية/Tahoma/عادي/هام] &#124; _wageb0[11 عناصر: Microsoft Sans Serif/Button20/Tahoma/Label28] &#124; _tam0[8 عناصر: wageb0/Microsoft Sans Serif/Button22/Tahoma] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 31: _Button2: عرض التوجيه &#124; _Button3: جديد &#124; _Button6: طباعة نتيجة البحث &#124; _Button9: عرض البحث &#124; _Button10: إغلاق &#124; _Button8 &#124; _RadioButton3: مخصص &#124; _RadioButton2: وارد سري &#124; _RadioButton1: وارد عام &#124; _Button4 &#124; _Button5 &#124; _Button7 &#124; _Button11 &#124; _Button12 &#124; _Button13 &#124; _Button14 &#124; _RadioButton4: القسم &#124; _RadioButton5: الإدارة &#124; _RadioButton6: الكل &#124; _RadioButton7: أنا فقط &#124; _atoz &#124; _... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)] |
| **15. الفلاتر (Filters)** | _reng، _DTP1، _date_from، _DTP2، _date_to، _w_kind، _w_malaf، _UserCreated، _w_place_kind، _w_basic_kind، _RadioButton3 (مخصص)، _RadioButton2 (وارد سري) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_wared_01_t, all_wared_01_tas, contorolform, g_mainform, msgbox_3, new_wared, Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), w_op_rd, wared &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تاريخ غير صالح |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (8): _t_id_main، _oto_main، _PictureBox5، _id_ky_main، _salahia، _atoz |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(msh_name, w_khas, prop); GlobalVariables2.copmpany_a_t; GlobalVariables2.copmpany_e_t; GlobalVariables2.emplo_name_in; GlobalVariables2.eta_t; GlobalVariables2.ete_t; GlobalVariables2.u_level; GlobalVariables2.u_level2; GlobalVariables2.u_wared_add; GlobalVariables2.u_wared_am; GlobalVariables2.u_wared_dell; GlobalVariables2.u_wared_khs; GlobalVariab... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform &#124; تفتح: all_wared_01_t, all_wared_01_tas, contorolform, g_mainform, msgbox_3, new_wared, Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), w_op_rd, wared &#124; جداول DB: mail_out، notes، Tb_Files، wared، wared_sub &#124; برامج خارجية/عمليات: Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (58 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_reng` | `ComboBox` | - | - | RW/Enabled/Visible | `_date_from` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_date_to` |
| `_date_from` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP1` |
| `_DTP2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Label2` |
| `_date_to` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP2` |
| `_w_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Button10` |
| `_t_id_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_oto_main` |
| `_oto_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_PictureBox5` |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_w_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label10` |
| `_w_geha` | `TextBox` | - | - | RW/Enabled/Visible | `_Label11` |
| `_id_ky_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_coo1` |
| `_w_madoo` | `TextBox` | - | - | RW/Enabled/Visible | `_Label5` |
| `_w_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label7` |
| `_w_malaf` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label8` |
| `_UserCreated` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label6` |
| `_w_place_kind` | `ComboBox` | - | - [Items(11): Label8 / ملف الحفظ / Tahoma / w_malaf / Label6 / اسم المستخدم] | RW/Enabled/Visible | `_Label9` |
| `_w_basic_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label12` |
| `_RadioButton3` | `RadioButton` | - | مخصص | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | - | وارد سري | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | - | وارد عام | RW/Enabled/Visible | `_GroupBox1` |
| `_w_basic_par` | `TextBox` | - | - | RW/Enabled/Visible | `_w_basic_id` |
| `_w_basic_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Button11` |
| `_w_m_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label16` |
| `_w_ahmia` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label18` |
| `_w_motaba` | `ComboBox` | - | - [Items(13): درجة الأهمية / Tahoma / عادي / هام / عاجل / أولوية قصوى] | RW/Enabled/Visible | `_Label19` |
| `_RadioButton4` | `RadioButton` | - | القسم | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | - | الإدارة | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | - | الكل | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton7` | `RadioButton` | - | أنا فقط | RW/Enabled/Visible | `_GroupBox2` |
| `_salahia` | `TextBox` | - | - | RW/Enabled/Hidden | `_atoz` |
| `_e_DTP2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Label22` |
| `_e_date_to` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_e_DTP2` |
| `_e_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_e_date_to` |
| `_e_date_from` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_e_DTP1` |
| `_e_reng` | `ComboBox` | - | - | RW/Enabled/Visible | `_e_date_from` |
| `_from_edara0` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label23` |
| `_from_kesm_name0` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label24` |
| `_from_emplo_name0` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label25` |
| `_to_emplo_name0` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label26` |
| `_to_kesm_name0` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label27` |
| `_to_edara0` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label28` |
| `_wageb0` | `ComboBox` | - | - [Items(11): Microsoft Sans Serif / Button20 / Tahoma / Label28 / إلى الإدارة / to_edara0] | RW/Enabled/Visible | `_Label29` |
| `_tam0` | `ComboBox` | - | - [Items(8): wageb0 / Microsoft Sans Serif / Button22 / Tahoma / Label30 / حالة الرد] | RW/Enabled/Visible | `_Label30` |
| `_wageb00` | `TextBox` | - | - | RW/Enabled/Hidden | `_tam00` |
| `_tam00` | `TextBox` | - | - | RW/Enabled/Hidden | `_Button1` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label31` |
| `_w_id_to` | `TextBox` | - | - | RW/Enabled/Visible | `_Label32` |
| `_date_to_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP2_h` |
| `_date_from_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP1_h` |
| `_reng2` | `ComboBox` | - | - | RW/Enabled/Visible | `_date_from_h` |
| `_DTP2_h` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Label34` |
| `_DTP1_h` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_date_to_h` |
| `_e_DTP2_h` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Label35` |
| `_e_date_to_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_e_DTP2_h` |
| `_e_DTP1_h` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_e_date_to_h` |
| `_e_date_from_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_e_DTP1_h` |
| `_e_reng2` | `ComboBox` | - | - | RW/Enabled/Visible | `_e_date_from_h` |

### ج) الأزرار وقوائم الإجراءات (31 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button2` | `Button` | عرض التوجيه | Enabled / Visible | `_Button3` |
| `_Button3` | `Button` | جديد | Enabled / Visible | `_Button6` |
| `_Button6` | `Button` | طباعة نتيجة البحث | Enabled / Visible | `_Panel1` |
| `_Button9` | `Button` | عرض البحث | Enabled / Visible | `_reng` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Label14` |
| `_Button8` | `Button` | - | Enabled / Visible | `_GroupBox1` |
| `_RadioButton3` | `RadioButton` | مخصص | Enabled / Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | وارد سري | Enabled / Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | وارد عام | Enabled / Visible | `_GroupBox1` |
| `_Button4` | `Button` | - | Enabled / Visible | `_Button5` |
| `_Button5` | `Button` | - | Enabled / Visible | `_Button7` |
| `_Button7` | `Button` | - | Enabled / Visible | `_w_basic_par` |
| `_Button11` | `Button` | - | Enabled / Visible | `_w_m_hala` |
| `_Button12` | `Button` | - | Enabled / Visible | `_w_ahmia` |
| `_Button13` | `Button` | - | Enabled / Visible | `_w_motaba` |
| `_Button14` | `Button` | - | Enabled / Visible | `_GroupBox2` |
| `_RadioButton4` | `RadioButton` | القسم | Enabled / Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | الإدارة | Enabled / Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | الكل | Enabled / Visible | `_GroupBox2` |
| `_RadioButton7` | `RadioButton` | أنا فقط | Enabled / Visible | `_GroupBox2` |
| `_atoz` | `Button` | - | Enabled / Hidden | `_Label17` |
| `_Button15` | `Button` | - | Enabled / Visible | `_from_kesm_name0` |
| `_Button16` | `Button` | - | Enabled / Visible | `_from_emplo_name0` |
| `_Button17` | `Button` | - | Enabled / Visible | `_to_edara0` |
| `_Button18` | `Button` | - | Enabled / Visible | `_wageb0` |
| `_Button19` | `Button` | - | Enabled / Visible | `_to_emplo_name0` |
| `_Button20` | `Button` | - | Enabled / Visible | `_to_kesm_name0` |
| `_Button21` | `Button` | - | Enabled / Visible | `_tam0` |
| `_Button22` | `Button` | - | Enabled / Visible | `_wageb00` |
| `_Button1` | `Button` | كشف تسليم | Enabled / Visible | `_project` |
| `_Button23` | `Button` | - | Enabled / Visible | `_w_id_to` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 8 استعلاماً)
- `Select users.emplo_id, hikal.edara, hikal.kesm_name, hikal.emplo_name, wared_sub.*, wared_sub.to_edara + '-' + wared_sub.to_kesm_name + '_' + wared_sub.to_emplo_name as allname, dbo.wared.*`
- `From dbo.wared_sub INNER Join`
- `DELETE FROM wared_sub WHERE id_ky_sub ='`
- `DELETE FROM notes WHERE id_ky ='`
- `DELETE FROM mail_out WHERE id_ky ='`
- `DELETE FROM Tb_Files WHERE id_ky ='`
- `DELETE FROM wared WHERE w_oto='`
- `SELECT * FROM wared WHERE w_oto='`

---

## SCR-036: صندوق الوارد المحال (`wared_inbox`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-036` |
| **2. الاسم العربي / الإنجليزي** | صندوق الوارد المحال / Incoming Inbox (عنوان النافذة الأصلي: `وارد - محال إليك`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> wared_inbox` |
| **5. الغرض الوظيفي (Purpose)** | صندوق عمل الموظف لاستلام الوارد المحال إليه والرد عليه وإعادة توجيهه وتحديث حالته |
| **6. نوع الشاشة (Screen Type)** | Inbox Workspace |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl4 [GroupControl: البيان] &#124; _NavigationPane1 [NavigationPane: بيانات اساسية] &#124; _NavigationPage1 [NavigationPage: البيانات الأساسية] &#124; _NavigationPage7 [NavigationPage: الوثائق المرفقة] &#124; _GroupBox2 [GroupBox] &#124; _GroupBox1 [GroupBox] &#124; _NavigationPage2 [NavigationPage: التوجيه والإطلاع] &#124; _GroupBox3 [GroupBox: وجوب الرد] &#124; _GroupBox4 [GroupBox: الإطلاع] &#124; _GroupBox5 [GroupBox] &#124; _Naviga... |
| **8. ملخص الحقول (Fields)** | الإجمالي 84: _repositoryItemImageComboBox1، _repositoryItemImageComboBox3، _repositoryItemDateEdit1، _repositoryItemImageComboBox4، _repositoryItemImageComboBox2، _RepositoryItemDateEdit2، _msg، _folder_p_name، _folder_id، _txt_Descriptions، _txt_autoId، _filesave، _txt_FileName، _txt_exctenseions، _txt_FileNameUniques، _autoId، _id_nom2، _col1، _FileName، _FileNameUnique، _exctenseions، _inout |
| **9. أنواع الحقول (Field Types)** | RepositoryItemImageComboBox، RepositoryItemDateEdit، TextBox، TextEdit، DataGridViewTextBoxColumn، RadioButton، MaskedTextBox، ComboBox، CheckBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | اختيار صف إحالة قبل تنفيذ الإجراء |
| **11. القيم الافتراضية (Default Values)** | _w_motaba[12 عناصر: Tahoma/Label20/درجة الأهمية/عادي] &#124; _khlal='0' &#124; _w_rd_khlal='0' &#124; _w_rd_set[11 عناصر: Tahoma/Label11/تاريخ وجود الرد/Label12] &#124; _salahia='أنا فقط' &#124; _ezhar0[12 عناصر: Microsoft Sans Serif/Button5/جميع الردود المباشرة على .../Button7] &#124; _etaha0[6 عناصر: ezhar0/Tahoma/Label41/حالة المعاملة] &#124; _etaha_s='أنا فقط' &#124; _ezhar_s='أنا فقط' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_FileNameUniques (ReadOnly)، _w_geha (ReadOnly)، _w_email (ReadOnly)، _w_gawal (ReadOnly)، _w_geha_nom (ReadOnly)، _cc (ReadOnly)، _m_date (ReadOnly)، _egraa (ReadOnly)، _date_m_rd (ReadOnly)، _date_b_rd (ReadOnly)، _khlal (ReadOnly)، _b_date (ReadOnly)، _w_rd_m_date (ReadOnly)، _w_rd_b_date (ReadOnly)، _t_open_date (ReadOnly)، _count_arch2 [محسوب: 0] |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 29: _SimpleButton1: إغلاق &#124; _zoom: تكبير &#124; _open_out: فتح خارجي &#124; _tad: تدوير &#124; _dell &#124; _col4: عرض &#124; _RadioButton7: أنا فقط &#124; _RadioButton4: القسم &#124; _RadioButton5: الإدارة &#124; _RadioButton6: الكل &#124; _RadioButton1: تنتظر رد الآخرين &#124; _RadioButton2: ينتظر ردك &#124; _RadioButton3: محال منك &#124; _RadioButton8: محال إليك &#124; _RadioButton10: محال إليك بريد &#124; _RadioButton9: محال منك بريد &#124; _Button13: الرد &#124; _Button2: تأكي... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView4 (GridView)، _DataGridView1 (DataGridView)، _ListView1 (ListView)] &#124; الأعمدة (17): العنوان (w_madoo)، t_open0، GridColumn1 (id_ky)، حذف، _autoId، id_nom، وصف المستند، عرض عرض، _FileName، _FileNameUnique، _exctenseions، _inout، GridColumn1 (oto_sub)، رد خلال (baky)، التاريخ م (b_date)، قيد (t_id)، التاريخ هـ (m_date) &#124;&#124; أعمدة القائمة المستخرجة (IL): id_ky_sub، تاريخ التوجيه، الوقت، رقم الموظف، الإدارة، القسم، اسم الموظف، البريد الإ... |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _repositoryItemImageComboBox1، _repositoryItemImageComboBox3، _repositoryItemDateEdit1، _repositoryItemImageComboBox4، _repositoryItemImageComboBox2، _RepositoryItemDateEdit2، _RadioButton7 (أنا فقط)، _RadioButton4 (القسم)، _RadioButton5 (الإدارة)، _RadioButton6 (الكل)، _RadioButton1 (تنتظر رد الآخرين)، _RadioButton2 (... |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _NavigationPage1: البيانات الأساسية &#124; _NavigationPage7: الوثائق المرفقة &#124; _NavigationPage2: التوجيه والإطلاع &#124; _NavigationPage4: مرسل بريد إلكتروني &#124; _NavigationPage3: أخرى |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_rd_memo_w, all_rodod, t_op_rd_w, taked, tawgih_wared, w_op_rd |
| **21. رسائل التحقق (Validation Messages)** | عفواً لقد تم تأكيد الاستلام مسبقاً |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; نفس 6 فلاتر البريد الوارد + تلوين صفوف (gridView4_RowCellStyle: t_open0='False', baky, etaha='مغلق') &#124; خلل حرج في Button10_Click: يكتب @etaha داخل عمود w_m_hala بدلاً من عمود etaha &#124; عناصر مخفية افتراضياً (22): _PdfViewer1، _msg، _folder_p_name، _folder_id، _txt_Descriptions، _txt_autoId |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(prop, ef_4, prop); DLookup(prop, ef_4a, prop); DLookup(prop, ef_4ap, prop); DLookup(prop, ef_5, prop); DLookup(prop, ef_5a, prop); DLookup(prop, ef_5ap, prop); DLookup(prop, ef_6a, prop); DLookup(prop, ef_6ap, prop); DLookup(u_nom=', to_u_nom, '); DLookup(وارد سري, ef_6, prop); GlobalVariables2.curnt_year; GlobalVariables2.emplo_id; GlobalVariables2.... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform, tawgih_wared &#124; تفتح: all_rd_memo_w, all_rodod, t_op_rd_w, taked, tawgih_wared, w_op_rd &#124; جداول DB: mail_out، notes، Tb_Files، wared، wared_ibox_mail، wared_inbox، wared_inbox2، wared_sub |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (84 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_repositoryItemImageComboBox1` | `RepositoryItemImageComboBox` | - | - | RW/Enabled/Visible | `-` |
| `_repositoryItemImageComboBox3` | `RepositoryItemImageComboBox` | - | - | RW/Enabled/Visible | `-` |
| `_repositoryItemDateEdit1` | `RepositoryItemDateEdit` | - | - | RW/Enabled/Visible | `-` |
| `_repositoryItemImageComboBox4` | `RepositoryItemImageComboBox` | - | - | RW/Enabled/Visible | `-` |
| `_repositoryItemImageComboBox2` | `RepositoryItemImageComboBox` | - | - | RW/Enabled/Visible | `-` |
| `_RepositoryItemDateEdit2` | `RepositoryItemDateEdit` | - | - | RW/Enabled/Visible | `-` |
| `_msg` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_folder_p_name` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_folder_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_txt_Descriptions` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_txt_autoId` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_filesave` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_txt_FileName` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_txt_exctenseions` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage7` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_NavigationPage7` |
| `_autoId` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_id_nom2` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_col1` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_FileName` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_FileNameUnique` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_exctenseions` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_inout` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `-` |
| `_RadioButton7` | `RadioButton` | - | أنا فقط | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton4` | `RadioButton` | - | القسم | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | - | الإدارة | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | - | الكل | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton1` | `RadioButton` | - | تنتظر رد الآخرين | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | - | ينتظر ردك | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton3` | `RadioButton` | - | محال منك | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton8` | `RadioButton` | - | محال إليك | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton10` | `RadioButton` | - | محال إليك بريد | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton9` | `RadioButton` | - | محال منك بريد | RW/Enabled/Visible | `_GroupBox1` |
| `_w_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_geha` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_w_email` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_w_gawal` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_w_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_geha_nom` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_w_madoo` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_m_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_ahmia` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_w_motaba` | `ComboBox` | - | - [Items(12): Tahoma / Label20 / درجة الأهمية / عادي / هام / عاجل] | RW/Enabled/Visible | `_NavigationPage1` |
| `_cc` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_m_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_egraa` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_wageb` | `CheckBox` | - | واجب الرد عليه | RW/Disabled/Visible | `_NavigationPage2` |
| `_date_m_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_date_b_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_khlal` | `TextBox` | - | 0 | RO/Enabled/Visible | `_NavigationPage2` |
| `_hala` | `ComboBox` | - | - | RW/Disabled/Visible | `_NavigationPage2` |
| `_b_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_w_rd_m_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox3` |
| `_w_rd_b_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox3` |
| `_w_rd_khlal` | `TextBox` | - | 0 | RW/Enabled/Visible | `_GroupBox3` |
| `_w_rd_set` | `ComboBox` | - | - [Items(11): Tahoma / Label11 / تاريخ وجود الرد / Label12 / يجب الرد خلال / w_rd_khlal] | RW/Enabled/Visible | `_GroupBox3` |
| `_t_open_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_talek` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_estlam` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_date_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_rd_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_id_ky` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage1` |
| `_oto_sub` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage1` |
| `_w_tak` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_w_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_w_m_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_w_b_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_to_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_kesm_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_kesm_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_edara` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_edara` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_salahia` | `TextBox` | - | أنا فقط | RW/Enabled/Hidden | `_PanelControl1` |
| `_ezhar` | `ComboBox` | - | - | RW/Enabled/Visible | `_PanelControl1` |
| `_etaha` | `ComboBox` | - | - | RW/Enabled/Visible | `_PanelControl1` |
| `_ezhar0` | `ComboBox` | - | - [Items(12): Microsoft Sans Serif / Button5 / جميع الردود المباشرة على هذه الرسالة / Button7 ...] | RW/Enabled/Visible | `_NavigationPage3` |
| `_etaha0` | `ComboBox` | - | - [Items(6): ezhar0 / Tahoma / Label41 / حالة المعاملة / جاري العمل عليها / منتهيه] | RW/Enabled/Visible | `_NavigationPage3` |
| `_etaha_s` | `TextBox` | - | أنا فقط | RW/Enabled/Hidden | `_PanelControl1` |
| `_ezhar_s` | `TextBox` | - | أنا فقط | RW/Enabled/Hidden | `_PanelControl1` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_PanelControl1` |
| `_estlam_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |

### ج) الأزرار وقوائم الإجراءات (29 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton1` | `SimpleButton` | إغلاق | Enabled / Visible | `_PanelControl1` |
| `_zoom` | `Button` | تكبير | Enabled / Visible | `_NavigationPage7` |
| `_open_out` | `Button` | فتح خارجي | Enabled / Visible | `_NavigationPage7` |
| `_tad` | `Button` | تدوير | Enabled / Visible | `_NavigationPage7` |
| `_dell` | `DataGridViewButtonColumn` | - | Enabled / Hidden | `-` |
| `_col4` | `DataGridViewButtonColumn` | عرض | Enabled / Visible | `-` |
| `_RadioButton7` | `RadioButton` | أنا فقط | Enabled / Visible | `_GroupBox2` |
| `_RadioButton4` | `RadioButton` | القسم | Enabled / Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | الإدارة | Enabled / Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | الكل | Enabled / Visible | `_GroupBox2` |
| `_RadioButton1` | `RadioButton` | تنتظر رد الآخرين | Enabled / Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | ينتظر ردك | Enabled / Visible | `_GroupBox1` |
| `_RadioButton3` | `RadioButton` | محال منك | Enabled / Visible | `_GroupBox1` |
| `_RadioButton8` | `RadioButton` | محال إليك | Enabled / Visible | `_GroupBox1` |
| `_RadioButton10` | `RadioButton` | محال إليك بريد | Enabled / Visible | `_GroupBox1` |
| `_RadioButton9` | `RadioButton` | محال منك بريد | Enabled / Visible | `_GroupBox1` |
| `_Button13` | `Button` | الرد | Enabled / Visible | `_GroupBox4` |
| `_Button2` | `Button` | تأكيد استلام | Disabled / Visible | `_PanelControl1` |
| `_Button1` | `Button` | رد | Disabled / Visible | `_PanelControl1` |
| `_Button4` | `Button` | إعادة توجيه | Disabled / Visible | `_PanelControl1` |
| `_Button3` | `Button` | جميع الردود المباشرة على هذه الرسالة | Enabled / Visible | `_GroupBox4` |
| `_Button6` | `Button` | نسخ إلى | Enabled / Visible | `_NavigationPage7` |
| `_Button10` | `Button` | تعديل الحاله | Enabled / Visible | `_NavigationPage3` |
| `_Button11` | `Button` | - | Enabled / Visible | `_PanelControl1` |
| `_Button9` | `Button` | جميع الردود والإحالات للرساله الاساسية | Enabled / Visible | `_NavigationPage3` |
| `_Button8` | `Button` | جميع الردود والإحالات للرساله الاساسية حسب الصلاحية | Enabled / Visible | `_NavigationPage3` |
| `_Button5` | `Button` | جميع الردود المباشرة على هذه الرسالة | Enabled / Visible | `_NavigationPage3` |
| `_Button7` | `Button` | آخر رد مباشر | Enabled / Visible | `_NavigationPage3` |
| `_Button12` | `Button` | تنزيل | Enabled / Visible | `_NavigationPage7` |

### د) أعمدة الشبكات المعرّفة في المصمم (17 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_title` | `GridColumn` | العنوان | `w_madoo` | Visible / Default |
| `_t_open0` | `GridColumn` | - | `t_open0` | Visible / Default |
| `_id_ky_g` | `GridColumn` | GridColumn1 | `id_ky` | Visible / Default |
| `_dell` | `DataGridViewButtonColumn` | حذف | `-` | Hidden / Default |
| `_autoId` | `DataGridViewTextBoxColumn` | - | `-` | Hidden / Default |
| `_id_nom2` | `DataGridViewTextBoxColumn` | id_nom | `-` | Hidden / Default |
| `_col1` | `DataGridViewTextBoxColumn` | وصف المستند | `-` | Visible / Default |
| `_col4` | `DataGridViewButtonColumn` | عرض عرض | `-` | Visible / Default |
| `_FileName` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / Default |
| `_FileNameUnique` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / Default |
| `_exctenseions` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / Default |
| `_inout` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / Default |
| `_oto_sub_g` | `GridColumn` | GridColumn1 | `oto_sub` | Visible / Default |
| `_baky` | `GridColumn` | رد خلال | `baky` | Visible / Default |
| `_b_date2` | `GridColumn` | التاريخ م | `b_date` | Visible / Default |
| `_t_id` | `GridColumn` | قيد | `t_id` | Visible / Default |
| `_m_date2` | `GridColumn` | التاريخ هـ | `m_date` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 15 استعلاماً)
- `SELECT COUNT(autoId) FROM Tb_Files WHERE tbl_kind = 'wared' and id_ky ='`
- `SELECT * FROM Tb_Files WHERE tbl_kind='wared' and id_ky='`
- `select * from Tb_Files where autoId=`
- `SELECT oto_sub,id_ky,id_ky_sub,b_date,m_date,t_id,t_open0,egraa as title,t_time,w_madoo from wared_inbox2`
- `Select oto_sub,id_ky,id_ky_sub,t_id,b_date,m_date,t_open0,egraa As title,w_madoo from wared_inbox`
- `Select oto_sub,id_ky,id_ky_sub,t_id,b_date,m_date,t_open0,egraa As title,t_time,w_madoo,DATEDIFF(Day, '`
- `', date_b_rd) AS baky from wared_inbox2`
- `', date_b_rd) AS baky from wared_inbox`

---

## SCR-037: توجيه الوارد (اختيار المرسل إليهم) (`tawgih_wared`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-037` |
| **2. الاسم العربي / الإنجليزي** | توجيه الوارد (اختيار المرسل إليهم) / Incoming Referral Dispatch (عنوان النافذة الأصلي: `اختيار المرسل إليهم`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> wared_inbox -> tawgih_wared` |
| **5. الغرض الوظيفي (Purpose)** | إحالة الوارد للأقسام والموظفين مع تحديد مهلة الرد والمرفقات وإشعار SMS |
| **6. نوع الشاشة (Screen Type)** | Workflow Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: المرسل إليهم] &#124; _GroupControl2 [GroupControl: الهيكل الإداري] &#124; _GroupControl3 [GroupControl: طريقة التوجيه] &#124; _GroupBox1 [GroupBox: إرفاق مستند إضافي مع الإحالة] |
| **8. ملخص الحقول (Fields)** | الإجمالي 36: _comb1، _id_ky، _t_id، _DateTimePicker1، _b_date، _hala، _date_m_rd، _DatPic، _tanbeh [تنبيه المستخدم]، _date_b_rd، _khlal [0]، _wageb [واجب الرد عليه]، _egraa، _ed_memo [إضافة نسخة من الملاحظات إلى ملاحظات...]، _m_date، _msg، _folder_p_name، _folder_id، _txt_Descriptions، _txt_autoId، _filesave، _txt_FileName |
| **9. أنواع الحقول (Field Types)** | ComboBoxEdit، TextBox، DateTimePicker، MaskedTextBox، ComboBox، CheckBox، TextEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | إلزامي: اختيار جهة/موظف مستقبل وتاريخ/إجراء التوجيه |
| **11. القيم الافتراضية (Default Values)** | _khlal='0' &#124; _per[13 عناصر: aol_messenger2.png/pencil_add.png/folder_downloads.png/undo-32x32.png] &#124; _par_oto_sub='0' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly)، _GridView2 (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _folder_w_s (ReadOnly)، _from_u_nom (ReadOnly)، _adddd (ReadOnly)، _par_oto_sub (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 10: _Btsave: إرســــال &#124; _Btclose: إغلاق &#124; _SimpleButton1: إضافة الهيكل الإداري كاملا &#124; _Button20 &#124; _Button1: استعراض من الكمبيوتر &#124; _Button2 &#124; _Button4 &#124; _SimpleButton2 &#124; _Button5: سحب بالماسح الضوئي &#124; _Button3: استدعاء من الأرشيف |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)، _ListView1 (ListView)، _giall (GridControl)، _GridView2 (GridView)، _listlogs (ListView)] &#124; الأعمدة (6): الموظف (emplo_name)، القسم (kesm_name)، الإدارة (edara)، القسم (kesm_name)، الإدارة (edara)، GridColumn1 (u_nom) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _comb1، _DateTimePicker1، _b_date، _hala، _date_m_rd، _DatPic، _tanbeh (تنبيه المستخدم)، _date_b_rd، _wageb (واجب الرد عليه)، _ed_memo (إضافة نسخة من الملاحظات إلى ...)، _m_date، _from_u_nom |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: arch_search, FaxColl, ins_folder, sendsms, wared_inbox &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | إرسال لعدة جهات |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; تدرج في wared_sub مع تعبئة حقل enjaz (خلافاً لـ tawgih_sader و tawgih_tamem) &#124; تحميل خط السير من hikal_flow &#124; عناصر مخفية افتراضياً (21): _GridView1، _id_ky، _t_id، _msg، _folder_p_name، _folder_id |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and main_u_nom=', '); DLookup(' and main_u_nom=', u_nom, '); DLookup(' and u_name=', '); DLookup(hikal, u_nom=', '); DLookup(main_u_nom=', u_nom, '); DLookup(sub_sender, main_u_nom=', '); DLookup(u_nom=', u_nom, '); DLookup(wared, id_ky=', '); GlobalVariables2.curnt_year; GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: wared, wared_inbox &#124; تفتح: arch_search, FaxColl, ins_folder, sendsms, wared_inbox &#124; جداول DB: hikal، notes، rodod، Tb_Files، wared، wared_sub |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (36 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_comb1` | `ComboBoxEdit` | - | - | RW/Enabled/Visible | `_GroupControl3` |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl3` |
| `_t_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl3` |
| `_DateTimePicker1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_b_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_date_m_rd` | `MaskedTextBox` | - | - | RW/Disabled/Visible | `_GroupControl1` |
| `_DatPic` | `DateTimePicker` | - | - | RW/Disabled/Visible | `_GroupControl1` |
| `_tanbeh` | `CheckBox` | - | تنبيه المستخدم | RW/Disabled/Visible | `_GroupControl1` |
| `_date_b_rd` | `MaskedTextBox` | - | - | RW/Disabled/Visible | `_GroupControl1` |
| `_khlal` | `TextBox` | - | 0 | RW/Disabled/Visible | `_GroupControl1` |
| `_wageb` | `CheckBox` | - | واجب الرد عليه | RW/Enabled/Visible | `_GroupControl1` |
| `_egraa` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_ed_memo` | `CheckBox` | - | إضافة نسخة من الملاحظات إلى ملاحظات الوارد | RW/Enabled/Visible | `_GroupControl1` |
| `_m_date` | `MaskedTextBox` | - | - | RW/Disabled/Visible | `_GroupControl1` |
| `_msg` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_folder_p_name` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_folder_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_Descriptions` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_autoId` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_filesave` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_FileName` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_exctenseions` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_Panel1` |
| `_folder_w_s` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupBox1` |
| `_cc` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_rd` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl3` |
| `_from_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_per` | `ComboBox` | - | - [Items(13): aol_messenger2.png / pencil_add.png / folder_downloads.png / undo-32x32.png / Ta...] | RW/Enabled/Visible | `_GroupControl1` |
| `_sms` | `CheckBox` | - | تجهيز رسالة جوال | RW/Disabled/Visible | `_Panel1` |
| `_w_id` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_w_madoo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_w_b_date` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_adddd` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupBox1` |
| `_er_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupBox1` |
| `_par_oto_sub` | `TextBox` | - | 0 | RO/Enabled/Hidden | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (10 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Btsave` | `Button` | إرســــال | Enabled / Visible | `_Panel1` |
| `_Btclose` | `Button` | إغلاق | Enabled / Visible | `_Panel1` |
| `_SimpleButton1` | `SimpleButton` | إضافة الهيكل الإداري كاملا | Enabled / Visible | `_GroupControl1` |
| `_Button20` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button1` | `Button` | استعراض من الكمبيوتر | Enabled / Visible | `_GroupBox1` |
| `_Button2` | `Button` | - | Enabled / Visible | `_GroupBox1` |
| `_Button4` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton2` | `SimpleButton` | - | Enabled / Visible | `_GroupControl3` |
| `_Button5` | `Button` | سحب بالماسح الضوئي | Enabled / Hidden | `_GroupBox1` |
| `_Button3` | `Button` | استدعاء من الأرشيف | Enabled / Visible | `_GroupBox1` |

### د) أعمدة الشبكات المعرّفة في المصمم (6 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_colengaz` | `GridColumn` | الموظف | `emplo_name` | Visible / Default |
| `_coledara` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_colkesm_s` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_GridColumn2` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_GridColumn3` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_u_nomg` | `GridColumn` | GridColumn1 | `u_nom` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 10 استعلاماً)
- `select * from hikal`
- `SELECT edara, kesm_name FROM hikal GROUP BY edara, kesm_name`
- `INSERT INTO wared_sub (id_ky_sub,t_id,b_date,m_date,t_time,from_u_nom,from_edara,from_kesm_name,from_emplo_name,to_u_nom,to_edara,to_kesm_name,to_emplo_name,t_open0,t_open,t_open_date,wageb,khlal,date_b_rd,date_m_rd,tanb...`
- `SELECT MAX(oto_sub) FROM wared_sub`
- `INSERT INTO notes (nots,n_datetime,emplo_name,yr,tbl_kind,id_ky,h_date)values (@nots,@n_datetime,@emplo_name,@yr,@tbl_kind,@id_ky,@h_date)`
- `UPDATE wared SET w_m_hala=@w_m_hala WHERE id_ky=@id_ky`
- `UPDATE wared_sub SET tam='true' ,date_rd='`
- `INSERT INTO rodod (tbl_kind,oto_sub,rd_nom,date_rd,emplo_name,time_out)values (@tbl_kind,@oto_sub,@rd_nom,@date_rd,@emplo_name,@time_out)`

---

## SCR-038: بيانات الرد على الوارد (`w_op_rd`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-038` |
| **2. الاسم العربي / الإنجليزي** | بيانات الرد على الوارد / Incoming Response Details (A) (عنوان النافذة الأصلي: `بيانات الرد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> sader_inbox -> w_op_rd` |
| **5. الغرض الوظيفي (Purpose)** | معاينة تفاصيل الإحالة والرد والوثائق المرفقة للوارد |
| **6. نوع الشاشة (Screen Type)** | Detail Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl4 [GroupControl: البيان] &#124; _NavigationPane1 [NavigationPane: بيانات اساسية] &#124; _NavigationPage7 [NavigationPage] &#124; _NavigationPage2 [NavigationPage: التوجيه والإطلاع] &#124; _GroupBox4 [GroupBox: الإطلاع] &#124; _GroupBox5 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 40: _msg، _folder_p_name، _folder_id، _txt_Descriptions، _txt_autoId، _filesave، _txt_FileName، _txt_exctenseions، _txt_FileNameUniques، _autoId، _id_nom2، _col1، _FileName، _FileNameUnique، _exctenseions، _inout، _cc، _m_date، _egraa، _wageb [واجب الرد عليه]، _date_m_rd، _date_b_rd |
| **9. أنواع الحقول (Field Types)** | TextBox، TextEdit، DataGridViewTextBoxColumn، MaskedTextBox، CheckBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | _khlal='0' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _cc (ReadOnly)، _m_date (ReadOnly)، _egraa (ReadOnly)، _date_m_rd (ReadOnly)، _date_b_rd (ReadOnly)، _khlal (ReadOnly)، _b_date (ReadOnly)، _t_open_date (ReadOnly)، _talek (ReadOnly)، _estlam (ReadOnly)، _date_rd (ReadOnly)، _rd_nom (ReadOnly)، _to_emplo_name (ReadOnly)، _from_emplo_name (ReadOnly)، _to_kesm_name (ReadOnly)، _count_arch2 [محسوب: ] |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 8: _SimpleButton1: إغلاق &#124; _zoom &#124; _open_out &#124; _tad &#124; _dell &#124; _col4 &#124; _Button13: الرد &#124; _Button3: جميع الردود المباشرة على هذه الرسال... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_DataGridView1 (DataGridView)] &#124; الأعمدة (9): _dell، _autoId، _id_nom2، _col1، _col4، _FileName، _FileNameUnique، _exctenseions، _inout |
| **15. الفلاتر (Filters)** | _m_date، _wageb (واجب الرد عليه)، _date_m_rd، _date_b_rd، _hala، _b_date، _t_open_date، _estlam، _date_rd، _rd_nom، _to_emplo_name، _from_emplo_name |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _NavigationPage7 &#124; _NavigationPage2: التوجيه والإطلاع |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_rodod |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _rd_nom، _oto_sub، _id_ky |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_rodod, all_wared_t, sader_inbox, wared, wared_inbox &#124; تفتح: all_rodod &#124; جداول DB: wared_inbox |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (40 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_msg` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_folder_p_name` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_folder_id` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_Descriptions` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_autoId` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_filesave` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_FileName` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_exctenseions` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RW/Enabled/Visible | `-` |
| `_autoId` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_id_nom2` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_col1` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_FileName` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_FileNameUnique` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_exctenseions` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_inout` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_cc` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_m_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_egraa` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_wageb` | `CheckBox` | - | واجب الرد عليه | RW/Disabled/Visible | `_NavigationPage2` |
| `_date_m_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_date_b_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_khlal` | `TextBox` | - | 0 | RO/Enabled/Visible | `_NavigationPage2` |
| `_hala` | `ComboBox` | - | - | RW/Disabled/Visible | `_NavigationPage2` |
| `_b_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_t_open_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_talek` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_estlam` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_date_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_rd_nom` | `MaskedTextBox` | - | - | RO/Enabled/Hidden | `_GroupBox4` |
| `_to_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_kesm_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_kesm_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_edara` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_edara` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_oto_sub` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage2` |
| `_id_ky` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage2` |

### ج) الأزرار وقوائم الإجراءات (8 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton1` | `SimpleButton` | إغلاق | Enabled / Visible | `_PanelControl1` |
| `_zoom` | `Button` | - | Enabled / Visible | `-` |
| `_open_out` | `Button` | - | Enabled / Visible | `-` |
| `_tad` | `Button` | - | Enabled / Visible | `-` |
| `_dell` | `DataGridViewButtonColumn` | - | Enabled / Visible | `-` |
| `_col4` | `DataGridViewButtonColumn` | - | Enabled / Visible | `-` |
| `_Button13` | `Button` | الرد | Enabled / Visible | `_GroupBox4` |
| `_Button3` | `Button` | جميع الردود المباشرة على هذه الرسالة | Enabled / Visible | `_GroupBox4` |

### د) أعمدة الشبكات المعرّفة في المصمم (9 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_dell` | `DataGridViewButtonColumn` | - | `-` | Visible / Default |
| `_autoId` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_id_nom2` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_col1` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_col4` | `DataGridViewButtonColumn` | - | `-` | Visible / Default |
| `_FileName` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_FileNameUnique` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_exctenseions` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_inout` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT * from wared_inbox where oto_sub ='`

---

## SCR-039: تأكيد استلام الوارد (`taked`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-039` |
| **2. الاسم العربي / الإنجليزي** | تأكيد استلام الوارد / Receipt Confirmation (Wared) (عنوان النافذة الأصلي: `تأكيد استلام المعاملة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> wared_inbox -> taked` |
| **5. الغرض الوظيفي (Purpose)** | تسجيل استلام الوارد وتحديث SureDone=1 في wared_sub وإضافة ملاحظة |
| **6. نوع الشاشة (Screen Type)** | Action Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: تأكيد الاستلام] |
| **8. ملخص الحقول (Fields)** | الإجمالي 4: _oto_sub، _estlam، _talek، _id_ky |
| **9. أنواع الحقول (Field Types)** | TextBox، TextEdit، MemoEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _SimpleButton1: إغلاق &#124; _SimpleButton2: تاريخ اليوم &#124; _SimpleButton3: تأكيد الاستلام |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تم تأكيد الاستلام |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _oto_sub، _id_ky |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.curnt_year; GlobalVariables2.emplo_name_in; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: wared_inbox &#124; جداول DB: notes، wared_sub |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (4 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_oto_sub` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_estlam` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_talek` | `MemoEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton1` | `SimpleButton` | إغلاق | Enabled / Visible | `_SimpleButton3` |
| `_SimpleButton2` | `SimpleButton` | تاريخ اليوم | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton3` | `SimpleButton` | تأكيد الاستلام | Enabled / Visible | `_GroupControl1` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `UPDATE wared_sub SET estlam=@estlam,talek=@talek,estlam_emplo_name=@estlam_emplo_name,SureDone=1 WHERE oto_sub=@oto_sub`
- `INSERT INTO notes (nots,n_datetime,emplo_name,yr,tbl_kind,id_ky,h_date)values (@nots,@n_datetime,@emplo_name,@yr,@tbl_kind,@id_ky,@h_date)`

---

## SCR-040: بيانات الرد للوارد (نسخة XtraForm) (`t_op_rd_w`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-040` |
| **2. الاسم العربي / الإنجليزي** | بيانات الرد للوارد (نسخة XtraForm) / Incoming Response Details (B) (عنوان النافذة الأصلي: `بيانات الرد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> wared_inbox -> t_op_rd_w` |
| **5. الغرض الوظيفي (Purpose)** | شاشة رد مكررة وظيفياً لـ w_op_rd وتسمح بتعديل حالة وجوب الرد |
| **6. نوع الشاشة (Screen Type)** | Detail Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl4 [GroupControl: البيان] &#124; _NavigationPane1 [NavigationPane: بيانات اساسية] &#124; _NavigationPage7 [NavigationPage] &#124; _NavigationPage2 [NavigationPage: التوجيه والإطلاع] &#124; _GroupBox4 [GroupBox: الإطلاع] &#124; _GroupBox5 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 40: _msg، _folder_p_name، _folder_id، _txt_Descriptions، _txt_autoId، _filesave، _txt_FileName، _txt_exctenseions، _txt_FileNameUniques، _autoId، _id_nom2، _col1، _FileName، _FileNameUnique، _exctenseions، _inout، _cc، _m_date، _egraa، _wageb [واجب الرد عليه]، _date_m_rd، _date_b_rd |
| **9. أنواع الحقول (Field Types)** | TextBox، TextEdit، DataGridViewTextBoxColumn، MaskedTextBox، CheckBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | _khlal='0' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _cc (ReadOnly)، _m_date (ReadOnly)، _egraa (ReadOnly)، _date_m_rd (ReadOnly)، _date_b_rd (ReadOnly)، _khlal (ReadOnly)، _b_date (ReadOnly)، _t_open_date (ReadOnly)، _talek (ReadOnly)، _estlam (ReadOnly)، _date_rd (ReadOnly)، _rd_nom (ReadOnly)، _to_emplo_name (ReadOnly)، _from_emplo_name (ReadOnly)، _to_kesm_name (ReadOnly)، _count_arch2 [محسوب: ] |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 10: _SimpleButton1: إغلاق &#124; _zoom &#124; _open_out &#124; _tad &#124; _dell &#124; _col4 &#124; _Button13: الرد &#124; _Button3: جميع الردود المباشرة على هذه الرسال... &#124; _SimpleButton2: طباعة &#124; _Button1: تعديل |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_DataGridView1 (DataGridView)] &#124; الأعمدة (9): _dell، _autoId، _id_nom2، _col1، _col4، _FileName، _FileNameUnique، _exctenseions، _inout |
| **15. الفلاتر (Filters)** | _m_date، _wageb (واجب الرد عليه)، _date_m_rd، _date_b_rd، _hala، _b_date، _t_open_date، _estlam، _date_rd، _rd_nom، _to_emplo_name، _from_emplo_name |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _NavigationPage7 &#124; _NavigationPage2: التوجيه والإطلاع |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_rodod &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تم تأكيد الاستلام |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _rd_nom، _oto_sub، _id_ky |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.emplo_id; GlobalVariables2.u_level; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_rd_memo_w, wared_inbox &#124; تفتح: all_rodod &#124; جداول DB: wared_inbox، wared_sub |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (40 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_msg` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_folder_p_name` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_folder_id` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_Descriptions` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_autoId` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_filesave` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_FileName` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_exctenseions` | `TextBox` | - | - | RW/Enabled/Visible | `-` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RW/Enabled/Visible | `-` |
| `_autoId` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_id_nom2` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_col1` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_FileName` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_FileNameUnique` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_exctenseions` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_inout` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `-` |
| `_cc` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_m_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_egraa` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_wageb` | `CheckBox` | - | واجب الرد عليه | RW/Enabled/Visible | `_NavigationPage2` |
| `_date_m_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_date_b_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_khlal` | `TextBox` | - | 0 | RO/Enabled/Visible | `_NavigationPage2` |
| `_hala` | `ComboBox` | - | - | RW/Disabled/Visible | `_NavigationPage2` |
| `_b_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage2` |
| `_t_open_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_talek` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_estlam` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_date_rd` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_rd_nom` | `MaskedTextBox` | - | - | RO/Enabled/Hidden | `_GroupBox4` |
| `_to_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_kesm_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_kesm_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_edara` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_edara` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_oto_sub` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage2` |
| `_id_ky` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage2` |

### ج) الأزرار وقوائم الإجراءات (10 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton1` | `SimpleButton` | إغلاق | Enabled / Visible | `_PanelControl1` |
| `_zoom` | `Button` | - | Enabled / Visible | `-` |
| `_open_out` | `Button` | - | Enabled / Visible | `-` |
| `_tad` | `Button` | - | Enabled / Visible | `-` |
| `_dell` | `DataGridViewButtonColumn` | - | Enabled / Visible | `-` |
| `_col4` | `DataGridViewButtonColumn` | - | Enabled / Visible | `-` |
| `_Button13` | `Button` | الرد | Enabled / Visible | `_GroupBox4` |
| `_Button3` | `Button` | جميع الردود المباشرة على هذه الرسالة | Enabled / Visible | `_GroupBox4` |
| `_SimpleButton2` | `SimpleButton` | طباعة | Enabled / Visible | `_PanelControl1` |
| `_Button1` | `Button` | تعديل | Enabled / Visible | `_NavigationPage2` |

### د) أعمدة الشبكات المعرّفة في المصمم (9 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_dell` | `DataGridViewButtonColumn` | - | `-` | Visible / Default |
| `_autoId` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_id_nom2` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_col1` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_col4` | `DataGridViewButtonColumn` | - | `-` | Visible / Default |
| `_FileName` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_FileNameUnique` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_exctenseions` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |
| `_inout` | `DataGridViewTextBoxColumn` | - | `-` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `SELECT * from wared_inbox where oto_sub ='`
- `UPDATE wared_sub SET wageb=@wageb WHERE oto_sub=@oto_sub`

---

## SCR-041: جميع الإحالات والملاحظات (وارد) (`all_rd_memo_w`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-041` |
| **2. الاسم العربي / الإنجليزي** | جميع الإحالات والملاحظات (وارد) / Incoming Referrals History (عنوان النافذة الأصلي: `جميع الإحالات والملاحظات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> wared_inbox -> all_rd_memo_w` |
| **5. الغرض الوظيفي (Purpose)** | استعراض وطباعة تاريخ جميع إحالات المعاملة الواردة |
| **6. نوع الشاشة (Screen Type)** | List Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: all_rd_memo_w) |
| **8. ملخص الحقول (Fields)** | الإجمالي 2: _id_ky، _tbl_kind |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button10: إغلاق &#124; _Button26: معاينة &#124; _Button6: طباعة التوضيح |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_List2 (ListView)] |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_wared_01_t2_w, contorolform, t_op_rd_w |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _id_ky، _tbl_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.copmpany_a_t; GlobalVariables2.copmpany_e_t; GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.eta_t; GlobalVariables2.ete_t; GlobalVariables2.u_level2; GlobalVariables2.user_edara; GlobalVariables2.user_kesm; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: wared_inbox &#124; تفتح: all_wared_01_t2_w, contorolform, t_op_rd_w &#124; جداول DB: wared_inbox |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (2 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Hidden | `_tbl_kind` |
| `_tbl_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Panel3` |
| `_Button26` | `Button` | معاينة | Enabled / Visible | `_id_ky` |
| `_Button6` | `Button` | طباعة التوضيح | Enabled / Visible | `_Panel3` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `Select * From wared_inbox where id_ky_sub ='`
- `Select * From wared_inbox where (id_ky_sub ='`

---

## SCR-042: وارد واجب الرد عليه (`wared_rd_atention`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-042` |
| **2. الاسم العربي / الإنجليزي** | وارد واجب الرد عليه / Incoming Due Responses Alert (عنوان النافذة الأصلي: `وارد واجب الرد عليه`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> wared_rd_atention` |
| **5. الغرض الوظيفي (Purpose)** | متابعة المعاملات الواردة التي تستوجب رداً بصادر وتواريخ استحقاقها |
| **6. نوع الشاشة (Screen Type)** | Alert & Search |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox1 [GroupBox] &#124; _GroupBox2 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 20: _reng، _DTP1، _date_from، _DTP2، _date_to، _t_id_main، _oto_main، _w_geha، _id_ky_main، _w_madoo، _w_place_kind، _RadioButton3 [مخصص]، _RadioButton2 [وارد سري]، _RadioButton1 [وارد عام]، _RadioButton4 [القسم]، _RadioButton5 [الإدارة]، _RadioButton6 [الكل]، _RadioButton7 [أنا فقط]، _salahia، _UserCreated |
| **9. أنواع الحقول (Field Types)** | ComboBox، DateTimePicker، MaskedTextBox، TextBox، RadioButton |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _w_place_kind[10 عناصر: Tahoma/w_geha/id_ky_main/Label5] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 13: _Button6 &#124; _Button9: عرض البحث &#124; _Button10: إغلاق &#124; _Button8 &#124; _RadioButton3: مخصص &#124; _RadioButton2: وارد سري &#124; _RadioButton1: وارد عام &#124; _RadioButton4: القسم &#124; _RadioButton5: الإدارة &#124; _RadioButton6: الكل &#124; _RadioButton7: أنا فقط &#124; _btn_clok: تعديل التنبيه &#124; _Button7 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)] |
| **15. الفلاتر (Filters)** | _reng، _DTP1، _date_from، _DTP2، _date_to، _w_place_kind، _RadioButton3 (مخصص)، _RadioButton2 (وارد سري)، _RadioButton1 (وارد عام)، _RadioButton4 (القسم)، _RadioButton5 (الإدارة)، _RadioButton6 (الكل) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: edit_atten, g_mainform, new_wared, Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), wared &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تاريخ غير صالح &#124;&#124; ' |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (4): _t_id_main، _oto_main، _id_ky_main، _salahia |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(U_username, w_khas, prop); GlobalVariables2.emplo_id; GlobalVariables2.u_level; GlobalVariables2.u_level2; GlobalVariables2.u_wared_am; GlobalVariables2.u_wared_khs; GlobalVariables2.u_wared_ser; GlobalVariables2.user_edara; GlobalVariables2.user_kesm; mod_main.c_print; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform &#124; تفتح: edit_atten, g_mainform, new_wared, Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), wared &#124; جداول DB: hikal، mail_out، notes، Tb_Files، users، wared، wared_sub &#124; برامج خارجية/عمليات: Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (20 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_reng` | `ComboBox` | - | - | RW/Enabled/Visible | `_date_from` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_date_to` |
| `_date_from` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP1` |
| `_DTP2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Label2` |
| `_date_to` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP2` |
| `_t_id_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_oto_main` |
| `_oto_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_coo` |
| `_w_geha` | `TextBox` | - | - | RW/Enabled/Visible | `_Label11` |
| `_id_ky_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_w_madoo` |
| `_w_madoo` | `TextBox` | - | - | RW/Enabled/Visible | `_Label5` |
| `_w_place_kind` | `ComboBox` | - | - [Items(10): Tahoma / w_geha / id_ky_main / Label5 / كلمة في الموضوع / w_madoo] | RW/Enabled/Visible | `_Label9` |
| `_RadioButton3` | `RadioButton` | - | مخصص | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | - | وارد سري | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | - | وارد عام | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton4` | `RadioButton` | - | القسم | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | - | الإدارة | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | - | الكل | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton7` | `RadioButton` | - | أنا فقط | RW/Enabled/Visible | `_GroupBox2` |
| `_salahia` | `TextBox` | - | - | RW/Enabled/Hidden | `_btn_clok` |
| `_UserCreated` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label6` |

### ج) الأزرار وقوائم الإجراءات (13 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button6` | `Button` | - | Enabled / Visible | `-` |
| `_Button9` | `Button` | عرض البحث | Enabled / Visible | `_reng` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Label3` |
| `_Button8` | `Button` | - | Enabled / Visible | `_GroupBox1` |
| `_RadioButton3` | `RadioButton` | مخصص | Enabled / Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | وارد سري | Enabled / Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | وارد عام | Enabled / Visible | `_GroupBox1` |
| `_RadioButton4` | `RadioButton` | القسم | Enabled / Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | الإدارة | Enabled / Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | الكل | Enabled / Visible | `_GroupBox2` |
| `_RadioButton7` | `RadioButton` | أنا فقط | Enabled / Visible | `_GroupBox2` |
| `_btn_clok` | `SimpleButton` | تعديل التنبيه | Disabled / Visible | `_UserCreated` |
| `_Button7` | `Button` | - | Enabled / Visible | `_Button10` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 7 استعلاماً)
- `SELECT * FROM wared WHERE w_oto='`
- `DELETE FROM wared_sub WHERE id_ky_sub ='`
- `DELETE FROM notes WHERE id_ky ='`
- `DELETE FROM mail_out WHERE id_ky ='`
- `DELETE FROM Tb_Files WHERE id_ky ='`
- `Select wared.*,DATEADD(Day, -[w_rd_khlal], w_rd_b_date) AS DateAdd, users.emplo_id, hikal.edara, hikal.kesm_name, hikal.emplo_name`
- `From hikal INNER Join users ON hikal.u_nom =users.emplo_id RIGHT OUTER Join`

---

## SCR-043: تعديل تنبيه وجوب الرد (وارد) (`edit_atten`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-043` |
| **2. الاسم العربي / الإنجليزي** | تعديل تنبيه وجوب الرد (وارد) / Edit Incoming Due Alert (عنوان النافذة الأصلي: `تنبيه`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> wared_rd_atention -> edit_atten` |
| **5. الغرض الوظيفي (Purpose)** | تعديل موعد الرد وربط الصادر المسدد وتحديث ملاحظات الوارد |
| **6. نوع الشاشة (Screen Type)** | Action Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox2 [GroupBox: الصادر المرتبط - الرد والتسديد] &#124; _GroupBox1 [GroupBox: وجوب الرد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 14: _w_oto، _w_link_sader_par، _w_link_sader_id، _w_rd_m_date، _DateTimePicker2، _w_rd_tanbeh [تنبيه المستخدم]، _w_rd_b_date، _w_rd_tanbeh_date [0]، _w_rd_khlal [0]، _w_rd_set، _w_m_date، _w_b_date، _egraa، _id_ky [0] |
| **9. أنواع الحقول (Field Types)** | TextBox، MaskedTextBox، DateTimePicker، CheckBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | _w_rd_tanbeh_date='0' &#124; _w_rd_khlal='0' &#124; _w_rd_set[11 عناصر: Tahoma/Label27/تاريخ وجود الرد/Label28] &#124; _id_ky='0' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button4: إلغاء الأمر &#124; _Button1: حفظ &#124; _Button16: اختيار صادر |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _w_rd_m_date، _DateTimePicker2، _w_rd_tanbeh (تنبيه المستخدم)، _w_rd_b_date، _w_rd_set، _w_m_date، _w_b_date |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | SQL Error &#124;&#124; General Error |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _w_m_date، _w_b_date، _id_ky |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.curnt_year; GlobalVariables2.emplo_name_in; GlobalVariables2.SQLstr_edit_atten_wared; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: wared_rd_atention &#124; جداول DB: notes، wared |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (14 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_w_oto` | `TextBox` | - | - | RW/Enabled/Visible | `_Button4` |
| `_w_link_sader_par` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox2` |
| `_w_link_sader_id` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox2` |
| `_w_rd_m_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_GroupBox1` |
| `_DateTimePicker2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_tanbeh` | `CheckBox` | - | تنبيه المستخدم | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_b_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_tanbeh_date` | `TextBox` | - | 0 | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_khlal` | `TextBox` | - | 0 | RW/Enabled/Visible | `_GroupBox1` |
| `_w_rd_set` | `ComboBox` | - | - [Items(11): Tahoma / Label27 / تاريخ وجود الرد / Label28 / يجب الرد خلال / w_rd_khlal] | RW/Enabled/Visible | `_GroupBox1` |
| `_w_m_date` | `MaskedTextBox` | - | - | RW/Enabled/Hidden | `_GroupBox1` |
| `_w_b_date` | `MaskedTextBox` | - | - | RW/Enabled/Hidden | `_GroupBox1` |
| `_egraa` | `TextBox` | - | - | RW/Enabled/Visible | `_Label13` |
| `_id_ky` | `TextBox` | - | 0 | RW/Enabled/Hidden | `_GroupBox1` |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button4` | `Button` | إلغاء الأمر | Enabled / Visible | `_Panel2` |
| `_Button1` | `Button` | حفظ | Enabled / Visible | `_GroupBox1` |
| `_Button16` | `Button` | اختيار صادر | Enabled / Visible | `_GroupBox2` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `UPDATE wared SET w_rd_set=@w_rd_set,w_rd_khlal=@w_rd_khlal,w_rd_b_date=@w_rd_b_date,w_rd_m_date=@w_rd_m_date,w_rd_tanbeh=@w_rd_tanbeh,w_rd_tanbeh_date=@w_rd_tanbeh_date,w_link_sader_id=@w_link_sader_id,w_link_sader_par=@...`
- `INSERT INTO notes (nots,n_datetime,emplo_name,yr,tbl_kind,id_ky)values (@nots,@n_datetime,@emplo_name,@yr,@tbl_kind,@id_ky)`

---

## SCR-044: كشف تسليم إحالات الوارد (`k_taslem_w`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-044` |
| **2. الاسم العربي / الإنجليزي** | كشف تسليم إحالات الوارد / Incoming Delivery Sheet Selector (عنوان النافذة الأصلي: `جميع الإحالات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> wared -> k_taslem_w` |
| **5. الغرض الوظيفي (Purpose)** | اختيار إحالات محددة من الوارد لطباعة كشف التسليم |
| **6. نوع الشاشة (Screen Type)** | Print Selector |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: k_taslem_w) |
| **8. ملخص الحقول (Fields)** | الإجمالي 2: _id_ky، _lis_in |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 7: _Btclose: إغلاق &#124; _Button4: كشف تسليم للاختيار &#124; _Button10: إغلاق &#124; _atoz &#124; _SimpleButton4: اختيار الكل &#124; _SimpleButton2: إلغاء الاختيار &#124; _Button9: عرض الإحالات |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_List2 (ListView)] |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_wared_01_tas, contorolform |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _id_ky، _lis_in |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.copmpany_a_t; GlobalVariables2.copmpany_e_t; GlobalVariables2.emplo_id; GlobalVariables2.eta_t; GlobalVariables2.ete_t; GlobalVariables2.u_level2; GlobalVariables2.user_edara; GlobalVariables2.user_kesm; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: wared &#124; تفتح: all_wared_01_tas, contorolform &#124; جداول DB: wared_sub |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (2 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Hidden | `_lis_in` |
| `_lis_in` | `TextBox` | - | - | RW/Enabled/Hidden | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (7 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Btclose` | `Button` | إغلاق | Enabled / Visible | `_Button4` |
| `_Button4` | `Button` | كشف تسليم للاختيار | Enabled / Visible | `_Button10` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_atoz` |
| `_atoz` | `Button` | - | Enabled / Visible | `_List2` |
| `_SimpleButton4` | `SimpleButton` | اختيار الكل | Enabled / Visible | `_Button9` |
| `_SimpleButton2` | `SimpleButton` | إلغاء الاختيار | Enabled / Visible | `_SimpleButton4` |
| `_Button9` | `Button` | عرض الإحالات | Enabled / Visible | `_id_ky` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 4 استعلاماً)
- `SELECT * from wared_sub where id_ky_sub ='`
- `SELECT * from wared_sub where (id_ky_sub ='`
- `Select users.emplo_id, hikal.edara, hikal.kesm_name, hikal.emplo_name, wared_sub.*, wared_sub.to_edara + '-' + wared_sub.to_kesm_name + '_' + wared_sub.to_emplo_name as allname, wared.*`
- `From wared_sub INNER Join`

---

## SCR-045: تنبيه وارد محال جديد (`wared_noti`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-045` |
| **2. الاسم العربي / الإنجليزي** | تنبيه وارد محال جديد / New Incoming Alert Popup (عنوان النافذة الأصلي: `notify_timer1`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> wared_noti` |
| **5. الغرض الوظيفي (Purpose)** | نافذة منبثقة تظهر عند ورود معاملة جديدة إلى wared_inbox |
| **6. نوع الشاشة (Screen Type)** | Notification Popup |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: wared_noti) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button1 |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | - | Enabled / Visible | `_Lab1` |

---

## SCR-046: تنبيه وارد واجب الرد عليه (`wared_noti_rd`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-046` |
| **2. الاسم العربي / الإنجليزي** | تنبيه وارد واجب الرد عليه / Incoming Due Reply Popup (عنوان النافذة الأصلي: `notify_timer1`) |
| **3. الوحدة الوظيفية (Module)** | MOD-03: إدارة البريد الوارد |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> wared_noti_rd` |
| **5. الغرض الوظيفي (Purpose)** | نافذة منبثقة تظهر عند حلول تاريخ وجوب الرد على وارد |
| **6. نوع الشاشة (Screen Type)** | Notification Popup |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: wared_noti_rd) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button1 |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | - | Enabled / Visible | `_Lab1` |

---

