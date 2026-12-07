# جرد العروض البرمجية في قاعدة البيانات (Views Inventory — PH-05)

**المرحلة:** PH-05 | **العدد الإجمالي:** `30` View (`VW-001`..`VW-030`) | **ملف Excel:** [Views_Inventory.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/05_Database_Analysis/Views_Inventory.xlsx)

> أظهر الفحص الحي (`SELECT TOP 0`) أن جميع العروض الـ **30** صالحة للترجمة البنيوية (`30/30`), غير أن **13 عرضاً** لا يرد لها ذكر في تفكيك IL للتطبيق الرئيسي، وعرض `wared_inbox3` يعاني خطأ نسخ قاتلاً بقراءة جداول `tamem` بدلاً من `wared`.

| معرف | المخطط | اسم العرض | الأعمدة | فحص الترجمة | الكيانات المرجعية | الشاشات المستهلكة (IL) | ملاحظات تقنية ومنطقية |
|---|---|---|---:|---|---|---|---|
| VW-001 | `dbo` | `all_tamem_t` | 61 | صالح (30/30) | `dbo.hikal, dbo.tamem, dbo.tamem_sub, dbo.users` | all_tamem_t |  |
| VW-002 | `dbo` | `fill_tree` | 10 | صالح (30/30) | `dbo.w_s_kind, dbo.w_s_kind_perm2` | arch_attention, arch_search, frm_attchmentsMange_2, ins_file, ins_folder |  |
| VW-003 | `dbo` | `folders_prem` | 9 | صالح (30/30) | `dbo.hikal, dbo.w_s_kind, dbo.w_s_kind_perm` | لا يوجد في IL الرئيسي (أو تقارير خارجية) |  |
| VW-004 | `dbo` | `out` | 12 | صالح (30/30) | `dbo.sader, dbo.Tb_Files` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | تكرار متطابق: كلاهما يقرأ من sader و Tb_Files مع COLLATE Arabic_CI_AS |
| VW-005 | `dbo` | `out_sader` | 12 | صالح (30/30) | `dbo.sader, dbo.Tb_Files` | files_out | تكرار متطابق: كلاهما يقرأ من sader و Tb_Files مع COLLATE Arabic_CI_AS |
| VW-006 | `dbo` | `out_wared` | 12 | صالح (30/30) | `dbo.Tb_Files, dbo.wared` | files_out | يحتوي COLLATE Arabic_CI_AS لحل تعارض ترميز Amran |
| VW-007 | `dbo` | `sader_ibox_mail` | 61 | صالح (30/30) | `dbo.hikal, dbo.mail_out, dbo.sader` | sader_inbox |  |
| VW-008 | `dbo` | `sader_inbox` | 77 | صالح (30/30) | `dbo.sader, dbo.sader_sub` | all_rd_memo_s, s_op_rd, sader_inbox, t_op_rd_s |  |
| VW-009 | `dbo` | `sader_stic` | 45 | صالح (30/30) | `dbo.hikal, dbo.sader, dbo.users` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | يحتوي منطق حساب المهلة DATEADD في العرض |
| VW-010 | `dbo` | `sader_w_rd` | 6 | صالح (30/30) | `dbo.sader, dbo.users` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | يحتوي منطق حساب المهلة DATEADD في العرض |
| VW-011 | `dbo` | `sum_Sajal` | 3 | صالح (30/30) | `dbo.tamemFalseCount, dbo.tamemtrueCount` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | عرض تجميعي متداخل لإحصائيات السجل العقاري |
| VW-012 | `dbo` | `tamem_ibox_mail` | 42 | صالح (30/30) | `dbo.hikal, dbo.mail_out, dbo.tamem` | tamem_inbox |  |
| VW-013 | `dbo` | `tamem_inbox` | 59 | صالح (30/30) | `dbo.tamem, dbo.tamem_sub` | all_rd_memo, t_op_rd, tamem_inbox |  |
| VW-014 | `dbo` | `tamem_inbox2` | 61 | صالح (30/30) | `dbo.tamem, dbo.tamem_sub` | tamem_inbox | تكرار متطابق في التعريف المنطقي |
| VW-015 | `dbo` | `tamem_inbox3` | 62 | صالح (30/30) | `dbo.tamem, dbo.tamem_sub` | لا يوجد في IL الرئيسي (أو تقارير خارجية) |  |
| VW-016 | `dbo` | `tamem_stic` | 31 | صالح (30/30) | `dbo.hikal, dbo.tamem, dbo.users` | لا يوجد في IL الرئيسي (أو تقارير خارجية) |  |
| VW-017 | `dbo` | `tamemFalse` | 61 | صالح (30/30) | `dbo.tamem, dbo.tamem_sub` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | تكرار متطابق في التعريف المنطقي |
| VW-018 | `dbo` | `tamemFalseCount` | 2 | صالح (30/30) | `dbo.tamemFalse` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | عرض تجميعي متداخل لإحصائيات السجل العقاري |
| VW-019 | `dbo` | `tamemTrue` | 61 | صالح (30/30) | `dbo.tamem, dbo.tamem_sub` | لا يوجد في IL الرئيسي (أو تقارير خارجية) |  |
| VW-020 | `dbo` | `tamemtrueCount` | 2 | صالح (30/30) | `dbo.tamemTrue` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | عرض تجميعي متداخل لإحصائيات السجل العقاري |
| VW-021 | `dbo` | `un_id` | 8 | صالح (30/30) | `dbo.sader, dbo.wared` | multi_sader, new_sader, new_wared, sader, wared |  |
| VW-022 | `dbo` | `View_1` | 3 | صالح (30/30) | `dbo.aksam, dbo.tamemFalseCount, dbo.tamemtrueCount` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | عرض تجميعي متداخل لإحصائيات السجل العقاري |
| VW-023 | `dbo` | `w_s_kind_perm2` | 7 | صالح (30/30) | `dbo.w_s_kind_perm` | لا يوجد في IL الرئيسي (أو تقارير خارجية) |  |
| VW-024 | `dbo` | `wared_ibox_mail` | 61 | صالح (30/30) | `dbo.hikal, dbo.mail_out, dbo.wared` | wared_inbox |  |
| VW-025 | `dbo` | `wared_inbox` | 78 | صالح (30/30) | `dbo.wared, dbo.wared_sub` | all_rd_memo_w, Form2, t_op_rd_w, w_op_rd, wared_inbox |  |
| VW-026 | `dbo` | `wared_inbox2` | 78 | صالح (30/30) | `dbo.wared, dbo.wared_sub` | wared_inbox |  |
| VW-027 | `dbo` | `wared_inbox3` | 62 | صالح (30/30) | `dbo.tamem, dbo.tamem_sub` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | خلل حرج: يقرأ من tamem و tamem_sub بالخطأ بدلاً من wared! |
| VW-028 | `dbo` | `wared_search` | 76 | صالح (30/30) | `dbo.hikal, dbo.users, dbo.wared, dbo.wared_sub` | userscontrol |  |
| VW-029 | `dbo` | `wared_stic` | 45 | صالح (30/30) | `dbo.hikal, dbo.users, dbo.wared` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | يحتوي COLLATE Arabic_CI_AS لحل تعارض ترميز Amran |
| VW-030 | `dbo` | `wared_w_rd` | 6 | صالح (30/30) | `dbo.users, dbo.wared` | لا يوجد في IL الرئيسي (أو تقارير خارجية) | يحتوي COLLATE Arabic_CI_AS لحل تعارض ترميز Amran |
