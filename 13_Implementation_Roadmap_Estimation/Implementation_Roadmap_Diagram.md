# مخطط خارطة طريق التنفيذ والتبعيات (Implementation Roadmap Visual Diagram)

**المرحلة:** PH-13 — خارطة طريق التنفيذ وتقدير الجهد والتعقيد  
**الملفات:** [Implementation_Roadmap_Diagram.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/13_Implementation_Roadmap_Estimation/Implementation_Roadmap_Diagram.svg) | [Implementation_Roadmap_Diagram.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/13_Implementation_Roadmap_Estimation/Implementation_Roadmap_Diagram.mmd)

> **تنبيه قراءة المخطط:** التواريخ في تمثيل Mermaid أسفله افتراضية لتمثيل المسافات النسبية فقط؛ بينما يوضّح مخطط **`SVG` الرسمي** المسار الحرج بالأسابيع النسبية (`Pre-T0`, `W1..W28`) دون أي وعود زمنية تقويمية مسبقة.

```mermaid
gantt
    title خارطة طريق التنفيذ الواقعية (التسلسل النسبي بالأسابيع من T0 — خيارات OPT-A vs OPT-B/C)
    dateFormat  YYYY-MM-DD
    axisFormat  W%W
    section بوابة ما قبل البدء
    MS-00 طوارئ Aldiwan + حسم DEC-007..014 + جرد العتاد :milestone, m0, 2026-01-01, 21d
    section البناء الأساسي والهندسي
    MS-01 الأساس المعماري وSQL النظيف وUmAlQura       :crit, p1, after m0, 21d
    MS-02 الأمن RBAC/RLS وAuditLogs والإدارة/LegacyActors :crit, p2, 2026-02-05, 28d
    MS-03 الوحدات الأساسية (المراسلات والأرشفة والبحث)     :crit, p3, 2026-02-26, 35d
    MS-04 محرك سير العمل وقائمة التحصيل والصندوق الموحد    :crit, p4, 2026-03-26, 28d
    MS-05 التقارير PDF/QR ولوحة SLA والماسح وSignalR      :p5, 2026-04-16, 28d
    section الهجرة والجودة والإطلاق
    MS-06 خط ETL (CLN/VAL) وبروفات Amran وAldiwan       :crit, p6, 2026-03-12, 63d
    MS-07 الاختبارات الشاملة والأمن والحمل وتمرين DR      :crit, p7, 2026-05-07, 21d
    MS-08 التشغيل التجريبي المقيد (Pilot & UAT)           :p8, 2026-05-28, 14d
    MS-09 إعداد الأدلة وتدريب الإدارات وفريق IT           :p9, 2026-06-04, 14d
    MS-10 النشر والقطع في نهاية الأسبوع + Hypercare 72h   :milestone, m10, 2026-06-18, 7d
    MS-11 الدعم الميداني وإسقاط MOD-10 (Wave 3)           :p11, after m10, 28d

```
