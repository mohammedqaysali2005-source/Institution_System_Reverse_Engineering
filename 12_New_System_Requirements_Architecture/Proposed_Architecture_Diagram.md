# المخطط المعماري المقترح للنظام الجديد (Proposed Architecture Diagram)

**المرحلة:** PH-12 — متطلبات النظام الجديد والمخطط المعماري  
**المراجع:** [Architecture_Options_Analysis.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/12_New_System_Requirements_Architecture/Architecture_Options_Analysis.md) | [Proposed_Module_Blueprint.md](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/12_New_System_Requirements_Architecture/Proposed_Module_Blueprint.md)  
**ملفات الرسم:** [Proposed_Architecture_Diagram.svg](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/12_New_System_Requirements_Architecture/Proposed_Architecture_Diagram.svg) | [Proposed_Architecture_Diagram.mmd](file:///c:/Users/lenovo/Desktop/Institution_System_Reverse_Engineering/12_New_System_Requirements_Architecture/Proposed_Architecture_Diagram.mmd)

## 1. التمثيل البصري المعماري (`Mermaid Flowchart`)

```mermaid
flowchart TB
    subgraph LEGACY["الوضع الحالي المُلغى (As-Is Anti-Patterns Removed)"]
        L1["WinForms 11نظام تراسل + 4 EXEs مساعدة<br/>اتصال SQL مباشر Port 1433 | conn.txt ('123')<br/>Crystal X86 | 13 .txt IPC | SIMPLE Backup"]
    end

    subgraph CLIENTS["خيارات طبقة العرض — معلَّقة لحسم DEC-014"]
        direction LR
        OPTA["خيار أ (OPT-A): الأبسط<br/>ASP.NET Core 8 MVC/Razor RTL<br/>متصفح LAN (صفر تثبيت)"]
        OPTB["خيار ب (OPT-B): المعياري القابل للتوسع<br/>React/Blazor SPA (OpenAPI Client)<br/>متصفح LAN + تجربة تفاعلية"]
        OPTC["خيار ج (OPT-C): المكيَّف للعتاد<br/>.NET 8 WPF/WinForms Client<br/>HTTPS REST فقط (USB TWAIN/Thermal)"]
    end

    HW["أجهزة المكاتب (OQ-028)<br/>ماسحات ضوئية (Web TWAIN / Agent) • طابعات QR حرارية"]

    subgraph CORE["النواة الخادمية المؤمَّنة المشتركة — ASP.NET Core 8 (HTTPS / TLS 1.2+)"]
        direction TB
        GW["بوابة المصادقة والتحقق<br/>Argon2id + MFA + JWT/Cookie + Rate Limit + Parameterized ORM"]
        subgraph MODS["الوحدات المستهدفة المعزولة (MOD-TGT-01 .. 08)"]
            M1["MOD-TGT-01: الهوية RBAC / RLS / SoD / ar-YE UmAlQura"]
            M2["MOD-TGT-02: سجل التدقيق Append-Only + Diff Viewer"]
            M3["MOD-TGT-03: المراسلات والسجل العقاري + State Machine + Checklist"]
            M4["MOD-TGT-04: الأرشفة والصناديق + المسح + Streaming ZIP"]
            M5["MOD-TGT-05: الإدارة + محرر hikal_flow + الإعدادات + LegacyActors"]
            M6["MOD-TGT-06: التقارير الموحدة PDF/XLSX + QR + لوحة SLA"]
            M7["MOD-TGT-07: الإشعارات SignalR + Outbox (SMS +967 / SMTP — DEC-013)"]
            M8["MOD-TGT-08: النسخ الآلي 3-2-1 + DR Drill + فحص صحة /health"]
        end
    end

    subgraph DATA["طبقة البيانات والتخزين والتعافي المحصنة (On-Premises LAN Only)"]
        DB[("SQL Server 2019+ (Compat>=150)<br/>FULL Recovery | RCSI=ON | Arabic_100_CI_AS<br/>PK + FK + SEQUENCE + Full-Text + AuditLogs")]
        VAULT[("مخزن الملفات المركزي (File Share / MinIO S3)<br/>تجزئة SHA-256 | مفصول عن SQL BLOB")]
        BKP[("النسخ الاحتياطي 3-2-1 والنسخة المعزولة NAS/Off-site<br/>Full يومي + Diff + Log 15m + VERIFYONLY (RPO<=15m / RTO<=2h)")]
        GATE["بوابة معزولة حتى DEC-009:<br/>PropRequest* (817) & Quarantined Orphans (DEC-007)"]
    end

    OPTA & OPTB & OPTC -->|HTTPS / TLS 1.2+ Only| GW
    HW -.-> OPTA & OPTB & OPTC
    GW --> MODS
    M1 & M2 & M3 & M5 & M6 & M7 --> DB
    M4 --> VAULT
    M4 --> DB
    M8 --> DB & VAULT & BKP
    DB --- GATE

```

## 2. مكونات الطبقات ونقاط التحول عن المعمارية الحالية

| الطبقة المعمارية | التغيير الجوهري عن الوضع الراهن (`As-Is`) | الخاضع للقرار الإداري |
|---|---|---|
| **طبقة العرض (`Presentation`)** | إنهاء العميل السميك والـ `5 EXEs` والتكرار الثلاثي؛ واستعاضة ذلك بأحد الخيارات الثلاثة (`OPT-A`, `OPT-B`, `OPT-C`) المتصلة عبر `HTTPS` فقط | **`DEC-014`** + `OQ-028` (العتاد) |
| **بوابة العبور والأمن (`Security Boundary`)** | حظر كامل لمنفذ `1433` عن الطرفيات، تفعيل `Argon2id/BCrypt`، `MFA`، `RBAC + RLS` بالخادم، وحذف `conn.txt` وأسرار المصمم | إلزامي في كل الخيارات (`Wave 0`) |
| **نواة الخدمات والأعمال (`Core Modules`)** | توحيد المنطق عبر `MOD-TGT-01..08`، معاملات ذرية (`Unit of Work`)، آلة حالات صريحة، تقويم `UmAlQuraCalendar`، وسجل `AuditLogs Append-Only` | `DEC-008` (هيكلة `tamem/wared`) و`DEC-013` (SMS/Email) |
| **البيانات والتعافي (`Data & DR Tier`)** | `SQL Server 2019+` (`FULL` + `RCSI=ON` + `Arabic_100_CI_AS` + `PK/FK/SEQUENCE`)، فصل المرفقات لمخزن مركزي، ونسخ `3-2-1` بموافقة `RPO/RTO` | `DEC-007` (الأيتام)، `DEC-009` (`PropRequest*`)، `OQ-025` |
