# مواصفات شاشات الوحدة MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية

**المرحلة:** PH-02 | **عدد الشاشات في هذا المستند:** 13 | **العودة للفهرس:** [00_INDEX.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/02_UI_Reverse_Engineering/Screen_Specifications/00_INDEX.md)

## جدول المحتويات السريع
- **SCR-001** — `SplScr`: شاشة البداية والتحميل (Splash Screen)
- **SCR-002** — `pass`: تسجيل الدخول (Auth Dialog)
- **SCR-003** — `intro`: إعداد الاتصال المبدئي (Dialog)
- **SCR-004** — `years`: اختيار السنة المالية (Dialog)
- **SCR-005** — `tch`: لوحة الأرقام اللمسية (Dialog)
- **SCR-006** — `fix_date`: تعديل صيغة التاريخ والوقت (Dialog)
- **SCR-007** — `g_mainform`: النافذة الأم (القوائم العلوية) (MDI Parent)
- **SCR-008** — `contorolform`: الشاشة الرئيسية ولوحة التحكم (MDI Dashboard)
- **SCR-009** — `suport`: الدعم الفني عن بعد (Dialog)
- **SCR-010** — `hawel`: حول البرنامج (Dialog)
- **SCR-011** — `gawla`: جولة شرح للبرنامج (Dialog)
- **SCR-012** — `loc`: نافذة حالة مساعدة (Form2) (Hidden/Aux Form)
- **SCR-013** — `msgbox_3`: رسالة تأكيد مخصصة (Dialog)

---

## SCR-001: شاشة البداية والتحميل (`SplScr`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-001` |
| **2. الاسم العربي / الإنجليزي** | شاشة البداية والتحميل / Splash Screen (عنوان النافذة الأصلي: `Form1`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `SplScr` |
| **5. الغرض الوظيفي (Purpose)** | عرض شعار النظام وتقدم التحميل المبدئي ثم الانتقال لشاشة الدخول أو إعداد الاتصال |
| **6. نوع الشاشة (Screen Type)** | Splash Screen |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: SplScr) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | قراءة سلسلة الاتصال من conn.txt والتحقق من توفر قاعدة البيانات وصيغة تاريخ الويندوز |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | لا توجد أزرار قياسية |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: intro |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; تشغيل أولي: شاشة ترحيب + شريط تقدم &#124; تعذر الاتصال -> فتح intro &#124; صيغة تاريخ مخالفة -> فتح fix_date &#124; نجاح -> فتح pass &#124; عناصر مخفية افتراضياً (3): _PictureEdit3، _LabelControl4، _PictureBox9 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: MyApplication &#124; تفتح: intro |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `02_UI_Reverse_Engineering/screenshots/SCR-001_SplScr_sanitized.png` |
| **26. حالة التحليل (Analysis Status)** | `OBSERVED_LIVE_AND_METADATA` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

---

## SCR-002: تسجيل الدخول (`pass`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-002` |
| **2. الاسم العربي / الإنجليزي** | تسجيل الدخول / Login Screen (عنوان النافذة الأصلي: `Form1`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass` |
| **5. الغرض الوظيفي (Purpose)** | مصادقة المستخدم عبر اسم المستخدم وكلمة المرور وتحميل مصفوفة الصلاحيات الـ 116 وإعدادات التقويم |
| **6. نوع الشاشة (Screen Type)** | Auth Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: pass) |
| **8. ملخص الحقول (Fields)** | الإجمالي 3: _uname، _inpass، _T1 |
| **9. أنواع الحقول (Field Types)** | ListBox، TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | إلزامي: اختيار اسم المستخدم (_uname) وإدخال كلمة المرور (_inpass) قبل تسجيل الدخول |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 6: _Button3: دخول النظام &#124; _Button1: خروج &#124; _Button2: الدعم الفني &#124; _Button4: السنة الحالية &#124; _fix_2: رؤية الإعدادات الصحيحه &#124; _Button5: تغيير إعدادت ويندوز |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: fix_date, g_mainform, intro, loc, Process.Start(intl.cpl), suport, tch, years &#124; حوارات تنبيه/تأكيد (3 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | اختر اسم المستخدم !.. &#124;&#124; هذا المستخدم موقوف موقتاً &#124;&#124; ' &#124;&#124; هذا المستخدم غير مرتبط بموظف في الهيكل الإداري ،، يجب ربطه بشكل صحيح |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; تعبئة قائمة المستخدمين من users &#124; فحص prop.share_on &#124; وضع السنة الهجرية/الميلادية (UmAlQuraCalendar / Gregorian) &#124; دعم لوحة أرقام لمسية (tch) &#124; تسجيل دخول ناجح يسجل في logs ويفتح g_mainform و contorolform &#124; عناصر مخفية افتراضياً (8): _Label5، _Label7، _Button2، _Button4، _yr_in، _LogoPictureBox |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(, share_on, prop); DLookup(hikal, u_nom=', '); DLookup(users, U_username= ', '); GlobalVariables2.emplo_id; GlobalVariables2.emplo_name_in; GlobalVariables2.GeneralGrDate; GlobalVariables2.GeneralHjDate; GlobalVariables2.SerialGeneralDate; GlobalVariables2.u_date_kind; GlobalVariables2.u_share_on; GlobalVariables2.u_use_server_date; GlobalVariables2.... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: g_mainform, intro, MyApplication, years &#124; تفتح: fix_date, g_mainform, intro, loc, Process.Start(intl.cpl), suport, tch, years &#124; جداول DB: hikal، logs، prop، users &#124; برامج خارجية/عمليات: Process.Start(intl.cpl) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `02_UI_Reverse_Engineering/screenshots/SCR-002_pass_sanitized.png` |
| **26. حالة التحليل (Analysis Status)** | `OBSERVED_LIVE_AND_METADATA` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (3 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_uname` | `ListBox` | - | - | RW/Enabled/Visible | `_inpass` |
| `_inpass` | `TextBox` | - | (كلمة مرور - فارغ) | RW/Enabled/Visible | `_Panel2` |
| `_T1` | `TextBox` | - | - | RW/Enabled/Visible | `_fix_1` |

### ج) الأزرار وقوائم الإجراءات (6 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button3` | `Button` | دخول النظام | Enabled / Visible | `__SELF__` |
| `_Button1` | `Button` | خروج | Enabled / Visible | `_Panel2` |
| `_Button2` | `Button` | الدعم الفني | Enabled / Hidden | `_Panel2` |
| `_Button4` | `Button` | السنة الحالية | Enabled / Hidden | `_Panel2` |
| `_fix_2` | `Button` | رؤية الإعدادات الصحيحه | Enabled / Hidden | `_Button5` |
| `_Button5` | `Button` | تغيير إعدادت ويندوز | Enabled / Visible | `_Button3` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 5 استعلاماً)
- `SELECT U_username FROM users`
- `SELECT * FROM users where U_username= '`
- `SELECT * FROM prop`
- `INSERT INTO logs (ip,user_name,m_name,date_time,msg,apr,loc)values (@ip,@user_name,@m_name,@date_time,@msg,@apr,@loc)`
- `SELECT * FROM hikal where emplo_name= 'رضا عقيل'`

---

## SCR-003: إعداد الاتصال المبدئي (`intro`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-003` |
| **2. الاسم العربي / الإنجليزي** | إعداد الاتصال المبدئي / Connection Intro Screen (عنوان النافذة الأصلي: `Form1`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `SplScr -> intro` |
| **5. الغرض الوظيفي (Purpose)** | إرشاد المستخدم عند تعذر الاتصال بقاعدة البيانات وفتح أداة الربط أو الدعم الفني |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: intro) |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _CnnStrTextBox |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 6: _Button1: الربط بالسيرفر المحلي &#124; _Button4 &#124; _LinkLabel2 &#124; _LinkLabel1 &#124; _Button2: اضغط هنا لتشغيل الدعم الفني &#124; _Button20: إنهاء البرنامج |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: msgbox_3, pass, Process.Start(\TeamViewerQS.exe) &#124; حوارات تنبيه/تأكيد (2 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | Please input a whole number. |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (3): _Button2، _Label5، _CnnStrTextBox |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: pass, SplScr &#124; تفتح: msgbox_3, pass, Process.Start(\TeamViewerQS.exe) &#124; برامج خارجية/عمليات: Process.Start(\TeamViewerQS.exe) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير ملتقطة (تظهر بشرط فشل الاتصال أو اختلاف صيغة التاريخ فقط)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_CnnStrTextBox` | `TextBox` | - | - | RW/Enabled/Hidden | `_Button20` |

### ج) الأزرار وقوائم الإجراءات (6 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | الربط بالسيرفر المحلي | Enabled / Visible | `_PictureBox6` |
| `_Button4` | `Button` | - | Enabled / Visible | `_Button1` |
| `_LinkLabel2` | `LinkLabel` | - | Enabled / Visible | `_Button2` |
| `_LinkLabel1` | `LinkLabel` | - | Enabled / Visible | `_LinkLabel2` |
| `_Button2` | `Button` | اضغط هنا لتشغيل الدعم الفني | Enabled / Hidden | `_Label5` |
| `_Button20` | `Button` | إنهاء البرنامج | Enabled / Visible | `_Label6` |

---

## SCR-004: اختيار السنة المالية (`years`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-004` |
| **2. الاسم العربي / الإنجليزي** | اختيار السنة المالية / Fiscal Year Selector (عنوان النافذة الأصلي: `السنة المالية`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> years` |
| **5. الغرض الوظيفي (Purpose)** | تحديد السنة المالية/الهجرية النشطة لجلسة المستخدم قبل أو أثناء الدخول |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: years) |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _yr |
| **9. أنواع الحقول (Field Types)** | ComboBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button8: إختيار |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | _yr |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: pass |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: pass &#124; تفتح: pass |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_yr` | `ComboBox` | - | - | RW/Enabled/Visible | `_Label1` |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button8` | `Button` | إختيار | Enabled / Visible | `_yr` |

---

## SCR-005: لوحة الأرقام اللمسية (`tch`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-005` |
| **2. الاسم العربي / الإنجليزي** | لوحة الأرقام اللمسية / Touch Numeric Keypad (عنوان النافذة الأصلي: `اكتب الرقم`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> tch` |
| **5. الغرض الوظيفي (Purpose)** | لوحة أرقام باللمس لإدخال كلمة المرور الرقمية (بقايا نظام نقاط البيع) |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: tch) |
| **8. ملخص الحقول (Fields)** | الإجمالي 1: _Tex |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 13: _Button1: 7 &#124; _Button2: 8 &#124; _Button3: 9 &#124; _Button4: 6 &#124; _Button5: 5 &#124; _Button6: 4 &#124; _Button7: 3 &#124; _Button8: 2 &#124; _Button9: 1 &#124; _Button10: OK اعتمد &#124; _Button11: مسح CLR &#124; _Button12: إلغاء الأمر &#124; _Button13: 0 |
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
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: pass |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (1 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_Tex` | `TextBox` | - | - | RW/Enabled/Visible | `_Button1` |

### ج) الأزرار وقوائم الإجراءات (13 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | 7 | Enabled / Visible | `_Button2` |
| `_Button2` | `Button` | 8 | Enabled / Visible | `_Button3` |
| `_Button3` | `Button` | 9 | Enabled / Visible | `_Button6` |
| `_Button4` | `Button` | 6 | Enabled / Visible | `_Button9` |
| `_Button5` | `Button` | 5 | Enabled / Visible | `_Button4` |
| `_Button6` | `Button` | 4 | Enabled / Visible | `_Button5` |
| `_Button7` | `Button` | 3 | Enabled / Visible | `_Button10` |
| `_Button8` | `Button` | 2 | Enabled / Visible | `_Button7` |
| `_Button9` | `Button` | 1 | Enabled / Visible | `_Button8` |
| `_Button10` | `Button` | OK اعتمد | Enabled / Visible | `_Button11` |
| `_Button11` | `Button` | مسح CLR | Enabled / Visible | `_Button12` |
| `_Button12` | `Button` | إلغاء الأمر | Enabled / Visible | `_Button13` |
| `_Button13` | `Button` | 0 | Enabled / Visible | `__SELF__` |

---

## SCR-006: تعديل صيغة التاريخ والوقت (`fix_date`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-006` |
| **2. الاسم العربي / الإنجليزي** | تعديل صيغة التاريخ والوقت / Date/Time Format Guide (عنوان النافذة الأصلي: `تعديل صيغة التاريخ والوقت`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> fix_date` |
| **5. الغرض الوظيفي (Purpose)** | تنبيه إرشادي يظهر عند عدم توافق تنسيق التاريخ في ويندوز مع dd/MM/yyyy |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: fix_date) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 1: _Button1: إغلاق |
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
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: pass |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `غير ملتقطة (تظهر بشرط فشل الاتصال أو اختلاف صيغة التاريخ فقط)` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (1 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button1` | `Button` | إغلاق | Enabled / Visible | `__SELF__` |

---

## SCR-007: النافذة الأم (القوائم العلوية) (`g_mainform`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-007` |
| **2. الاسم العربي / الإنجليزي** | النافذة الأم (القوائم العلوية) / Main MDI Shell (عنوان النافذة الأصلي: `برنامج تــــراســـل .. للمــراســلات الإدارية`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform` |
| **5. الغرض الوظيفي (Purpose)** | الحاوية الرئيسية للتطبيق وشريط القوائم الـ 8 وشريط الحالة السفلي |
| **6. نوع الشاشة (Screen Type)** | MDI Parent |
| **7. أقسام التخطيط (Layout Sections)** | _ToolStripStatusLabel [ToolStripStatusLabel: Status] &#124; _FileMenu [ToolStripMenuItem: البرنامج] &#124; _MenuStrip [MenuStrip: MenuStrip] &#124; _EditMenu [ToolStripMenuItem: خط سير المعاملات] &#124; _ToolsMenu [ToolStripMenuItem: سجل المعاملات الوارده] &#124; _إعدادالبرنامجToolStripMenuItem [ToolStripMenuItem: إعدادات البرنامج] &#124; _وظائفأخرىToolStripMenuItem [ToolStripMenuItem: أدوات إدارية] &#124; _إنهاءالبرنامجToolStripMe... |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | غير منطبق (نافذة حاوية للقوائم العلوية MDI) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 39: _FileMenu: البرنامج &#124; _EditMenu: خط سير المعاملات &#124; _ToolsMenu: سجل المعاملات الوارده &#124; _إعدادالبرنامجToolStripMenuItem: إعدادات البرنامج &#124; _وظائفأخرىToolStripMenuItem: أدوات إدارية &#124; _إنهاءالبرنامجToolStripMenuItem: إنهاء البرنامج &#124; _البضاعةالأصنافToolStripMenuItem: سجل معاملات &#124; _تقريرحركةصنفToolStripMenuItem: إضافة معاملة جديده &#124; _تقريربضاعةمخزنToolStripMenuItem: المعاملات الواردة &#124; _الخزينةToolStripMenuItem: سجل الوارد - بحث عن وارد &... |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: all_sader, all_sader_t, all_tamem, all_tamem_t, all_wared, all_wared_t, arch_attention, arch_search, backup, barcode, contorolform, frm_attchmentsMange_2, gawla, GornalArchive, hawel, msgbox_3, new_sader, new_wared, pass, Process.Start(), Process.Start(\Doc.exe), props, restor, sader_inbox, sader_rd_atention, suport, tamem, tamem_inbox, tools, wared_inbox, wared_rd_atention |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; تخفي قائمة أرشيف القيود المحاسبية (_أرشيفالقيودالمحاسبيةToolStripMenuItem Vis=False) &#124; تطبق الصلاحيات على القوائم الثمان &#124; عناصر مخفية افتراضياً (7): _وظائفأخرىToolStripMenuItem، _ToolStripSeparator9، _ToolStripSeparator11، _مساعدةToolStripMenuItem، _تصميمملصقاتالباركودللاصنافToolStripMenuItem، _أرشيفالقيودالمحاسبيةToolStripMenuItem |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_7, prop); DLookup(prop, ef_7a, prop); DLookup(prop, ef_7ap, prop); GlobalVariables2.emplo_id; GlobalVariables2.GeneralGrDate; GlobalVariables2.GeneralHjDate; GlobalVariables2.u_a01; GlobalVariables2.u_arch_01; GlobalVariables2.u_arch_02; GlobalVariables2.u_arch_08; GlobalVariables2.u_bak_ok; GlobalVariables2.u_barcode; GlobalVariables2.u_damg; Glo... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_sader, all_sader_t, all_tamem, all_tamem_t, all_wared, all_wared_t, contorolform, FaxColl, frm_attchmentsMange_2, frm_faw, GornalArchiveIn, new_sader, new_wared, pass, sader, sader_rd_atention, t_outlook, wared, wared_rd_atention &#124; تفتح: all_sader, all_sader_t, all_tamem, all_tamem_t, all_wared, all_wared_t, arch_attention, arch_search, backup, barcode, contorolform, frm_attchmentsMange_2, gawla, GornalArchive, hawel, msgb... |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (39 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_FileMenu` | `ToolStripMenuItem` | البرنامج | Enabled / Visible | `_MenuStrip` |
| `_EditMenu` | `ToolStripMenuItem` | خط سير المعاملات | Enabled / Visible | `_MenuStrip` |
| `_ToolsMenu` | `ToolStripMenuItem` | سجل المعاملات الوارده | Enabled / Visible | `_MenuStrip` |
| `_إعدادالبرنامجToolStripMenuItem` | `ToolStripMenuItem` | إعدادات البرنامج | Enabled / Visible | `-` |
| `_وظائفأخرىToolStripMenuItem` | `ToolStripMenuItem` | أدوات إدارية | Enabled / Hidden | `-` |
| `_إنهاءالبرنامجToolStripMenuItem` | `ToolStripMenuItem` | إنهاء البرنامج | Enabled / Visible | `-` |
| `_البضاعةالأصنافToolStripMenuItem` | `ToolStripMenuItem` | سجل معاملات | Enabled / Visible | `_EditMenu` |
| `_تقريرحركةصنفToolStripMenuItem` | `ToolStripMenuItem` | إضافة معاملة جديده | Enabled / Visible | `_EditMenu` |
| `_تقريربضاعةمخزنToolStripMenuItem` | `ToolStripMenuItem` | المعاملات الواردة | Enabled / Visible | `_EditMenu` |
| `_الخزينةToolStripMenuItem` | `ToolStripMenuItem` | سجل الوارد - بحث عن وارد | Enabled / Visible | `_ToolsMenu` |
| `_سندقبضToolStripMenuItem` | `ToolStripMenuItem` | إضافة وراد جديد | Enabled / Visible | `_ToolsMenu` |
| `_سندصرفToolStripMenuItem` | `ToolStripMenuItem` | الوارد واجب الرد عليه بصادر | Enabled / Visible | `_ToolsMenu` |
| `_الفواتيرToolStripMenuItem` | `ToolStripMenuItem` | سجل المعاملات الصادرة | Enabled / Visible | `_MenuStrip` |
| `_فاتورةمبيعاتToolStripMenuItem` | `ToolStripMenuItem` | سجل الصادر - بحث عن صادر | Enabled / Visible | `_الفواتيرToolStripMenuItem` |
| `_مرتجعمبيعاتToolStripMenuItem` | `ToolStripMenuItem` | إضافة صادر جديد | Enabled / Visible | `_الفواتيرToolStripMenuItem` |
| `_عرضأسعارToolStripMenuItem` | `ToolStripMenuItem` | صندوق الصادر المحول | Enabled / Visible | `_الفواتيرToolStripMenuItem` |
| `_مساعدةToolStripMenuItem` | `ToolStripMenuItem` | مساعدة | Enabled / Hidden | `_MenuStrip` |
| `_الدعمالفنيعبرالإنترنتToolStripMenuItem` | `ToolStripMenuItem` | الدعم الفني عبر الإنترنت | Enabled / Visible | `_مساعدةToolStripMenuItem` |
| `_دروستعليماستخدامالبرنامجToolStripMenuItem` | `ToolStripMenuItem` | دروس تعليم استخدام البرنامج | Enabled / Visible | `_مساعدةToolStripMenuItem` |
| `_موقعالبرنامجToolStripMenuItem` | `ToolStripMenuItem` | موقع البرنامج على الإنترنت | Enabled / Visible | `_مساعدةToolStripMenuItem` |
| `_معلوماتالإتصالبناToolStripMenuItem` | `ToolStripMenuItem` | معلومات الإتصال بنا | Enabled / Visible | `_مساعدةToolStripMenuItem` |
| `_حولالبرنامجToolStripMenuItem` | `ToolStripMenuItem` | حول البرنامج | Enabled / Visible | `_مساعدةToolStripMenuItem` |
| `_تصميمملصقاتالباركودللاصنافToolStripMenuItem` | `ToolStripMenuItem` | تصميم ملصقات الباركود | Enabled / Hidden | `-` |
| `_تسجيلخروجToolStripMenuItem` | `ToolStripMenuItem` | تسجيل خروج | Enabled / Visible | `-` |
| `_معالجةالأصنافتحتالتصريفToolStripMenuItem` | `ToolStripMenuItem` | الصادر الواجب الرد عليه بوارد | Enabled / Visible | `_الفواتيرToolStripMenuItem` |
| `_الأرشفةالإلكترونيةالمنفصلةToolStripMenuItem` | `ToolStripMenuItem` | الأرشفة الإلكترونية المستقلة | Enabled / Visible | `_MenuStrip` |
| `_البريدالإلكترونيToolStripMenuItem` | `ToolStripMenuItem` | اشعار الوثائق | Enabled / Visible | `_MenuStrip` |
| `_مراقبةالبريدالإلكترونيToolStripMenuItem` | `ToolStripMenuItem` | الاشعارات المطلوبة | Enabled / Visible | `_البريدالإلكترونيToolStripMenuItem` |
| `_ToolStripMenuItem1` | `ToolStripMenuItem` | أرشفة مستندات جديدة | Enabled / Visible | `_الأرشفةالإلكترونيةالمنفصلةToolStripMenu...` |
| `_البحثفيالأرشيفToolStripMenuItem` | `ToolStripMenuItem` | البحث في الأرشيف | Enabled / Visible | `_الأرشفةالإلكترونيةالمنفصلةToolStripMenu...` |
| `_إعداداتمجلداتالحفظToolStripMenuItem` | `ToolStripMenuItem` | إعدادات مجلدات الحفظ | Enabled / Visible | `_الأرشفةالإلكترونيةالمنفصلةToolStripMenu...` |
| `_ToolStripMenuItem2` | `ToolStripMenuItem` | صندوق الوارد المحول | Enabled / Visible | `_ToolsMenu` |
| `_أرشيفالقيودالمحاسبيةToolStripMenuItem` | `ToolStripMenuItem` | أرشيف القيود | Enabled / Hidden | `_MenuStrip` |
| `_بحثعنقيدToolStripMenuItem` | `ToolStripMenuItem` | بحث عن قيد | Enabled / Hidden | `_أرشيفالقيودالمحاسبيةToolStripMenuItem` |
| `_تنبيهاتتاريخانتهاءالمستنداتToolStripMenuItem` | `ToolStripMenuItem` | تنبيهات تاريخ انتهاء المستندات | Enabled / Visible | `_الأرشفةالإلكترونيةالمنفصلةToolStripMenu...` |
| `_الشاشةالرئيسيةToolStripMenuItem` | `ToolStripMenuItem` | الشاشة الرئيسية | Enabled / Visible | `-` |
| `_البحثفيالإحالاتوكشفالتسليمToolStripMenuItem` | `ToolStripMenuItem` | البحث في الإحالات وكشف التسليم | Enabled / Visible | `_ToolsMenu` |
| `_البحثفيالإحالاتوكشفالتسليمToolStripMenuItem1` | `ToolStripMenuItem` | البحث في الإحالات وكشف التسليم | Enabled / Visible | `_الفواتيرToolStripMenuItem` |
| `_البحثفيالرسائلToolStripMenuItem` | `ToolStripMenuItem` | البحث في المعاملات | Enabled / Visible | `_EditMenu` |

---

## SCR-008: الشاشة الرئيسية ولوحة التحكم (`contorolform`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-008` |
| **2. الاسم العربي / الإنجليزي** | الشاشة الرئيسية ولوحة التحكم / Main Control Dashboard (عنوان النافذة الأصلي: `الشاشة الرئيسية`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> contorolform` |
| **5. الغرض الوظيفي (Purpose)** | لوحة تحكم بـ 7 تبويبات رئيسية و6 صناديق وصول سريع مع عدادات حية ومؤقت إشعارات |
| **6. نوع الشاشة (Screen Type)** | MDI Dashboard |
| **7. أقسام التخطيط (Layout Sections)** | _PP1 [ProgressPanel: الخطوط الخطوط] &#124; _TabN1 [TabNavigationPage: إعدادات البرنامج] &#124; _TabN2 [TabNavigationPage: عمليات الوارد] &#124; _TabN3 [TabNavigationPage: عمليات الصادر] &#124; _TabN4 [TabNavigationPage: خطوط سير المعاملات] &#124; _TabN5 [TabNavigationPage: الأرشيف المستقل للوثائق] &#124; _TabN6 [TabNavigationPage: أرشيف الصناديق] &#124; _TabN7 [TabNavigationPage] |
| **8. ملخص الحقول (Fields)** | الإجمالي 10: _wared_chek، _wared_total، _tamem_chek، _tamem_total، _wared_chek_rd، _wared_total_rd، _sader_chek_rd، _sader_total_rd، _sader_chek، _sader_total |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | غير منطبق (لوحة تحكم رئيسية) |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | _tamem_count [محسوب: ]، _wared_count [محسوب: ]، _wared_count_rd [محسوب: ]، _sader_count_rd [محسوب: ]، _sader_count [محسوب: ] |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 25: _Button3: سجل معاملات &#124; _Button2: بحث في الأرشيف المستقل للوثائق &#124; _Button6: سجل الإحالات &#124; _Button17: حول البرنامج &#124; _Button18: جولة شرح &#124; _Button19: الدعم الفني &#124; _Button20: إنهاء البرنامج &#124; _Button22: معاملة جديد &#124; _Button23: أرشفة جديد &#124; _Button1: تنبيهات الوثائق &#124; _Button12: سجل الإحالات للمعاملات &#124; _Button15: وارد جديد &#124; _Button24: سجل المعاملات الواردة &#124; _Button5: سجل الإحالات &#124; _Button10: صادر جديد &#124; ... |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | استعلام مباشر بالمعرفات الأساسية عبر SQL |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | _TabN1: إعدادات البرنامج &#124; _TabN2: عمليات الوارد &#124; _TabN3: عمليات الصادر &#124; _TabN4: خطوط سير المعاملات &#124; _TabN5: الأرشيف المستقل للوثائق &#124; _TabN6: أرشيف الصناديق &#124; _TabN7 |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: aksam, all_sader, all_sader_t, all_tamem, all_tamem_t, all_wared, all_wared_t, arch_attention, arch_search, arch_search_faw, backup, counter_01, files_out, frm_attchmentsMange_2, frm_faw, g_mainform, gawla, hawel, koko, msgbox_3, new_sader, new_wared, Process.Start(.\Fonts\), Process.Start(\Rep.exe), Process.Start(\RepSajal.exe), Process.Start(https://www.youtube.com/watch?v=uM60EcM5BJc&t=1s), props, sader_inbox, sader_noti, sader_noti_rd, sader_rd_atention, suport, tamem, tame... |
| **21. رسائل التحقق (Validation Messages)** | ' and lok ='False' &#124;&#124; Please input a whole number. &#124;&#124; \View.txt |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; 7 تبويبات رئيسية &#124; إخفاء TabN6 (أرشيف الصناديق) إذا prop.faw = False &#124; أزرار TabN2 افتراضياً Vis=False في المصمم &#124; محاولة قراءة View.txt المفقود &#124; مؤقت timer_noti_Tick يظهر 5 نوافذ تنبيه تلقائية عند وجود إحالات غير مقروءة أو قريبة الانتهاء &#124; عناصر مخفية افتراضياً (38): _PictureBox2، _Button17، _Button18، _Button19، _Button12، _Button15 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | DLookup(ef_7, prop); DLookup(prop, ef_7a, prop); DLookup(prop, ef_7ap, prop); GlobalVariables2.c_Branch_Id; GlobalVariables2.curnt_year; GlobalVariables2.emplo_id; GlobalVariables2.GeneralGrDate; GlobalVariables2.GeneralHjDate; GlobalVariables2.u_arch_01; GlobalVariables2.u_arch_02; GlobalVariables2.u_arch_08; GlobalVariables2.u_bak_ok; GlobalVariables2.u_da... |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_rd_memo, all_rd_memo_s, all_rd_memo_w, all_sader, all_sader_t, all_tamem, all_tamem_t, all_wared, all_wared_t, g_mainform, k_taslem, k_taslem_w, regest, sader, tamem, wared &#124; تفتح: aksam, all_sader, all_sader_t, all_tamem, all_tamem_t, all_wared, all_wared_t, arch_attention, arch_search, arch_search_faw, backup, counter_01, files_out, frm_attchmentsMange_2, frm_faw, g_mainform, gawla, hawel, koko, msgbox_3, new_sader, new_... |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (10 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_wared_chek` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_wared_total` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_tamem_chek` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_tamem_total` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_wared_chek_rd` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_wared_total_rd` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_sader_chek_rd` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_sader_total_rd` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_sader_chek` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |
| `_sader_total` | `TextBox` | - | - | RW/Enabled/Hidden | `_Pan` |

### ج) الأزرار وقوائم الإجراءات (25 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button3` | `Button` | سجل معاملات | Enabled / Visible | `_TabN4` |
| `_Button2` | `Button` | بحث في الأرشيف المستقل للوثائق | Enabled / Visible | `_TabN5` |
| `_Button6` | `Button` | سجل الإحالات | Enabled / Visible | `_TabN4` |
| `_Button17` | `Button` | حول البرنامج | Enabled / Hidden | `_Pan` |
| `_Button18` | `Button` | جولة شرح | Enabled / Hidden | `_Pan` |
| `_Button19` | `Button` | الدعم الفني | Enabled / Hidden | `_Pan` |
| `_Button20` | `Button` | إنهاء البرنامج | Enabled / Visible | `_Pan` |
| `_Button22` | `Button` | معاملة جديد | Enabled / Visible | `_TabN4` |
| `_Button23` | `Button` | أرشفة جديد | Enabled / Visible | `_TabN5` |
| `_Button1` | `Button` | تنبيهات الوثائق | Enabled / Visible | `_TabN5` |
| `_Button12` | `Button` | سجل الإحالات للمعاملات | Enabled / Hidden | `_TabN2` |
| `_Button15` | `Button` | وارد جديد | Enabled / Hidden | `_TabN2` |
| `_Button24` | `Button` | سجل المعاملات الواردة | Enabled / Hidden | `_TabN2` |
| `_Button5` | `Button` | سجل الإحالات | Enabled / Visible | `_TabN3` |
| `_Button10` | `Button` | صادر جديد | Enabled / Visible | `_TabN3` |
| `_Button11` | `Button` | سجل المعاملات الصادرة | Enabled / Visible | `_TabN3` |
| `_Button25` | `Button` | - | Enabled / Visible | `_Pan` |
| `_Button9` | `Button` | - | Enabled / Visible | `_Pan` |
| `_Button7` | `Button` | Button7 | Enabled / Hidden | `_Pan` |
| `_Button8` | `Button` | تنبيهات الوثائق | Enabled / Visible | `_TabN6` |
| `_Button13` | `Button` | أرشفة جديد | Enabled / Visible | `_TabN6` |
| `_Button14` | `Button` | بحث في الأرشيف الخاص | Enabled / Visible | `_TabN6` |
| `_Button16` | `Button` | إعدادت البرنامج | Enabled / Visible | `_TabN1` |
| `_Button4` | `Button` | تقارير المراسلات | Enabled / Visible | `_TabN7` |
| `_Button21` | `Button` | تقاريــر المعاملات | Enabled / Visible | `_TabN7` |

### هـ) استعلامات SQL والجداول المتأثرة (عينة من IL — 1 استعلاماً)
- `SELECT TOP(1) logo_img,faw FROM prop`

---

## SCR-009: الدعم الفني عن بعد (`suport`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-009` |
| **2. الاسم العربي / الإنجليزي** | الدعم الفني عن بعد / Remote Technical Support (عنوان النافذة الأصلي: `الدعم الفني`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> suport` |
| **5. الغرض الوظيفي (Purpose)** | عرض خطوات الدعم الفني وإطلاق TeamViewerQS (المفقود) وروابط التواصل |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: suport) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 4: _Button10: إغلاق &#124; _Button1: اضغط هنا لتشغيل الدعم الفني &#124; _LinkLabel2: www.kwidesoft.com &#124; _LinkLabel1: http://www.kwidesoft.com/ |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: Process.Start(\TeamViewerQS.exe), Process.Start(http://www.kwidesoft.com), Process.Start(http://www.kwidesoft.com/), Process.Start(https://web.whatsapp.com/) &#124; حوارات تنبيه/تأكيد (1 رسالة) |
| **21. رسائل التحقق (Validation Messages)** | Please input a whole number. |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform, pass &#124; تفتح: Process.Start(\TeamViewerQS.exe), Process.Start(http://www.kwidesoft.com), Process.Start(http://www.kwidesoft.com/), Process.Start(https://web.whatsapp.com/) &#124; برامج خارجية/عمليات: Process.Start(https://web.whatsapp.com/); Process.Start(\TeamViewerQS.exe); Process.Start(http://www.kwidesoft.com); Process.Start(http://www.kwidesoft.com/) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (4 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Label10` |
| `_Button1` | `Button` | اضغط هنا لتشغيل الدعم الفني | Enabled / Visible | `_PictureBox2` |
| `_LinkLabel2` | `LinkLabel` | www.kwidesoft.com | Enabled / Visible | `_PictureBox8` |
| `_LinkLabel1` | `LinkLabel` | http://www.kwidesoft.com/ | Enabled / Visible | `_LinkLabel2` |

---

## SCR-010: حول البرنامج (`hawel`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-010` |
| **2. الاسم العربي / الإنجليزي** | حول البرنامج / About Program (عنوان النافذة الأصلي: `حول البرنامج`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> hawel` |
| **5. الغرض الوظيفي (Purpose)** | عرض رقم الإصدار وتفاصيل المطور ورابط تحميل التحديثات |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: hawel) |
| **8. ملخص الحقول (Fields)** | الإجمالي 2: _TextBox1 [01:01:2018]، _TextBox2 [التحديثات التي تمت على البرنامج] |
| **9. أنواع الحقول (Field Types)** | TextBox |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | _TextBox1='01:01:2018' &#124; _TextBox2='التحديثات التي تمت على البرنامج' |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 4: _Button10: إغلاق &#124; _LinkLabel2: www.kwidesoft.com &#124; _LinkLabel1: http://www.kwidesoft.com/ &#124; _LinkLabel3: إضغط هنا للتحميل |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: Process.Start(http://www.kwidesoft.com), Process.Start(http://www.kwidesoft.com/), Process.Start(http://www.kwidesoft.com/barcode/Barcode.exe), Process.Start(https://web.whatsapp.com/) |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل &#124; عناصر مخفية افتراضياً (2): _LinkLabel3، _Label5 |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform &#124; تفتح: Process.Start(http://www.kwidesoft.com), Process.Start(http://www.kwidesoft.com/), Process.Start(http://www.kwidesoft.com/barcode/Barcode.exe), Process.Start(https://web.whatsapp.com/) &#124; برامج خارجية/عمليات: Process.Start(https://web.whatsapp.com/); Process.Start(http://www.kwidesoft.com); Process.Start(http://www.kwidesoft.com/); Process.Start(http://www.kwidesoft.com/barcode/Barcode.exe) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ب) تفصيل حقول الإدخال والاختيار (2 عنصراً)
| الاسم البرمجي | النوع | النص / التسمية / التلميح | القيمة الافتراضية / العناصر | الحالة (RO / En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- | --- |
| `_TextBox1` | `TextBox` | - | 01:01:2018 | RW/Disabled/Visible | `_WebBrowser1` |
| `_TextBox2` | `TextBox` | - | التحديثات التي تمت على البرنامج | RW/Enabled/Visible | `_Button10` |

### ج) الأزرار وقوائم الإجراءات (4 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_PictureBox8` |
| `_LinkLabel2` | `LinkLabel` | www.kwidesoft.com | Enabled / Visible | `_Label5` |
| `_LinkLabel1` | `LinkLabel` | http://www.kwidesoft.com/ | Enabled / Visible | `_LinkLabel2` |
| `_LinkLabel3` | `LinkLabel` | إضغط هنا للتحميل | Enabled / Hidden | `_PictureBox6` |

---

## SCR-011: جولة شرح للبرنامج (`gawla`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-011` |
| **2. الاسم العربي / الإنجليزي** | جولة شرح للبرنامج / Program Tour / Tutorials (عنوان النافذة الأصلي: `جولة شرح للبرنامج`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> g_mainform -> gawla` |
| **5. الغرض الوظيفي (Purpose)** | عرض روابط فيديوهات الشرح على يوتيوب وروابط الموقع والدعم |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: gawla) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button10: إغلاق &#124; _LinkLabel1: http://www.kwidesoft.com/ &#124; _LinkLabel2: www.kwidesoft.com |
| **14. الجداول والشبكات (Tables & Grids)** | لا توجد جداول أو شبكات بيانات |
| **15. الفلاتر (Filters)** | لا توجد فلاتر مخصصة |
| **16. سلوك البحث (Search Behavior)** | لا يوجد بحث مدمج |
| **17. الفرز (Sorting)** | غير منطبق / لا يوجد فرز |
| **18. الترقيم (Pagination)** | غير منطبق |
| **19. التبويبات (Tabs)** | لا توجد تبويبات |
| **20. مربعات الحوار والنوافذ الفرعية (Dialogs)** | الشاشات المفتوحة: Process.Start(http://www.kwidesoft.com), Process.Start(https://web.whatsapp.com/), Process.Start(https://www.youtube.com/watch?v=RHg7CeA0b7U&list=PLt1ULHWtkdbXaYBvCx2-AWs7712WL9lmb) |
| **21. رسائل التحقق (Validation Messages)** | لا توجد رسائل تحقق نصية مستخرجة |
| **22. الحالات المرئية (Visible States)** | حالة الوصول: متاحة من مسار التنقل |
| **23. أدلة الدور والصلاحيات (Role/Access)** | لا توجد إشارات صلاحية u_* مستخرجة مباشرة |
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: contorolform, g_mainform &#124; تفتح: Process.Start(http://www.kwidesoft.com), Process.Start(https://web.whatsapp.com/), Process.Start(https://www.youtube.com/watch?v=RHg7CeA0b7U&list=PLt1ULHWtkdbXaYBvCx2-AWs7712WL9lmb) &#124; برامج خارجية/عمليات: Process.Start(https://web.whatsapp.com/); Process.Start(https://www.youtube.com/watch?v=RHg7CeA0b7U&list=PLt1ULHWtkdbXaYBvCx2-AWs7712WL9lmb); Process.Start(http://www.kwidesoft.com) |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button10` | `Button` | إغلاق | Enabled / Visible | `_Label10` |
| `_LinkLabel1` | `LinkLabel` | http://www.kwidesoft.com/ | Enabled / Visible | `_LinkLabel2` |
| `_LinkLabel2` | `LinkLabel` | www.kwidesoft.com | Enabled / Visible | `_PictureBox9` |

---

## SCR-012: نافذة حالة مساعدة (Form2) (`loc`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-012` |
| **2. الاسم العربي / الإنجليزي** | نافذة حالة مساعدة (Form2) / Lock / Auxiliary State Form (عنوان النافذة الأصلي: `Form2`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `pass -> loc` |
| **5. الغرض الوظيفي (Purpose)** | نموذج فارغ يُستدعى في مسار التحقق من الترخيص/الإقفال من pass |
| **6. نوع الشاشة (Screen Type)** | Hidden/Aux Form |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: loc) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | لا توجد أزرار قياسية |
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
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: msgbox_save, pass |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

---

## SCR-013: رسالة تأكيد مخصصة (`msgbox_3`)

### أ) البطاقة التعريفية والخصائص الـ 27 (SOP Screen Specification)
| البند / الخاصية | القيمة الموثقة |
| --- | --- |
| **1. معرف الشاشة (Screen ID)** | `SCR-013` |
| **2. الاسم العربي / الإنجليزي** | رسالة تأكيد مخصصة / Custom Confirmation Dialog (عنوان النافذة الأصلي: `رسالة`) |
| **3. الوحدة الوظيفية (Module)** | MOD-01: بدء التشغيل والمصادقة والحاوية الرئيسية |
| **4. مسار التنقل (Navigation Path)** | `SplScr -> intro -> msgbox_3` |
| **5. الغرض الوظيفي (Purpose)** | صندوق حوار تأكيد قياسي (تأكيد / لا / تراجع) مستخدم عبر كافة الشاشات |
| **6. نوع الشاشة (Screen Type)** | Dialog |
| **7. أقسام التخطيط (Layout Sections)** | نموذج قياسي مفرد (حاوية رئيسية واحدة: msgbox_3) |
| **8. ملخص الحقول (Fields)** | لا توجد حقول إدخال مباشرة (0) |
| **9. أنواع الحقول (Field Types)** | لا يوجد |
| **10. الإلزامية والاختيارية (Required/Optional)** | نموذج حوار/تنبيه/عرض غير مخصص لإدخال سجل رئيسي أو يحفظ قيمة مفردة عند التأكيد |
| **11. القيم الافتراضية (Default Values)** | فارغ / قراءة ديناميكية عند التحميل |
| **12. للقراءة فقط / المحسوب (Read-Only/Calc)** | غير مرصود (تعديل متاح افتراضياً) |
| **13. الأزرار والإجراءات (Buttons & Actions)** | الإجمالي 3: _Button3: تأكيد &#124; _Button1: لا &#124; _Button2: تراجع |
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
| **24. الاعتماديات والجداول (Dependencies)** | تُفتح من: all_sader, all_wared, all_wared_t, arch_attention, arch_search, barcode, contorolform, frm_attchmentsMange_2, frm_faw, frm_faw_det, g_mainform, GornalArchiveIn, intro, props, sader, sms_temp, tamem, userscontrol, wared |
| **25. مرجع لقطة الشاشة (Screenshot Ref)** | `REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE` |
| **26. حالة التحليل (Analysis Status)** | `METADATA_VERIFIED (IL & Designer; Live UI Blocked by Auth)` |
| **27. مستوى الثقة (Confidence Level)** | **VERIFIED** |

### ج) الأزرار وقوائم الإجراءات (3 عنصراً)
| الاسم البرمجي | النوع | النص الظاهر | الحالة (En / Vis) | الحاوية الأب |
| --- | --- | --- | --- | --- |
| `_Button3` | `Button` | تأكيد | Enabled / Visible | `_Button1` |
| `_Button1` | `Button` | لا | Enabled / Visible | `_Label1` |
| `_Button2` | `Button` | تراجع | Enabled / Visible | `_Button3` |

---

