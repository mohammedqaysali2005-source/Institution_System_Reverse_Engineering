# مواصفات شاشات الوحدات MOD-07 و MOD-08 و MOD-10: الأدوات، التراسل الإلكتروني، والشاشات المهجورة

**المرحلة:** PH-02 | **عدد الشاشات في هذا المستند:** 21 | **العودة للفهرس:** [00_INDEX.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Specifications/00_INDEX.md)

## جدول المحتويات السريع
- **SCR-098** — `barcode`: إعدادات وتصميم ملصقات الباركود (Settings & Designer)
- **SCR-099** — `print_barcode`: طباعة ملصق الباركود (Print Dialog)
- **SCR-100** — `tools`: أدوات إدارية (Utility Hub)
- **SCR-101** — `backup`: النسخ الاحتياطي لقاعدة البيانات (Utility Dialog)
- **SCR-102** — `restor`: استعادة النسخة الاحتياطية (Utility Dialog)
- **SCR-103** — `counter_01`: لوحة الإحصائيات (Analytics Screen)
- **SCR-104** — `SendEMail1`: إرسال بريد إلكتروني (Messaging Form)
- **SCR-105** — `maillist`: اختيار المرسل إليهم (بريد) (Picker Dialog)
- **SCR-106** — `mailfiles`: إضافة مرفقات البريد (Picker Dialog)
- **SCR-107** — `t_outlook`: رسائل البريد الإلكتروني الواردة (Inbox Viewer)
- **SCR-108** — `sendsms`: إرسال رسائل الجوال SMS (Messaging Dialog)
- **SCR-109** — `sms_temp`: قوالب رسائل الجوال (Lookup CRUD)
- **SCR-110** — `Admin`: شاشة دخول قديمة (Admin) (Orphan Form (Dead))
- **SCR-111** — `regest`: تفعيل البرنامج (غير مربوط) (Orphan Form (Dead))
- **SCR-112** — `GornalArchiveIn`: الأرشفة الخاصة (نسخة مهجورة) (Orphan Form (Dead))
- **SCR-113** — `koyod`: بحث في القيود المحاسبية (Orphan Form (Dead))
- **SCR-114** — `Form1`: نموذج تطوير يتيم (Form1) (Orphan Form (Dead))
- **SCR-115** — `Form2`: نموذج تطوير يتيم (Form2) (Orphan Form (Dead))
- **SCR-116** — `msgbox_f`: صندوق رسالة مهجور (F) (Orphan Dialog)
- **SCR-117** — `msgbox_save`: صندوق رسالة حفظ مهجور (Orphan Dialog)
- **SCR-118** — `msgbox_save2`: صندوق رسالة حفظ2 مهجور (Orphan Dialog)

---

## SCR-098: إعدادات وتصميم ملصقات الباركود (`barcode`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-098` |
| **2. الاسم العربي / الإنجليزي** | إعدادات وتصميم ملصقات الباركود / Barcode Designer & Settings (عنوان النافذة الأصلي: `إعدادات الباركود`) |
| **3. الوحدة الوظيفية (Module)** | MOD-07: الباركود والنسخ الاحتياطي والأدوات |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> barcode` |
| **5. الغرض الوظيفي (Purpose)** | تخصيص أبعاد وخطوط وحقول ملصقات الباركود/PDF417 والنماذج المتعددة في barcode و multi_barcode |
| **6. نوع الشاشة (Screen Type)** | Settings & Designer |
| **7. أقسام التخطيط (Layout Sections)** | _NavPane1 [NavigationPane: الموظفين والهيكل الإداري] &#124; _NavigationPage5 [NavigationPage: إعدادات ملصق الباركود] &#124; _NavigationPage8 [NavigationPage: باركود متعدد الشعارات] &#124; _GrBox2 [GroupBox: تفاصيل النموذج] |
| **8. ملخص الحقول (Fields)** | الإجمالي 72: _printer_list، _top1، _size1، _font1 [Tahoma]، _r_marg، _par_hight، _par_wide، _left_marg، _Check7 [رقم الباركود]، _top_marg، _Check4_3 [الوقت]، _Check4_2 [الموافق]، _Check6 [المستلم]، _Check5 [المرفقات]، _Check4 [تاريخ القيد]، _Check3 [رقم القيد]، _Check2 [العنوان 2]، _Check1 [العنوان 1]، _multi_bar [السماح باستخدام باركود متعدد النماذ...]، _Checkimg [الشعار]، _br_oto2، _Pic_wide |
| **9. أنواع الحقول (Field Types)** | ComboBox، SpinEdit، CheckBox، TextBox، TextEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _font1='Tahoma' &#124; _font7='Tahoma' &#124; _font6='Tahoma' &#124; _font5='Tahoma' &#124; _font4='Tahoma' &#124; _font3='Tahoma' &#124; _font2='Tahoma' &#124; _b_date[15 عناصر: money.png/My Money XP.png/note_edit (2).png/pencil_delete.png] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 20: _Button1: إغلاق &#124; _Button17: حفظ وتجربة &#124; _Button20: حذف &#124; _Button21: تعديل &#124; _Button22: جديد &#124; _Button24 &#124; _Button25 &#124; _bold1: B &#124; _bold7: B &#124; _bold6: B &#124; _bold5: B &#124; _bold4: B &#124; _bold3: B &#124; _bold2: B &#124; _Button2 &#124; _Button3 &#124; _Button4: تجربة &#124; _Button5: حفظ &#124; _Button6 &#124; _Button7: حفظ وإغلاق |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView2 (ListView)] |
| **15. الفلاتر (Filters)** | _printer_list، _font1 (Tahoma)، _Check7 (رقم الباركود)، _Check4_3 (الوقت)، _Check4_2 (الموافق)، _Check6 (المستلم)، _Check5 (المرفقات)، _Check4 (تاريخ القيد)، _Check3 (رقم القيد)، _Check2 (العنوان 2)، _Check1 (العنوان 1)، _multi_bar (السماح باستخدام باركود متعدد...) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | _NavigationPage5: إعدادات ملصق الباركود &#124; _NavigationPage8: باركود متعدد الشعارات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: bar_p2, msgbox_3, print_barcode |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (4): _br_oto2، _b_date، _br_oto، _hala |
| **23. أدلة الدور والصلاحيات (Role/Access)** | GlobalVariables2.mli_to_pixl; GlobalVariables2.SQLstr_bar_n; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: g_mainform, props, tools &#124; تفتح: bar_p2, msgbox_3, print_barcode &#124; جداول DB: barcode، multi_barcode |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (72 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_printer_list` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_top1` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_size1` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_font1` | `ComboBox` | - | Tahoma | RW/Enabled/Visible | `_NavigationPage5` |
| `_r_marg` | `SpinEdit` | - | - | RW/Enabled/Visible | `_Panel3` |
| `_par_hight` | `SpinEdit` | - | - | RW/Enabled/Visible | `_Panel3` |
| `_par_wide` | `SpinEdit` | - | - | RW/Enabled/Visible | `_Panel3` |
| `_left_marg` | `SpinEdit` | - | - | RW/Enabled/Visible | `_Panel3` |
| `_Check7` | `CheckBox` | - | رقم الباركود | RW/Enabled/Visible | `_Panel4` |
| `_top_marg` | `SpinEdit` | - | - | RW/Enabled/Visible | `_Panel3` |
| `_Check4_3` | `CheckBox` | - | الوقت | RW/Enabled/Visible | `_Panel4` |
| `_Check4_2` | `CheckBox` | - | الموافق | RW/Enabled/Visible | `_Panel4` |
| `_Check6` | `CheckBox` | - | المستلم | RW/Enabled/Visible | `_Panel4` |
| `_Check5` | `CheckBox` | - | المرفقات | RW/Enabled/Visible | `_Panel4` |
| `_Check4` | `CheckBox` | - | تاريخ القيد | RW/Enabled/Visible | `_Panel4` |
| `_Check3` | `CheckBox` | - | رقم القيد | RW/Enabled/Visible | `_Panel4` |
| `_Check2` | `CheckBox` | - | العنوان 2 | RW/Enabled/Visible | `_Panel4` |
| `_Check1` | `CheckBox` | - | العنوان 1 | RW/Enabled/Visible | `_Panel4` |
| `_multi_bar` | `CheckBox` | - | السماح باستخدام باركود متعدد النماذج | RW/Enabled/Visible | `_NavigationPage8` |
| `_Checkimg` | `CheckBox` | - | الشعار | RW/Enabled/Visible | `_Panel4` |
| `_br_oto2` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage8` |
| `_Pic_wide` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_bar_width` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_Pic_hight` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_bar_hight` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_Pic_top` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_pic_mode` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_top7` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_size7` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_font7` | `ComboBox` | - | Tahoma | RW/Enabled/Visible | `_NavigationPage5` |
| `_bar_top` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_bar_kind` | `ComboBox` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_top6` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_size6` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_font6` | `ComboBox` | - | Tahoma | RW/Enabled/Visible | `_NavigationPage5` |
| `_top5` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_size5` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_font5` | `ComboBox` | - | Tahoma | RW/Enabled/Visible | `_NavigationPage5` |
| `_top4` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_size4` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_font4` | `ComboBox` | - | Tahoma | RW/Enabled/Visible | `_NavigationPage5` |
| `_top3` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_size3` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_font3` | `ComboBox` | - | Tahoma | RW/Enabled/Visible | `_NavigationPage5` |
| `_top2` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_size2` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_font2` | `ComboBox` | - | Tahoma | RW/Enabled/Visible | `_NavigationPage5` |
| `_enw_02` | `TextEdit` | - | - | RW/Enabled/Visible | `_Panel5` |
| `_enw_01` | `TextEdit` | - | - | RW/Enabled/Visible | `_Panel5` |
| `_Txte_image` | `TextBox` | - | - | RW/Enabled/Visible | `_Panel5` |
| `_hi_7` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_hi_6` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_hi_5` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_hi_4` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_hi_3` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_hi_2` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_hi_1` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_wid7` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_wid6` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_wid5` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_wid4` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_wid3` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_wid2` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_wid1` | `SpinEdit` | - | - | RW/Enabled/Visible | `_NavigationPage5` |
| `_b_date` | `ComboBox` | - | - [Items(15): money.png / My Money XP.png / note_edit (2).png / pencil_delete.png / richtext_e...] | RW/Enabled/Hidden | `_NavigationPage5` |
| `_br_size` | `ComboBox` | - | - | RW/Enabled/Visible | `_GrBox2` |
| `_br_rass` | `TextBox` | - | - | RW/Enabled/Visible | `_GrBox2` |
| `_br_id` | `TextBox` | - | - | RW/Enabled/Visible | `_GrBox2` |
| `_br_img_path` | `TextBox` | - | - | RW/Enabled/Visible | `_GrBox2` |
| `_br_oto` | `TextBox` | - | - | RW/Enabled/Hidden | `_GrBox2` |
| `_hala` | `TextBox` | - | - | RW/Enabled/Hidden | `_NavigationPage8` |
| `_br_rass2` | `TextBox` | - | - | RW/Enabled/Visible | `_GrBox2` |

### ج) الأزرار وقوائم الإجراءات (20 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_Panel2` |
| `_Button17` | `Button` | حفظ وتجربة | Enabled / Visible | `_NavigationPage5` |
| `_Button20` | `Button` | حذف | Enabled / Visible | `_NavigationPage8` |
| `_Button21` | `Button` | تعديل | Enabled / Visible | `_NavigationPage8` |
| `_Button22` | `Button` | جديد | Enabled / Visible | `_NavigationPage8` |
| `_Button24` | `Button` | - | Enabled / Visible | `_Panel5` |
| `_Button25` | `Button` | - | Enabled / Visible | `_Panel5` |
| `_bold1` | `CheckButton` | B | Enabled / Visible | `_NavigationPage5` |
| `_bold7` | `CheckButton` | B | Enabled / Visible | `_NavigationPage5` |
| `_bold6` | `CheckButton` | B | Enabled / Visible | `_NavigationPage5` |
| `_bold5` | `CheckButton` | B | Enabled / Visible | `_NavigationPage5` |
| `_bold4` | `CheckButton` | B | Enabled / Visible | `_NavigationPage5` |
| `_bold3` | `CheckButton` | B | Enabled / Visible | `_NavigationPage5` |
| `_bold2` | `CheckButton` | B | Enabled / Visible | `_NavigationPage5` |
| `_Button2` | `Button` | - | Enabled / Visible | `_GrBox2` |
| `_Button3` | `Button` | - | Enabled / Visible | `_GrBox2` |
| `_Button4` | `Button` | تجربة | Disabled / Visible | `_GrBox2` |
| `_Button5` | `Button` | حفظ | Disabled / Visible | `_GrBox2` |
| `_Button6` | `Button` | - | Enabled / Visible | `_NavigationPage5` |
| `_Button7` | `Button` | حفظ وإغلاق | Enabled / Visible | `_Panel2` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 6 استعلاماً)
- `INSERT INTO multi_barcode (br_id,br_rass,br_rass2,br_img_path,br_size,br_img)values (@br_id,@br_rass,@br_rass2,@br_img_path,@br_size,@br_img)`
- `UPDATE multi_barcode SET br_id=@br_id,br_rass=@br_rass,br_rass2=@br_rass2,br_img_path=@br_img_path,br_size=@br_size,br_img=@br_img WHERE br_oto=@br_oto`
- `SELECT * FROM multi_barcode where br_oto= '`
- `DELETE FROM multi_barcode WHERE br_oto='`
- `SELECT * FROM multi_barcode`
- `SELECT * FROM barcode`

---

## SCR-099: طباعة ملصق الباركود (`print_barcode`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-099` |
| **2. الاسم العربي / الإنجليزي** | طباعة ملصق الباركود / Print Barcode Dialog (عنوان النافذة الأصلي: `إعدادات الباركود`) |
| **3. الوحدة الوظيفية (Module)** | MOD-07: الباركود والنسخ الاحتياطي والأدوات |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> barcode -> print_barcode` |
| **5. الغرض الوظيفي (Purpose)** | اختيار الطابعة ونموذج الملصق وطباعته عبر تقارير bar_p أو bar_p2 |
| **6. نوع الشاشة (Screen Type)** | Print Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: print_barcode) |
| **8. ملخص الحقول (Fields)** | الإجمالي 6: _printer_list، _pp، _br_id، _m_date، _b_date، _printer_list2 |
| **9. أنواع الحقول (Field Types)** | ComboBox، MaskedTextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button1: إغلاق &#124; _Button17: طباعة ملصق &#124; _Button2: طباعة على الخطاب |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _printer_list، _pp، _br_id، _m_date، _b_date، _printer_list2 |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: bar_p, bar_p2 |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _t_time، _m_date، _b_date |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(multi_bar, barcode); DLookup(multi_barcode, br_id=', '); DLookup(multi_barcode, br_rass=', '); DLookup(printer_list, barcode); GlobalVariables2.mli_to_pixl; GlobalVariables2.u_ppar; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: barcode, sader &#124; تفتح: bar_p, bar_p2 &#124; جداول DB: barcode، multi_barcode |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (6 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_printer_list` | `ComboBox` | - | - | RW/Enabled/Visible | `_Button17` |
| `_pp` | `ComboBox` | - | - | RW/Enabled/Visible | `_Button1` |
| `_br_id` | `ComboBox` | - | - | RW/Enabled/Visible | `_b_date` |
| `_m_date` | `MaskedTextBox` | - | - | RW/Enabled/Hidden | `_t_time` |
| `_b_date` | `MaskedTextBox` | - | - | RW/Enabled/Hidden | `_m_date` |
| `_printer_list2` | `ComboBox` | - | - | RW/Enabled/Visible | `_Button1` |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `_br_id` |
| `_Button17` | `Button` | طباعة ملصق | Enabled / Visible | `_Panel1` |
| `_Button2` | `Button` | طباعة على الخطاب | Enabled / Visible | `_printer_list2` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT * FROM barcode`
- `SELECT * FROM multi_barcode where br_id= '`
- `SELECT * FROM barcode`

---

## SCR-100: أدوات إدارية (`tools`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-100` |
| **2. الاسم العربي / الإنجليزي** | أدوات إدارية / Admin Utilities Hub (عنوان النافذة الأصلي: `أدوات إدارية`) |
| **3. الوحدة الوظيفية (Module)** | MOD-07: الباركود والنسخ الاحتياطي والأدوات |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tools` |
| **5. الغرض الوظيفي (Purpose)** | بوابة سريعة للنسخ الاحتياطي، الاسترجاع، الباركود، وتفريغ المستندات |
| **6. نوع الشاشة (Screen Type)** | Utility Hub |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: tools) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 6: _Button10: إغلاق &#124; _Button2 &#124; _Button1 &#124; _Button3 &#124; _Button5 &#124; _Button4 |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: backup, barcode, files_out, restor &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | Please input a whole number. |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: g_mainform &#124; تفتح: backup, barcode, files_out, restor |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (6 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Label10` |
| `_Button2` | `Button` | - | Enabled / Visible | `_Button1` |
| `_Button1` | `Button` | - | Enabled / Visible | `_Button3` |
| `_Button3` | `Button` | - | Enabled / Visible | `_Button5` |
| `_Button5` | `Button` | - | Enabled / Visible | `_Label6` |
| `_Button4` | `Button` | - | Enabled / Visible | `_Label5` |

---

## SCR-101: النسخ الاحتياطي لقاعدة البيانات (`backup`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-101` |
| **2. الاسم العربي / الإنجليزي** | النسخ الاحتياطي لقاعدة البيانات / Database Backup (عنوان النافذة الأصلي: `النسخ الاحتياطي لقاعدة البيانات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-07: الباركود والنسخ الاحتياطي والأدوات |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> backup` |
| **5. الغرض الوظيفي (Purpose)** | إنشاء نسخة احتياطية لقاعدة البيانات إلى مسار محدد (افتراضياً اسم قديم barcode_db) |
| **6. نوع الشاشة (Screen Type)** | Utility Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox1 [GroupBox: نسخ قاعدة البيانات] |
| **8. ملخص الحقول (Fields)** | الإجمالي 2: _ComboBox1 [barcode_db]، _math |
| **9. أنواع الحقول (Field Types)** | ComboBox، TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | _ComboBox1='barcode_db' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button1: ابدأ النسخ الاحتياطي &#124; _Button10: إغلاق |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _ComboBox1 (barcode_db) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | المسار الذي تم تحديده للنسخ الاحتياطي غير متوفر أو للقراءة فقط |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(bak, prop); mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform, tools &#124; جداول DB: sys |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (2 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_ComboBox1` | `ComboBox` | - | barcode_db | RW/Enabled/Visible | `_GroupBox1` |
| `_math` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupBox1` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | ابدأ النسخ الاحتياطي | Enabled / Visible | `_GroupBox1` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `__SELF__` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT name from sys.databases`

---

## SCR-102: استعادة النسخة الاحتياطية (`restor`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-102` |
| **2. الاسم العربي / الإنجليزي** | استعادة النسخة الاحتياطية / Database Restore (عنوان النافذة الأصلي: `استعادة النسخة الإحتياطية`) |
| **3. الوحدة الوظيفية (Module)** | MOD-07: الباركود والنسخ الاحتياطي والأدوات |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> restor` |
| **5. الغرض الوظيفي (Purpose)** | استرجاع ملف نسخ احتياطي من المسار الثابت D:\Backup\ |
| **6. نوع الشاشة (Screen Type)** | Utility Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox2 [GroupBox: استعادة النسخة الاحتياطية] |
| **8. ملخص الحقول (Fields)** | الإجمالي 2: _ComboBox2، _ComboBox3 [barcode_db] |
| **9. أنواع الحقول (Field Types)** | ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | _ComboBox3='barcode_db' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button2: ابدأ استعادة النسخة &#124; _Button10: إغلاق |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _ComboBox2، _ComboBox3 (barcode_db) |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: g_mainform, tools &#124; جداول DB: disk، sys |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (2 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_ComboBox2` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupBox2` |
| `_ComboBox3` | `ComboBox` | - | barcode_db | RW/Enabled/Visible | `_GroupBox2` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button2` | `Button` | ابدأ استعادة النسخة | Enabled / Visible | `_GroupBox2` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `__SELF__` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `SELECT name from sys.databases`
- `from disk='D:\Backup\`

---

## SCR-103: لوحة الإحصائيات (`counter_01`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-103` |
| **2. الاسم العربي / الإنجليزي** | لوحة الإحصائيات / Statistics Counter Dashboard (عنوان النافذة الأصلي: `إحصائيات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-07: الباركود والنسخ الاحتياطي والأدوات |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform -> counter_01` |
| **5. الغرض الوظيفي (Purpose)** | عرض عدادات إحصائية للوارد والصادر ومعاملات السجل والأرشيف حسب الموظف والفترة والصلاحية |
| **6. نوع الشاشة (Screen Type)** | Analytics Screen |
| **7. أقسام التخطيط (Layout Sections)** | _GroupBox1 [GroupBox] &#124; _GroupBox3 [GroupBox] &#124; _GroupBox4 [GroupBox] &#124; _GroupBox5 [GroupBox] &#124; _GroupBox2 [GroupBox] &#124; _GroupBox6 [GroupBox] |
| **8. ملخص الحقول (Fields)** | الإجمالي 21: _RadioButton3 [مخصص]، _RadioButton2 [صادر سري]، _RadioButton1 [صادر عام]، _RadioButton8 [أنا فقط]، _RadioButton9 [القسم]، _RadioButton10 [الإدارة]، _RadioButton11 [الكل]، _RadioButton12 [مخصص]، _RadioButton13 [وارد سري]، _RadioButton14 [وارد عام]، _emplo_name، _s_place_kind، _RadioButton6 [المراسلات الداخلية]، _RadioButton4 [الأرشفة الإلكترونية]، _DTP2، _date_to، _DTP1، _date_from، _reng، _UserCreated، _emplo_id |
| **9. أنواع الحقول (Field Types)** | RadioButton، ComboBox، DateTimePicker، MaskedTextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _s_place_kind[11 عناصر: Microsoft Sans Serif/Button7/Tahoma/Label6] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 17: _Button6 &#124; _Button9: تحديث &#124; _Button10: إغلاق &#124; _RadioButton3: مخصص &#124; _RadioButton2: صادر سري &#124; _RadioButton1: صادر عام &#124; _RadioButton8: أنا فقط &#124; _RadioButton9: القسم &#124; _RadioButton10: الإدارة &#124; _RadioButton11: الكل &#124; _RadioButton12: مخصص &#124; _RadioButton13: وارد سري &#124; _RadioButton14: وارد عام &#124; _Button7 &#124; _Button8 &#124; _RadioButton6: المراسلات الداخلية &#124; _RadioButton4: الأرشفة الإلكترونية |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _RadioButton3 (مخصص)، _RadioButton2 (صادر سري)، _RadioButton1 (صادر عام)، _RadioButton8 (أنا فقط)، _RadioButton9 (القسم)، _RadioButton10 (الإدارة)، _RadioButton11 (الكل)، _RadioButton12 (مخصص)، _RadioButton13 (وارد سري)، _RadioButton14 (وارد عام)، _emplo_name، _s_place_kind |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(emplo_name, w_khas, prop); DLookup(prop, s_khas, prop); DLookup(users, emplo_name=', '); GlobalVariables2.emplo_id; GlobalVariables2.user_edara; GlobalVariables2.user_kesm |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (21 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_RadioButton3` | `RadioButton` | - | مخصص | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | - | صادر سري | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | - | صادر عام | RW/Enabled/Visible | `_GroupBox1` |
| `_RadioButton8` | `RadioButton` | - | أنا فقط | RW/Enabled/Visible | `_GroupBox3` |
| `_RadioButton9` | `RadioButton` | - | القسم | RW/Enabled/Visible | `_GroupBox3` |
| `_RadioButton10` | `RadioButton` | - | الإدارة | RW/Enabled/Visible | `_GroupBox3` |
| `_RadioButton11` | `RadioButton` | - | الكل | RW/Enabled/Visible | `_GroupBox3` |
| `_RadioButton12` | `RadioButton` | - | مخصص | RW/Enabled/Visible | `_GroupBox4` |
| `_RadioButton13` | `RadioButton` | - | وارد سري | RW/Enabled/Visible | `_GroupBox4` |
| `_RadioButton14` | `RadioButton` | - | وارد عام | RW/Enabled/Visible | `_GroupBox4` |
| `_emplo_name` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupBox5` |
| `_s_place_kind` | `ComboBox` | - | - [Items(11): Microsoft Sans Serif / Button7 / Tahoma / Label6 / اسم الموظف / emplo_name] | RW/Enabled/Visible | `_GroupBox5` |
| `_RadioButton6` | `RadioButton` | - | المراسلات الداخلية | RW/Enabled/Visible | `_GroupBox2` |
| `_RadioButton4` | `RadioButton` | - | الأرشفة الإلكترونية | RW/Enabled/Visible | `_GroupBox6` |
| `_DTP2` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_GroupBox5` |
| `_date_to` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_GroupBox5` |
| `_DTP1` | `DateTimePicker` | - | - | RW/Enabled/Visible | `_GroupBox5` |
| `_date_from` | `MaskedTextBox` | - | - | RW/Enabled/Visible | `_GroupBox5` |
| `_reng` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupBox5` |
| `_UserCreated` | `MaskedTextBox` | - | - | RW/Disabled/Visible | `_GroupBox5` |
| `_emplo_id` | `MaskedTextBox` | - | - | RW/Disabled/Visible | `_GroupBox5` |

### ج) الأزرار وقوائم الإجراءات (17 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button6` | `Button` | - | Enabled / Visible | `-` |
| `_Button9` | `Button` | تحديث | Enabled / Visible | `_GroupBox1` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_GroupBox4` |
| `_RadioButton3` | `RadioButton` | مخصص | Enabled / Visible | `_GroupBox1` |
| `_RadioButton2` | `RadioButton` | صادر سري | Enabled / Visible | `_GroupBox1` |
| `_RadioButton1` | `RadioButton` | صادر عام | Enabled / Visible | `_GroupBox1` |
| `_RadioButton8` | `RadioButton` | أنا فقط | Enabled / Visible | `_GroupBox3` |
| `_RadioButton9` | `RadioButton` | القسم | Enabled / Visible | `_GroupBox3` |
| `_RadioButton10` | `RadioButton` | الإدارة | Enabled / Visible | `_GroupBox3` |
| `_RadioButton11` | `RadioButton` | الكل | Enabled / Visible | `_GroupBox3` |
| `_RadioButton12` | `RadioButton` | مخصص | Enabled / Visible | `_GroupBox4` |
| `_RadioButton13` | `RadioButton` | وارد سري | Enabled / Visible | `_GroupBox4` |
| `_RadioButton14` | `RadioButton` | وارد عام | Enabled / Visible | `_GroupBox4` |
| `_Button7` | `Button` | - | Enabled / Visible | `_GroupBox5` |
| `_Button8` | `Button` | - | Enabled / Visible | `_GroupBox5` |
| `_RadioButton6` | `RadioButton` | المراسلات الداخلية | Enabled / Visible | `_GroupBox2` |
| `_RadioButton4` | `RadioButton` | الأرشفة الإلكترونية | Enabled / Visible | `_GroupBox6` |

---

## SCR-104: إرسال بريد إلكتروني (`SendEMail1`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-104` |
| **2. الاسم العربي / الإنجليزي** | إرسال بريد إلكتروني / Send Email (عنوان النافذة الأصلي: `إرسال بريد إلكتروني`) |
| **3. الوحدة الوظيفية (Module)** | MOD-08: البريد الإلكتروني والرسائل القصيرة SMS |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> SendEMail1` |
| **5. الغرض الوظيفي (Purpose)** | إنشاء وإرسال بريد إلكتروني عبر SMTP مع مرفقات وتسجيل السجل في mail_out |
| **6. نوع الشاشة (Screen Type)** | Messaging Form |
| **7. أقسام التخطيط (Layout Sections)** | _M2 [GroupControl: المرفقات] &#124; _M3 [GroupControl: تفاصيل الرسالة] |
| **8. ملخص الحقول (Fields)** | الإجمالي 9: _Attachment_ListBox، _MailSubject، _MessageBody، _id_ky، _tabel_kind، _kind_out، _Attachment، _uniq2، _ReseverEmail |
| **9. أنواع الحقول (Field Types)** | ListBox، TextEdit، MemoEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 7: _DeleteSelectedAttachment: حذف المحدد &#124; _AddNewAttachment: ... إضافة ملفات &#124; _SimpleButton1: إضافة المستقبلين &#124; _SendMassege: إرسال الرسالة &#124; _CancelSendAsync: إلغاء الأمر &#124; _PreveiwMassege: استعراض الرسالة &#124; _Btclose: إغلاق |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_DataGrid1 (DataGridView)] |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: mailfiles, maillist, tamem &#124; حوارات تنبيه/تأكيد (3 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | تم إرسال البريد بنجاح .. &#124;&#124; الإنترنت غير متصل &#124;&#124; توثيق الإرسال |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (5): _PictureBox1، _PreveiwMassege، _DataGrid1، _Attachment، _uniq2 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(hikal, e_email=', '); DLookup(hikal, u_nom=', '); GlobalVariables2.emplo_id; GlobalVariables2.form_kind; GlobalVariables2.GeneralHjDate; GlobalVariables2.morfak_nom; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: mailfiles, maillist, sader, tamem, wared &#124; تفتح: mailfiles, maillist, tamem &#124; جداول DB: mail_out، morfakat |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (9 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_Attachment_ListBox` | `ListBox` | - | - | RW/Enabled/Visible | `_M2` |
| `_MailSubject` | `TextEdit` | - | - | RW/Enabled/Visible | `_M3` |
| `_MessageBody` | `MemoEdit` | - | - | RW/Enabled/Visible | `_M3` |
| `_id_ky` | `TextEdit` | - | - | RW/Enabled/Visible | `_M3` |
| `_tabel_kind` | `TextEdit` | - | - | RW/Enabled/Visible | `_M3` |
| `_kind_out` | `TextEdit` | - | - | RW/Enabled/Visible | `_M3` |
| `_Attachment` | `MemoEdit` | - | - | RW/Enabled/Hidden | `_M3` |
| `_uniq2` | `MemoEdit` | - | - | RW/Enabled/Hidden | `_M3` |
| `_ReseverEmail` | `MemoEdit` | - | - | RW/Enabled/Visible | `_M3` |

### ج) الأزرار وقوائم الإجراءات (7 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_DeleteSelectedAttachment` | `SimpleButton` | حذف المحدد | Enabled / Visible | `_M2` |
| `_AddNewAttachment` | `SimpleButton` | ... إضافة ملفات | Enabled / Visible | `_M2` |
| `_SimpleButton1` | `SimpleButton` | إضافة المستقبلين | Enabled / Visible | `_M3` |
| `_SendMassege` | `SimpleButton` | إرسال الرسالة | Enabled / Visible | `_CancelSendAsync` |
| `_CancelSendAsync` | `SimpleButton` | إلغاء الأمر | Enabled / Visible | `_PreveiwMassege` |
| `_PreveiwMassege` | `SimpleButton` | استعراض الرسالة | Enabled / Hidden | `_Panel1` |
| `_Btclose` | `SimpleButton` | إغلاق | Enabled / Visible | `_PictureBox1` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `SELECT memo2 as [ملاحظات],bayan as [البيان], namee as [الاسم] FROM morfakat WHERE w_s_kind='`
- `INSERT INTO mail_out (tabel_kind,id_ky,from_u_nom,to_u_nom,to_edara,to_kesm_name,to_emplo_name,Attachment,ReseverEmail,MailSubject,MessageBody,date_out,time_out,date_out_h)values (@tabel_kind,@id_ky,@from_u_nom,@to_u_nom...`

---

## SCR-105: اختيار المرسل إليهم (بريد) (`maillist`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-105` |
| **2. الاسم العربي / الإنجليزي** | اختيار المرسل إليهم (بريد) / Email Recipients Picker (عنوان النافذة الأصلي: `اختيار المرسل إليهم`) |
| **3. الوحدة الوظيفية (Module)** | MOD-08: البريد الإلكتروني والرسائل القصيرة SMS |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> SendEMail1 -> maillist` |
| **5. الغرض الوظيفي (Purpose)** | اختيار الموظفين من جدول hikal لإرسال البريد الإلكتروني |
| **6. نوع الشاشة (Screen Type)** | Picker Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl2 [GroupControl: اختر الجهة بالنقر المزدج] &#124; _GroupControl1 [GroupControl: الجهات المختارة] |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _ME1 |
| **9. أنواع الحقول (Field Types)** | MemoEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 4: _SimpleButton1: تحديث الجهات &#124; _SimpleButton2: مسح المختارة &#124; _SimpleButton3: إلغاء الأمر &#124; _SimpleButton4: اعتماد المختارة |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)] &#124; الأعمدة (4): الموظف (emplo_name)، القسم (kesm_name)، الإدارة (edara)، البريد الإلكتروني (e_email) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: SendEMail1 &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | إرسال لعدة جهات |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: SendEMail1 &#124; تفتح: SendEMail1 &#124; جداول DB: hikal |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_ME1` | `MemoEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (4 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton1` | `SimpleButton` | تحديث الجهات | Enabled / Visible | `_SimpleButton2` |
| `_SimpleButton2` | `SimpleButton` | مسح المختارة | Enabled / Visible | `_SimpleButton3` |
| `_SimpleButton3` | `SimpleButton` | إلغاء الأمر | Enabled / Visible | `_SimpleButton4` |
| `_SimpleButton4` | `SimpleButton` | اعتماد المختارة | Enabled / Visible | `__SELF__` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_colengaz` | `GridColumn` | الموظف | `emplo_name` | Visible / Default |
| `_coledara` | `GridColumn` | القسم | `kesm_name` | Visible / Default |
| `_colkesm_s` | `GridColumn` | الإدارة | `edara` | Visible / Default |
| `_GridColumn1` | `GridColumn` | البريد الإلكتروني | `e_email` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `select * from hikal`

---

## SCR-106: إضافة مرفقات البريد (`mailfiles`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-106` |
| **2. الاسم العربي / الإنجليزي** | إضافة مرفقات البريد / Email Attachments Picker (عنوان النافذة الأصلي: `إضافة المرفقات`) |
| **3. الوحدة الوظيفية (Module)** | MOD-08: البريد الإلكتروني والرسائل القصيرة SMS |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> SendEMail1 -> mailfiles` |
| **5. الغرض الوظيفي (Purpose)** | انتقاء مرفقات من جدول Tb_Files لإرفاقها بالبريد الإلكتروني |
| **6. نوع الشاشة (Screen Type)** | Picker Dialog |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl2 [GroupControl: اختر الملف بالنقر المزدج] &#124; _GroupControl1 [GroupControl: الجهات المختارة] |
| **8. ملخص الحقول (Fields)** | الإجمالي 8: _ME1، _fil، _oto2، _ME2، _uniq2، _form_log، _id_ky، _tbl_kind |
| **9. أنواع الحقول (Field Types)** | MemoEdit، TextEdit، TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _GridView3 (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 7: _SimpleButton1: تحديث المرفقات &#124; _SimpleButton2: مسح المختارة &#124; _SimpleButton3: إلغاء الأمر &#124; _SimpleButton4: اعتماد المختارة &#124; _SimpleButton5 &#124; _SimpleButton6 &#124; _SimpleButton8 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridView1 (GridControl)، _GridView3 (GridView)] &#124; الأعمدة (6): اسم المرفق (FileName)، نوع المرفق (exctenseions)، خصائص المرفق (Descriptions)، تاريخ الإضافة (Date_Add)، GridColumn1 (oto)، GridColumn1 (FileNameUnique) |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: SendEMail1 |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (6): _ME2، _uniq2، _form_log، _id_ky، _tbl_kind، _PdfViewer1 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: SendEMail1 &#124; تفتح: SendEMail1 &#124; جداول DB: Tb_Files |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (8 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_ME1` | `MemoEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_fil` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_oto2` | `TextEdit` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_ME2` | `MemoEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_uniq2` | `MemoEdit` | - | - | RW/Enabled/Hidden | `_GroupControl1` |
| `_form_log` | `TextBox` | - | - | RW/Enabled/Hidden | `__SELF__` |
| `_id_ky` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl2` |
| `_tbl_kind` | `TextBox` | - | - | RW/Enabled/Hidden | `_GroupControl2` |

### ج) الأزرار وقوائم الإجراءات (7 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton1` | `SimpleButton` | تحديث المرفقات | Enabled / Visible | `_SimpleButton2` |
| `_SimpleButton2` | `SimpleButton` | مسح المختارة | Enabled / Visible | `_SimpleButton3` |
| `_SimpleButton3` | `SimpleButton` | إلغاء الأمر | Enabled / Visible | `_SimpleButton4` |
| `_SimpleButton4` | `SimpleButton` | اعتماد المختارة | Enabled / Visible | `_SimpleButton5` |
| `_SimpleButton5` | `SimpleButton` | - | Enabled / Visible | `_SimpleButton6` |
| `_SimpleButton6` | `SimpleButton` | - | Enabled / Visible | `_SimpleButton8` |
| `_SimpleButton8` | `SimpleButton` | - | Enabled / Visible | `_PictureBox1` |

### د) أعمدة الشبكات المعرّفة في المصمم (6 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_colFileName` | `GridColumn` | اسم المرفق | `FileName` | Visible / Default |
| `_colFileType` | `GridColumn` | نوع المرفق | `exctenseions` | Visible / Default |
| `_colFileinfo` | `GridColumn` | خصائص المرفق | `Descriptions` | Visible / Default |
| `_colFileSize` | `GridColumn` | تاريخ الإضافة | `Date_Add` | Visible / Default |
| `_autoId` | `GridColumn` | GridColumn1 | `oto` | Visible / Default |
| `_FileNameUnique` | `GridColumn` | GridColumn1 | `FileNameUnique` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 3 استعلاماً)
- `SELECT * FROM Tb_Files WHERE tbl_kind ='`
- `SELECT files2 FROM Tb_Files WHERE autoId='`
- `SELECT files2 FROM Tb_Files WHERE autoId='`

---

## SCR-107: رسائل البريد الإلكتروني الواردة (`t_outlook`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-107` |
| **2. الاسم العربي / الإنجليزي** | رسائل البريد الإلكتروني الواردة / Outlook / Incoming Mail Monitor (عنوان النافذة الأصلي: `رسائل البريد الإلكتروني`) |
| **3. الوحدة الوظيفية (Module)** | MOD-08: البريد الإلكتروني والرسائل القصيرة SMS |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> new_sader -> t_outlook` |
| **5. الغرض الوظيفي (Purpose)** | عرض رسائل البريد الإلكتروني من جدول e_mail وتحويلها إلى وارد أو صادر أو تعميم |
| **6. نوع الشاشة (Screen Type)** | Inbox Viewer |
| **7. أقسام التخطيط (Layout Sections)** | _SplitContainerControl1 [SplitContainerControl: SplitContainerControl1] &#124; _SplitContainerControl2 [SplitContainerControl: SplitContainerControl2] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: إنساء وارد لهذه المستندات] &#124; _إنشاءصادرلهذهالمستنداتToolStripMenuItem [ToolStripMenuItem: إنشاء صادر لهذه المستندات] &#124; _إرسالهذهالمستنداتبريدإلكترونيToolStripMenuItem [ToolStripMenuItem: إرسال هذه المستندات بريد ... |
| **8. ملخص الحقول (Fields)** | الإجمالي 11: _repositoryItemImageComboBox1، _repositoryItemImageComboBox2، _repositoryItemImageComboBox3، _repositoryItemDateEdit1، _repositoryItemImageComboBox4، _Spt1، _s_body، _s_subject، _s_from، _s_email، _kind |
| **9. أنواع الحقول (Field Types)** | RepositoryItemImageComboBox، RepositoryItemDateEdit، SpinEdit، MemoEdit، TextEdit، ComboBoxEdit |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 11: _SimpleButton2: عرض الرسائل &#124; _biOpen: &Open Item &#124; _biDelete: &Delete Item &#124; _biRead: &Mark as Read &#124; _zoom: تكبير &#124; _SimpleButton3: تدوير &#124; _ToolStripMenuItem1: إنساء وارد لهذه المستندات &#124; _إنشاءصادرلهذهالمستنداتToolStripMenuItem: إنشاء صادر لهذه المستندات &#124; _إرسالهذهالمستنداتبريدإلكترونيToolStripMenuItem: إرسال هذه المستندات بريد إلكتروني &#124; _SimpleButton6 &#124; _SimpleButton1: إغلاق |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_gridControl1 (GridControl)، _gridView1 (GridView)، _ListView1 (ListView)] &#124; الأعمدة (14): Priority (Priority_m)، Read (Read_m)، Attachment (Attachment_m)، العنوان (Subject_m)، مرسل من (From_m)، To (to_m)، Sent (Sent_m)، تاريخ الوصول (Received_m)، Flag (Flag_m)، nom، GridColumn11 (body_m)، GridColumn12 (id_m)، id_path، From_email |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _repositoryItemImageComboBox1، _repositoryItemImageComboBox2، _repositoryItemImageComboBox3، _repositoryItemDateEdit1، _repositoryItemImageComboBox4، _kind |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: frm_attchmentsMange_2, g_mainform, new_sader, new_wared, Process.Start(), tamem |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (1): _PdfViewer1 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_7, prop); DLookup(prop, ef_7a, prop); DLookup(prop, ef_7ap, prop); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u_arch_kind; GlobalVariables2.u_arch_path_g; GlobalVariables2.u_level; GlobalVariables2.u_sader_add; GlobalVariables2.u_tam_02; GlobalVariables2.u_wared_add; GlobalVariables2.user_edara; GlobalVariables2.us... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: new_sader, new_wared &#124; تفتح: frm_attchmentsMange_2, g_mainform, new_sader, new_wared, Process.Start(), tamem &#124; جداول DB: e_mail &#124; برامج خارجية/عمليات: Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (11 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_repositoryItemImageComboBox1` | `RepositoryItemImageComboBox` | - | - | RW/Enabled/Visible | `-` |
| `_repositoryItemImageComboBox2` | `RepositoryItemImageComboBox` | - | - | RW/Enabled/Visible | `-` |
| `_repositoryItemImageComboBox3` | `RepositoryItemImageComboBox` | - | - | RW/Enabled/Visible | `-` |
| `_repositoryItemDateEdit1` | `RepositoryItemDateEdit` | - | - | RW/Enabled/Visible | `-` |
| `_repositoryItemImageComboBox4` | `RepositoryItemImageComboBox` | - | - | RW/Enabled/Visible | `-` |
| `_Spt1` | `SpinEdit` | - | - | RW/Enabled/Visible | `_SplitContainerControl1` |
| `_s_body` | `MemoEdit` | - | - | RW/Enabled/Visible | `_SplitContainerControl2` |
| `_s_subject` | `TextEdit` | - | - | RW/Enabled/Visible | `_SplitContainerControl2` |
| `_s_from` | `TextEdit` | - | - | RW/Enabled/Visible | `_SplitContainerControl2` |
| `_s_email` | `TextEdit` | - | - | RW/Enabled/Visible | `_SplitContainerControl2` |
| `_kind` | `ComboBoxEdit` | - | - | RW/Enabled/Visible | `_SplitContainerControl1` |

### ج) الأزرار وقوائم الإجراءات (11 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton2` | `SimpleButton` | عرض الرسائل | Enabled / Visible | `_SplitContainerControl1` |
| `_biOpen` | `BarButtonItem` | &Open Item | Enabled / Visible | `-` |
| `_biDelete` | `BarButtonItem` | &Delete Item | Enabled / Visible | `-` |
| `_biRead` | `BarButtonItem` | &Mark as Read | Enabled / Visible | `-` |
| `_zoom` | `SimpleButton` | تكبير | Enabled / Visible | `_SplitContainerControl1` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_SplitContainerControl1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | إنساء وارد لهذه المستندات | Enabled / Visible | `_ContextMenuStrip1` |
| `_إنشاءصادرلهذهالمستنداتToolStripMenuItem` | `ToolStripMenuItem` | إنشاء صادر لهذه المستندات | Enabled / Visible | `_ContextMenuStrip1` |
| `_إرسالهذهالمستنداتبريدإلكترونيToolStripMenuItem` | `ToolStripMenuItem` | إرسال هذه المستندات بريد إلكتروني | Enabled / Visible | `_ContextMenuStrip1` |
| `_SimpleButton6` | `SimpleButton` | - | Enabled / Visible | `_SplitContainerControl1` |
| `_SimpleButton1` | `SimpleButton` | إغلاق | Enabled / Visible | `_SplitContainerControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (14 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_gridColumn1` | `GridColumn` | Priority | `Priority_m` | Visible / Default |
| `_gridColumn2` | `GridColumn` | Read | `Read_m` | Visible / Default |
| `_gridColumn3` | `GridColumn` | Attachment | `Attachment_m` | Visible / Default |
| `_gridColumn4` | `GridColumn` | العنوان | `Subject_m` | Visible / Default |
| `_gridColumn5` | `GridColumn` | مرسل من | `From_m` | Visible / Default |
| `_gridColumn6` | `GridColumn` | To | `to_m` | Visible / Default |
| `_gridColumn7` | `GridColumn` | Sent | `Sent_m` | Visible / Default |
| `_gridColumn8` | `GridColumn` | تاريخ الوصول | `Received_m` | Visible / Default |
| `_gridColumn9` | `GridColumn` | Flag | `Flag_m` | Visible / Default |
| `_GridColumn10` | `GridColumn` | nom | `nom` | Visible / Default |
| `_GridColumn11` | `GridColumn` | GridColumn11 | `body_m` | Visible / Default |
| `_GridColumn12` | `GridColumn` | GridColumn12 | `id_m` | Visible / Default |
| `_GridColumn13` | `GridColumn` | id_path | `id_path` | Visible / Default |
| `_From_email` | `GridColumn` | From_email | `From_email` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT * FROM e_mail`

---

## SCR-108: إرسال رسائل الجوال SMS (`sendsms`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-108` |
| **2. الاسم العربي / الإنجليزي** | إرسال رسائل الجوال SMS / Send SMS (Mobily.ws) (عنوان النافذة الأصلي: `رسائل الجوال`) |
| **3. الوحدة الوظيفية (Module)** | MOD-08: البريد الإلكتروني والرسائل القصيرة SMS |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> tamem -> sendsms` |
| **5. الغرض الوظيفي (Purpose)** | إرسال رسائل SMS عبر مزود mobily.ws باستخدام القوالب وتسجيلها في sms_out |
| **6. نوع الشاشة (Screen Type)** | Messaging Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: sendsms) |
| **8. ملخص الحقول (Fields)** | الإجمالي 5: _txtNumbers، _txtMessage، _TxtSender، _kind0، _temp1 |
| **9. أنواع الحقول (Field Types)** | TextBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _lblNumbers [محسوب: Numbers] |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 4: _button1: Send SMS &#124; _Button3: إرسال &#124; _Button10: إغلاق &#124; _Button2: Button2 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_List2 (ListView)] |
| **15. الفلاتر (Filters)** | _temp1 |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة &#124; حوارات تنبيه/تأكيد (16 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | الجوال غير موجود &#124;&#124; كلمة السر خاطئة &#124;&#124; تم إرسال الرسالة بنجاح &#124;&#124; إن رصيدك لدى موبايلي قد إنتهى ولم يعد به أي رسائل. (لحل المشكلة قم بشحن رصيدك من الرسائل ل... &#124;&#124; إن رصيدك الحالي لا يكفي لإتمام عملية الإرسال. (لحل المشكلة قم بشحن رصيدك من الرسائل لدى مو... &#124;&#124; إن إسم المستخدم الذي إستخدمته للدخول إلى حساب الرسائل غير صحيح (تأكد من أن إسم المستخدم ال... &#124;&#124; هناك خطأ في كلمة المرور (تأكد من أن كلمة الم... |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _kind0، _Button2 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(hikal, emplo_name=', '); DLookup(prop, mobile_name, prop); DLookup(prop, mobile_pass, prop); DLookup(sms_temp, temp_id= ', '); DLookup(temp_id, mobile_sender, prop); GlobalVariables2.emplo_name_in; mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: sader, tamem, tawgih_sader, tawgih_tamem, tawgih_wared, wared &#124; جداول DB: sms_out |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (5 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txtNumbers` | `TextBox` | - | - | RW/Enabled/Visible | `_Label4` |
| `_txtMessage` | `TextBox` | - | - | RW/Enabled/Visible | `_Label5` |
| `_TxtSender` | `TextBox` | - | - | RW/Disabled/Visible | `_txtMessage` |
| `_kind0` | `TextBox` | - | - | RW/Enabled/Hidden | `_Label9` |
| `_temp1` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label10` |

### ج) الأزرار وقوائم الإجراءات (4 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_button1` | `Button` | Send SMS | Enabled / Visible | `-` |
| `_Button3` | `Button` | إرسال | Enabled / Visible | `_Button10` |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_List2` |
| `_Button2` | `Button` | Button2 | Enabled / Hidden | `__SELF__` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `INSERT INTO sms_out (emplo_name,U_username,sms,to_emplo_name,numbers,numbersall,send_date,txtMessage)values (@emplo_name,@U_username,@sms,@to_emplo_name,@numbers,@numbersall,@send_date,@txtMessage)`

---

## SCR-109: قوالب رسائل الجوال (`sms_temp`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-109` |
| **2. الاسم العربي / الإنجليزي** | قوالب رسائل الجوال / SMS Templates CRUD (عنوان النافذة الأصلي: `قوالب رسائل الجوال`) |
| **3. الوحدة الوظيفية (Module)** | MOD-08: البريد الإلكتروني والرسائل القصيرة SMS |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> props -> sms_temp` |
| **5. الغرض الوظيفي (Purpose)** | إدارة قوالب الرسائل النصية في جدول sms_temp |
| **6. نوع الشاشة (Screen Type)** | Lookup CRUD |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: sms_temp) |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _oto، _temp_id، _temp_desc |
| **9. أنواع الحقول (Field Types)** | DataGridViewTextBoxColumn |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _Button2: حفظ &#124; _dell |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_DataGridView1 (DataGridView)] &#124; الأعمدة (4): حذف، _oto، اسم القالب، نص القالب |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: msgbox_3 |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (1): _oto |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: props &#124; تفتح: msgbox_3 &#124; جداول DB: sms_temp |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_oto` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Hidden | `_DataGridView1` |
| `_temp_id` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `_DataGridView1` |
| `_temp_desc` | `DataGridViewTextBoxColumn` | - | - | RW/Enabled/Visible | `_DataGridView1` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button2` | `Button` | حفظ | Enabled / Visible | `_DataGridView1` |
| `_dell` | `DataGridViewButtonColumn` | - | Enabled / Visible | `_DataGridView1` |

### د) أعمدة الشبكات المعرّفة في المصمم (4 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_dell` | `DataGridViewButtonColumn` | حذف | `-` | Visible / Default |
| `_oto` | `DataGridViewTextBoxColumn` | - | `-` | Hidden / Default |
| `_temp_id` | `DataGridViewTextBoxColumn` | اسم القالب | `-` | Visible / Default |
| `_temp_desc` | `DataGridViewTextBoxColumn` | نص القالب | `-` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `DELETE FROM sms_temp WHERE oto='`

---

## SCR-110: شاشة دخول قديمة (Admin) (`Admin`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-110` |
| **2. الاسم العربي / الإنجليزي** | شاشة دخول قديمة (Admin) / Legacy Admin Login (عنوان النافذة الأصلي: `Login`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | شاشة دخول موروثة من نظام قديم (stor1) غير مربوطة بأي مسار |
| **6. نوع الشاشة (Screen Type)** | Orphan Form (Dead) |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: Admin) |
| **8. ملخص الحقول (Fields)** | الإجمالي 2: _txt_userName، _txt_Password |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _PasswordLabel=[REDACTED - قيمة محمية في المصمم] |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 2: _btn_ok: &OK &#124; _btn_cancel: &Cancel |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) |
| **23. أدلة الدور والصلاحيات (Role/Access)** | Mod_General.App_Arabic_Lanquage; Mod_General.recSetting; UserInformations.AllowAdd; UserInformations.allowdelete; UserInformations.AlowUpdate; UserInformations.EditImages; UserInformations.User_ID; UserInformations.User_Pwd; UserInformations.user_UId; UserInformations.users_add_Groups; UserInformations.UsrName |
| **24. الاعتماديات والجداول (Dependencies)** | جداول DB: Tb_Setting، Tb_Users |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (2 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt_userName` | `TextBox` | - | - | RW/Enabled/Visible | `_txt_Password` |
| `_txt_Password` | `TextBox` | - | (كلمة مرور - فارغ) | RW/Enabled/Visible | `_btn_ok` |

### ج) الأزرار وقوائم الإجراءات (2 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_ok` | `Button` | &OK | Enabled / Visible | `_btn_cancel` |
| `_btn_cancel` | `Button` | &Cancel | Enabled / Visible | `-` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 2 استعلاماً)
- `SELECT Id, UsrName, AllowAdd, AlowUpdate, EditImages,allowdelete, User_Id, User_Pwd FROM Tb_Users where USER_ID ='`
- `select * from Tb_Setting`

---

## SCR-111: تفعيل البرنامج (غير مربوط) (`regest`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-111` |
| **2. الاسم العربي / الإنجليزي** | تفعيل البرنامج (غير مربوط) / Software Activation (عنوان النافذة الأصلي: `تفعيل البرنامج`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | نموذج تفعيل بالبصمة العتادية (MAC/CPU/Disk) معطّل الوصول إليه |
| **6. نوع الشاشة (Screen Type)** | Orphan Form (Dead) |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: regest) |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _taf [0]، _te2 [0]، _Te1 |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | _taf='0' &#124; _te2='0' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _te2 (RO+Disabled) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 4: _Button1: تفعيل بعد الشراء &#124; _Button2: إلغاء الأمر &#124; _LinkLabel2: www.kwidesoft.com &#124; _Button3: تجريبي |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: contorolform |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) &#124; عناصر مخفية افتراضياً (2): _Button3، _Te1 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تفتح: contorolform &#124; جداول DB: sader |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_taf` | `TextBox` | - | 0 | RW/Enabled/Visible | `_Panel2` |
| `_te2` | `TextBox` | - | 0 | RO/Disabled/Visible | `_Label1` |
| `_Te1` | `TextBox` | - | - | RW/Enabled/Hidden | `_PictureBox6` |

### ج) الأزرار وقوائم الإجراءات (4 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | تفعيل بعد الشراء | Enabled / Visible | `_Panel2` |
| `_Button2` | `Button` | إلغاء الأمر | Enabled / Visible | `_Panel2` |
| `_LinkLabel2` | `LinkLabel` | www.kwidesoft.com | Enabled / Visible | `__SELF__` |
| `_Button3` | `Button` | تجريبي | Enabled / Hidden | `_Panel2` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT MIN(s_b_date) AS Expr1 FROM sader`

---

## SCR-112: الأرشفة الخاصة (نسخة مهجورة) (`GornalArchiveIn`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-112` |
| **2. الاسم العربي / الإنجليزي** | الأرشفة الخاصة (نسخة مهجورة) / Legacy Special Archive (عنوان النافذة الأصلي: `الأرشفة الخاصة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | نسخة أقدم من شاشة الأرشفة الخاصة للقيود غير مستدعاة من أي قائمة |
| **6. نوع الشاشة (Screen Type)** | Orphan Form (Dead) |
| **7. أقسام التخطيط (Layout Sections)** | _GroupControl1 [GroupControl: بيانات المرفق] &#124; _إضافةمجموعةسجلالواردToolStripMenuItem [ToolStripMenuItem: تجهيز المستند] &#124; _ToolStripMenuItem1 [ToolStripMenuItem: إضافة مستندات أرشيف لهذا المجلد] |
| **8. ملخص الحقول (Fields)** | الإجمالي 23: _txt_FileName، _txt_autoId، _txt_Descriptions، _txt_FileNameUnique، _doc_id2، _tbl_kind، _lvl، _txt_FileNameUniques، _Extenstionss، _id، _w_s، _p_name، _msg، _inout، _atten [CheckBox1]، _atten_dys، _atten_date، _atten_date_h، _date_add، _GornalID، _GornalMovment، _GornalYear |
| **9. أنواع الحقول (Field Types)** | TextEdit، MemoEdit، ComboBoxEdit، CheckBox، TextBox، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | يتضمن تحققاً برمجياً من حقول محددة كما يظهر في رسائل التحقق (IL)؛ باقي الحقول اختيارية أو بدون قيد قاعدة بيانات |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _txt_autoId (ReadOnly)، _txt_FileNameUnique (ReadOnly)، _doc_id2 (ReadOnly)، _tbl_kind (ReadOnly)، _txt_FileNameUniques (ReadOnly)، _Extenstionss (ReadOnly)، _inout (ReadOnly) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 12: _btn_save: حفظ &#124; _btn_Delete: حذف &#124; _btn_Attach: ارفاق مستند موجود &#124; _btn_scannner: سحب بالماسح &#124; _btn_ok: إغلاق &#124; _btn_Editattachments: معاينه خارجية &#124; _SimpleButton2: محتويات الملف الحالي &#124; _SimpleButton3: تدوير &#124; _zoom: تكبير &#124; _إضافةمجموعةسجلالواردToolStripMenuItem: تجهيز المستند &#124; _ToolStripMenuItem1: إضافة مستندات أرشيف لهذا المجلد &#124; _SimpleButton4: إضافة صلاحيات مستخدمين لهذا للمستند |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_GridControl1 (GridControl)، _GridView1 (GridView)] &#124; الأعمدة (9): GridColumn3 (autoId)، تاريخ الإضافة (Date_Add)، تاريخ الأرشفة (Date_Add)، توضيح (Descriptions)، autoId، رقم الحركة (folder2)، الموضوع (mawdoo)، رقم القيد (folder1)، السنة (folder3) |
| **15. الفلاتر (Filters)** | [صف التصفية التلقائي ShowAutoFilterRow مفعل] _lvl، _atten (CheckBox1)، _GornalMovment، _GornalYear |
| **16. سلوك البحث (Search Behavior)** | بحث تفاعلي فوري داخل الشبكة (AutoFilterRow / AllowIncrementalSearch) |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: add_u_arch, arc_atten, arch_folder, g_mainform, msgbox_3, print_arch, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe) &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | error &#124;&#124; يجب اختيار قيد لعرض بياناته |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) &#124; عناصر مخفية افتراضياً (22): _txt_FileName، _txt_autoId، _txt_Descriptions، _txt_FileNameUnique، _doc_id2، _tbl_kind |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_sal, props); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.u_arch_03; GlobalVariables2.u_arch_04; GlobalVariables2.u_arch_05; GlobalVariables2.u_arch_06; GlobalVariables2.u_arch_kind; GlobalVariables2.u_arch_path_g; GlobalVariables2.u_date_kind; GlobalVariables2.u_faw_04; GlobalVariables2.u_faw_05; GlobalVariables2.u_... |
| **24. الاعتماديات والجداول (Dependencies)** | تفتح: add_u_arch, arc_atten, arch_folder, g_mainform, msgbox_3, print_arch, Process.Start(), Process.Start(\), Process.Start(\Scanner.exe) &#124; جداول DB: arch_user، kesm، Tb_Files &#124; برامج خارجية/عمليات: Process.Start(\Scanner.exe); Process.Start(\); Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (23 عنصراً)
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
| `_GornalID` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_GornalMovment` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_GornalYear` | `ComboBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |
| `_GornalMemo` | `TextBox` | - | - | RW/Enabled/Visible | `_GroupControl1` |

### ج) الأزرار وقوائم الإجراءات (12 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_btn_save` | `SimpleButton` | حفظ | Disabled / Visible | `_GroupControl1` |
| `_btn_Delete` | `SimpleButton` | حذف | Disabled / Visible | `_GroupControl1` |
| `_btn_Attach` | `SimpleButton` | ارفاق مستند موجود | Enabled / Visible | `_GroupControl1` |
| `_btn_scannner` | `SimpleButton` | سحب بالماسح | Enabled / Visible | `_GroupControl1` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_GroupControl1` |
| `_btn_Editattachments` | `SimpleButton` | معاينه خارجية | Disabled / Visible | `_GroupControl1` |
| `_SimpleButton2` | `SimpleButton` | محتويات الملف الحالي | Enabled / Visible | `_GroupControl1` |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_Panel2` |
| `_zoom` | `SimpleButton` | تكبير | Enabled / Visible | `_SimpleButton3` |
| `_إضافةمجموعةسجلالواردToolStripMenuItem` | `ToolStripMenuItem` | تجهيز المستند | Enabled / Visible | `_ContextMenuStrip1` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | إضافة مستندات أرشيف لهذا المجلد | Enabled / Visible | `_ContextMenuStrip2` |
| `_SimpleButton4` | `SimpleButton` | إضافة صلاحيات مستخدمين لهذا للمستند | Enabled / Hidden | `_GroupControl1` |

### د) أعمدة الشبكات المعرّفة في المصمم (9 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_GridColumn3` | `GridColumn` | GridColumn3 | `autoId` | Visible / Default |
| `_GridColumn5` | `GridColumn` | تاريخ الإضافة | `Date_Add` | Visible / Default |
| `_GridColumn2` | `GridColumn` | تاريخ الأرشفة | `Date_Add` | Visible / Default |
| `_GridColumn1` | `GridColumn` | توضيح | `Descriptions` | Visible / Default |
| `_ColautoId` | `GridColumn` | autoId | `autoId` | Visible / Default |
| `_folder2` | `GridColumn` | رقم الحركة | `folder2` | Visible / Default |
| `_mawdoog` | `GridColumn` | الموضوع | `mawdoo` | Visible / Default |
| `_folder1` | `GridColumn` | رقم القيد | `folder1` | Visible / Default |
| `_folder3` | `GridColumn` | السنة | `folder3` | Visible / Default |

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

## SCR-113: بحث في القيود المحاسبية (`koyod`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-113` |
| **2. الاسم العربي / الإنجليزي** | بحث في القيود المحاسبية / Journal Entries Search (عنوان النافذة الأصلي: `بحث في القيود`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | شاشة بحث محاسبي موروثة مخفية كلياً عن المسارات |
| **6. نوع الشاشة (Screen Type)** | Orphan Form (Dead) |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: koyod) |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _k، _yr، _hr |
| **9. أنواع الحقول (Field Types)** | TextEdit، ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 7: _SimpleButton3: تدوير &#124; _zoom: تكبير &#124; _btn_ok: إغلاق &#124; _Button6: بحث &#124; _SimpleButton4: طباعة الكل &#124; _SimpleButton2: طباعة سريعة &#124; _SimpleButton1: فتح خارجي |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_ListView1 (ListView)] |
| **15. الفلاتر (Filters)** | _yr، _hr |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | فرز تفاعلي عبر رؤوس الأعمدة (GridView/ListView) |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: print_k, Process.Start() |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(' and U_username=', '); GlobalVariables2.emplo_name_in; GlobalVariables2.u_acc_path; GlobalVariables2.u_acc02; GlobalVariables2.u_acc03 |
| **24. الاعتماديات والجداول (Dependencies)** | تفتح: print_k, Process.Start() &#124; برامج خارجية/عمليات: Process.Start() |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_k` | `TextEdit` | - | - | RW/Enabled/Visible | `_PanelControl1` |
| `_yr` | `ComboBox` | - | - | RW/Enabled/Visible | `_PanelControl1` |
| `_hr` | `ComboBox` | - | - | RW/Enabled/Visible | `_PanelControl1` |

### ج) الأزرار وقوائم الإجراءات (7 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_SimpleButton3` | `SimpleButton` | تدوير | Enabled / Visible | `_PanelControl3` |
| `_zoom` | `SimpleButton` | تكبير | Enabled / Visible | `_PanelControl3` |
| `_btn_ok` | `SimpleButton` | إغلاق | Enabled / Visible | `_PanelControl3` |
| `_Button6` | `Button` | بحث | Enabled / Visible | `_PanelControl1` |
| `_SimpleButton4` | `SimpleButton` | طباعة الكل | Enabled / Visible | `_PanelControl3` |
| `_SimpleButton2` | `SimpleButton` | طباعة سريعة | Enabled / Visible | `_PanelControl3` |
| `_SimpleButton1` | `SimpleButton` | فتح خارجي | Enabled / Visible | `_PanelControl3` |

---

## SCR-114: نموذج تطوير يتيم (Form1) (`Form1`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-114` |
| **2. الاسم العربي / الإنجليزي** | نموذج تطوير يتيم (Form1) / Orphan Dev Test Form1 (عنوان النافذة الأصلي: `Form1`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | نموذج تجريبي يحوي زراً يفتح شاشة sader |
| **6. نوع الشاشة (Screen Type)** | Orphan Form (Dead) |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: Form1) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button1: Button1 |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: sader |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | تفتح: sader &#124; جداول DB: barcode |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | Button1 | Enabled / Visible | `__SELF__` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT * FROM barcode`

---

## SCR-115: نموذج تطوير يتيم (Form2) (`Form2`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-115` |
| **2. الاسم العربي / الإنجليزي** | نموذج تطوير يتيم (Form2) / Orphan Dev Test Form2 (عنوان النافذة الأصلي: `Form2`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | نموذج تجريبي يحوي استعلاماً ثابتاً لـ wared_inbox وشجرة TreeList |
| **6. نوع الشاشة (Screen Type)** | Orphan Form (Dead) |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: Form2) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | لم يُرصد تحقق صارم للحقول الإلزامية في مستوى الواجهة (أو يقبل الحفظ بالتهيئة الافتراضية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button1: Button1 |
| **14. الجداول والشبكات (Tables & Grids)** | الشبكات: [_TreeList1 (TreeList)] &#124; الأعمدة (1): اسم الحساب (to_emplo_name) |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | فرز مبدئي عبر SQL (ORDER BY) + فرز تفاعلي بنقر رؤوس الأعمدة |
| **18. الترقيم (Pagination)** | لا يوجد ترقيم صفحات (Pagination=None) — جلب كلي في الذاكرة |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) |
| **23. أدلة الدور والصلاحيات (Role/Access)** | mod_main.Conn |
| **24. الاعتماديات والجداول (Dependencies)** | جداول DB: wared_inbox |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | Button1 | Enabled / Visible | `_TreeList1` |

### د) أعمدة الشبكات المعرّفة في المصمم (1 عموداً)
| اسم العمود | النوع | العنوان الظاهر | الحقل المرتبط (FieldName) | الظهور / التعديل |
| --- | --- | --- | --- | --- |
| `_TreeListColumn1` | `TreeListColumn` | اسم الحساب | `to_emplo_name` | Visible / Default |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT * from wared_inbox where id_ky='1-1-2020-1441' ORDER BY w_oto`

---

## SCR-116: صندوق رسالة مهجور (F) (`msgbox_f`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-116` |
| **2. الاسم العربي / الإنجليزي** | صندوق رسالة مهجور (F) / Orphan Message Box F (عنوان النافذة الأصلي: `رسالة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | نموذج رسالة شكر مخصص يستدعيه Mod2 ولا تصل إليه الشاشات |
| **6. نوع الشاشة (Screen Type)** | Orphan Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: msgbox_f) |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _txt |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button3: شكراً |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | اعتماديات داخلية على GlobalVariables2 / mod_main |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt` | `TextBox` | - | - | RW/Enabled/Visible | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button3` | `Button` | شكراً | Enabled / Visible | `_txt` |

---

## SCR-117: صندوق رسالة حفظ مهجور (`msgbox_save`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-117` |
| **2. الاسم العربي / الإنجليزي** | صندوق رسالة حفظ مهجور / Orphan Message Box Save (عنوان النافذة الأصلي: `رسالة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | نموذج رسالة حفظ مخصص يفتح loc ويستدعيه Mod2 |
| **6. نوع الشاشة (Screen Type)** | Orphan Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: msgbox_save) |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _lbl1 |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button3: شكراً |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: loc |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تفتح: loc |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_lbl1` | `TextBox` | - | - | RW/Enabled/Visible | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button3` | `Button` | شكراً | Enabled / Visible | `_lbl1` |

---

## SCR-118: صندوق رسالة حفظ2 مهجور (`msgbox_save2`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-118` |
| **2. الاسم العربي / الإنجليزي** | صندوق رسالة حفظ2 مهجور / Orphan Message Box Save2 (عنوان النافذة الأصلي: `رسالة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-10: شاشات ميتة وبقايا نظام محاسبي سابق |
| **4. مسار التنقل (Navigation Path)** | `UNREACHABLE_FROM_ENTRY` |
| **5. الغرض الوظيفي (Purpose)** | نموذج رسالة حفظ مخصص ثانٍ يستدعيه Mod2 |
| **6. نوع الشاشة (Screen Type)** | Orphan Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: msgbox_save2) |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _txt |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button3: شكراً |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | لا تفتح شاشات فرعية مسجلة |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: غير متصلة بمسار التنقل (شاشة ميتة/مهجورة UNREACHABLE) |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | اعتماديات داخلية على GlobalVariables2 / mod_main |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير متاح (شاشة مهجورة غير قابلة للوصول عبر الواجهة)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (UNREACHABLE / DEAD SCREEN)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_txt` | `TextBox` | - | - | RW/Enabled/Visible | `__SELF__` |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button3` | `Button` | شكراً | Enabled / Visible | `_txt` |

---

