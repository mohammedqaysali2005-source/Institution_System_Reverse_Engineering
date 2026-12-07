# مواصفات شاشات الوحدة MOD-02: معاملات السجل العقاري والتعميم

**المرحلة:** PH-02 | **عدد الشاشات في هذا المستند:** 12 | **العودة للفهرس:** [00_INDEX.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Specifications/00_INDEX.md)

## جدول المحتويات السريع
- **SCR-020** — `tamem`: بطاقة المعاملة (التسجيل العقاري) (Master-Detail Form)
- **SCR-021** — `tamem_inbox`: صندوق معاملات السجل العقاري (Inbox Workspace)
- **SCR-022** — `all_tamem`: سجل معاملات السجل (Search & List)
- **SCR-023** — `all_tamem_t`: البحث في إحالات معاملات السجل (Search & List)
- **SCR-024** — `tawgih_tamem`: توجيه المعاملة واختيار المرسل إليهم (Workflow Dialog)
- **SCR-025** — `t_op_rd`: بيانات الرد على الإحالة (Detail Dialog)
- **SCR-026** — `taked_t`: تأكيد استلام المعاملة (Action Dialog)
- **SCR-027** — `all_rd_memo`: جميع الإحالات والملاحظات (List Dialog)
- **SCR-028** — `w_note`: إضافة ملاحظة (Action Dialog)
- **SCR-029** — `all_rodod`: جميع الردود المباشرة على الرسالة (List Dialog)
- **SCR-030** — `tamem_noti`: تنبيه معاملات جديدة واردة (Notification Popup)
- **SCR-031** — `FaxColl`: تجهيز المستندات للتوجيه (Staging Tool)

---

## SCR-020: بطاقة المعاملة (التسجيل العقاري) (`tamem`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-020` |
| **2. الاسم العربي / الإنجليزي** | بطاقة المعاملة (التسجيل العقاري) / Transaction / Tamem Card (عنوان النافذة الأصلي: `المعاملة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem` |
| **5. الغرض الوظيفي (Purpose)** | إنشاء وتعديل واستعراض معاملات التسجيل العقاري/التعاميم وخط سيرها ومرفقاتها وحالاتها |
| **6. نوع الشاشة (Screen Type)** | Master-Detail Form |
| **7. أقسام التخطيط (Layout Sections)** | _NavigationPane1 [NavigationPane: بيانات اساسية] &#124; _NavigationPage1 [NavigationPage: البيانات الأساسية] &#124; _NavigationPage4 [NavigationPage: خط السيــــر] &#124; _NavigationPage7 [NavigationPage: الوثائق المرفقة] &#124; _NavigationPage2 [NavigationPage: أخرى] &#124; _NavigationPage3 [NavigationPage: الحالة والملاحظات] |
| **8. ملخص الحقول (Fields)** | الإجمالي 37: _t_subject، _title، _geha_id، _t_id، _t_taksem، _m_date [0]، _DTP1، _b_date [0]، _notes، _hala [new]، _nyaba_id، _nyaba، _geha، _oto، _id_ky، _txt_FileNameUniques، _filesave، _txt_FileName، _txt_exctenseions، _txt_autoId، _autoId، _id_nom2 |
| **9. أنواع الحقول (Field Types)** | TextBox، MaskedTextBox، DateTimePicker، TextEdit، DataGridViewTextBoxColumn، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | إلزامي في Button4_Click: البيانات الأساسية (t_id, b_date, m_date, title, notes) + المشروع (project) إجباري إذا كان u_project='True' + مطابقة المشاريع العقارية الأولية وما قبل 2019 مع nyaba_id (37 أو 4/2) + إلزام اختيار مجلد أرشفة (folder_w_s) عند التجهيز من البريد أو FaxColl |
| **11. القيم الافتراضية (Default Values)** | _m_date='0' &#124; _b_date='0' &#124; _hala='new' &#124; _etaha[6 عناصر: ezhar/Tahoma/Label38/حالة إتاحة التراسل] &#124; _ezhar[12 عناصر: Tahoma/Label16/تاريخ / وقت الإنشاء :/الحالة والملاحظات] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _geha_id (ReadOnly)، _nyaba_id (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _folder_w_s (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 31: _Button10: إغلاق &#124; _Button5: طباعة F11 &#124; _Button4: حفظ F9 &#124; _open_out: فتح خارجي &#124; _tad: تدوير &#124; _Button3: سحب بالماسح &#124; _Button1: إرفاق مستند موجود &#124; _Button8 &#124; _Button13 &#124; _Button9: البدء بخط سير المعامل &#124; _Button11: أرسال المعاملة كبريد &#124; _Button14: حذف &#124; _SimpleButton1 &#124; _SimpleButton2 &#124; _dell &#124; _col4: استعراض &#124; _zoom: تكبير &#124; _Button2 &#124; _SimpleButton3 &#124; _Button6: حذف &#124; _Button15:... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_DataGridView1 (DataGridView)، _List2 (ListView)، _ListView1 (ListView)، _ListView2 (ListView)، _listlogs (ListView)] &#124; الأعمدة (9): حذف، _autoId، id_nom، وصف المستند، استعراض استعراض، _FileName، _FileNameUnique، _exctenseions، _inout &#124;&#124; أعمدة القائمة المستخرجة (IL): id_ky_sub، تاريخ التوجيه، التاريخ هـ، الوقت، رقم الموظف، الإدارة، القسم، اسم الموظف، البريد الإلكتروني، تم الإطلاع، وقت الإطلاع، تاريخ الملاحظة، الملاحظة، بواسطة |
| **15. الفلاتر (Filters)** | _m_date (0)، _DTP1، _b_date (0)، _w_m_hala، _etaha، _ezhar، _project |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _NavigationPage1: البيانات الأساسية &#124; _NavigationPage4: خط السيــــر &#124; _NavigationPage7: الوثائق المرفقة &#124; _NavigationPage2: أخرى &#124; _NavigationPage3: الحالة والملاحظات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: contorolform, FaxColl, haikal_in, ins_folder, mash_in, msgbox_3, p_tamem, p_tamem_memo, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe), Process.Start(\tamem.exe), SendEMail1, sendsms, t_op_rd, tawgih_tamem, w_note &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | SQL Error &#124;&#124; General Error &#124;&#124; يجب تعبئة البيانات الأساسية للمعاملة &#124;&#124; إسم المشروع حقل إجباري &#124;&#124; تاريخ غير صالح &#124;&#124; لديك مستندات مجهزة من الإيميل ... يجب اختيار مجلد الحفظ الإلكتروني قبل الحفظ |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; أوضاع حفظ/جديد/تعديل عبر reset_butons &#124; تفعيل/تعطيل الأزرار وفق chk_per (صلاحيات pers/users) &#124; تحذير هيكلي: استعلام maxid_tamem يحتوي قيد السنة 1447 ثابتاً &#124; عناصر مخفية افتراضياً (21): _Button13، _PdfViewer1، _txt_FileNameUniques، _filesave، _txt_FileName، _txt_exctenseions |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_7, prop); DLookup(hikal, u_nom=', '); DLookup(msh_name, logo, prop); DLookup(prop, ef_7a, prop); DLookup(prop, ef_7ap, prop); DLookup(tamem, id_ky=', '); DLookup(tamem, t_id=', ' ); DLookup(u_nom=', to_u_nom, '); DLookup(نشط, ef_7, prop); GlobalVariables2.c_Branch_Id; GlobalVariables2.copmpany_a_t; GlobalVariables2.copmpany_e_t; GlobalVariables2.c... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_tamem, all_tamem_t, contorolform, FaxColl, g_mainform, SendEMail1, t_outlook &#124; تفتح: contorolform, FaxColl, haikal_in, ins_folder, mash_in, msgbox_3, p_tamem, p_tamem_memo, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe), Process.Start(\tamem.exe), SendEMail1, sendsms, t_op_rd, tawgih_tamem, w_note &#124; جداول DB: mail_out، notes، tamem، tamem_sub، Tb_Files &#124; برامج خارجية/عمليات: Process.Start(\tamem.exe); Proce... |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (37 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_t_subject` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_title` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_geha_id` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_t_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_t_taksem` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_m_date` | `MaskedTextBox` | - | 0 | RW/Enabled/Visible | `_Panel5` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Panel5` |
| `_b_date` | `MaskedTextBox` | - | 0 | RW/Enabled/Visible | `_Panel5` |
| `_notes` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_hala` | `TextBox` | - | new | RW/Enabled/Visible | `_Panel1` |
| `_nyaba_id` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_nyaba` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_geha` | `TextBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |
| `_oto` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel1` |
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
| `_w_m_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage3` |
| `_log` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_etaha` | `ComboBox` | - | - [Items(6): ezhar / Tahoma / Label38 / حالة إتاحة التراسل / متاح / مغلق] | RW/Enabled/Visible | `_NavigationPage3` |
| `_ezhar` | `ComboBox` | - | - [Items(12): Tahoma / Label16 / تاريخ / وقت الإنشاء : / الحالة والملاحظات / NavigationPage3.I...] | RW/Enabled/Visible | `_NavigationPage3` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage1` |

### ج) الأزرار وقوائم الإجراءات (31 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Panel3` |
| `_Button5` | `Button` | طباعة F11 | Disabled / Visible | `_Panel3` |
| `_Button4` | `Button` | حفظ F9 | Enabled / Visible | `_Panel3` |
| `_open_out` | `Button` | فتح خارجي | Enabled / Visible | `_NavigationPage7` |
| `_tad` | `Button` | تدوير | Enabled / Visible | `_NavigationPage7` |
| `_Button3` | `Button` | سحب بالماسح | Disabled / Visible | `_NavigationPage7` |
| `_Button1` | `Button` | إرفاق مستند موجود | Disabled / Visible | `_NavigationPage7` |
| `_Button8` | `Button` | - | Enabled / Visible | `_Panel5` |
| `_Button13` | `Button` | - | Enabled / Hidden | `_NavigationPage1` |
| `_Button9` | `Button` | البدء بخط سير المعامل | Enabled / Visible | `_NavigationPage4` |
| `_Button11` | `Button` | أرسال المعاملة كبريد | Enabled / Visible | `_NavigationPage4` |
| `_Button14` | `Button` | حذف | Enabled / Visible | `_NavigationPage4` |
| `_SimpleButton1` | `SimpleButton` | - | Enabled / Visible | `_NavigationPage4` |
| `_SimpleButton2` | `SimpleButton` | - | Enabled / Visible | `_NavigationPage4` |
| `_dell` | `DataGridViewButtonColumn` | - | Enabled / Visible | `-` |
| `_col4` | `DataGridViewButtonColumn` | استعراض | Enabled / Visible | `-` |
| `_zoom` | `Button` | تكبير | Enabled / Visible | `_NavigationPage7` |
| `_Button2` | `Button` | - | Enabled / Visible | `_NavigationPage7` |
| `_SimpleButton3` | `SimpleButton` | - | Enabled / Visible | `_NavigationPage7` |
| `_Button6` | `Button` | حذف | Enabled / Visible | `_NavigationPage4` |
| `_Button15` | `Button` | SMS | Enabled / Visible | `_NavigationPage4` |
| `_Button7` | `Button` | SMS | Enabled / Visible | `_NavigationPage4` |
| `_Button21` | `Button` | حذف | Disabled / Visible | `_NavigationPage3` |
| `_SimpleButton4` | `SimpleButton` | - | Enabled / Visible | `_NavigationPage3` |
| `_Button20` | `Button` | - | Enabled / Visible | `_NavigationPage3` |
| `_BtnNote` | `Button` | إضافة ملاحظة | Enabled / Visible | `_NavigationPage3` |
| `_Button26` | `Button` | معاينة | Disabled / Visible | `_NavigationPage4` |
| `_Button12` | `Button` | معاملة جديدة | Disabled / Visible | `_Panel3` |
| `_Button16` | `Button` | - | Enabled / Hidden | `_NavigationPage1` |
| `_Button17` | `Button` | طباعة | Enabled / Visible | `_NavigationPage3` |
| `_Button18` | `Button` | - | Enabled / Hidden | `_NavigationPage1` |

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

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 15 استعلاماً)
- `SELECT * from notes where id_ky ='`
- `DELETE FROM notes WHERE n_oto='`
- `SELECT tamem.*,tamem_sub.* FROM tamem LEFT OUTER JOIN tamem_sub ON tamem.id_ky = tamem_sub.id_ky_sub`
- `SELECT tamem.*,notes .* FROM tamem LEFT OUTER JOIN notes ON tamem.id_ky = notes.id_ky`
- `INSERT INTO tamem (t_id,t_taksem,b_date,m_date,t_time,title,t_subject,notes,geha_id,geha,nyaba_id,nyaba,yr,id_ky,DateCreated,UserCreated,DateModified,UserModified,w_m_hala,etaha,ezhar,project,h_yr,k_nom,w_rd_khlal)values...`
- `UPDATE tamem SET t_taksem=@t_taksem,title=@title,t_subject=@t_subject,notes=@notes,geha_id=@geha_id,geha=@geha,nyaba_id=@nyaba_id,nyaba=@nyaba,DateModified=@DateModified,UserModified=@UserModified,t_id=@t_id,b_date=@b_da...`
- `SELECT max(CONVERT(INT, t_id)) as id FROM tamem where h_yr= '1447'`
- `SELECT * from tamem_sub where id_ky_sub ='`

---

## SCR-021: صندوق معاملات السجل العقاري (`tamem_inbox`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-021` |
| **2. الاسم العربي / الإنجليزي** | صندوق معاملات السجل العقاري / Real Estate Transactions Inbox (عنوان النافذة الأصلي: `صندوق معاملات السجل العقاري`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem_inbox` |
| **5. الغرض الوظيفي (Purpose)** | متابعة الإحالات الواردة والصادرة في السجل العقاري مع الاستلام والرد وإعادة التوجيه ومعاينة المرفقات |
| **6. نوع الشاشة (Screen Type)** | Inbox Workspace |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl4 [GroupControl: البيان] &#124; _NavigationPane1 [NavigationPane: بيانات اساسية] &#124; _NavigationPage1 [NavigationPage: البيانات الأساسية] &#124; _NavigationPage7 [NavigationPage: الوثائق المرفقة] &#124; _GroupBox2 [GroupBox] &#124; _GroupBox1 [GroupBox] &#124; _NavigationPage2 [NavigationPage: التوجيه والإطلاع] &#124; _GroupBox4 [GroupBox: الإطلاع] &#124; _GroupBox5 [GroupBox] &#124; _NavigationPage4 [NavigationPage: مرسل بري... |
| **8. ملخص الحقول (Fields)** | الإجمالي 76: _repositoryItemImageComboBox1، _repositoryItemImageComboBox3، _repositoryItemDateEdit1، _repositoryItemImageComboBox4، _repositoryItemImageComboBox2، _RepositoryItemDateEdit2، _msg، _folder_p_name، _folder_id، _txt_Descriptions، _txt_autoId، _filesave، _txt_FileName، _txt_exctenseions، _txt_FileNameUniques، _autoId، _id_nom2، _col1، _FileName، _FileNameUnique، _exctenseions، _inout |
| **9. أنواع الحقول (Field Types)** | RepositoryItemImageComboBox، RepositoryItemDateEdit، TextBox، TextEdit، DataGridViewTextBoxColumn، RadioButton، MaskedTextBox، CheckBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | اختيار صف إحالة قبل تنفيذ: استلام / رد / إعادة توجيه / معاينة مرفقات |
| **11. القيم الافتراضية (Default Values)** | _khlal='0' &#124; _salahia='أنا فقط' &#124; _ezhar0[11 عناصر: Tahoma/edit_hala/-----------------------/Label18] &#124; _etaha0[6 عناصر: ezhar0/Tahoma/Label14/حالة إتاحة التراسل] &#124; _etaha_s='أنا فقط' &#124; _ezhar_s='أنا فقط' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_FileNameUniques (ReadOnly)، _cc (ReadOnly)، _m_date (ReadOnly)، _egraa (ReadOnly)، _date_m_rd (ReadOnly)، _date_b_rd (ReadOnly)، _khlal (ReadOnly)، _b_date (ReadOnly)، _t_open_date (ReadOnly)، _talek (ReadOnly)، _estlam (ReadOnly)، _date_rd (ReadOnly)، _rd_nom (ReadOnly)، _mm_date (ReadOnly)، _bb_date (ReadOnly)، _count_arch2 [محسوب: 0] |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 29: _SimpleButton1: إغلاق &#124; _zoom: تكبير &#124; _open_out: فتح خارجي &#124; _tad: تدوير &#124; _dell &#124; _col4: عرض &#124; _RadioButton7: أنا فقط &#124; _RadioButton4: القسم &#124; _RadioButton5: الإدارة &#124; _RadioButton6: الكل &#124; _RadioButton1: تنتظر رد الآخرين &#124; _RadioButton2: ينتظر ردك &#124; _RadioButton3: مرسل منك &#124; _RadioButton8: مرسل إليك &#124; _RadioButton10: النزول الميداني &#124; _RadioButton9: مرسل منك بريد &#124; _Button13: الرد &#124; _Button2: تأك... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView4 (GridView)، _DataGridView1 (DataGridView)، _ListView1 (ListView)] &#124; الأعمدة (19): صاحب المعاملة (title)، t_open0، GridColumn1 (id_ky)، حذف، _autoId، id_nom، وصف المستند، عرض عرض، _FileName، _FileNameUnique، _exctenseions، _inout، GridColumn1 (oto_sub)، رد خلال (baky)، رقم البطاقة (t_subject)، التاريخ (b_date)، متاح (etah... &#124;&#124; أعمدة القائمة المستخرجة (IL): id_ky_sub، تاريخ التوجيه، الوقت، رقم الموظف، الإدارة، القسم، اسم الموظف، ا... |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _repositoryItemImageComboBox1، _repositoryItemImageComboBox3، _repositoryItemDateEdit1، _repositoryItemImageComboBox4، _repositoryItemImageComboBox2، _RepositoryItemDateEdit2، _RadioButton7 (أنا فقط)، _RadioButton4 (القسم)، _RadioButton5 (الإدارة)، _RadioButton6 (الكل)، _RadioButton1 (تنتظر رد الآخرين)، _RadioButton2 (... |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _NavigationPage1: البيانات الأساسية &#124; _NavigationPage7: الوثائق المرفقة &#124; _NavigationPage2: التوجيه والإطلاع &#124; _NavigationPage4: مرسل بريد إلكتروني &#124; _NavigationPage3: الاحالات والملاحظات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_rd_memo, all_rodod, Process.Start(\Eng.exe), t_op_rd, taked_t, tawgih_tamem |
| **21. رسائل التحقق (Validation Messages)** | عفواً لقد تم تأكيد الاستلام مسبقاً |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; 6 فلاتر راديو (بانتظار التأكيد، تم تأكيد الاستلام، منجزة، غير منجزة، النزول الميداني، الكل) &#124; تلوين الصفوف غير المقروءة والمتأخرة &#124; خلل: يستخدم GlobalVariables2.SQLstr_docs_sader و DataMember='sader_inbox' &#124; عناصر مخفية افتراضياً (23): _PdfViewer1، _msg، _folder_p_name، _folder_id، _txt_Descriptions، _txt_autoId |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_7, prop); DLookup(prop, ef_7a, prop); DLookup(prop, ef_7ap, prop); DLookup(u_nom=', to_u_nom, '); GlobalVariables2.curnt_year; GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.SQLstr_docs_sader; GlobalVariables2.u_arch_path_g; GlobalVariables2.u_edit_arch_trasl; GlobalVariables2.u_ehala_all; GlobalVariables2.u_level; Glo... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform, tawgih_tamem &#124; تفتح: all_rd_memo, all_rodod, Process.Start(\Eng.exe), t_op_rd, taked_t, tawgih_tamem &#124; جداول DB: mail_out، notes، tamem، tamem_ibox_mail، tamem_inbox، tamem_inbox2، tamem_sub، Tb_Files &#124; برامج خارجية/عمليات: Process.Start(\Eng.exe) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (76 عنصراً)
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
| `_RadioButton3` | `RadioButton` | - | مرسل منك | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton8` | `RadioButton` | - | مرسل إليك | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton10` | `RadioButton` | - | النزول الميداني | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton9` | `RadioButton` | - | مرسل منك بريد | RW/Enabled/Visible | `_GroupBox1` |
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
| `_rd_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox4` |
| `_t_taksem` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_tt_id` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel4` |
| `_mm_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_bb_date` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_to_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_emplo_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_kesm_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_kesm_name` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_edara` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_edara` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_to_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_from_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Visible | `_GroupBox5` |
| `_salahia` | `TextBox` | - | أنا فقط | RW/Enabled/Hidden | `_PanelControl1` |
| `_tbl_kind` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage1` |
| `_id_ky` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage1` |
| `_tt_open_date` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_nyaba` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_geha` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_notes` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_t_subject` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_ttitel` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |
| `_oto_sub` | `TextBox` | - | - | RO/Enabled/Hidden | `_NavigationPage1` |
| `_etaha` | `ComboBox` | - | - | RW/Enabled/Visible | `_PanelControl1` |
| `_ezhar` | `ComboBox` | - | - | RW/Enabled/Visible | `_PanelControl1` |
| `_ezhar0` | `ComboBox` | - | - [Items(11): Tahoma / edit_hala / ----------------------- / Label18 / آخر تعديل للحالة / Butt...] | RW/Enabled/Visible | `_NavigationPage3` |
| `_etaha0` | `ComboBox` | - | - [Items(6): ezhar0 / Tahoma / Label14 / حالة إتاحة التراسل / متاح / مغلق] | RW/Enabled/Visible | `_NavigationPage3` |
| `_etaha_s` | `TextBox` | - | أنا فقط | RW/Enabled/Hidden | `_PanelControl1` |
| `_ezhar_s` | `TextBox` | - | أنا فقط | RW/Enabled/Hidden | `_PanelControl1` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_PanelControl1` |
| `_project0` | `TextBox` | - | - | RO/Enabled/Visible | `_NavigationPage1` |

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
| `_RadioButton3` | `RadioButton` | مرسل منك | Enabled / Visible | `_GroupBox1` |
| `_RadioButton8` | `RadioButton` | مرسل إليك | Enabled / Visible | `_GroupBox1` |
| `_RadioButton10` | `RadioButton` | النزول الميداني | Enabled / Visible | `_GroupBox1` |
| `_RadioButton9` | `RadioButton` | مرسل منك بريد | Enabled / Visible | `_GroupBox1` |
| `_Button13` | `Button` | الرد | Enabled / Visible | `_GroupBox4` |
| `_Button2` | `Button` | تأكيد استلام | Disabled / Visible | `_PanelControl1` |
| `_Button1` | `Button` | رد | Disabled / Visible | `_PanelControl1` |
| `_Button4` | `Button` | إحالة للإداراة التالية | Disabled / Visible | `_PanelControl1` |
| `_Button3` | `Button` | جميع الردود المباشرة على هذه المعاملة | Enabled / Visible | `_GroupBox4` |
| `_Button6` | `Button` | نسخ إلى | Enabled / Visible | `_NavigationPage7` |
| `_Button8` | `Button` | جميع الردود والإحالات للرساله الاساسية حسب الصلاحية | Enabled / Visible | `_NavigationPage3` |
| `_Button5` | `Button` | جميع الردود المباشرة على هذه المعاملة | Enabled / Visible | `_NavigationPage3` |
| `_Button7` | `Button` | آخر رد مباشر | Enabled / Visible | `_NavigationPage3` |
| `_Button9` | `Button` | جميع الردود والإحالات للرساله الاساسية | Enabled / Visible | `_NavigationPage3` |
| `_Button10` | `Button` | تعديل الحاله | Enabled / Visible | `_NavigationPage3` |
| `_Button11` | `Button` | - | Enabled / Visible | `_PanelControl1` |
| `_Button14` | `Button` | تنزيل | Enabled / Visible | `_NavigationPage7` |

### د) أعمدة الشبكات المعرّفة في المصمم (19 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_title` | `GridColumn` | صاحب المعاملة | `title` | Visible / Default |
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
| `_t_subject2` | `GridColumn` | رقم البطاقة | `t_subject` | Visible / Default |
| `_b_date2` | `GridColumn` | التاريخ | `b_date` | Visible / Default |
| `_etaha2` | `GridColumn` | متاح | `etaha` | Visible / Default |
| `_m_date2` | `GridColumn` | التاريخ هـ | `m_date` | Visible / Default |
| `_t_id` | `GridColumn` | قيد | `t_id` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 15 استعلاماً)
- `SELECT oto_sub,id_ky,id_ky_sub,b_date,t_id,m_date,t_open0,egraa,t_subject,title,t_time,etaha from tamem_inbox2`
- `Select oto_sub,id_ky,id_ky_sub,t_id,b_date,m_date,t_open0,egraa ,t_subject, title,etaha from tamem_inbox`
- `Select oto_sub,id_ky,id_ky_sub,t_id,b_date,m_date,t_open0,egraa ,t_subject, title,t_time,DATEDIFF(Day, '`
- `', date_b_rd) AS baky,etaha from tamem_inbox`
- `Select oto_sub,id_ky,id_ky_sub,b_date,t_id,m_date,t_open0,egraa ,t_subject, title,t_time,DATEDIFF(Day, '`
- `SELECT id_ky,date_out as b_date,t_id,date_out_h as m_date,'False' as t_open0,MailSubject as title,etaha from tamem_ibox_mail`
- `SELECT SureDone FROM tamem_sub WHERE id_ky_sub= '`
- `SELECT tam FROM tamem_sub WHERE enjaz= 1 and oto_sub='`

---

## SCR-022: سجل معاملات السجل (`all_tamem`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-022` |
| **2. الاسم العربي / الإنجليزي** | سجل معاملات السجل / Transactions Register & Search (عنوان النافذة الأصلي: `معاملات السجل`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> all_tamem` |
| **5. الغرض الوظيفي (Purpose)** | البحث الشامل في معاملات السجل بالتاريخ الهجري والميلادي والمشروع والموضع وعرض إحالاتها |
| **6. نوع الشاشة (Screen Type)** | Search & List |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox2 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 27: _reng، _DTP1، _date_from، _DTP2، _date_to، _s_title، _t_id_main، _oto_main، _s_t_subject، _s_nyaba، _s_geha، _s_notes، _id_ky_main، _RadioButton7 [أنا فقط]، _RadioButton4 [القسم]، _RadioButton5 [الإدارة]، _RadioButton6 [الكل]، _salahia، _w_m_hala، _etaha، _project، _t_id0 |
| **9. أنواع الحقول (Field Types)** | ComboBox، DateTimePicker، MaskedTextBox، TextBox، RadioButton |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _etaha[11 عناصر: Tahoma/salahia/Microsoft Sans Serif/Button12] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 13: _Button1: اعتماد الطلب &#124; _Button2: تعديل &#124; _Button3: جديد &#124; _Button6: طباعة البحث &#124; _Button9: عرض المعاملات &#124; _Button10: إغلاق &#124; _RadioButton7: أنا فقط &#124; _RadioButton4: القسم &#124; _RadioButton5: الإدارة &#124; _RadioButton6: الكل &#124; _Button12 &#124; _Button4 &#124; _Button5 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)، _List2 (ListView)] &#124;&#124; أعمدة القائمة المستخرجة (IL): id_ky، رقم المعاملة، رقم الدفتر، تاريخ المعاملة، الموافق، الوقت، اسم مقدم الطلب، حالة المعاملة، نوع الخدمة، id_ky_sub، تاريخ الإرسال، مرسله من الموظف، إلى :رقم الموظف، إلى : الإدارة، إلى : القسم، إلى الموظف، تم الانجاز، ... |
| **15. الفلاتر (Filters)** | _reng، _DTP1، _date_from، _DTP2، _date_to، _RadioButton7 (أنا فقط)، _RadioButton4 (القسم)، _RadioButton5 (الإدارة)، _RadioButton6 (الكل)، _w_m_hala، _etaha، _project |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_tamem_01, contorolform, g_mainform, Process.Start(\Doc.exe), Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), tamem &#124; حوارات تنبيه/تأكيد (4 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تاريخ غير صالح0 &#124;&#124; تاريخ غير صالح1 &#124;&#124; 2تاريخ غير صالح &#124;&#124; 3تاريخ غير صالح |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (5): _t_id_main، _oto_main، _PictureBox5، _id_ky_main، _salahia |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_7, prop); DLookup(hikal, u_nom=', '); DLookup(prop, ef_7a, prop); DLookup(prop, ef_7ap, prop); DLookup(تعديل, ef_7, prop); GlobalVariables2.copmpany_a_t; GlobalVariables2.copmpany_e_t; GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.eta_t; GlobalVariables2.ete_t; GlobalVariables2.u_level; GlobalVariables2.u_level2; Glob... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform &#124; تفتح: all_tamem_01, contorolform, g_mainform, Process.Start(\Doc.exe), Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), tamem &#124; جداول DB: hikal، mail_out، notes، tamem، tamem_sub، Tb_Files، users &#124; برامج خارجية/عمليات: Process.Start(\Doc.exe); Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (27 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_reng` | `ComboBox` | - | - | RW/Enabled/Visible | `_date_from` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_date_to` |
| `_date_from` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP1` |
| `_DTP2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Label2` |
| `_date_to` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP2` |
| `_s_title` | `TextBox` | - | - | RW/Enabled/Visible | `_Button10` |
| `_t_id_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_oto_main` |
| `_oto_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_Label17` |
| `_s_t_subject` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_s_nyaba` | `TextBox` | - | - | RW/Enabled/Visible | `_Label9` |
| `_s_geha` | `TextBox` | - | - | RW/Enabled/Visible | `_Label10` |
| `_s_notes` | `TextBox` | - | - | RW/Enabled/Visible | `_Label11` |
| `_id_ky_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_coo1` |
| `_RadioButton7` | `RadioButton` | - | أنا فقط | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton4` | `RadioButton` | - | القسم | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | - | الإدارة | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | - | الكل | RW/Enabled/Visible | `_GroupBox2` |
| `_salahia` | `TextBox` | - | - | RW/Enabled/Hidden | `_w_m_hala` |
| `_w_m_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label16` |
| `_etaha` | `ComboBox` | - | - [Items(11): Tahoma / salahia / Microsoft Sans Serif / Button12 / Label16 / حالة المعاملة] | RW/Enabled/Visible | `_Label38` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label5` |
| `_t_id0` | `TextBox` | - | - | RW/Enabled/Visible | `_Label6` |
| `_DTP2_h` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_reng2` |
| `_DTP1_h` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_DTP2_h` |
| `_date_to_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_Label22` |
| `_date_from_h` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_date_to_h` |
| `_reng2` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label24` |

### ج) الأزرار وقوائم الإجراءات (13 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | اعتماد الطلب | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | تعديل | Enabled / Visible | `_Button3` |
| `_Button3` | `Button` | جديد | Enabled / Visible | `_Button6` |
| `_Button6` | `Button` | طباعة البحث | Enabled / Visible | `_Panel1` |
| `_Button9` | `Button` | عرض المعاملات | Enabled / Visible | `_reng` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Label14` |
| `_RadioButton7` | `RadioButton` | أنا فقط | Enabled / Visible | `_GroupBox2` |
| `_RadioButton4` | `RadioButton` | القسم | Enabled / Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | الإدارة | Enabled / Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | الكل | Enabled / Visible | `_GroupBox2` |
| `_Button12` | `Button` | - | Enabled / Visible | `_etaha` |
| `_Button4` | `Button` | - | Enabled / Visible | `_project` |
| `_Button5` | `Button` | - | Enabled / Visible | `_t_id0` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 9 استعلاماً)
- `Select tamem.*, users.emplo_id, hikal.edara, hikal.kesm_name, hikal.emplo_name`
- `From hikal INNER Join users ON hikal.u_nom =users.emplo_id RIGHT OUTER Join`
- `SELECT * from tamem_sub where`
- `SELECT * from tamem_sub where id_ky_sub ='`
- `SELECT * FROM tamem WHERE oto='`
- `DELETE FROM tamem_sub WHERE id_ky_sub ='`
- `DELETE FROM notes WHERE tbl_kind='tamem' and id_ky ='`
- `DELETE FROM mail_out WHERE id_ky ='`

---

## SCR-023: البحث في إحالات معاملات السجل (`all_tamem_t`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-023` |
| **2. الاسم العربي / الإنجليزي** | البحث في إحالات معاملات السجل / Transaction Referrals Search (عنوان النافذة الأصلي: `البحث في إحالات معاملات السجل`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> all_tamem_t` |
| **5. الغرض الوظيفي (Purpose)** | البحث المتقدم في إحالات المعاملات حسب المرسِل والمستقبِل وحالة الرد ووجوب الرد |
| **6. نوع الشاشة (Screen Type)** | Search & List |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox2 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 41: _t_id_main، _oto_main، _id_ky_main، _RadioButton4 [القسم]، _RadioButton5 [الإدارة]، _RadioButton6 [الكل]، _RadioButton7 [أنا فقط]، _salahia، _e_DTP2، _e_date_to، _e_DTP1، _e_date_from، _e_reng، _from_edara0، _from_kesm_name0، _from_emplo_name0، _to_emplo_name0، _to_kesm_name0، _to_edara0، _wageb0، _tam0، _wageb00 |
| **9. أنواع الحقول (Field Types)** | TextBox، RadioButton، DateTimePicker، MaskedTextBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _wageb0[11 عناصر: Microsoft Sans Serif/Button20/Tahoma/Label28] &#124; _tam0[8 عناصر: wageb0/Microsoft Sans Serif/Button22/Tahoma] &#124; _etaha_s='أنا فقط' &#124; _ezhar_s='أنا فقط' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 24: _Button2: عرض التوجيه &#124; _Button3: جديد &#124; _Button6: طباعة نتيجة البحث &#124; _Button9: عرض البحث &#124; _Button10: إغلاق &#124; _RadioButton4: القسم &#124; _RadioButton5: الإدارة &#124; _RadioButton6: الكل &#124; _RadioButton7: أنا فقط &#124; _atoz &#124; _Button15 &#124; _Button16 &#124; _Button17 &#124; _Button18 &#124; _Button19 &#124; _Button20 &#124; _Button21 &#124; _Button22 &#124; _Button1: كشف تسليم &#124; _Button12 &#124; _Button7 &#124; _Button4: تأكيد استلام - ر... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)] |
| **15. الفلاتر (Filters)** | _RadioButton4 (القسم)، _RadioButton5 (الإدارة)، _RadioButton6 (الكل)، _RadioButton7 (أنا فقط)، _e_DTP2، _e_date_to، _e_DTP1، _e_date_from، _e_reng، _from_edara0، _from_kesm_name0، _from_emplo_name0 |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_sader_01_tas, all_tam_01_t, contorolform, g_mainform, Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), t_op_rd, tamem &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | 0.000000 &#124;&#124; تاريخ غير صالح |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (14): _t_id_main، _oto_main، _PictureBox5، _id_ky_main، _salahia، _atoz |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_7, prop); DLookup(hikal, u_nom=', '); DLookup(prop, ef_7a, prop); DLookup(prop, ef_7ap, prop); GlobalVariables2.copmpany_a_t; GlobalVariables2.copmpany_e_t; GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.eta_t; GlobalVariables2.ete_t; GlobalVariables2.u_level; GlobalVariables2.u_level2; GlobalVariables2.u_tam_01; Globa... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform &#124; تفتح: all_sader_01_tas, all_tam_01_t, contorolform, g_mainform, Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M), t_op_rd, tamem &#124; جداول DB: all_tamem_t، tamem، tamem_sub &#124; برامج خارجية/عمليات: Process.Start(https://www.youtube.com/watch?v=rIFG_C9145M) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (41 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_t_id_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_oto_main` |
| `_oto_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_PictureBox5` |
| `_id_ky_main` | `TextBox` | - | - | RW/Enabled/Hidden | `_coo1` |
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
| `_s_notes` | `TextBox` | - | - | RW/Enabled/Visible | `_Label11` |
| `_s_nyaba` | `TextBox` | - | - | RW/Enabled/Visible | `_Label9` |
| `_s_geha` | `TextBox` | - | - | RW/Enabled/Visible | `_Label10` |
| `_s_t_subject` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_s_title` | `TextBox` | - | - | RW/Enabled/Visible | `_Label14` |
| `_DTP2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_Label2` |
| `_date_to` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP2` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_date_to` |
| `_date_from` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_DTP1` |
| `_reng` | `ComboBox` | - | - | RW/Enabled/Visible | `_date_from` |
| `_w_m_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label16` |
| `_UserCreated` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label6` |
| `_oto_sub` | `TextBox` | - | - | RW/Enabled/Hidden | `_etaha` |
| `_etaha_s` | `TextBox` | - | أنا فقط | RW/Enabled/Hidden | `_project` |
| `_ezhar_s` | `TextBox` | - | أنا فقط | RW/Enabled/Hidden | `_etaha_s` |
| `_ezhar` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label5` |
| `_etaha` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label38` |
| `_project` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label7` |

### ج) الأزرار وقوائم الإجراءات (24 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button2` | `Button` | عرض التوجيه | Enabled / Visible | `_Button3` |
| `_Button3` | `Button` | جديد | Enabled / Visible | `_Button6` |
| `_Button6` | `Button` | طباعة نتيجة البحث | Enabled / Visible | `_Panel1` |
| `_Button9` | `Button` | عرض البحث | Enabled / Visible | `_Button10` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_t_id_main` |
| `_RadioButton4` | `RadioButton` | القسم | Enabled / Visible | `_GroupBox2` |
| `_RadioButton5` | `RadioButton` | الإدارة | Enabled / Visible | `_GroupBox2` |
| `_RadioButton6` | `RadioButton` | الكل | Enabled / Visible | `_GroupBox2` |
| `_RadioButton7` | `RadioButton` | أنا فقط | Enabled / Visible | `_GroupBox2` |
| `_atoz` | `Button` | - | Enabled / Hidden | `_e_reng` |
| `_Button15` | `Button` | - | Enabled / Visible | `_from_kesm_name0` |
| `_Button16` | `Button` | - | Enabled / Visible | `_from_emplo_name0` |
| `_Button17` | `Button` | - | Enabled / Visible | `_to_edara0` |
| `_Button18` | `Button` | - | Enabled / Visible | `_wageb0` |
| `_Button19` | `Button` | - | Enabled / Visible | `_to_emplo_name0` |
| `_Button20` | `Button` | - | Enabled / Visible | `_to_kesm_name0` |
| `_Button21` | `Button` | - | Enabled / Visible | `_tam0` |
| `_Button22` | `Button` | - | Enabled / Visible | `_wageb00` |
| `_Button1` | `Button` | كشف تسليم | Enabled / Hidden | `_reng` |
| `_Button12` | `Button` | - | Enabled / Visible | `_Button4` |
| `_Button7` | `Button` | - | Enabled / Visible | `_w_m_hala` |
| `_Button4` | `Button` | تأكيد استلام - رد -إعادة توجيه | Enabled / Hidden | `_oto_sub` |
| `_Button5` | `Button` | - | Enabled / Visible | `_Button8` |
| `_Button8` | `Button` | عرض البحث | Enabled / Hidden | `__SELF__` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 4 استعلاماً)
- `SELECT * FROM tamem WHERE oto='`
- `Select users.emplo_id, hikal.edara, hikal.kesm_name, hikal.emplo_name, tamem_sub.*, tamem.*`
- `From tamem_sub INNER Join`
- `Select * from all_tamem_t`

---

## SCR-024: توجيه المعاملة واختيار المرسل إليهم (`tawgih_tamem`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-024` |
| **2. الاسم العربي / الإنجليزي** | توجيه المعاملة واختيار المرسل إليهم / Transaction Referral Dispatch (عنوان النافذة الأصلي: `اختيار المرسل إليهم`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> tawgih_tamem` |
| **5. الغرض الوظيفي (Purpose)** | توجيه وإحالة المعاملة للأقسام/الموظفين وفق hikal_flow أو التوجيه الحر وإرفاق ملفات |
| **6. نوع الشاشة (Screen Type)** | Workflow Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: المرسل إليهم] &#124; _GroupControl2 [GroupControl: الهيكل الإداري] &#124; _GroupControl3 [GroupControl: طريقة التوجيه] &#124; _GroupBox1 [GroupBox: إرفاق مستند إضافي مع الإحالة] |
| **8. ملخص الحقول (Fields)** | الإجمالي 34: _comb1، _id_ky، _t_id، _DateTimePicker1، _b_date، _date_m_rd، _DatPic، _tanbeh [تنبيه المستخدم]، _date_b_rd، _khlal [0]، _wageb [واجب الرد عليه]، _egraa، _m_date، _msg، _folder_p_name، _folder_id، _txt_Descriptions، _txt_autoId، _filesave، _txt_FileName، _txt_exctenseions، _txt_FileNameUniques |
| **9. أنواع الحقول (Field Types)** | ComboBoxEdit، TextBox، DateTimePicker، MaskedTextBox، CheckBox، TextEdit، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | إلزامي: تحديد موظف/قسم واحد على الأقل من الشبكة لإرسال التوجيه وتحديد نوع التوجيه |
| **11. القيم الافتراضية (Default Values)** | _khlal='0' &#124; _per[13 عناصر: pencil_add.png/folder_downloads.png/undo-32x32.png/Tahoma] &#124; _par_oto_sub='0' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly)، _GridView2 (ReadOnly)، _txt_FileName (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _folder_w_s (ReadOnly)، _from_u_nom (ReadOnly)، _adddd (ReadOnly)، _par_oto_sub (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 11: _Btsave: إرســـــال &#124; _Btclose: إغلاق &#124; _SimpleButton1: إضافة الهيكل الإداري كاملا &#124; _Button1: استعراض من الكمبيوتر &#124; _Button2 &#124; _Button20 &#124; _Button3 &#124; _Button4 &#124; _SimpleButton2 &#124; _Button5: سحب بالماسح الضوئي &#124; _Button6: استدعاء من الأرشيف |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)، _ListView1 (ListView)، _giall (GridControl)، _GridView2 (GridView)، _listlogs (ListView)] &#124; الأعمدة (6): الموظف (emplo_name)، القسم (kesm_name)، الإدارة (edara)، القسم (kesm_name)، الإدارة (edara)، GridColumn1 (u_nom) &#124;&#124; أعمدة القائمة المستخرجة (IL): u_nom، الإدارة، القسم، الموظف، نوع التوجيه |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _comb1، _DateTimePicker1، _b_date، _date_m_rd، _DatPic، _tanbeh (تنبيه المستخدم)، _date_b_rd، _wageb (واجب الرد عليه)، _m_date، _from_u_nom، _ed_memo (إضافة نسخة من الملاحظات إلى ...)، _hala |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: arch_search, FaxColl, ins_folder, Process.Start(), sendsms, tamem_inbox, wared &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | إرسال لعدة جهات &#124;&#124; إسم المشروع حقل إجباري &#124;&#124; يجب اختيار الموظفين المحال إليهم &#124;&#124; تاريخ وجوب الرد غير صالح |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; تصفية التوجيه التلقائي عبر hikal_flow (بحسب القسم/الإدارة المرسِلة) &#124; قيد برمجي صلب: الزر _SimpleButton2 (توجيه حر لكل الأقسام) يظهر فقط للمستخدم المسمى 'هاني نواس' &#124; عناصر مخفية افتراضياً (20): _GridView1، _id_ky، _t_id، _msg، _folder_p_name، _folder_id |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and main_u_nom=', '); DLookup(' and main_u_nom=', u_nom, '); DLookup(' and u_name=', '); DLookup(hikal, u_nom=', '); DLookup(main_u_nom=', u_nom, '); DLookup(sub_sender, main_u_nom=', '); DLookup(tamem, id_ky=', '); DLookup(u_nom=', u_nom, '); GlobalVariables2.curnt_year; GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: tamem, tamem_inbox &#124; تفتح: arch_search, FaxColl, ins_folder, Process.Start(), sendsms, tamem_inbox, wared &#124; جداول DB: hikal، hikal_flow، notes، rodod، tamem، tamem_sub، Tb_Files &#124; برامج خارجية/عمليات: Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (34 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_comb1` | `ComboBoxEdit` | - | - | RW/Enabled/Visible | `_GroupControl3` |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl3` |
| `_t_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl3` |
| `_DateTimePicker1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_b_date` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_date_m_rd` | `MaskedTextBox` | - | - | RW/Disabled/Visible | `_GroupControl1` |
| `_DatPic` | `DateTimePicker` | - | - | RW/Disabled/Visible | `_GroupControl1` |
| `_tanbeh` | `CheckBox` | - | تنبيه المستخدم | RW/Disabled/Visible | `_GroupControl1` |
| `_date_b_rd` | `MaskedTextBox` | - | - | RW/Disabled/Visible | `_GroupControl1` |
| `_khlal` | `TextBox` | - | 0 | RW/Disabled/Visible | `_GroupControl1` |
| `_wageb` | `CheckBox` | - | واجب الرد عليه | RW/Enabled/Visible | `_GroupControl1` |
| `_egraa` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_m_date` | `MaskedTextBox` | - | - | RW/Disabled/Visible | `_GroupControl1` |
| `_msg` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_folder_p_name` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_folder_id` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_Descriptions` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_autoId` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_filesave` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_FileName` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupBox1` |
| `_txt_exctenseions` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_txt_FileNameUniques` | `TextEdit` | - | - | RO/Enabled/Hidden | `_Panel1` |
| `_folder_w_s` | `TextEdit` | - | - | RO/Enabled/Visible | `_GroupBox1` |
| `_cc` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_rd` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl3` |
| `_from_u_nom` | `MaskedTextBox` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_ed_memo` | `CheckBox` | - | إضافة نسخة من الملاحظات إلى ملاحظات الرسالة | RW/Enabled/Visible | `_GroupControl1` |
| `_hala` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_per` | `ComboBox` | - | - [Items(13): pencil_add.png / folder_downloads.png / undo-32x32.png / Tahoma / GroupControl1 ...] | RW/Enabled/Visible | `_GroupControl1` |
| `_sms` | `CheckBox` | - | تجهيز رسالة جوال | RW/Disabled/Visible | `_Panel1` |
| `_t_subject` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_er_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_Panel1` |
| `_adddd` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupBox1` |
| `_par_oto_sub` | `TextBox` | - | 0 | RO/Enabled/Visible | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (11 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Btsave` | `Button` | إرســـــال | Enabled / Visible | `_Panel1` |
| `_Btclose` | `Button` | إغلاق | Enabled / Visible | `_Panel1` |
| `_SimpleButton1` | `SimpleButton` | إضافة الهيكل الإداري كاملا | Enabled / Visible | `_GroupControl1` |
| `_Button1` | `Button` | استعراض من الكمبيوتر | Enabled / Visible | `_GroupBox1` |
| `_Button2` | `Button` | - | Enabled / Visible | `_GroupBox1` |
| `_Button20` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button3` | `Button` | - | Enabled / Visible | `_GroupBox1` |
| `_Button4` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton2` | `SimpleButton` | - | Enabled / Visible | `_GroupControl3` |
| `_Button5` | `Button` | سحب بالماسح الضوئي | Enabled / Hidden | `_GroupBox1` |
| `_Button6` | `Button` | استدعاء من الأرشيف | Enabled / Visible | `_GroupBox1` |

### د) أعمدة الشبكات المعرّفة في المصمم (6 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_colengaz` | `GridColumn` | الموظف | `emplo_name` | Visible / Default |
| `_coledara` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_colkesm_s` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_GridColumn2` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_GridColumn3` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_u_nomg` | `GridColumn` | GridColumn1 | `u_nom` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 12 استعلاماً)
- `SELECT u_nom, edara, kesm_name FROM hikal_flow where to_edara = '`
- `SELECT u_nom, edara, kesm_name FROM hikal_flow where to_edara= '`
- `INSERT INTO tamem_sub (id_ky_sub,t_id,b_date,m_date,t_time,from_u_nom,from_edara,from_kesm_name,from_emplo_name,to_u_nom,to_edara,to_kesm_name,to_emplo_name,t_open0,t_open,t_open_date,wageb,khlal,date_b_rd,date_m_rd,tanb...`
- `SELECT MAX(oto_sub) FROM tamem_sub`
- `INSERT INTO notes (nots,n_datetime,emplo_name,yr,tbl_kind,id_ky,h_date)values (@nots,@n_datetime,@emplo_name,@yr,@tbl_kind,@id_ky,@h_date)`
- `UPDATE tamem SET w_m_hala=@w_m_hala WHERE id_ky=@id_ky`
- `UPDATE tamem_sub SET tam='true' ,date_rd='`
- `INSERT INTO rodod (tbl_kind,oto_sub,rd_nom,date_rd,emplo_name,time_out)values (@tbl_kind,@oto_sub,@rd_nom,@date_rd,@emplo_name,@time_out)`

---

## SCR-025: بيانات الرد على الإحالة (`t_op_rd`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-025` |
| **2. الاسم العربي / الإنجليزي** | بيانات الرد على الإحالة / Referral Response Details (عنوان النافذة الأصلي: `بيانات الرد`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> t_op_rd` |
| **5. الغرض الوظيفي (Purpose)** | عرض تفاصيل الإحالة والاستلام والردود المرتبطة وتعديل حالة وجوب الرد |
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
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_rd_memo, all_rodod, all_tamem_t, tamem, tamem_inbox &#124; تفتح: all_rodod &#124; جداول DB: tamem_inbox، tamem_sub |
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
- `SELECT * from tamem_inbox where oto_sub ='`
- `UPDATE tamem_sub SET wageb=@wageb WHERE oto_sub=@oto_sub`

---

## SCR-026: تأكيد استلام المعاملة (`taked_t`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-026` |
| **2. الاسم العربي / الإنجليزي** | تأكيد استلام المعاملة / Receipt Confirmation (Tamem) (عنوان النافذة الأصلي: `تأكيد استلام المعاملة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem_inbox -> taked_t` |
| **5. الغرض الوظيفي (Purpose)** | تسجيل تاريخ الاستلام والتعليق وتحديث SureDone=1 وإضافة ملاحظة تلقائية |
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
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: tamem_inbox &#124; جداول DB: notes، tamem_sub |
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
- `UPDATE tamem_sub SET estlam=@estlam,talek=@talek,estlam_emplo_name=@estlam_emplo_name,SureDone=1 WHERE oto_sub=@oto_sub`
- `INSERT INTO notes (nots,n_datetime,emplo_name,yr,tbl_kind,id_ky,h_date)values (@nots,@n_datetime,@emplo_name,@yr,@tbl_kind,@id_ky,@h_date)`

---

## SCR-027: جميع الإحالات والملاحظات (`all_rd_memo`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-027` |
| **2. الاسم العربي / الإنجليزي** | جميع الإحالات والملاحظات / All Referrals & Notes View (عنوان النافذة الأصلي: `جميع الإحالات والملاحظات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem_inbox -> all_rd_memo` |
| **5. الغرض الوظيفي (Purpose)** | عرض التسلسل التاريخي الكامل لإحالات المعاملة وطباعة التوضيح |
| **6. نوع الشاشة (Screen Type)** | List Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: all_rd_memo) |
| **8. ملخص الحقول (Fields)** | الإجمالي 2: _id_ky، _tbl_kind |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button10: إغلاق &#124; _Button26: معاينة - &#124; _Button6: طباعة التوضيح |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_List2 (ListView)] |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_tam_01_t2, contorolform, t_op_rd |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _id_ky، _tbl_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.copmpany_a_t; GlobalVariables2.copmpany_e_t; GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.eta_t; GlobalVariables2.ete_t; GlobalVariables2.u_level2; GlobalVariables2.user_edara; GlobalVariables2.user_kesm; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: tamem_inbox &#124; تفتح: all_tam_01_t2, contorolform, t_op_rd &#124; جداول DB: tamem_inbox |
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
| `_Button26` | `Button` | معاينة - | Enabled / Visible | `_id_ky` |
| `_Button6` | `Button` | طباعة التوضيح | Enabled / Visible | `_Panel3` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `Select * From tamem_inbox where id_ky_sub ='`
- `Select * From tamem_inbox where (id_ky_sub ='`

---

## SCR-028: إضافة ملاحظة (`w_note`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-028` |
| **2. الاسم العربي / الإنجليزي** | إضافة ملاحظة / Add/Edit Note Dialog (عنوان النافذة الأصلي: `ملاحظة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> w_note` |
| **5. الغرض الوظيفي (Purpose)** | كتابة وحفظ الملاحظات النصية على المعاملة أو الوارد أو الصادر |
| **6. نوع الشاشة (Screen Type)** | Action Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: w_note) |
| **8. ملخص الحقول (Fields)** | الإجمالي 5: _id_ky، _n_datetime، _nots، _hala، _tbl_kind |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button4: إلغاء الأمر &#124; _Button1: حفظ &#124; _Button18 |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _id_ky، _hala، _tbl_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.emplo_name_in; GlobalVariables2.GeneralHjDate; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: sader, tamem, wared &#124; جداول DB: notes |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (5 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Hidden | `_Button1` |
| `_n_datetime` | `TextBox` | - | - | RW/Enabled/Visible | `_Label10` |
| `_nots` | `TextBox` | - | - | RW/Enabled/Visible | `_Label13` |
| `_hala` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala2` |
| `_tbl_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button4` | `Button` | إلغاء الأمر | Enabled / Visible | `_Panel2` |
| `_Button1` | `Button` | حفظ | Enabled / Visible | `_nots` |
| `_Button18` | `Button` | - | Enabled / Visible | `_hala` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `INSERT INTO notes (tbl_kind,id_ky,n_datetime,nots,emplo_name,h_date)values (@tbl_kind,@id_ky,@n_datetime,@nots,@emplo_name,@h_date)`
- `UPDATE notes SET tbl_kind=@tbl_kind,id_ky=@id_ky,n_datetime=@n_datetime,nots=@nots,emplo_name=@emplo_name WHERE n_oto=@n_oto`

---

## SCR-029: جميع الردود المباشرة على الرسالة (`all_rodod`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-029` |
| **2. الاسم العربي / الإنجليزي** | جميع الردود المباشرة على الرسالة / Direct Responses List (عنوان النافذة الأصلي: `جميع الردود المباشرة على هذه الرسالة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem_inbox -> all_rodod` |
| **5. الغرض الوظيفي (Purpose)** | استعراض كافة الردود المباشرة المرتبطة برقم إحالة محدد من جدول rodod |
| **6. نوع الشاشة (Screen Type)** | List Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: all_rodod) |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _oto_sub، _rd_nom0، _tbl_kind |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button4: إغلاق &#124; _open_out: معاينة |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)] |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: s_op_rd, t_op_rd, w_op_rd |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _oto_sub، _rd_nom0، _tbl_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: s_op_rd, sader_inbox, t_op_rd, t_op_rd_s, t_op_rd_w, tamem_inbox, w_op_rd, wared_inbox &#124; تفتح: s_op_rd, t_op_rd, w_op_rd &#124; جداول DB: rodod |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_oto_sub` | `TextBox` | - | - | RW/Enabled/Hidden | `_Label5` |
| `_rd_nom0` | `TextBox` | - | - | RW/Enabled/Hidden | `_tbl_kind` |
| `_tbl_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_ListView1` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button4` | `Button` | إغلاق | Enabled / Visible | `_Panel2` |
| `_open_out` | `Button` | معاينة | Enabled / Visible | `__SELF__` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT * from rodod where tbl_kind ='`

---

## SCR-030: تنبيه معاملات جديدة واردة (`tamem_noti`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-030` |
| **2. الاسم العربي / الإنجليزي** | تنبيه معاملات جديدة واردة / New Transactions Alert (عنوان النافذة الأصلي: `notify_timer1`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> tamem_noti` |
| **5. الغرض الوظيفي (Purpose)** | نافذة منبثقة تظهر عند وصول إحالة جديدة غير مقروءة في tamem_inbox |
| **6. نوع الشاشة (Screen Type)** | Notification Popup |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: tamem_noti) |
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
| `_Button1` | `Button` | - | Enabled / Visible | `__SELF__` |

---

## SCR-031: تجهيز المستندات للتوجيه (`FaxColl`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-031` |
| **2. الاسم العربي / الإنجليزي** | تجهيز المستندات للتوجيه / Document Routing Staging (عنوان النافذة الأصلي: `تجهيز المستندات للتوجيه`) |
| **3. الوحدة الوظيفية (Module)** | MOD-02: معاملات السجل العقاري والتعميم |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> FaxColl` |
| **5. الغرض الوظيفي (Purpose)** | تجهيز حزمة مستندات من الأرشيف أو البريد لإنشاء وارد/صادر/تعميم أو دمجها بالمعاملة النشطة |
| **6. نوع الشاشة (Screen Type)** | Staging Tool |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl2 [GroupControl] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: إنساء وارد لهذه المستندات] &#124; _إنشاءصادرلهذهالمستنداتToolStripMenuItem [ToolStripMenuItem: إنشاء صادر لهذه المستندات] &#124; _إرسالهذهالمستنداتبريدإلكترونيToolStripMenuItem [ToolStripMenuItem: إرسال هذه المستندات بريد إلكتروني] &#124; _دمجمعالرسالهالنشطهToolStripMenuItem [ToolStripMenuItem: دمج مع الرساله النشطه] |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _ListB1، _ad_img_kind، _ListB2 |
| **9. أنواع الحقول (Field Types)** | ListBoxControl، TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 17: _ToolStripMenuItem1: إنساء وارد لهذه المستندات &#124; _إنشاءصادرلهذهالمستنداتToolStripMenuItem: إنشاء صادر لهذه المستندات &#124; _sampleDropDownButton: اختر اطريقة التوجيه للمستندات للأقس... &#124; _BarButtonItem6: إنشاء وارد لهذه الصادر &#124; _barButtonItem1: Copy &#124; _barButtonItem2: Paste &#124; _barButtonItem3: Delete &#124; _barButtonItem4: Open &#124; _barButtonItem5: Save &#124; _BarButtonItem7: إنشاء وارد لهذه المستندات &#124; _BarButtonItem8: إنشاء صادر لهذه المستندات &... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView2 (GridView)] |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: arch_search, g_mainform, new_sader, new_wared, tamem |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _ad_img_kind، _ListB2 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_7, prop); DLookup(prop, ef_7a, prop); DLookup(prop, ef_7ap, prop); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u_level; GlobalVariables2.u_sader_add; GlobalVariables2.u_tam_02; GlobalVariables2.u_wared_add; GlobalVariables2.user_edara; GlobalVariables2.user_kesm |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: arch_search, new_sader, new_wared, sader, tamem, tawgih_sader, tawgih_tamem, tawgih_wared, wared &#124; تفتح: arch_search, g_mainform, new_sader, new_wared, tamem |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_ListB1` | `ListBoxControl` | - | - | RW/Enabled/Visible | `_GroupControl2` |
| `_ad_img_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_ListB2` |
| `_ListB2` | `ListBoxControl` | - | - | RW/Enabled/Hidden | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (17 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | إنساء وارد لهذه المستندات | Enabled / Visible | `_ContextMenuStrip1` |
| `_إنشاءصادرلهذهالمستنداتToolStripMenuItem` | `ToolStripMenuItem` | إنشاء صادر لهذه المستندات | Enabled / Visible | `_ContextMenuStrip1` |
| `_sampleDropDownButton` | `DropDownButton` | اختر اطريقة التوجيه للمستندات للأقسام الرئيسية | Enabled / Visible | `_GroupControl2` |
| `_BarButtonItem6` | `BarButtonItem` | إنشاء وارد لهذه الصادر | Enabled / Visible | `-` |
| `_barButtonItem1` | `BarButtonItem` | Copy | Enabled / Visible | `-` |
| `_barButtonItem2` | `BarButtonItem` | Paste | Enabled / Visible | `-` |
| `_barButtonItem3` | `BarButtonItem` | Delete | Enabled / Visible | `-` |
| `_barButtonItem4` | `BarButtonItem` | Open | Enabled / Visible | `-` |
| `_barButtonItem5` | `BarButtonItem` | Save | Enabled / Visible | `-` |
| `_BarButtonItem7` | `BarButtonItem` | إنشاء وارد لهذه المستندات | Enabled / Visible | `-` |
| `_BarButtonItem8` | `BarButtonItem` | إنشاء صادر لهذه المستندات | Enabled / Visible | `-` |
| `_إرسالهذهالمستنداتبريدإلكترونيToolStripMenuItem` | `ToolStripMenuItem` | إرسال هذه المستندات بريد إلكتروني | Enabled / Visible | `_ContextMenuStrip1` |
| `_BarButtonItem9` | `BarButtonItem` | أرسال بريد إلكتروني | Enabled / Visible | `-` |
| `_BarButtonItem10` | `BarButtonItem` | أرسال في رسالة داخلية | Enabled / Visible | `-` |
| `_Button12` | `Button` | - | Enabled / Visible | `_ad_img_kind` |
| `_دمجمعالرسالهالنشطهToolStripMenuItem` | `ToolStripMenuItem` | دمج مع الرساله النشطه | Enabled / Visible | `_ContextMenuStrip1` |
| `_BarButtonItem11` | `BarButtonItem` | دمج في الرساله النشطه | Enabled / Visible | `-` |

---

