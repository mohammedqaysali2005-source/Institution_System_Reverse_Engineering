# خريطة الملاحة والتنقل الشاملة (Navigation Map)
# نظام تراسل (TRASOL) — الهيئة العامة للأراضي والمساحة والتخطيط العمراني

**الوثيقة:** `02_UI_Reverse_Engineering/Navigation_Map.md`  
**الإصدار:** 1.0 | **التاريخ:** 2026-11-30  
**مصدر الأدلة:** فحص واجهة المستخدم الحية (`SplScr`, `pass`) + تحليل IL Metadata & Assembly Controls للنظام الرئيسي والوحدات المساعدة (`VERIFIED`)  
**الرسوم المرفقة:** [`Navigation_Map.svg`](./Navigation_Map.svg) | [`Navigation_Map.mmd`](./Navigation_Map.mmd)

---

## 1. ملخص هيكلة الملاحة الكلية

| الفئة | العدد | الحالة والتوضيح |
|---|---:|---|
| إجمالي الشاشات والتقارير في `11نظام تراسل 2022.exe` | **134** | **110** شاشة وحواراً + **24** تقريراً ومُصمَّم طباعة — (إضافةً إلى `MyApplication`) |
| القابلة للوصول من نقطة البداية (`REACHABLE`) | **123** | **101** شاشة/حواراً (بما فيها `SplScr` و `pass`) + **22** تقريراً مدمجاً |
| غير القابلة للوصول (`UNREACHABLE / DEAD`) | **11** | **9** شاشات وحوارات يتيمة + **2** تقرير غير مربوط (`bar1`, `print_k`) |
| ملفات تنفيذية خارجية مستدعاة من الواجهة ومفقودة | **8** | `Scanner.exe`, `Wared_Move.exe`, `tamem.exe`, `Doc.exe`, `Eng.exe`, `RepSajal.exe`, `Rep.exe`, `TeamViewerQS.exe` |
| وحدات تنفيذية مساعدة موجودة في المجلد | **5 (+1 DLL)** | `Cover2022.exe`, `cover2021.exe`, `cover2021_3.exe`, `All_waradFinl.exe` (معطل)، `ConnectionStringDialogTest.exe` + `ConnectionStringDialog.dll` |

---

## 2. مسار الإقلاع وتسجيل الدخول (Boot & Authentication Flow)

```
[تشغيل 11نظام تراسل 2022.exe] ➔ afdal.My.MyApplication
   ├── OnCreateSplashScreen() ──▶ [SCR-001: SplScr] ("نظام تراسل للمراسلات الإدارية")
   │      └── Timer1_Tick (مشروط عند فقدان الاتصال/فشل الإقلاع) ──▶ [SCR-003: intro]
   │             ├── زر "الربط بالسيرفر المحلي" ──▶ [ConnectionStringDialogTest.MainForm]
   │             │      └── زر "إعداد ...." ──▶ [ConnectionStringDialog.DBConnectionDialogForm]
   │             ├── زر "اضغط هنا لتشغيل الدعم الفني" [Vis=False] ──▶ [MISSING: \TeamViewerQS.exe]
   │             └── بعد الحفظ ──▶ [SCR-002: pass]
   │
   └── OnCreateMainForm() ──────▶ [SCR-002: pass] ("Form1" - تسجيل الدخول)
          ├── pass_Load() ──▶ يتحقق من الريجستري (sShortDate, iCalendarType) عند prop.share_on=False
          │                   وإن تعذّر الاتصال ──▶ [SCR-003: intro] (ShowDialog)
          ├── زر "السنة الحالية" [Vis=False بالتصميم] ──▶ [SCR-004: years] (اختيار السنة)
          ├── زر لوحة الأرقام [Button26] ──▶ [SCR-005: tch] (لوحة أرقام لمسية)
          ├── زر "رؤية الإعدادات الصحيحه" / "تغيير إعدادات ويندوز" ──▶ [SCR-006: fix_date] أو Process.Start(intl.cpl)
          ├── زر "الدعم الفني" [Vis=False بالتصميم] ──▶ [SCR-009: suport]
          └── زر "دخول النظام" (pass2) ──▶ عند نجاح التحقق:
                 ├── إنشاء شاشة [SCR-007: g_mainform] (MDI Parent)
                 └── فتح تلقائي داخل mainform_Load:
                        ├── [SCR-008: contorolform] (MDI Child - الشاشة الرئيسية)
                        └── فحص نسخة/ترخيص؟ أو فتح مشروط لـ [SCR-010: hawel] / [SCR-005: loc]
```

> [!WARNING]
> **ملاحظة حية (Live Safety):** التُقطت الشاشات ما قبل المصادقة (`SplScr` و `pass`) بصورة منقحة في [`screenshots/`](./screenshots/). جميع المسارات اللاحقة لشاشة `pass` موثَّقة بدقة `VERIFIED` من تفكيك تعليمات التجميع (`IL Metadata & Navigation Graph`)؛ بينما يتطلب التنقل التفاعلي الحي بعد شاشة `pass` **بيانات دخول اختبارية مصرحاً بها** (`REQUIRES AUTHORIZATION / TEST CREDENTIALS — NOT EXECUTED LIVE`).

---

## 3. خريطة القوائم الرئيسية والفرعية في النافذة الأم (`g_mainform.MenuStrip`)

النافذة الأم [`g_mainform`](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) (`برنامج تــــراســـل .. للمــراســلات الإدارية`) هي حاوية **MDI Parent** تضم شريط القوائم العلوي `MenuStrip` المكوّن من **8 قوائم رئيسية** (منها قائمة واحدة مخفية كلياً + قائمة ثانية مخفية مبدئياً) وشريط حالة سفلي `StatusStrip`:

| # | القائمة الرئيسية (المعروض في الواجهة) | المعرّف البرمجي الداخلي | الحالة الظاهرة بالتصميم | القوائم الفرعية والأمر / الشاشة المستهدفة | الصلاحية المرتبطة |
|---:|---|---|---|---|---|
| **1** | **البرنامج** | `_FileMenu` | ظاهر | • **إعدادات البرنامج** ➔ [`props`](Screen_Specifications/06_MOD06_Admin_Reference_Specs.md) | `u_a01` (في `u_level='مستخدم'`) |
| | | | مخفي (`Vis=False`) | • **أدوات إدارية** ➔ [`tools`](Screen_Specifications/07_MOD07_08_10_Tools_Comms_Legacy_Specs.md) *(تفتح: `backup`, `restor`, `barcode`, `files_out`)* | — |
| | | | مخفي (`Vis=False`) | • **تصميم ملصقات الباركود** ➔ [`barcode`](Screen_Specifications/07_MOD07_08_10_Tools_Comms_Legacy_Specs.md) | `u_barcode` |
| | | | ظاهر | • **عمل نسخة احتياطية** ➔ [`backup`](Screen_Specifications/07_MOD07_08_10_Tools_Comms_Legacy_Specs.md) (`ShowDialog`) | — |
| | | | ظاهر | • **استرجاع نسخة احتياطية** ➔ [`restor`](Screen_Specifications/07_MOD07_08_10_Tools_Comms_Legacy_Specs.md) (`ShowDialog`) | — |
| | | | ظاهر | • **الشاشة الرئيسية** ➔ [`contorolform`](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) | — |
| | | | ظاهر | • **تسجيل خروج** ➔ [`pass`](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) | — |
| | | | ظاهر | • **إنهاء البرنامج** ➔ يفتح `msgbox_3` أو `backup` (إن كان `u_bak_ok=True`) | `u_bak_ok` |
| **2** | **خط سير المعاملات** | `_EditMenu` *(الاسم القديم في القالب)* | ظاهر | • **سجل معاملات** (`_البضاعةالأصنافToolStripMenuItem`) ➔ [`all_tamem`](Screen_Specifications/02_MOD02_Tamem_Workflow_Specs.md) | `u_tam_01` |
| | | | ظاهر | • **إضافة معاملة جديده** (`_تقريرحركةصنفToolStripMenuItem`) ➔ [`tamem`](Screen_Specifications/02_MOD02_Tamem_Workflow_Specs.md) | `u_tam_02` |
| | | | ظاهر | • **المعاملات الواردة** (`_تقريربضاعةمخزنToolStripMenuItem`) ➔ [`tamem_inbox`](Screen_Specifications/02_MOD02_Tamem_Workflow_Specs.md) | `u_tamem_box` |
| | | | ظاهر | • **البحث في المعاملات** (`_البحثفيالرسائلToolStripMenuItem`) ➔ [`all_tamem_t`](Screen_Specifications/02_MOD02_Tamem_Workflow_Specs.md) | `u_tam_ehala` |
| **3** | **سجل المعاملات الوارده** | `_ToolsMenu` *(الاسم القديم)* | ظاهر | • **سجل الوارد - بحث عن وارد** (`_الخزينةToolStripMenuItem`) ➔ [`all_wared`](Screen_Specifications/03_MOD03_Wared_Incoming_Specs.md) | `u_wared_search` |
| | | | ظاهر | • **إضافة وراد جديد** `[خطأ إملائي]` (`_سندقبضToolStripMenuItem`) ➔ [`new_wared`](Screen_Specifications/03_MOD03_Wared_Incoming_Specs.md) | `u_wared_add` |
| | | | ظاهر | • **صندوق الوارد المحول** (`_ToolStripMenuItem2`) ➔ [`wared_inbox`](Screen_Specifications/03_MOD03_Wared_Incoming_Specs.md) | `u_wared_box` |
| | | | ظاهر | • **الوارد واجب الرد عليه بصادر** (`_سندصرفToolStripMenuItem`) ➔ [`wared_rd_atention`](Screen_Specifications/03_MOD03_Wared_Incoming_Specs.md) | — |
| | | | ظاهر | • **البحث في الإحالات وكشف التسليم** ➔ [`all_wared_t`](Screen_Specifications/03_MOD03_Wared_Incoming_Specs.md) | `u_wared_ehala` |
| **4** | **سجل المعاملات الصادرة** | `_الفواتيرToolStripMenuItem` *(بقايا محاسبة)* | ظاهر | • **سجل الصادر - بحث عن صادر** (`_فاتورةمبيعات...`) ➔ [`all_sader`](Screen_Specifications/04_MOD04_Sader_Outgoing_Specs.md) | `u_sader_search` |
| | | | ظاهر | • **إضافة صادر جديد** (`_مرتجعمبيعات...`) ➔ [`new_sader`](Screen_Specifications/04_MOD04_Sader_Outgoing_Specs.md) | `u_sader_add` |
| | | | ظاهر | • **صندوق الصادر المحول** (`_عرضأسعار...`) ➔ [`sader_inbox`](Screen_Specifications/04_MOD04_Sader_Outgoing_Specs.md) | `u_sader_box` |
| | | | ظاهر | • **الصادر الواجب الرد عليه بوارد** (`_معالجةالأصناف...`) ➔ [`sader_rd_atention`](Screen_Specifications/04_MOD04_Sader_Outgoing_Specs.md) | — |
| | | | ظاهر | • **البحث في الإحالات وكشف التسليم** ➔ [`all_sader_t`](Screen_Specifications/04_MOD04_Sader_Outgoing_Specs.md) | `u_sader_ehala` |
| **5** | **الأرشفة الإلكترونية المستقلة** | `_الأرشفةالإلكترونيةالمنفصلة...` | ظاهر | • **أرشفة مستندات جديدة** ➔ [`frm_attchmentsMange_2`](Screen_Specifications/05_MOD05_Archive_Boxes_Specs.md) | `u_arch_02` |
| | | | ظاهر | • **البحث في الأرشيف** ➔ [`arch_search`](Screen_Specifications/05_MOD05_Archive_Boxes_Specs.md) | `u_arch_01` |
| | | | ظاهر | • **إعدادات مجلدات الحفظ** ➔ *(بدون معالج نقر موثَّق؛ تتم عبر `props`)* | — |
| | | | ظاهر | • **تنبيهات تاريخ انتهاء المستندات** ➔ [`arch_attention`](Screen_Specifications/05_MOD05_Archive_Boxes_Specs.md) | `u_arch_08` |
| **6** | **اشعار الوثائق** | `_البريدالإلكترونيToolStripMenuItem` | ظاهر | • **الاشعارات المطلوبة** (`_مراقبةالبريدالإلكتروني...`) ➔ `Process.Start(\Doc.exe)` **[MISSING]** | — |
| **7** | **أرشيف القيود** | `_أرشيفالقيودالمحاسبية...` | مخفي (`Vis=False`) | • **بحث عن قيد** ➔ [`GornalArchive`](Screen_Specifications/05_MOD05_Archive_Boxes_Specs.md) | `u_faw_01` |
| **8** | **مساعدة** | `_مساعدةToolStripMenuItem` | مخفي (`Vis=False`) | • **الدعم الفني عبر الإنترنت** ➔ `suport`<br>• **دروس تعليم استخدام البرنامج** ➔ `gawla`<br>• **موقع البرنامج على الإنترنت** ➔ `Process.Start()`<br>• **معلومات الإتصال بنا** ➔ `hawel`<br>• **حول البرنامج** ➔ `hawel` | — |

---

## 4. خريطة لوحة التحكم والشاشة الرئيسية (`contorolform`)

تُفتح [`contorolform`](Screen_Specifications/01_MOD01_Startup_Auth_Shell_Specs.md) (`الشاشة الرئيسية`) تلقائياً داخل `g_mainform` وتتكوّن من منطقتين:

### أ. التبويبات السبعة (`_TabPane1`)
1. **`TabN1` — إعدادات البرنامج:**
   - زر `إعدادت البرنامج` ➔ `props`
2. **`TabN2` — عمليات الوارد** *(أزراره مضبوطة بالتصميم `Vis=False` وقد تتفعل من `View.txt` / الصلاحيات)*:
   - `سجل المعاملات الواردة` ➔ `all_wared` (`u_wared_search`)
   - `سجل الإحالات للمعاملات` ➔ `all_wared_t` (`u_wared_ehala`)
   - `وارد جديد` ➔ `new_wared` (`u_wared_add`)
3. **`TabN3` — عمليات الصادر:**
   - `سجل الإحالات` ➔ `all_sader_t` (`u_sader_ehala`)
   - `صادر جديد` ➔ `new_sader` (`u_sader_add`)
   - `سجل المعاملات الصادرة` ➔ `all_sader` (`u_sader_search`)
4. **`TabN4` — خطوط سير المعاملات:**
   - `سجل الإحالات` ➔ `all_tamem_t` (`u_tam_ehala`)
   - `معاملة جديد` ➔ `tamem` (`u_tam_02`)
   - `سجل معاملات` ➔ `all_tamem` (`u_tam_01`)
5. **`TabN5` — الأرشيف المستقل للوثائق:**
   - `تنبيهات الوثائق` ➔ `arch_attention` (`u_arch_08`)
   - `بحث في الأرشيف المستقل للوثائق` ➔ `arch_search` (`u_arch_01`)
   - `أرشفة جديد` ➔ `frm_attchmentsMange_2` (`u_arch_02`)
6. **`TabN6` — أرشيف الصناديق** *(ظهوره مشروط بقيمة `prop.faw = True` في قاعدة البيانات)*:
   - `تنبيهات الوثائق` ➔ `arch_attention` *(أو `aksam`؟ عبر `Button8`)* — تحقق في `contorolform`: `_Button8` في `TabN6`!
   - `أرشفة جديد` ➔ `frm_faw` (`u_faw_02`)
   - `بحث في الأرشيف الخاص` ➔ `arch_search_faw` (`u_faw_01`)
7. **`TabN7` — (تبويب بلا عنوان نصي):**
   - `تقارير المراسلات` ➔ `Process.Start(\Rep.exe)` **[MISSING]**
   - `تقاريــر المعاملات` ➔ `Process.Start(\RepSajal.exe)` **[MISSING]**

### ب. أيقونات الصناديق السريعة، الإعدادات الفردية، والإشعارات التلقائية
- **صندوق معاملات السجل** (`PictureBox6`) ➔ `tamem_inbox` (`u_tamem_box`)
- **صندوق إحالات الوارد** (`PictureBox7`) ➔ `wared_inbox` (`u_wared_box`)
- **وارد واجب الرد** (`PictureBox8`) ➔ `wared_rd_atention`
- **صندوق إحالات الصادر** (`PictureBox1`) ➔ `sader_inbox` (`u_sader_box`)
- **صادر واجب الرد** (`PictureBox3`) ➔ `sader_rd_atention`
- **وثائق تحتاج تجديد** (`PictureBox4`) ➔ `arch_attention` (`u_arch_08`)
- **إعدادات المستخدم الحالي** (`Button25`) ➔ `users_2` ➔ `user_edit` (تغيير كلمة المرور) / `userscontrol`
- **شاشة الإحصائيات** (`Button9` / `counter_01`) ➔ `counter_01`
- **المؤقت التلقائي (`timer_noti_Tick`):** يطلق نوافذ إشعارات منبثقة في الزاوية (`tamem_noti`, `wared_noti`, `wared_noti_rd`, `sader_noti`, `sader_noti_rd`) عند ارتفاع العداد مقارنة بآخر فحص وبشرط تفعيل صلاحيات الإشعار (`u_tam_12`, `u_wared_12`, `u_wared_122`, `u_sader_12`, `u_sader_122`).

---

## 5. مسارات الملاحة الفرعية داخل الوحدات (Sub-Screen Flows)

### 5.1 مسار معاملات السجل العقاري / التعاميم (`tamem`)
- **إنشاء/عرض معاملة (`tamem`):**
  - استعلام/تجهيز مستندات ➔ `FaxColl` (تحضير من السكانر/الأرشيف/البريد)
  - اختيار مجلد حفظ إلكتروني ➔ `ins_folder`
  - اختيار مشروع ➔ `mash_in` ➔ `mashroo`
  - معاينة الهيكل الإداري ➔ `haikal_in`
  - البدء بخط السير / إحالة ➔ `tawgih_tamem` ➔ (إرسال SMS: `sendsms` / إلحاق من الأرشيف: `arch_search`)
  - استعراض رد محدد ➔ `t_op_rd` ➔ `all_rodod`
  - إضافة ملاحظة ➔ `w_note`
  - إرسال بريد إلكتروني ➔ `SendEMail1` ➔ (`maillist`, `mailfiles`)
  - طباعة ➔ `p_tamem` (بيان مع إحالات) / `p_tamem_memo` (بيان مع ملاحظات)
  - خارجي مفقود ➔ `\Scanner.exe`, `\tamem.exe`
- **صندوق معاملات السجل (`tamem_inbox`):**
  - تأكيد استلام ➔ `taked_t` (Dialog)
  - رد ➔ `tawgih_tamem` (في وضع `rd="rd"`)
  - إحالة للإدارة التالية ➔ `tawgih_tamem`
  - معاينة بيانات الرد ➔ `t_op_rd`
  - جميع الردود المباشرة ➔ `all_rodod`
  - جميع الإحالات والملاحظات ➔ `all_rd_memo` ➔ تقرير `all_tam_01_t2` / `t_op_rd`
  - فلتر النزول الميداني (`RadioButton10`) ➔ `Process.Start(\Eng.exe)` **[MISSING]**

### 5.2 مسار الوارد (`wared`)
- `new_wared` (اختيار النوع: عام/سري/مخصص + داخلي/خارجي، أو من `t_outlook` / `FaxColl`) ➔ `wared`
- داخل `wared`: نفس تفريعات `tamem` مع استبدال الصناديق والجهات: `geha_in` ➔ `gehat`، `tawgih_wared`، `w_op_rd`، `k_taslem_w` ➔ `all_wared_01_tas`، `p_wared`، `p_wared_memo`، إنشاء صادر مرتبط (`new_sader` / `sader`)، طباعة الاستمارة عبر **`Cover2022.exe`** (`Button10`) أو **`cover2021.exe`** (`Button12`)، وخارجي مفقود `\Scanner.exe` و `\Wared_Move.exe`.
- `wared_inbox` ➔ `taked`, `tawgih_wared`, `w_op_rd`, `t_op_rd_w`, `all_rd_memo_w` ➔ `all_wared_01_t2_w`, `all_rodod`.
- `wared_rd_atention` ➔ `edit_atten`, `wared`, `new_wared`.

### 5.3 مسار الصادر (`sader`)
- `new_sader` ➔ `sader`
- داخل `sader`: `tawgih_sader`, `s_op_rd`, `k_taslem` ➔ `all_sader_01_tas`, `multi_sader` (إنشاء نسخ لجهات متعددة من `gehat`), `print_barcode` ➔ `bar_p`/`bar_p2`, `p_sader`, `p_sader_memo`, ربط بوارد (`new_wared`/`wared`), ومفقود `\Scanner.exe`.
- `sader_inbox` ➔ `taked_s`, `tawgih_sader`, `t_op_rd_s`, `w_op_rd`, `all_rd_memo_s` ➔ `all_sader_01_t2_s`, `ins_file`, `all_rodod`.
- `sader_rd_atention` ➔ `edit_atten_s`, `sader`, `new_sader`.

### 5.4 مسار الأرشفة الإلكترونية والخاصة
- `frm_attchmentsMange_2` ➔ `arch_folder` (استيراد شجرة مجلدات), `arc_atten`, `add_u_arch` *(معطوبة لغياب `kesm`/`arch_user`)*, `print_arch` ➔ `arch_par`, ومفقود `\Scanner.exe`.
- `arch_search` ➔ `ins_file` (نسخ لمجلد آخر), `FaxColl`, `arc_atten`, `add_u_arch`, `print_arch`.
- `arch_attention` ➔ `arc_atten2`, `add_u_arch`.
- `frm_faw` ➔ `mash_in`, `arch_folder`, `arc_atten`, `add_u_arch`, `print_arch`.
- `GornalArchive` ➔ `frm_faw_det`, `add_u_arch`.

### 5.5 مسار الإعدادات والصلاحيات (`props`)
- من `props` (11 تبويباً) تتفرع الشاشات الفرعية:
  - الهيكل والموظفون: `edarat`, `aksam`, `emplo`, `add_u_sender`
  - التصنيفات: `momlah`, `halat`, `mashroo`, `malafat`
  - الجهات: `gehat`
  - المجلدات والصلاحيات: `add_u_folder`, `ins_folder`
  - المستخدمون: `userscontrol`
  - الرسائل والباركود: `sms_temp`, `barcode` ➔ `print_barcode` ➔ (`bar_p`, `bar_p2`)

---

## 6. المناطق غير القابلة للوصول والمفقودة (Inaccessible & Unreachable Inventory)

### أ. شاشات وتقارير يتيمة داخل `11نظام تراسل 2022.exe` (`UNREACHABLE_FROM_ENTRY` — 11 كياناً)
لا يوجد أي مسار ملاحي (`Show` / `ShowDialog` / `New`) يصل إليها من نقطة الإقلاع أو القوائم أو الأزرار:
1. `Admin` — شاشة دخول قديمة متبقية من قالب `stor1`.
2. `regest` — شاشة تفعيل البرنامج (تم تجاوزها في النسخة النهائية؛ تُحيل لـ `contorolform` لو فُتحت).
3. `GornalArchiveIn` — نسخة أرشيف خاص بديلة مهجورة (استُعيض عنها بـ `frm_faw`).
4. `koyod` — شاشة بحث في القيود المحاسبية (بقايا محاسبة مخفية).
5. `print_k` — تقرير `XtraReport` تابع لـ `koyod`.
6. `bar1` — تقرير باركود قديم يحمل حقول أصناف (`_k_name`, `_k_price`, `_k_kode`).
7. `Form1` — شاشة تجريبية تحوي `Button1` يفتح `sader`.
8. `Form2` — شاشة تجريبية تحوي استعلاماً مقحماً `'1-1-2020-1441'` و `TreeList1`.
9. `msgbox_f`, `msgbox_save`, `msgbox_save2` — مربعات رسائل غير مستعملة في الواجهة (رغم وجود مرجع في `Mod2` دون واجهة مستدعية من الشاشات).

### ب. ملفات تنفيذية خارجية مستدعاة ومفقودة (`NOT_ACCESSIBLE` — 8 ملفات)
| الملف المستدعى | الشاشات التي تستدعيه | الوظيفة المتوقعة |
|---|---|---|
| `\Scanner.exe` | `wared`, `sader`, `tamem`, `frm_attchmentsMange_2`, `frm_faw`, `frm_faw_det`, `GornalArchiveIn` | سحب المستندات من الماسح الضوئي |
| `\Wared_Move.exe` | `wared` | نقل/حركة الوارد (`Button5`: "الحركة") |
| `\tamem.exe` | `tamem` | عملية خارجية مساعدة للمعاملة |
| `\Doc.exe` | `g_mainform`, `all_tamem` | إشعارات الوثائق / محرر مستندات |
| `\Eng.exe` | `tamem_inbox` (`_RadioButton10`) | وحدة النزول الميداني للمهندسين |
| `\RepSajal.exe` | `contorolform` (`_Button21` في `TabN7`) | تقارير معاملات السجل العقاري |
| `\Rep.exe` | `contorolform` (`_Button4` في `TabN7`) | تقارير المراسلات العامة |
| `\TeamViewerQS.exe` | `intro`, `suport` | برنامج الدعم الفني عن بُعد (أُرفق `AnyDesk.exe` يدوياً بدلاً منه) |

### ج. وحدة مساعدة معطلة عند التشغيل (`NOT_ACCESSIBLE_RUNTIME`)
- **`All_waradFinl.exe`**: يحتوي 4 شاشات و 5 تقارير Crystal، لكنه ينهار فور الإقلاع بـ `FileLoadException` لطلب `DevComponents.DotNetBar2 v11.0.0.0` بينما الموجود `v10.4.0.1`.

### د. جداول بيانات حية بدون شاشة في النظام الرئيسي (`NO_UI_FOUND`)
- `PropRequest` (133 صفاً)، `PropRequestSub` (653 صفاً)، `PropStructure` (31 صفاً)، `aksamSajal` (19 صفاً)، `Visitors` (0 صف)، `w_eng` (0 صف)، `docx_Files` (0 صف) — لم يُرصد لها أي شاشة في `11نظام تراسل 2022.exe` (يحتمل ارتباط بعضها بـ `RepSajal.exe`, `Eng.exe`, `Doc.exe` أو نظام خارجي — OQ-001/OQ-003).

---

*آخر تحديث: 2026-11-30 | فريق التحليل المؤسسي*
