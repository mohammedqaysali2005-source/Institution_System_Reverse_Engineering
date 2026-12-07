# مواصفات شاشات الوحدة MOD-06: الإدارة والتهيئة والبيانات المرجعية

**المرحلة:** PH-02 | **عدد الشاشات في هذا المستند:** 18 | **العودة للفهرس:** [00_INDEX.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Specifications/00_INDEX.md)

## جدول المحتويات السريع
- **SCR-080** — `props`: إعدادات البرنامج (11 تبويباً) (Settings Hub)
- **SCR-081** — `userscontrol`: إدارة المستخدمين والصلاحيات (Admin Form)
- **SCR-082** — `users_2`: خيارات المستخدم (Settings Dialog)
- **SCR-083** — `user_edit`: تعديل بيانات مستخدم (كلمة المرور) (Action Dialog)
- **SCR-084** — `add_u_sender`: تخصيص المرسلين المسموح لهم (Admin Dialog)
- **SCR-085** — `add_u_folder`: صلاحيات مجلدات الأرشيف (Admin Dialog)
- **SCR-086** — `edarat`: تكويد الإدارات (Lookup CRUD)
- **SCR-087** — `aksam`: تكويد الأقسام (Lookup CRUD)
- **SCR-088** — `koko`: الأقسام (نسخة مكررة معطوبة) (Lookup CRUD)
- **SCR-089** — `emplo`: تكويد الهيكل الإداري والموظفين (Lookup CRUD)
- **SCR-090** — `haikal_in`: استعراض الهيكل الإداري (Picker Dialog)
- **SCR-091** — `gehat`: الجهات الخارجية (Lookup CRUD)
- **SCR-092** — `geha_in`: اختيار الجهة (Picker Dialog)
- **SCR-093** — `halat`: حالات المعاملات (Lookup CRUD)
- **SCR-094** — `malafat`: ملفات الحفظ المكتبية (Lookup CRUD)
- **SCR-095** — `mashroo`: المشاريع والخدمات (Lookup CRUD)
- **SCR-096** — `mash_in`: قائمة المشاريع (Picker Dialog)
- **SCR-097** — `momlah`: أنواع المعاملات (Lookup CRUD)

---

## SCR-080: إعدادات البرنامج (11 تبويباً) (`props`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-080` |
| **2. الاسم العربي / الإنجليزي** | إعدادات البرنامج (11 تبويباً) / System Settings (عنوان النافذة الأصلي: `إعدادات البرنامج`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props` |
| **5. الغرض الوظيفي (Purpose)** | إدارة كافة إعدادات المؤسسة، التقويم، الترقيم، الأرشفة، SMS، البريد، شجرة المجلدات، والوصول للقوائم المرجعية |
| **6. نوع الشاشة (Screen Type)** | Settings Hub |
| **7. أقسام التخطيط (Layout Sections)** | _NavPane1 [NavigationPane: الموظفين والهيكل الإداري] &#124; _Nav2 [NavigationPage: الموظفين والهيكل الإداري] &#124; _Nav4 [NavigationPage: أنواع المعاملات والحالات] &#124; _Nav5 [NavigationPage: المشاريع وملفات الحفظ المكتبية] &#124; _Nav6 [NavigationPage: مجلدات الحفظ الإلكترونية] &#124; _Nav3 [NavigationPage: الجهات التي يرد منها ويصدر إليها] &#124; _Nav10 [NavigationPage: إعدادت التقويم ، أخرى] &#124; _Nav7 [NavigationPage: إعدا... |
| **8. ملخص الحقول (Fields)** | الإجمالي 87: _a2، _a3، _a4، _a1، _mobile_pass، _mobile_name، _mobile_sender، _send_4 [تجهيز رسالة جوال في الصادر المسلم -...]، _send_2 [تجهيز رسالة جوال في الوارد المسلم -...]، _nombers، _date_kind، _s_khas، _w_khas، _a_k، _a_e، _send_3 [تجهيز رسالة جوال للجهة الصادر إليها...]، _send_1 [تجهيز رسالة جوال للجهة الوارد منها ...]، _email_3 [تجهيز رسالة بريد للجهة الصادر إليها...]، _email_1 [تجهيز رسالة بريد للجهة الموردة للمع...]، _email_4 [تجهيز رسالة ... |
| **9. أنواع الحقول (Field Types)** | TextBox، CheckBox، ComboBox، DateEdit، DataGridViewTextBoxColumn، TextEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | تحديد مسارات حفظ المرفقات وتقارير الإخراج وإعدادات الخادم |
| **11. القيم الافتراضية (Default Values)** | _nombers[11 عناصر: Tahoma/GroupBox3/التقويم/use_server_date] &#124; _date_kind[6 عناصر: nombers/Tahoma/Label25/شكل الأرقام] &#124; _arch_path3='ddd.' &#124; _arch_path2='ddd.' &#124; _arch_path1='ddd.' &#124; _arch_kind[10 عناصر: ....../Tahoma/arch_path2/ddd.] &#124; _bak='ddd.' &#124; _copmpany_e='0' &#124; _ete='0' &#124; _arch_path_g='ddd.' &#124; _acc_path='ddd.' &#124; _arch_path4='ddd.' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _DataGridView1 (RO+Disabled)، _nomg (ReadOnly)، _p_idg (ReadOnly)، _idg (ReadOnly)، _w_sg (ReadOnly)، _p_id (ReadOnly)، _id (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 60: _Button1: إغلاق &#124; _Button10: حذف &#124; _Button9: تعديل &#124; _Button8: جديد &#124; _Button11: جديد &#124; _Button12: تعديل &#124; _Button13: حذف &#124; _Button4: جديد &#124; _Button5: تعديل &#124; _Button6: حذف &#124; _Button7: حذف &#124; _Button3: تعديل &#124; _Button2: جديد &#124; _LinkLabel1: https://www.mobily.ws/ar/ &#124; _Button29: حذف &#124; _Button30: تعديل &#124; _Button31: جديد &#124; _Button26: حذف &#124; _Button27: تعديل &#124; _Button28: جديد &#124; _Button23: .... |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_emplo_list (ListView)، _momlah_list (ListView)، _malfat_list (ListView)، _gehat_list (ListView)، _aksam_list (ListView)، _edarat_list (ListView)، _DataGridView1 (DataGridView)، _TreeList1 (TreeList)، _users_list (ListView)، _TreeView1 (TreeView)، _hala_list (ListView)، _mash_list (ListView)] &#124; الأعمدة (5): nom، _p_idg، رقم المجلد، اسم المجلد، دليل المجلدات (w_s) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _send_4 (تجهيز رسالة جوال في الصادر ا...)، _send_2 (تجهيز رسالة جوال في الوارد ا...)، _nombers، _date_kind، _send_3 (تجهيز رسالة جوال للجهة الصاد...)، _send_1 (تجهيز رسالة جوال للجهة الوار...)، _email_3 (تجهيز رسالة بريد للجهة الصاد...)، _email_1 (تجهيز رسالة بريد للجهة المور...)، _email_4 (تجهيز رسالة بريد في الصادر ا... |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _Nav2: الموظفين والهيكل الإداري &#124; _Nav4: أنواع المعاملات والحالات &#124; _Nav5: المشاريع وملفات الحفظ المكتبية &#124; _Nav6: مجلدات الحفظ الإلكترونية &#124; _Nav3: الجهات التي يرد منها ويصدر إليها &#124; _Nav10: إعدادت التقويم ، أخرى &#124; _Nav7: إعدادات رسائل الجوال &#124; _Nav8: إعدادت البريد الإلكتروني &#124; _Nav9: إعدادات الأرشفة الإلكترونية &#124; _Nav1: الجهة التي تستخد... |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_folder, add_u_sender, aksam, barcode, edarat, emplo, gehat, halat, ins_folder, malafat, mashroo, momlah, msgbox_3, Process.Start(https://www.mobily.ws/ar/), sms_temp, userscontrol &#124; حوارات تنبيه/تأكيد (6 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | ID &#124;&#124; لا يمكن ترك اسم المجلد فارغ &#124;&#124; لا يمكن ان يكون رقم المجلد 0 &#124;&#124; لا يمكن ان يكون رقم المجلد حاول الحفظ مره أخرى &#124;&#124; تم الحفظ بنجاح.. &#124;&#124; تم التحديث بنجاح.. |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; شجرة صلاحيات TreeList1 + إعدادات البريد/التقويم/النزول الميداني &#124; نصوص افتراضية ناقصة مثل 'ddd.' &#124; عناصر مخفية افتراضياً (15): _a2، _a3، _a4، _a1، _a_k، _a_e |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(users, emplo_name=', '); DLookup(w_s_kind, id=', '); DLookup(w_s_kind, p_id=', '); GlobalVariables2.c_Branch_Id; GlobalVariables2.emplo_id; GlobalVariables2.SQLstr_bar_n; GlobalVariables2.SQLstr_props; GlobalVariables2.u_a01; GlobalVariables2.u_b01; GlobalVariables2.u_b02; GlobalVariables2.u_b03; GlobalVariables2.u_b04; GlobalVariables2.u_barcode; Gl... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: add_u_folder, aksam, contorolform, edarat, emplo, g_mainform, gehat, halat, malafat, mashroo, momlah, userscontrol &#124; تفتح: add_u_folder, add_u_sender, aksam, barcode, edarat, emplo, gehat, halat, ins_folder, malafat, mashroo, momlah, msgbox_3, Process.Start(https://www.mobily.ws/ar/), sms_temp, userscontrol &#124; جداول DB: aksam، edarat، gehat، halat، hikal، kinds_frist_r، kinds_units، malfat، mashro، momlah، prop، Tb_Files، users... |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (87 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_a2` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav2` |
| `_a3` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav4` |
| `_a4` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav5` |
| `_a1` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav3` |
| `_mobile_pass` | `TextBox` | - | (كلمة مرور - فارغ) | RW/Enabled/Visible | `_GroupBox1` |
| `_mobile_name` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox1` |
| `_mobile_sender` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox1` |
| `_send_4` | `CheckBox` | - | تجهيز رسالة جوال في الصادر المسلم - المحول | RW/Enabled/Visible | `_GroupBox2` |
| `_send_2` | `CheckBox` | - | تجهيز رسالة جوال في الوارد المسلم - المحول | RW/Enabled/Visible | `_GroupBox2` |
| `_nombers` | `ComboBox` | - | - [Items(11): Tahoma / GroupBox3 / التقويم / use_server_date / استخدام تاريخ السيرفر / Label39] | RW/Enabled/Visible | `_GroupBox3` |
| `_date_kind` | `ComboBox` | - | - [Items(6): nombers / Tahoma / Label25 / شكل الأرقام / ميلادي / هجري] | RW/Enabled/Visible | `_GroupBox3` |
| `_s_khas` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox6` |
| `_w_khas` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox6` |
| `_a_k` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav2` |
| `_a_e` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav2` |
| `_send_3` | `CheckBox` | - | تجهيز رسالة جوال للجهة الصادر إليها المعاملة | RW/Enabled/Visible | `_GroupBox2` |
| `_send_1` | `CheckBox` | - | تجهيز رسالة جوال للجهة الوارد منها المعاملة | RW/Enabled/Visible | `_GroupBox2` |
| `_email_3` | `CheckBox` | - | تجهيز رسالة بريد للجهة الصادر إليها المعاملة | RW/Enabled/Visible | `_GroupBox7` |
| `_email_1` | `CheckBox` | - | تجهيز رسالة بريد للجهة الموردة للمعاملة | RW/Enabled/Visible | `_GroupBox7` |
| `_email_4` | `CheckBox` | - | تجهيز رسالة بريد في الصادر المسلم - المحول | RW/Enabled/Visible | `_GroupBox7` |
| `_email_2` | `CheckBox` | - | تجهيز رسالة بريد في الوارد المسلم - المحول | RW/Enabled/Visible | `_GroupBox7` |
| `_tar_nom_3` | `CheckBox` | - | إغلاق التعديل على الترقيم | RW/Enabled/Visible | `_GroupBox5` |
| `_tar_nom_2` | `CheckBox` | - | ترقيم الوارد متصل مع الصادر | RW/Enabled/Visible | `_GroupBox5` |
| `_tar_nom_1` | `CheckBox` | - | ترقيم منفصل لأنواع المعاملات ( عام - سري - خاص ) | RW/Enabled/Visible | `_GroupBox5` |
| `_arch_path_all` | `CheckBox` | - | مسار واحد لجميع الأنواع | RW/Enabled/Visible | `_GroupBox4` |
| `_arch_path3` | `TextBox` | - | ddd. | RW/Enabled/Visible | `_GroupBox4` |
| `_arch_path2` | `TextBox` | - | ddd. | RW/Enabled/Visible | `_GroupBox4` |
| `_arch_path1` | `TextBox` | - | ddd. | RW/Enabled/Visible | `_GroupBox4` |
| `_arch_kind` | `ComboBox` | - | - [Items(10): ...... / Tahoma / arch_path2 / ddd. / Label23 / مسار تخزين المستندات - العام] | RW/Enabled/Visible | `_GroupBox4` |
| `_DateEdit1` | `DateEdit` | - | - | RW/Enabled/Hidden | `_GroupBox5` |
| `_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupBox5` |
| `_bak` | `TextBox` | - | ddd. | RW/Enabled/Visible | `_GroupBox8` |
| `_taz` | `TextBox` | - | - | RW/Enabled/Visible | `_Nav1` |
| `_copmpany_e` | `TextBox` | - | 0 | RW/Enabled/Visible | `_Nav1` |
| `_v_hed_2` | `CheckBox` | - | التقارير | RW/Enabled/Visible | `_Nav1` |
| `_v_hed_1` | `CheckBox` | - | الخطابات المنشأة من البرنامج | RW/Enabled/Visible | `_Nav1` |
| `_ete` | `TextBox` | - | 0 | RW/Enabled/Visible | `_Nav1` |
| `_copmpany_a` | `TextBox` | - | - | RW/Enabled/Visible | `_Nav1` |
| `_eta` | `TextBox` | - | - | RW/Enabled/Visible | `_Nav1` |
| `_logo` | `TextBox` | - | - | RW/Enabled/Visible | `_Nav1` |
| `_nomg` | `DataGridViewTextBoxColumn` | - | - | RO/Enabled/Hidden | `_DataGridView1` |
| `_p_idg` | `DataGridViewTextBoxColumn` | - | - | RO/Enabled/Hidden | `_DataGridView1` |
| `_idg` | `DataGridViewTextBoxColumn` | - | - | RO/Enabled/Visible | `_DataGridView1` |
| `_w_sg` | `DataGridViewTextBoxColumn` | - | - | RO/Enabled/Visible | `_DataGridView1` |
| `_p_id` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupBox12` |
| `_id` | `TextBox` | - | - | RO/Enabled/Visible | `_GroupControl1` |
| `_w_s` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Nav6` |
| `_arch_path_g` | `TextBox` | - | ddd. | RW/Enabled/Visible | `_GroupBox4` |
| `_damg` | `CheckBox` | - | دمج المستندات من جميع الأنواع عند العرض حسب الصلاح... | RW/Enabled/Visible | `_GroupBox4` |
| `_a33` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav11` |
| `_bak_ok` | `CheckBox` | - | نسخة احتياطية عند الإغلاق | RW/Enabled/Visible | `_GroupBox8` |
| `_share_on` | `CheckBox` | - | لا تتحكم في إعدادات الجهاز | RW/Enabled/Visible | `_GroupBox3` |
| `_acc_path` | `TextBox` | - | ddd. | RW/Enabled/Visible | `_GroupBox9` |
| `_arch_path4` | `TextBox` | - | ddd. | RW/Enabled/Visible | `_GroupBox4` |
| `_send_5` | `CheckBox` | - | تجهيز رسالة جوال لمعاملات السجل | RW/Enabled/Visible | `_GroupBox2` |
| `_email_5` | `CheckBox` | - | تجهيز رسالة بريد لمعاملات السجل | RW/Enabled/Visible | `_GroupBox7` |
| `_tar_nom_tak` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupBox5` |
| `_ef_1` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_7a` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_7` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_6a` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_6` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_5a` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_5` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_4a` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_4` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_3a` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_3` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_2a` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_2` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_1a` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_7ap` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_6ap` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_5ap` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_4ap` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_3ap` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_2ap` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_ef_1ap` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox10` |
| `_eh_ros` | `CheckBox` | - | إحالة المعاملات لرؤساء الأقسام فقط | RW/Enabled/Visible | `_GroupBox11` |
| `_a3_hala` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav4` |
| `_mash_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_Nav5` |
| `_project` | `CheckBox` | - | نوع الملف إجباري في المعاملات | RW/Enabled/Visible | `_GroupBox11` |
| `_sr_user` | `TextBox` | - | - | RW/Enabled/Visible | `_Nav11` |
| `_use_server_date` | `CheckBox` | - | استخدام تاريخ السيرفر | RW/Enabled/Visible | `_GroupBox3` |
| `_tar_kesm` | `CheckBox` | - | ترقيم منفصل للأقسام | RW/Enabled/Visible | `_GroupBox5` |
| `_faw` | `CheckBox` | - | إظهار الأشيف الخاص | RW/Enabled/Visible | `_GroupBox11` |

### ج) الأزرار وقوائم الإجراءات (60 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Panel2` |
| `_Button10` | `Button` | حذف | Enabled / Visible | `_Nav2` |
| `_Button9` | `Button` | تعديل | Enabled / Visible | `_Nav2` |
| `_Button8` | `Button` | جديد | Enabled / Visible | `_Nav2` |
| `_Button11` | `Button` | جديد | Enabled / Visible | `_Nav4` |
| `_Button12` | `Button` | تعديل | Enabled / Visible | `_Nav4` |
| `_Button13` | `Button` | حذف | Enabled / Visible | `_Nav4` |
| `_Button4` | `Button` | جديد | Enabled / Visible | `_Nav5` |
| `_Button5` | `Button` | تعديل | Enabled / Visible | `_Nav5` |
| `_Button6` | `Button` | حذف | Enabled / Visible | `_Nav5` |
| `_Button7` | `Button` | حذف | Enabled / Visible | `_Nav3` |
| `_Button3` | `Button` | تعديل | Enabled / Visible | `_Nav3` |
| `_Button2` | `Button` | جديد | Enabled / Visible | `_Nav3` |
| `_LinkLabel1` | `LinkLabel` | https://www.mobily.ws/ar/ | Enabled / Visible | `_GroupBox1` |
| `_Button29` | `Button` | حذف | Enabled / Visible | `_Nav2` |
| `_Button30` | `Button` | تعديل | Enabled / Visible | `_Nav2` |
| `_Button31` | `Button` | جديد | Enabled / Visible | `_Nav2` |
| `_Button26` | `Button` | حذف | Enabled / Visible | `_Nav2` |
| `_Button27` | `Button` | تعديل | Enabled / Visible | `_Nav2` |
| `_Button28` | `Button` | جديد | Enabled / Visible | `_Nav2` |
| `_Button23` | `Button` | ...... | Enabled / Visible | `_GroupBox4` |
| `_Button18` | `Button` | ...... | Enabled / Visible | `_GroupBox4` |
| `_Button19` | `Button` | ...... | Enabled / Visible | `_GroupBox4` |
| `_Button20` | `Button` | حفظ وإغلاق | Enabled / Visible | `_Panel2` |
| `_Button21` | `Button` | ...... | Enabled / Visible | `_GroupBox8` |
| `_Button22` | `Button` | - | Enabled / Visible | `_Nav1` |
| `_Button24` | `Button` | - | Enabled / Visible | `_Nav1` |
| `_SimpleButton4` | `SimpleButton` | تخصيص مستخدمين لهذا المجلد | Enabled / Visible | `_GroupBox12` |
| `_Button14` | `Button` | ...... | Enabled / Visible | `_GroupBox4` |
| `_toolStripMenuItem0` | `ToolStripMenuItem` | إضافة مجلد رئيسي | Enabled / Visible | `_ContextMenuStrip2` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | إضافة مجلد فرعي | Enabled / Visible | `_ContextMenuStrip2` |
| `_Button15` | `Button` | حفظ | Enabled / Visible | `_GroupControl1` |
| `_Button17` | `Button` | جديد | Enabled / Visible | `_Nav11` |
| `_Button25` | `Button` | تعديل | Enabled / Visible | `_Nav11` |
| `_Button32` | `Button` | حذف | Enabled / Visible | `_Nav11` |
| `_Button16` | `Button` | حذف | Enabled / Visible | `_GroupControl1` |
| `_Button36` | `Button` | ...... | Enabled / Visible | `_GroupBox9` |
| `_Button33` | `Button` | ...... | Enabled / Visible | `_GroupBox4` |
| `_اختيارالمجلدToolStripMenuItem` | `ToolStripMenuItem` | اختيار المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_Button34` | `Button` | قوالب الرسائل | Enabled / Visible | `_GroupBox1` |
| `_Button35` | `Button` | تصميم ملصقات الباركود | Enabled / Visible | `_Panel2` |
| `_Button37` | `Button` | - | Enabled / Visible | `_GroupBox10` |
| `_Button43` | `Button` | - | Enabled / Visible | `_GroupBox10` |
| `_Button40` | `Button` | - | Enabled / Visible | `_GroupBox10` |
| `_Button41` | `Button` | - | Enabled / Visible | `_GroupBox10` |
| `_Button42` | `Button` | - | Enabled / Visible | `_GroupBox10` |
| `_Button39` | `Button` | - | Enabled / Visible | `_GroupBox10` |
| `_Button38` | `Button` | - | Enabled / Visible | `_GroupBox10` |
| `_Button44` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button45` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button46` | `Button` | تخصيص | Enabled / Visible | `_Nav2` |
| `_Button47` | `Button` | جديد | Enabled / Visible | `_Nav4` |
| `_Button48` | `Button` | تعديل | Enabled / Visible | `_Nav4` |
| `_Button49` | `Button` | حذف | Enabled / Visible | `_Nav4` |
| `_Button50` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button51` | `Button` | جديد | Enabled / Visible | `_Nav5` |
| `_Button52` | `Button` | تعديل | Enabled / Visible | `_Nav5` |
| `_Button53` | `Button` | حذف | Enabled / Visible | `_Nav5` |
| `_Button54` | `Button` | - | Enabled / Visible | `_Nav11` |
| `_Button55` | `Button` | بحث | Enabled / Visible | `_Nav11` |

### د) أعمدة الشبكات المعرّفة في المصمم (5 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_nomg` | `DataGridViewTextBoxColumn` | nom | `-` | Hidden / RO |
| `_p_idg` | `DataGridViewTextBoxColumn` | Column1 | `-` | Hidden / RO |
| `_idg` | `DataGridViewTextBoxColumn` | رقم المجلد | `-` | Visible / RO |
| `_w_sg` | `DataGridViewTextBoxColumn` | اسم المجلد | `-` | Visible / RO |
| `_TreeListColumn1` | `TreeListColumn` | دليل المجلدات | `w_s` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 39 استعلاماً)
- `SELECT * from hikal where k_oto='`
- `SELECT * from halat where oto='`
- `DELETE FROM halat WHERE oto='`
- `SELECT * from mashro where msh_oto='`
- `DELETE FROM mashro WHERE msh_oto='`
- `SELECT * from aksam where k_oto='`
- `DELETE FROM edarat WHERE e_oto='`
- `DELETE FROM aksam WHERE k_oto='`

---

## SCR-081: إدارة المستخدمين والصلاحيات (`userscontrol`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-081` |
| **2. الاسم العربي / الإنجليزي** | إدارة المستخدمين والصلاحيات / Users & Permissions Matrix (عنوان النافذة الأصلي: `صلاحيات المستخدمين`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> userscontrol` |
| **5. الغرض الوظيفي (Purpose)** | إدارة حسابات users و116 صلاحية عبر 8 تبويبات وتخصيص السنوات وعرض سجل الدخول |
| **6. نوع الشاشة (Screen Type)** | Admin Form |
| **7. أقسام التخطيط (Layout Sections)** | _TabPage1 [TabPage: إعدادات البرنامج الأساسية] &#124; _TabPage2 [TabPage: الأرشفة المستقلة والخاصة] &#124; _TabPage3 [TabPage: مراقبة البريد الوارد] &#124; _TabPage4 [TabPage] &#124; _TabPage5 [TabPage: معاملات السجل] &#124; _TabPage6 [TabPage: سجل الوارد] &#124; _TabPage7 [TabPage: سجل الصادر] &#124; _TabPage8 [TabPage: سجل الدخول] |
| **8. ملخص الحقول (Fields)** | الإجمالي 138: _stop1 [إيقاف المستخدم]، _a3، _U_username، _U_pasward، _oto، _hala [new]، _u_mobile [966]، _u_email [@]، _arch_02 [تفعيل]، _arch_01 [تفعيل]، _u_level2، _arch_03 [تفعيل]، _arch_05 [تفعيل]، _arch_04 [تفعيل]، _emplo_name، _emplo_edara، _emplo_kesm، _emplo_id، _mail_04 [تفعيل]، _mail_03 [تفعيل]، _mail_02 [تفعيل]، _mail_01 [تفعيل] |
| **9. أنواع الحقول (Field Types)** | CheckBox، TextBox، ComboBox، DataGridViewTextBoxColumn |
| **10. الإلزامية والاختيارية (Required/Optional)** | بيانات الموظف (الاسم، اسم المستخدم، كلمة المرور، القسم، الإدارة) عند الإضافة/التعديل |
| **11. القيم الافتراضية (Default Values)** | _hala='new' &#124; _u_mobile='966' &#124; _u_email='@' &#124; _u_level[11 عناصر: emplo_edara/Tahoma/Label46/القسم] &#124; _hr='0' &#124; _yr='0' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _DataGridView1 (ReadOnly)، _otog (ReadOnly)، _U_usernameg (ReadOnly)، _yrg (ReadOnly)، _hrg (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 7: _Button2: حفظ &#124; _Button1: إغلاق &#124; _Button11: إضافة &#124; _Button13: حذف &#124; _Button4: نسخ من المستخدم &#124; _Button16: عرض &#124; _Button3: نسخ الصلاحيات من المستخدم |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_DataGridView1 (DataGridView)، _logs (ListView)] &#124; الأعمدة (4): oto، U_username، السنة، الحركة &#124;&#124; أعمدة القائمة المستخرجة (IL): اسم الجهاز، وقت الدخول |
| **15. الفلاتر (Filters)** | _stop1 (إيقاف المستخدم)، _arch_02 (تفعيل)، _arch_01 (تفعيل)، _u_level2، _arch_03 (تفعيل)، _arch_05 (تفعيل)، _arch_04 (تفعيل)، _emplo_name، _mail_04 (تفعيل)، _mail_03 (تفعيل)، _mail_02 (تفعيل)، _mail_01 (تفعيل) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _TabPage1: إعدادات البرنامج الأساسية &#124; _TabPage2: الأرشفة المستقلة والخاصة &#124; _TabPage3: مراقبة البريد الوارد &#124; _TabPage4 &#124; _TabPage5: معاملات السجل &#124; _TabPage6: سجل الوارد &#124; _TabPage7: سجل الصادر &#124; _TabPage8: سجل الدخول |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: msgbox_3, props &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | لا يمكن ترك اسم المجلد فارغ &#124;&#124; هذه الصلاحية موجوده من قبل &#124;&#124; يجب كتابة اسم المستخدم وكلمة المرور ومستوى الصلاحية وصلاحية الإطلاع |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; إدارة 116 عمود صلاحية عبر تبويبات (التعاميم/السجل، الوارد، الصادر، الأرشفة، أخرى) + رقم جوال افتراضي سعودي '966' + عرض أجهزة الدخول المتزامن &#124; عناصر مخفية افتراضياً (6): _a3، _oto، _hala، _otog، _U_usernameg، _new_op2 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and U_username=', '); DLookup(hikal, emplo_name=', '); DLookup(users, U_username=', '); GlobalVariables2.SQLstr_users; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props, users_2 &#124; تفتح: msgbox_3, props &#124; جداول DB: logs، user_year_h، users |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (138 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_stop1` | `CheckBox` | - | إيقاف المستخدم | RW/Enabled/Visible | `_Panel1` |
| `_a3` | `TextBox` | - | - | RW/Enabled/Hidden | `_U_username` |
| `_U_username` | `TextBox` | - | - | RW/Enabled/Visible | `_Label21` |
| `_U_pasward` | `TextBox` | - | (كلمة مرور - فارغ) | RW/Enabled/Visible | `_Label2` |
| `_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_Button1` |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `_u_email` |
| `_u_mobile` | `TextBox` | - | 966 | RW/Enabled/Visible | `_Label3` |
| `_u_email` | `TextBox` | - | @ | RW/Enabled/Visible | `_Label4` |
| `_arch_02` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_arch_01` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_u_level2` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label17` |
| `_arch_03` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_arch_05` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_arch_04` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_emplo_name` | `ComboBox` | - | - | RW/Enabled/Visible | `_emplo_edara` |
| `_emplo_edara` | `TextBox` | - | - | RW/Enabled/Visible | `_Label29` |
| `_emplo_kesm` | `TextBox` | - | - | RW/Enabled/Visible | `_Label46` |
| `_emplo_id` | `TextBox` | - | - | RW/Enabled/Visible | `_u_level` |
| `_mail_04` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage3` |
| `_mail_03` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage3` |
| `_mail_02` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage3` |
| `_mail_01` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage3` |
| `_j01` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_i01` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_h04` | `CheckBox` | - | حذف | RW/Enabled/Visible | `_TabPage1` |
| `_h03` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_h01` | `CheckBox` | - | استعراض | RW/Enabled/Visible | `_TabPage1` |
| `_h02` | `CheckBox` | - | إضافة | RW/Enabled/Visible | `_TabPage1` |
| `_g04` | `CheckBox` | - | حذف | RW/Enabled/Visible | `_TabPage1` |
| `_g03` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_g01` | `CheckBox` | - | استعراض | RW/Enabled/Visible | `_TabPage1` |
| `_g02` | `CheckBox` | - | إضافة | RW/Enabled/Visible | `_TabPage1` |
| `_f04` | `CheckBox` | - | حذف | RW/Enabled/Visible | `_TabPage1` |
| `_f03` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_f01` | `CheckBox` | - | استعراض | RW/Enabled/Visible | `_TabPage1` |
| `_f02` | `CheckBox` | - | إضافة | RW/Enabled/Visible | `_TabPage1` |
| `_e04` | `CheckBox` | - | حذف | RW/Enabled/Visible | `_TabPage1` |
| `_e03` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_e01` | `CheckBox` | - | استعراض | RW/Enabled/Visible | `_TabPage1` |
| `_e02` | `CheckBox` | - | إضافة | RW/Enabled/Visible | `_TabPage1` |
| `_d04` | `CheckBox` | - | حذف | RW/Enabled/Visible | `_TabPage1` |
| `_d03` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_d01` | `CheckBox` | - | استعراض | RW/Enabled/Visible | `_TabPage1` |
| `_d02` | `CheckBox` | - | إضافة | RW/Enabled/Visible | `_TabPage1` |
| `_c04` | `CheckBox` | - | حذف | RW/Enabled/Visible | `_TabPage1` |
| `_c03` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_c01` | `CheckBox` | - | استعراض | RW/Enabled/Visible | `_TabPage1` |
| `_c02` | `CheckBox` | - | إضافة | RW/Enabled/Visible | `_TabPage1` |
| `_b04` | `CheckBox` | - | حذف | RW/Enabled/Visible | `_TabPage1` |
| `_b03` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_b01` | `CheckBox` | - | استعراض | RW/Enabled/Visible | `_TabPage1` |
| `_b02` | `CheckBox` | - | إضافة | RW/Enabled/Visible | `_TabPage1` |
| `_a01` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_l01` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_k01` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_h05` | `CheckBox` | - | تخصيص صلاحية | RW/Enabled/Visible | `_TabPage1` |
| `_arch_06` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_u_level` | `ComboBox` | - | - [Items(11): emplo_edara / Tahoma / Label46 / القسم / emplo_kesm / emplo_id] | RW/Enabled/Visible | `_Label28` |
| `_acc01` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage4` |
| `_hr` | `TextBox` | - | 0 | RW/Enabled/Visible | `_TabPage4` |
| `_yr` | `TextBox` | - | 0 | RW/Enabled/Visible | `_TabPage4` |
| `_otog` | `DataGridViewTextBoxColumn` | - | - | RO/Enabled/Hidden | `_DataGridView1` |
| `_U_usernameg` | `DataGridViewTextBoxColumn` | - | - | RO/Enabled/Hidden | `_DataGridView1` |
| `_yrg` | `DataGridViewTextBoxColumn` | - | - | RO/Enabled/Visible | `_DataGridView1` |
| `_hrg` | `DataGridViewTextBoxColumn` | - | - | RO/Enabled/Visible | `_DataGridView1` |
| `_mos` | `ComboBox` | - | - | RW/Enabled/Visible | `_TabPage4` |
| `_acc03` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage4` |
| `_acc02` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage4` |
| `_arch_07` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_tam_06` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_05` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_04` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_03` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_02` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_01` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_08` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_07` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_10` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_09` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_11` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_tam_12` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_arch_08` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_wared_122` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_12` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_khs` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_ser` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_am` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_sms_2` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_sms_1` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_edit` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_add` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_view` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_search` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_dell` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_sader_dell` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_edit` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_add` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_view` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_search` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_sms_2` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_sms_1` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_122` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_khs` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_ser` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_am` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_barcode` | `CheckBox` | - | تعديل | RW/Enabled/Visible | `_TabPage1` |
| `_wared_08` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_07` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_06` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_05` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_10` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_wared_09` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_sader_08` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_07` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_06` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_05` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_10` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_09` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_sader_12` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_wared_ehala` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_tam_ehala` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_sader_ehala` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_tamem_box` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage5` |
| `_wared_box` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage6` |
| `_sader_box` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_ehala_all` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage1` |
| `_email_on` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage1` |
| `_sms_on` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage1` |
| `_edit_arch_trasl` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage1` |
| `_copydb` | `CheckBox` | - | السماح للمستخدم بالنسخ الاحتياطي عند الإغلاق | RW/Enabled/Visible | `_Button3` |
| `_new_op2` | `CheckBox` | - | إضافي2 | RW/Enabled/Hidden | `_TabPage1` |
| `_mos01` | `ComboBox` | - | - | RW/Enabled/Visible | `__SELF__` |
| `_new_op1` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage7` |
| `_faw_05` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_faw_04` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_faw_03` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_faw_02` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |
| `_faw_01` | `CheckBox` | - | تفعيل | RW/Enabled/Visible | `_TabPage2` |

### ج) الأزرار وقوائم الإجراءات (7 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_hala` |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button11` | `Button` | إضافة | Enabled / Visible | `_TabPage4` |
| `_Button13` | `Button` | حذف | Enabled / Visible | `_TabPage4` |
| `_Button4` | `Button` | نسخ من المستخدم | Enabled / Visible | `_TabPage4` |
| `_Button16` | `Button` | عرض | Enabled / Visible | `_TabPage8` |
| `_Button3` | `Button` | نسخ الصلاحيات من المستخدم | Enabled / Visible | `_mos01` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_otog` | `DataGridViewTextBoxColumn` | oto | `-` | Hidden / RO |
| `_U_usernameg` | `DataGridViewTextBoxColumn` | U_username | `-` | Hidden / RO |
| `_yrg` | `DataGridViewTextBoxColumn` | السنة | `-` | Visible / RO |
| `_hrg` | `DataGridViewTextBoxColumn` | الحركة | `-` | Visible / RO |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 9 استعلاماً)
- `INSERT INTO users (U_username,U_pasward,stop,u_email,u_mobile,u_level,u_level2,emplo_id,emplo_edara,emplo_kesm,emplo_name,arch_01,arch_02,arch_03,arch_04,arch_05,arch_06,arch_07,mail_01,mail_02,mail_03,mail_04,a01,b01,b0...`
- `UPDATE users SET U_username='`
- `INSERT INTO user_year_h (U_username,yr,hr) values (@U_username,@yr,@hr)`
- `SELECT * FROM user_year_h WHERE U_username ='`
- `DELETE FROM user_year_h WHERE U_username='`
- `INSERT INTO user_year_h ([U_username],[yr],[hr]) SELECT '`
- `' as us ,[yr],[hr] from user_year_h WHERE U_username ='`
- `Select * from logs where user_name='`

---

## SCR-082: خيارات المستخدم (`users_2`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-082` |
| **2. الاسم العربي / الإنجليزي** | خيارات المستخدم / Current User Preferences (عنوان النافذة الأصلي: `خيارات المستخدم`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> users_2` |
| **5. الغرض الوظيفي (Purpose)** | تعديل إعدادات التنبيهات والـ SMS الشخصية للمستخدم والوصول لتغيير كلمة المرور |
| **6. نوع الشاشة (Screen Type)** | Settings Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: users_2) |
| **8. ملخص الحقول (Fields)** | الإجمالي 10: _wared_12 [إظهار تنبيه الوارد واجب الرد عليه ب...]، _wared_122 [إظهار تنبيه الوارد المحال]، _wared_sms_1 [تجهيز رسالة جوال عند حفظ الوارد الج...]، _wared_sms_2 [تجهيز رسالة جوال عند إحالة وارد]، _sader_sms_2 [تجهيز رسالة جوال عند إحالة صادر]، _sader_sms_1 [تجهيز رسالة جوال عند حفظ الصادر الج...]، _sader_122 [إظهار تنبيه الصادر المحال]، _sader_12 [إظهار تنبيه الصادر واجب الرد عليه ب...]، _tam_12 [إظهار تنبيه المعاملات المحالة]، _tam_11 [... |
| **9. أنواع الحقول (Field Types)** | CheckBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: حفظ و إغلاق &#124; _Button2: تعديل كلمة المرور |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _wared_12 (إظهار تنبيه الوارد واجب الرد...)، _wared_122 (إظهار تنبيه الوارد المحال)، _wared_sms_1 (تجهيز رسالة جوال عند حفظ الو...)، _wared_sms_2 (تجهيز رسالة جوال عند إحالة و...)، _sader_sms_2 (تجهيز رسالة جوال عند إحالة ص...)، _sader_sms_1 (تجهيز رسالة جوال عند حفظ الص...)، _sader_122 (إظهار تنبيه الصادر المحال)، _sa... |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: user_edit, userscontrol &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | حدث خطأ غير معروف |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.SQLstr_props2; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform &#124; تفتح: user_edit, userscontrol &#124; جداول DB: users |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (10 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_wared_12` | `CheckBox` | - | إظهار تنبيه الوارد واجب الرد عليه بصادر | RW/Enabled/Visible | `_wared_122` |
| `_wared_122` | `CheckBox` | - | إظهار تنبيه الوارد المحال | RW/Enabled/Visible | `_wared_sms_1` |
| `_wared_sms_1` | `CheckBox` | - | تجهيز رسالة جوال عند حفظ الوارد الجديد | RW/Enabled/Visible | `_wared_sms_2` |
| `_wared_sms_2` | `CheckBox` | - | تجهيز رسالة جوال عند إحالة وارد | RW/Enabled/Visible | `_sader_122` |
| `_sader_sms_2` | `CheckBox` | - | تجهيز رسالة جوال عند إحالة صادر | RW/Enabled/Visible | `_sader_12` |
| `_sader_sms_1` | `CheckBox` | - | تجهيز رسالة جوال عند حفظ الصادر الجديد | RW/Enabled/Visible | `_sader_sms_2` |
| `_sader_122` | `CheckBox` | - | إظهار تنبيه الصادر المحال | RW/Enabled/Visible | `_sader_sms_1` |
| `_sader_12` | `CheckBox` | - | إظهار تنبيه الصادر واجب الرد عليه بوارد | RW/Enabled/Visible | `_Label5` |
| `_tam_12` | `CheckBox` | - | إظهار تنبيه المعاملات المحالة | RW/Enabled/Visible | `_Label3` |
| `_tam_11` | `CheckBox` | - | تجهيز رسالة جوال عند إحالة رساله داخلة | RW/Enabled/Visible | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | حفظ و إغلاق | Enabled / Visible | `_wared_12` |
| `_Button2` | `Button` | تعديل كلمة المرور | Enabled / Visible | `_tam_12` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT * FROM users WHERE U_username='`

---

## SCR-083: تعديل بيانات مستخدم (كلمة المرور) (`user_edit`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-083` |
| **2. الاسم العربي / الإنجليزي** | تعديل بيانات مستخدم (كلمة المرور) / Change Password (عنوان النافذة الأصلي: `تعديل بيانات مستخدم`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> users_2 -> user_edit` |
| **5. الغرض الوظيفي (Purpose)** | تغيير كلمة المرور النصية في جدول users للمستخدم المحدد |
| **6. نوع الشاشة (Screen Type)** | Action Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: user_edit) |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _new_pass، _old_pass، _user_d |
| **9. أنواع الحقول (Field Types)** | TextEdit، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: حفظ &#124; _Button2: إلغاء الأمر |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _user_d |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة &#124; حوارات تنبيه/تأكيد (3 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | خطأ &#124;&#124; هل تريد تغيير كلمة المرور الحالية؟ &#124;&#124; تم التعديل بنجاح |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup('and U_pasward=', '); mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: users_2 &#124; جداول DB: users |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_new_pass` | `TextEdit` | - | (كلمة مرور - فارغ) | RW/Enabled/Visible | `_LabelControl1` |
| `_old_pass` | `TextEdit` | - | (كلمة مرور - فارغ) | RW/Enabled/Visible | `_LabelControl3` |
| `_user_d` | `ComboBox` | - | - | RW/Enabled/Visible | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | حفظ | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | إلغاء الأمر | Enabled / Visible | `_user_d` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `UPDATE users SET U_pasward='`

---

## SCR-084: تخصيص المرسلين المسموح لهم (`add_u_sender`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-084` |
| **2. الاسم العربي / الإنجليزي** | تخصيص المرسلين المسموح لهم / Delegate / Sub-Sender Mapping (عنوان النافذة الأصلي: `إضافة موظفين`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> add_u_sender` |
| **5. الغرض الوظيفي (Purpose)** | تحديد الموظفين المسموح لهم بمراسلة موظف محدد وتخزينهم في sub_sender |
| **6. نوع الشاشة (Screen Type)** | Admin Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: -] &#124; _GroupControl2 [GroupControl: الهيكل الإداري] &#124; _GroupControl3 [GroupControl: طريقة التخصيص] |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _comb1، _main_u_nom، _lvit |
| **9. أنواع الحقول (Field Types)** | ComboBoxEdit، TextEdit، TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly)، _GridView2 (ReadOnly)، _main_u_nom (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Btsave: حفظ التخصيص &#124; _btn_ok: إغلاق |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)، _ListView1 (ListView)، _giall (GridControl)، _GridView2 (GridView)] &#124; الأعمدة (5): الموظف (emplo_name)، القسم (kesm_name)، الإدارة (edara)، القسم (kesm_name)، الإدارة (edara) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _comb1 |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تخصيص لعدة جهات &#124;&#124; تصدير لعدة جهات |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _GridView1، _main_u_nom، _lvit |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(users, emplo_name =', '); mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props &#124; جداول DB: hikal، sub_sender، w_s_kind_perm |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_comb1` | `ComboBoxEdit` | - | - | RW/Enabled/Visible | `_GroupControl3` |
| `_main_u_nom` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_lvit` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Btsave` | `Button` | حفظ التخصيص | Enabled / Visible | `_GroupControl1` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (5 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_colengaz` | `GridColumn` | الموظف | `emplo_name` | Visible / Default |
| `_coledara` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_colkesm_s` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_GridColumn2` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_GridColumn3` | `GridColumn` | الإدارة | `edara` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 10 استعلاماً)
- `select * from hikal`
- `SELECT edara, kesm_name FROM hikal GROUP BY edara, kesm_name`
- `SELECT * from sub_sender where main_u_nom='`
- `DELETE from sub_sender where main_u_nom='`
- `SELECT * FROM hikal where emplo_name= '`
- `INSERT INTO sub_sender (main_u_nom,U_username,u_nom,edara,kesm_name,emplo_name) values (@main_u_nom,@U_username,@u_nom,@edara,@kesm_name,@emplo_name)`
- `SELECT edara, kesm_name, emplo_name FROM hikal WHERE kesm_name='`
- `SELECT edara, kesm_name, emplo_name FROM hikal WHERE edara='`

---

## SCR-085: صلاحيات مجلدات الأرشيف (`add_u_folder`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-085` |
| **2. الاسم العربي / الإنجليزي** | صلاحيات مجلدات الأرشيف / Folder Permissions Assignment (عنوان النافذة الأصلي: `إضافة مستخدمين`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> add_u_folder` |
| **5. الغرض الوظيفي (Purpose)** | منح صلاحية كاملة/محدودة للموظفين على مجلدات w_s_kind وتخزينها في w_s_kind_perm |
| **6. نوع الشاشة (Screen Type)** | Admin Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: -] &#124; _GroupControl2 [GroupControl: الهيكل الإداري] &#124; _GroupControl3 [GroupControl: طريقة التخصيص] |
| **8. ملخص الحقول (Fields)** | الإجمالي 5: _comb1، _id، _lvit، _per، _tree [التخصيص للمجلد والفرعي منه] |
| **9. أنواع الحقول (Field Types)** | ComboBoxEdit، TextEdit، TextBox، ComboBox، CheckBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | _per[13 عناصر: pencil_add.png/folder_downloads.png/undo-32x32.png/Tahoma] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly)، _GridView2 (ReadOnly)، _id (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 5: _SimpleButton1: إضافة جميع الإدارات &#124; _Btsave: حفظ التخصيص &#124; _btn_ok: إغلاق &#124; _Button1 &#124; _Button2: Button2 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)، _ListView1 (ListView)، _giall (GridControl)، _GridView2 (GridView)، _ListView2 (ListView)] &#124; الأعمدة (5): الموظف (emplo_name)، القسم (kesm_name)، الإدارة (edara)، القسم (kesm_name)، الإدارة (edara) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _comb1، _per، _tree (التخصيص للمجلد والفرعي منه) |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props &#124; حوارات تنبيه/تأكيد (3 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تخصيص لعدة جهات &#124;&#124; تصدير لعدة جهات &#124;&#124; text |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (6): _GridView1، _SimpleButton1، _id، _lvit، _ListView2، _Button2 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(users, emplo_name =', '); mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props &#124; تفتح: props &#124; جداول DB: hikal، w_s_kind_perm |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (5 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_comb1` | `ComboBoxEdit` | - | - | RW/Enabled/Visible | `_GroupControl3` |
| `_id` | `TextEdit` | - | - | RO/Enabled/Hidden | `_GroupControl1` |
| `_lvit` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_per` | `ComboBox` | - | - [Items(13): pencil_add.png / folder_downloads.png / undo-32x32.png / Tahoma / GroupControl1 ...] | RW/Enabled/Visible | `_GroupControl1` |
| `_tree` | `CheckBox` | - | التخصيص للمجلد والفرعي منه | RW/Enabled/Visible | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (5 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton1` | `SimpleButton` | إضافة جميع الإدارات | Enabled / Hidden | `_GroupControl1` |
| `_Btsave` | `Button` | حفظ التخصيص | Enabled / Visible | `_GroupControl1` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_Button1` | `Button` | - | Enabled / Visible | `_GroupControl1` |
| `_Button2` | `Button` | Button2 | Enabled / Hidden | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (5 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_colengaz` | `GridColumn` | الموظف | `emplo_name` | Visible / Default |
| `_coledara` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_colkesm_s` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_GridColumn2` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_GridColumn3` | `GridColumn` | الإدارة | `edara` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 9 استعلاماً)
- `select * from hikal`
- `SELECT edara, kesm_name FROM hikal GROUP BY edara, kesm_name`
- `SELECT * from w_s_kind_perm where w_s_id='`
- `DELETE from w_s_kind_perm where w_s_id='`
- `SELECT * FROM hikal where emplo_name= '`
- `INSERT INTO w_s_kind_perm (w_s_id,U_username,u_nom,edara,kesm_name,emplo_name,perm_kind) values (@w_s_id,@U_username,@u_nom,@edara,@kesm_name,@emplo_name,@perm_kind)`
- `SELECT edara, kesm_name, emplo_name FROM hikal WHERE kesm_name='`
- `SELECT edara, kesm_name, emplo_name FROM hikal WHERE edara='`

---

## SCR-086: تكويد الإدارات (`edarat`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-086` |
| **2. الاسم العربي / الإنجليزي** | تكويد الإدارات / Departments CRUD (عنوان النافذة الأصلي: `الإدارات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> edarat` |
| **5. الغرض الوظيفي (Purpose)** | إضافة وتعديل الإدارات في جدول edarat |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: edarat) |
| **8. ملخص الحقول (Fields)** | الإجمالي 4: _hala [new]، _e_oto، _e_name، _e_nom |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _hala، _e_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props &#124; تفتح: props &#124; جداول DB: edarat |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (4 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `__SELF__` |
| `_e_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_e_name` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_e_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_e_nom` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT max(CONVERT(INT, e_nom)) as id FROM edarat`
- `INSERT INTO edarat (e_nom,e_name)values (@e_nom,@e_name)`
- `UPDATE edarat SET e_nom=@e_nom,e_name=@e_name WHERE e_oto=@e_oto`

---

## SCR-087: تكويد الأقسام (`aksam`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-087` |
| **2. الاسم العربي / الإنجليزي** | تكويد الأقسام / Sections CRUD (عنوان النافذة الأصلي: `الأقسام`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> aksam` |
| **5. الغرض الوظيفي (Purpose)** | إضافة وتعديل الأقسام ورمز التقسيم في جدول aksam |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: aksam) |
| **8. ملخص الحقول (Fields)** | الإجمالي 5: _hala [new]، _k_oto، _k_name، _k_nom، _ext |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _hala، _k_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, props &#124; تفتح: props &#124; جداول DB: aksam |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (5 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `_ext` |
| `_k_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_k_name` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_k_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |
| `_ext` | `TextBox` | - | - | RW/Enabled/Visible | `_Label4` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_k_nom` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT max(CONVERT(INT, k_nom)) as id FROM aksam`
- `INSERT INTO aksam (k_nom,k_name,ext)values (@k_nom,@k_name,@ext)`
- `UPDATE aksam SET k_nom=@k_nom,k_name=@k_name,ext=@ext WHERE k_oto=@k_oto`

---

## SCR-088: الأقسام (نسخة مكررة معطوبة) (`koko`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-088` |
| **2. الاسم العربي / الإنجليزي** | الأقسام (نسخة مكررة معطوبة) / Sections Duplicate CRUD (عنوان النافذة الأصلي: `الأقسام`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> koko` |
| **5. الغرض الوظيفي (Purpose)** | نسخة مكررة غير متكاملة من aksam تفتح من contorolform وتحوي استعلام FileTable مهجوراً |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: koko) |
| **8. ملخص الحقول (Fields)** | الإجمالي 4: _hala [new]، _k_oto، _k_name، _k_nom |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | اختيار إدارة/قسم |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; نموذج مكرر مهجور عملياً من aksam ويحتوي استعلاماً على جدول FileTable غير موجود (files WHERE name='ss.jpg') &#124; عناصر مخفية افتراضياً (2): _hala، _k_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform &#124; جداول DB: aksam، files |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (4 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `_PictureBox1` |
| `_k_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_k_name` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_k_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_k_nom` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `SELECT max(CONVERT(INT, k_nom)) as id FROM aksam`
- `SELECT stream_id, file_stream, name, path_locator, parent_path_locator, file_type, cached_file_size, creation_time, last_write_time, last_access_time, is_directory, is_offline, is_hidden, is_readonly, is_archive, is_syst...`

---

## SCR-089: تكويد الهيكل الإداري والموظفين (`emplo`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-089` |
| **2. الاسم العربي / الإنجليزي** | تكويد الهيكل الإداري والموظفين / Employees & Org Structure CRUD (عنوان النافذة الأصلي: `الهيكل الإداري`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> emplo` |
| **5. الغرض الوظيفي (Purpose)** | إدارة الموظفين ومواقعهم التنظيمية في جدول hikal |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: emplo) |
| **8. ملخص الحقول (Fields)** | الإجمالي 13: _rass، _hala [new]، _k_oto، _kesm_name، _u_name، _edara، _u_nom، _e_email، _jawal، _ext، _ppar، _moder [مدير القسم]، _k_nom |
| **9. أنواع الحقول (Field Types)** | TextBox، ComboBox، CheckBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _kesm_name، _edara، _moder (مدير القسم) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _hala، _k_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(aksam, k_name =', '); DLookup(hikal, u_nom =', '); mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props &#124; تفتح: props &#124; جداول DB: hikal |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (13 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_rass` | `TextBox` | - | - | RW/Enabled/Visible | `_Label16` |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `_rass` |
| `_k_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_kesm_name` | `ComboBox` | - | - | RW/Enabled/Visible | `_k_oto` |
| `_u_name` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_edara` | `ComboBox` | - | - | RW/Enabled/Visible | `_u_name` |
| `_u_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |
| `_e_email` | `TextBox` | - | - | RW/Enabled/Visible | `_Label11` |
| `_jawal` | `TextBox` | - | - | RW/Enabled/Visible | `_Label12` |
| `_ext` | `TextBox` | - | - | RW/Enabled/Visible | `_Label14` |
| `_ppar` | `TextBox` | - | - | RW/Enabled/Visible | `_Label4` |
| `_moder` | `CheckBox` | - | مدير القسم | RW/Enabled/Visible | `__SELF__` |
| `_k_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel1` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_u_nom` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT max(CONVERT(INT, u_nom)) as id FROM hikal`
- `INSERT INTO hikal (u_nom,edara,kesm_name,emplo_name,ext,jawal,e_email,rass,ppar,moder,k_nom)values (@u_nom,@edara,@kesm_name,@emplo_name,@ext,@jawal,@e_email,@rass,@ppar,@moder,@k_nom)`
- `UPDATE hikal SET edara=@edara,kesm_name=@kesm_name,emplo_name=@emplo_name,ext=@ext,e_email=@e_email,rass=@rass,jawal=@jawal,ppar=@ppar,u_nom=@u_nom,moder=@moder,k_nom=@k_nom WHERE k_oto=@k_oto`

---

## SCR-090: استعراض الهيكل الإداري (`haikal_in`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-090` |
| **2. الاسم العربي / الإنجليزي** | استعراض الهيكل الإداري / Org Structure Picker (عنوان النافذة الأصلي: `الهيكل الإداري`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> haikal_in` |
| **5. الغرض الوظيفي (Purpose)** | عرض قائمة الموظفين والهيكل الإداري من hikal للاختيار السريع |
| **6. نوع الشاشة (Screen Type)** | Picker Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl2 [GroupControl: الهيكل الإداري] |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Btclose: إغلاق |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)] &#124; الأعمدة (4): الموظف (emplo_name)، القسم (kesm_name)، الإدارة (edara)، id (u_nom) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: sader, tamem, wared &#124; جداول DB: hikal |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Btclose` | `Button` | إغلاق | Enabled / Visible | `_GroupControl2` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_colengaz` | `GridColumn` | الموظف | `emplo_name` | Visible / Default |
| `_coledara` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_colkesm_s` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_GridColumn1` | `GridColumn` | id | `u_nom` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `select * from hikal`

---

## SCR-091: الجهات الخارجية (`gehat`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-091` |
| **2. الاسم العربي / الإنجليزي** | الجهات الخارجية / External Entities CRUD (عنوان النافذة الأصلي: `الجهات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> gehat` |
| **5. الغرض الوظيفي (Purpose)** | إضافة وتعديل جهات المراسلة وبيانات تواصلها في جدول gehat |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: gehat) |
| **8. ملخص الحقول (Fields)** | الإجمالي 10: _rass، _hala [new]، _g_oto، _g_nam، _g_nom، _g_fax، _g_adress، _g_email، _g_mobile، _g_tel |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _hala، _g_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: geha_in, props &#124; تفتح: props &#124; جداول DB: gehat |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (10 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_rass` | `TextBox` | - | - | RW/Enabled/Visible | `_Label16` |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `_rass` |
| `_g_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_g_nam` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_g_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |
| `_g_fax` | `TextBox` | - | - | RW/Enabled/Visible | `_Label11` |
| `_g_adress` | `TextBox` | - | - | RW/Enabled/Visible | `_Label12` |
| `_g_email` | `TextBox` | - | - | RW/Enabled/Visible | `_Label4` |
| `_g_mobile` | `TextBox` | - | - | RW/Enabled/Visible | `_g_tel` |
| `_g_tel` | `TextBox` | - | - | RW/Enabled/Visible | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_g_nom` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT max(CONVERT(INT, g_nom)) as id FROM gehat`
- `INSERT INTO gehat (g_nom,g_nam,g_mobile,g_tel,g_fax,g_adress,g_email,rass)values (@g_nom,@g_nam,@g_mobile,@g_tel,@g_fax,@g_adress,@g_email,@rass)`
- `UPDATE gehat SET g_nam='`

---

## SCR-092: اختيار الجهة (`geha_in`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-092` |
| **2. الاسم العربي / الإنجليزي** | اختيار الجهة / External Entities Picker (عنوان النافذة الأصلي: `الجهات التي يرد منها ويصدر إليها`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> wared -> geha_in` |
| **5. الغرض الوظيفي (Purpose)** | عرض واختيار جهة من جدول gehat داخل شاشة الوارد/الصادر مع زر إضافة |
| **6. نوع الشاشة (Screen Type)** | Picker Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl2 [GroupControl: الجهات] |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 4: _Btclose: إغلاق &#124; _Button3: جهة جديده &#124; _Button1: إغلاق &#124; _Button2: تحديث القائمة |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)] &#124; الأعمدة (4): بريد إلكتروني (g_email)، جوال (g_mobile)، اسم الجهة (g_nam)، id (g_nom) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: gehat |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.u_e02; GlobalVariables2.u_level; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: sader, wared &#124; تفتح: gehat &#124; جداول DB: gehat |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (4 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Btclose` | `Button` | إغلاق | Enabled / Visible | `_GroupControl2` |
| `_Button3` | `Button` | جهة جديده | Enabled / Visible | `_GroupControl2` |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_GroupControl2` |
| `_Button2` | `Button` | تحديث القائمة | Enabled / Visible | `_GroupControl2` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_g_email` | `GridColumn` | بريد إلكتروني | `g_email` | Visible / Default |
| `_g_mobile` | `GridColumn` | جوال | `g_mobile` | Visible / Default |
| `_g_nam` | `GridColumn` | اسم الجهة | `g_nam` | Visible / Default |
| `_g_nom` | `GridColumn` | id | `g_nom` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `select * from gehat`

---

## SCR-093: حالات المعاملات (`halat`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-093` |
| **2. الاسم العربي / الإنجليزي** | حالات المعاملات / Transaction Statuses CRUD (عنوان النافذة الأصلي: `حالات المعاملات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> halat` |
| **5. الغرض الوظيفي (Purpose)** | إضافة وتعديل حالات المعاملات في جدول halat |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: halat) |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _hala [new]، _mo_oto، _mo_name |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _hala، _mo_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props &#124; تفتح: props &#124; جداول DB: halat |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `__SELF__` |
| `_mo_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_mo_name` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_mo_name` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `INSERT INTO halat (hala)values (@hala)`
- `UPDATE halat SET hala='`

---

## SCR-094: ملفات الحفظ المكتبية (`malafat`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-094` |
| **2. الاسم العربي / الإنجليزي** | ملفات الحفظ المكتبية / Physical Filing Cabinets CRUD (عنوان النافذة الأصلي: `ملفات الحفظ`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> malafat` |
| **5. الغرض الوظيفي (Purpose)** | إدارة أسماء ملفات الحفظ الورقية في جدول malfat |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: malafat) |
| **8. ملخص الحقول (Fields)** | الإجمالي 4: _hala [new]، _m_oto، _m_name، _m_nom |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _hala، _m_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props &#124; تفتح: props &#124; جداول DB: malfat |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (4 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `__SELF__` |
| `_m_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_m_name` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_m_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_m_nom` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT max(CONVERT(INT, m_nom)) as id FROM malfat`
- `INSERT INTO malfat (m_nom,m_name)values (@m_nom,@m_name)`
- `UPDATE malfat SET m_nom='`

---

## SCR-095: المشاريع والخدمات (`mashroo`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-095` |
| **2. الاسم العربي / الإنجليزي** | المشاريع والخدمات / Projects / Services CRUD (عنوان النافذة الأصلي: `المشاريع`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> mashroo` |
| **5. الغرض الوظيفي (Purpose)** | إضافة وتعديل أنواع المشاريع والخدمات في جدول mashro |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: mashroo) |
| **8. ملخص الحقول (Fields)** | الإجمالي 4: _hala [new]، _msh_oto، _msh_name، _msh_nom |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _hala، _msh_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: mash_in, props &#124; تفتح: props &#124; جداول DB: mashro |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (4 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `__SELF__` |
| `_msh_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_msh_name` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_msh_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_msh_nom` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT max(CONVERT(INT, msh_nom)) as id FROM mashro`
- `INSERT INTO mashro (msh_nom,msh_name)values (@msh_nom,@msh_name)`
- `UPDATE mashro SET msh_nom=@msh_nom,msh_name=@msh_name WHERE msh_oto=@msh_oto`

---

## SCR-096: قائمة المشاريع (`mash_in`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-096` |
| **2. الاسم العربي / الإنجليزي** | قائمة المشاريع / Projects Picker (عنوان النافذة الأصلي: `قائمة المشاريع مراكز تكلفة ومجموعات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> mash_in` |
| **5. الغرض الوظيفي (Purpose)** | اختيار مشروع من جدول mashro داخل المعاملات والأرشفة الخاصة |
| **6. نوع الشاشة (Screen Type)** | Picker Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl2 [GroupControl: المشاريع] |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 4: _Btclose: إغلاق &#124; _Button1: إغلاق &#124; _Button2: تحديث القائمة &#124; _Button3: إضافة جديد |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)] &#124; الأعمدة (1): اسم المشروع (msh_name) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: mashroo |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.u_g02; GlobalVariables2.u_level; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: frm_faw, sader, tamem, wared &#124; تفتح: mashroo &#124; جداول DB: mashro |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (4 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Btclose` | `Button` | إغلاق | Enabled / Visible | `_GroupControl2` |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_GroupControl2` |
| `_Button2` | `Button` | تحديث القائمة | Enabled / Visible | `_GroupControl2` |
| `_Button3` | `Button` | إضافة جديد | Enabled / Visible | `_GroupControl2` |

### د) أعمدة الشبكات المعرّفة في المصمم (1 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_msh_name` | `GridColumn` | اسم المشروع | `msh_name` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `select * from mashro`

---

## SCR-097: أنواع المعاملات (`momlah`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-097` |
| **2. الاسم العربي / الإنجليزي** | أنواع المعاملات / Correspondence Types CRUD (عنوان النافذة الأصلي: `أنواع المعاملات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-06: الإدارة والتهيئة والبيانات المرجعية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> momlah` |
| **5. الغرض الوظيفي (Purpose)** | إدارة تصنيفات أنواع الخطابات والمعاملات في جدول momlah |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: momlah) |
| **8. ملخص الحقول (Fields)** | الإجمالي 4: _hala [new]، _mo_oto، _mo_name، _mo_nom |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _hala='new' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: إغلاق &#124; _Button2: حفظ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: props |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _hala، _mo_oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props &#124; تفتح: props &#124; جداول DB: momlah |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (4 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_hala` | `TextBox` | - | new | RW/Enabled/Hidden | `__SELF__` |
| `_mo_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_hala` |
| `_mo_name` | `TextBox` | - | - | RW/Enabled/Visible | `_Label3` |
| `_mo_nom` | `TextBox` | - | - | RW/Enabled/Visible | `_Label2` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_mo_nom` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT max(CONVERT(INT, mo_nom)) as id FROM momlah`
- `INSERT INTO momlah (mo_nom,mo_name)values (@mo_nom,@mo_name)`
- `UPDATE momlah SET mo_nom='`

---

