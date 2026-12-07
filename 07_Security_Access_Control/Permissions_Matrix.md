# مصفوفة الصلاحيات التفصيلية (Permissions Matrix — PH-07)

**المرحلة:** PH-07 | **إجمالي أعمدة الصلاحية (bit):** 117 عموداً (116 صلاحية + stop) | **ملف Excel الشامل:** [Permissions_Matrix.xlsx](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/07_Security_Access_Control/Permissions_Matrix.xlsx)

> **ضوابط إضافية مرصودة:** إضافةً للمصفوفة أدناه، يطبق النظام **نطاقات الرؤية الـ 4** (u_level2: أنا فقط / القسم / الإدارة / الكل)، **صلاحيات مجلدات الأرشفة** (w_s_kind_perm = 0 صف)، و**صلاحيات تفويض المرسلين** (sub_sender = 0 صف).

| معرف | العمود | المتغير | الوحدة | M1 | M2 | M3 | M4 | M5 | التكرار | شاشات IL المستدعية | التقييم الأمني |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PERM-001 | stop | u_stop | MOD-01/06 | · | · | · | · | · | 0 / 13 | — (غير مقروءة مباشرة بـ IL أو عبر props_Load) | علم تعطيل الحساب (0/13 موقوف) |
| PERM-002 | arch_01 | u_arch_01 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | contorolform, g_mainform, pass, tawgih_sader, tawgih_tamem, tawgih_wared | مقيدة بأدوار محددة |
| PERM-003 | arch_02 | u_arch_02 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | contorolform, g_mainform, pass | مقيدة بأدوار محددة |
| PERM-004 | arch_03 | u_arch_03 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | arch_search, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchiveIn, pass | مقيدة بأدوار محددة |
| PERM-005 | arch_04 | u_arch_04 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | arch_search, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchiveIn, pass | مقيدة بأدوار محددة |
| PERM-006 | arch_05 | u_arch_05 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | arch_attention, arch_search, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchiveIn, pass | مقيدة بأدوار محددة |
| PERM-007 | arch_06 | u_arch_06 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | arch_search, frm_attchmentsMange_2, frm_faw, frm_faw_det, GornalArchiveIn, pass | مقيدة بأدوار محددة |
| PERM-008 | arch_07 | u_arch_07 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | frm_attchmentsMange_2, pass | مقيدة بأدوار محددة |
| PERM-009 | arch_08 | u_arch_08 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | contorolform, g_mainform, pass | مقيدة بأدوار محددة |
| PERM-010 | mail_01 | u_mail_01 | MOD-08 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | pass | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-011 | mail_02 | u_mail_02 | MOD-08 | ✓ | ✓ | ✓ | · | · | 4 / 13 | pass | مقيدة بأدوار محددة |
| PERM-012 | mail_03 | u_mail_03 | MOD-08 | ✓ | ✓ | ✓ | · | · | 4 / 13 | pass | مقيدة بأدوار محددة |
| PERM-013 | mail_04 | u_mail_04 | MOD-08 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | pass | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-014 | a01 | u_a01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | g_mainform, pass, props | مقيدة بأدوار محددة |
| PERM-015 | b01 | u_b01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-016 | b02 | u_b02 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-017 | b03 | u_b03 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-018 | b04 | u_b04 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-019 | c01 | u_c01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-020 | c02 | u_c02 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-021 | c03 | u_c03 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-022 | c04 | u_c04 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-023 | d01 | u_d01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-024 | d02 | u_d02 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-025 | d03 | u_d03 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-026 | d04 | u_d04 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-027 | e01 | u_e01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-028 | e02 | u_e02 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | geha_in, pass, props | مقيدة بأدوار محددة |
| PERM-029 | e03 | u_e03 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-030 | e04 | u_e04 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-031 | f01 | u_f01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-032 | f02 | u_f02 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-033 | f03 | u_f03 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | pass, props | مقيدة بأدوار محددة |
| PERM-034 | f04 | u_f04 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-035 | g01 | u_g01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-036 | g02 | u_g02 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | mash_in, props | مقيدة بأدوار محددة |
| PERM-037 | g03 | u_g03 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-038 | g04 | u_g04 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-039 | h01 | u_h01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-040 | h02 | u_h02 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-041 | h03 | u_h03 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-042 | h04 | u_h04 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-043 | h05 | u_h05 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-044 | i01 | u_i01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-045 | j01 | u_j01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-046 | k01 | u_k01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | g_mainform, props | مقيدة بأدوار محددة |
| PERM-047 | l01 | u_l01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | props | مقيدة بأدوار محددة |
| PERM-048 | acc01 | u_acc01 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | — (غير مقروءة مباشرة بـ IL أو عبر props_Load) | مقيدة بأدوار محددة |
| PERM-049 | acc02 | u_acc02 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | koyod | مقيدة بأدوار محددة |
| PERM-050 | acc03 | u_acc03 | MOD-06 / MOD-01 | ✓ | ✓ | · | · | · | 2 / 13 | koyod | مقيدة بأدوار محددة |
| PERM-051 | tam_01 | u_tam_01 | MOD-02 | ✓ | ✓ | · | · | · | 2 / 13 | all_tamem, all_tamem_t, contorolform, g_mainform | مقيدة بأدوار محددة |
| PERM-052 | tam_02 | u_tam_02 | MOD-02 | · | · | · | · | · | 0 / 13 | all_tamem_t, contorolform, FaxColl, g_mainform, t_outlook | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-053 | tam_03 | u_tam_03 | MOD-02 | · | · | · | · | · | 0 / 13 | all_tamem | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-054 | tam_04 | u_tam_04 | MOD-02 | · | · | · | · | · | 0 / 13 | — (غير مقروءة مباشرة بـ IL أو عبر props_Load) | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-055 | tam_05 | u_tam_05 | MOD-02 | ✓ | ✓ | · | · | · | 2 / 13 | tamem | مقيدة بأدوار محددة |
| PERM-056 | tam_06 | u_tam_06 | MOD-02 | ✓ | ✓ | · | · | · | 2 / 13 | tamem | مقيدة بأدوار محددة |
| PERM-057 | tam_07 | u_tam_07 | MOD-02 | · | · | · | · | · | 0 / 13 | tamem | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-058 | tam_08 | u_tam_08 | MOD-02 | · | · | · | · | · | 0 / 13 | tamem | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-059 | tam_09 | u_tam_09 | MOD-02 | ✓ | ✓ | · | · | · | 2 / 13 | tamem | مقيدة بأدوار محددة |
| PERM-060 | tam_10 | u_tam_10 | MOD-02 | · | · | · | · | · | 0 / 13 | tamem | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-061 | tam_11 | u_tam_11 | MOD-02 | ✓ | ✓ | · | · | · | 2 / 13 | tamem, users_2 | مقيدة بأدوار محددة |
| PERM-062 | tam_12 | u_tam_12 | MOD-02 | ✓ | ✓ | · | · | · | 2 / 13 | contorolform, users_2 | مقيدة بأدوار محددة |
| PERM-063 | sms_on | u_sms_on | MOD-08 / MOD-03 / MOD-04 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | sader, tawgih_sader, tawgih_tamem, tawgih_wared, wared | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-064 | email_on | u_email_on | MOD-08 | ✓ | ✓ | · | · | · | 2 / 13 | sader, wared | مقيدة بأدوار محددة |
| PERM-065 | wared_am | u_wared_am | MOD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | all_wared, all_wared_t, new_wared, wared_rd_atention | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-066 | wared_ser | u_wared_ser | MOD-03 | ✓ | ✓ | · | · | · | 2 / 13 | all_wared, all_wared_t, new_wared, wared_rd_atention | مقيدة بأدوار محددة |
| PERM-067 | wared_khs | u_wared_khs | MOD-03 | ✓ | ✓ | · | · | · | 2 / 13 | all_wared, all_wared_t, new_wared, wared_rd_atention | مقيدة بأدوار محددة |
| PERM-068 | wared_12 | u_wared_12 | MOD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | contorolform, users_2 | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-069 | wared_122 | u_wared_122 | MOD-03 | · | · | ✓ | ✓ | ✓ | 11 / 13 | contorolform, users_2 | مقيدة بأدوار محددة |
| PERM-070 | wared_sms_1 | u_wared_sms_1 | MOD-08 / MOD-03 / MOD-04 | · | · | · | · | · | 0 / 13 | sader, users_2, wared | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-071 | wared_sms_2 | u_wared_sms_2 | MOD-08 / MOD-03 / MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | tawgih_tamem, tawgih_wared, users_2 | مقيدة بأدوار محددة |
| PERM-072 | wared_search | u_wared_search | MOD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | contorolform, g_mainform | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-073 | wared_view | u_wared_view | MOD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | all_wared, all_wared_t, sader, wared | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-074 | wared_add | u_wared_add | MOD-03 | · | · | ✓ | ✓ | · | 10 / 13 | all_wared, all_wared_t, contorolform, FaxColl, g_mainform, sader, t_outlook | مقيدة بأدوار محددة |
| PERM-075 | wared_edit | u_wared_edit | MOD-03 | · | · | · | · | · | 0 / 13 | all_wared | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-076 | wared_dell | u_wared_dell | MOD-03 | · | · | · | · | · | 0 / 13 | all_wared, all_wared_t | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-077 | wared_05 | u_wared_05 | MOD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | wared | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-078 | wared_06 | u_wared_06 | MOD-03 | ✓ | ✓ | · | · | · | 2 / 13 | wared | مقيدة بأدوار محددة |
| PERM-079 | wared_07 | u_wared_07 | MOD-03 | · | · | · | · | · | 0 / 13 | wared | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-080 | wared_08 | u_wared_08 | MOD-03 | · | · | · | · | · | 0 / 13 | wared | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-081 | wared_09 | u_wared_09 | MOD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | wared | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-082 | wared_10 | u_wared_10 | MOD-03 | ✓ | ✓ | · | · | · | 2 / 13 | wared | مقيدة بأدوار محددة |
| PERM-083 | sader_am | u_sader_am | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | all_sader, all_sader_t, new_sader, sader_rd_atention | مقيدة بأدوار محددة |
| PERM-084 | sader_ser | u_sader_ser | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | all_sader, all_sader_t, new_sader, sader_rd_atention | مقيدة بأدوار محددة |
| PERM-085 | sader_khs | u_sader_khs | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | all_sader, all_sader_t, new_sader, sader_rd_atention | مقيدة بأدوار محددة |
| PERM-086 | sader_12 | u_sader_12 | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | contorolform, users_2 | مقيدة بأدوار محددة |
| PERM-087 | sader_122 | u_sader_122 | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | contorolform, users_2 | مقيدة بأدوار محددة |
| PERM-088 | sader_sms_1 | u_sader_sms_1 | MOD-08 / MOD-03 / MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | sader, users_2 | مقيدة بأدوار محددة |
| PERM-089 | sader_sms_2 | u_sader_sms_2 | MOD-08 / MOD-03 / MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | tawgih_sader, users_2 | مقيدة بأدوار محددة |
| PERM-090 | sader_search | u_sader_search | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | contorolform, g_mainform | مقيدة بأدوار محددة |
| PERM-091 | sader_view | u_sader_view | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | all_sader, all_sader_t, sader, wared | مقيدة بأدوار محددة |
| PERM-092 | sader_add | u_sader_add | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | all_sader, all_sader_t, contorolform, FaxColl, g_mainform, sader, t_outlook, wared | مقيدة بأدوار محددة |
| PERM-093 | sader_edit | u_sader_edit | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | all_sader | مقيدة بأدوار محددة |
| PERM-094 | sader_dell | u_sader_dell | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | all_sader | مقيدة بأدوار محددة |
| PERM-095 | sader_05 | u_sader_05 | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | sader | مقيدة بأدوار محددة |
| PERM-096 | sader_06 | u_sader_06 | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | sader | مقيدة بأدوار محددة |
| PERM-097 | sader_07 | u_sader_07 | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | sader | مقيدة بأدوار محددة |
| PERM-098 | sader_08 | u_sader_08 | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | sader | مقيدة بأدوار محددة |
| PERM-099 | sader_09 | u_sader_09 | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | sader | مقيدة بأدوار محددة |
| PERM-100 | sader_10 | u_sader_10 | MOD-04 | ✓ | ✓ | · | · | · | 2 / 13 | sader | مقيدة بأدوار محددة |
| PERM-101 | barcode | u_barcode | MOD-07/09 | ✓ | ✓ | · | · | · | 2 / 13 | g_mainform, props | مقيدة بأدوار محددة |
| PERM-102 | wared_ehala | u_wared_ehala | MOD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | contorolform, g_mainform | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-103 | sader_ehala | u_sader_ehala | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | contorolform, g_mainform | مقيدة بأدوار محددة |
| PERM-104 | tam_ehala | u_tam_ehala | MOD-02 | ✓ | ✓ | · | · | · | 2 / 13 | contorolform, g_mainform | مقيدة بأدوار محددة |
| PERM-105 | wared_box | u_wared_box | MOD-03 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | contorolform, g_mainform | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-106 | sader_box | u_sader_box | MOD-04 | ✓ | ✓ | ✓ | · | · | 4 / 13 | contorolform, g_mainform | مقيدة بأدوار محددة |
| PERM-107 | tamem_box | u_tamem_box | MOD-02 | ✓ | ✓ | · | · | · | 2 / 13 | contorolform, g_mainform | مقيدة بأدوار محددة |
| PERM-108 | ehala_all | u_ehala_all | MOD-02/03/04 | ✓ | ✓ | ✓ | ✓ | ✓ | 13 / 13 | sader_inbox, tamem_inbox, wared_inbox | ممنوحة للجميع (13/13 — مراجعة مبدأ أقل صلاحية) |
| PERM-109 | edit_arch_trasl | u_edit_arch_trasl | MOD-02..05 | ✓ | ✓ | · | · | · | 2 / 13 | sader, sader_inbox, tamem, tamem_inbox, wared, wared_inbox | مقيدة بأدوار محددة |
| PERM-110 | copydb | u_copydb | MOD-07 | ✓ | · | · | · | · | 1 / 13 | — (غير مقروءة مباشرة بـ IL أو عبر props_Load) | حساسة جداً: النسخ الاحتياطي (1/13) |
| PERM-111 | new_op1 | u_new_op1 | MOD-01/06 | ✓ | ✓ | · | · | · | 2 / 13 | sader, sader_inbox | مقيدة بأدوار محددة |
| PERM-112 | new_op2 | u_new_op2 | MOD-01/06 | · | · | · | · | · | 0 / 13 | — (غير مقروءة مباشرة بـ IL أو عبر props_Load) | ميتة/غير مستخدمة (0/13 — Dead Bit) |
| PERM-113 | faw_01 | u_faw_01 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | contorolform, g_mainform | مقيدة بأدوار محددة |
| PERM-114 | faw_02 | u_faw_02 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | contorolform | مقيدة بأدوار محددة |
| PERM-115 | faw_03 | u_faw_03 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | frm_faw, frm_faw_det | مقيدة بأدوار محددة |
| PERM-116 | faw_04 | u_faw_04 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | frm_faw, frm_faw_det, GornalArchiveIn | مقيدة بأدوار محددة |
| PERM-117 | faw_05 | u_faw_05 | MOD-05 | ✓ | ✓ | · | · | · | 2 / 13 | frm_faw, frm_faw_det, GornalArchiveIn | مقيدة بأدوار محددة |
