# SIIGPA — Academic Planning Management System (Case Study)

Role-based academic planning, multi-stage review, and PDF archival workflow system built for the Department of Exact, Physical, and Natural Sciences (DACEFyN) at the National University of La Rioja (UNLaR).

> [!NOTE]
> This repository is an architectural and engineering **case study** of a supervised professional internship (PPS) project developed by an 8-student team for UNLaR. Because the source code belongs to the team and the host institution, no application source code, screenshots, or institutional datasets are published here. This document covers the problem space, system architecture, data model, workflow state machines, and **my specific contributions** (requirements analysis, end-to-end QA, and technical documentation). All domain examples are genericized.

---

## Problem & Context

Before SIIGPA, annual course syllabi (**PAAC** — *Planificación Anual de Asignatura/Cátedra*) and individual annual teaching plans (**PAAD** — *Planificación Anual de Actividades Docentes*) were drafted in disconnected spreadsheets and paper forms, then routed manually across multiple academic bodies under strict university regulations (Ord. HCS 171/2019, 219/2022, and 448/2011).

This manual workflow created concrete operational bottlenecks:
- **No traceability across review rounds:** field-level observations from pedagogical and disciplinary reviewers were exchanged via email or printed notes, making it difficult to verify whether every observation was addressed before resubmission.
- **Coupled approvals causing delays:** an individual instructor's pending annual plan could stall the approval of an entire course syllabus, even when institutional regulations separate course-level and personal-level accountability.
- **Fragmented final records:** once approved by the Departmental Council, generating the official file (*expediente*), resolution numbers, and signed PDF packages required manual assembly with no integrity verification.

---

## Solution Overview

SIIGPA digitizes the complete lifecycle into a unified web application with strict role-based access control (RBAC), decoupled PAAC and PAAD state machines, field-anchored review comments, and private S3-compatible PDF archival.

### Tech Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| **Framework & UI** | Next.js 14 (App Router), TypeScript, Tailwind CSS | Server Components, Server Actions, and responsive A4 print views |
| **State Management** | Redux Toolkit | Client UI state (selected academic cycle, program, active document, review panel) |
| **Authentication & RBAC** | NextAuth (Credentials + bcrypt) | Role-based session enforcement and mandatory first-login credential update |
| **Database & ORM** | PostgreSQL + Prisma 5 | Relational core + `JSONB` payloads for regulation-versioned PAAC/PAAD forms |
| **Document Archival** | PDFKit + AWS SDK S3 → MinIO AIStor | Automated PDF bundle generation and private S3-compatible object storage |
| **Infrastructure** | Docker & Docker Compose | Containerized app + PostgreSQL + optional MinIO profile with runtime key generation |
| **Automated Testing** | `node:test` + `tsx` | Unit, state-transition, PDF archival, and isolated DB integration checks |

---

## Architecture

```mermaid
flowchart LR
    U["Browser (5 Institutional Roles)"] -->|"HTTPS / Server Actions & API Routes"| APP["Next.js 14 App Router (TypeScript + Redux Toolkit)"]
    APP -->|"Session & Role Checks"| AUTH["NextAuth RBAC (Credentials + bcrypt)"]
    APP -->|"Type-Safe Queries & Transactions"| ORM["Prisma 5 ORM"]
    ORM -->|"Relational Entities + JSONB Forms"| DB[("PostgreSQL")]
    APP -->|"Formalized Expedition Trigger"| PDF["PDFKit Document Generator"]
    PDF -->|"Signed Uploads & Authenticated Proxy Downloads"| S3[("Private S3 / MinIO AIStor Bucket")]
    PDF -->|"SHA Checksum & File Index"| ORM
    DC["Docker Compose (App + DB + Optional MinIO Profile)"] -.->|"Orchestrates & Generates Runtime Keys"| APP
```

---

## Domain Model

The persistence layer comprises **16 Prisma models, 4 enums, and 7 database migrations**, separating institutional hierarchy, dynamic planning payloads, atomic field observations, and archived PDF metadata:

```mermaid
erDiagram
    Carrera ||--o{ PlanEstudio : "contains"
    PlanEstudio ||--o{ Asignatura : "defines"
    Carrera ||--o{ Usuario : "evaluates_via_direction"
    Asignatura ||--o{ AsignacionCatedra : "assigns"
    Usuario ||--o{ AsignacionCatedra : "teaches"
    Asignatura ||--o{ Planificacion : "has_annual_PAAC"
    Planificacion ||--o{ IntegrantePlanificacion : "includes_team"
    Usuario ||--o{ IntegrantePlanificacion : "participates_in"
    Usuario ||--o{ PaadAnual : "owns_annual_PAAD"
    PaadAnual ||--o{ PresentacionPaad : "snapshots"
    Planificacion ||--o{ ItemObservacion : "receives_anchored_notes"
    PaadAnual ||--o{ ItemObservacion : "receives_anchored_notes"
    Planificacion ||--o{ ArchivoExpediente : "archives_PDFs_for"
```

---

## Workflow State Machines

### 1. Course Syllabus Lifecycle (PAAC — 8 States)

```mermaid
stateDiagram-v2
    [*] --> BORRADOR : Draft
    BORRADOR --> ENVIADO_A_REVISION : Submitted for review
    ENVIADO_A_REVISION --> OBSERVADO : Observed (field notes)
    OBSERVADO --> BORRADOR : Returned to author
    ENVIADO_A_REVISION --> APROBADO_PEDAGOGICO : Pedagogical approval (UAP)
    ENVIADO_A_REVISION --> APROBADO_DISCIPLINAR : Disciplinary approval (Program Direction)
    APROBADO_PEDAGOGICO --> APROBADO_PLENO : Disciplinary approval added
    APROBADO_DISCIPLINAR --> APROBADO_PLENO : Pedagogical approval added
    APROBADO_PLENO --> ELEVADO_AL_CONSEJO : Elevated to Council
    ELEVADO_AL_CONSEJO --> FINALIZADO : Finalized (file & resolution assigned)
    FINALIZADO --> [*]
```

### 2. Instructor Annual Plan Lifecycle (PAAD — 6 States)

Each instructor maintains a single annual PAAD shared across all assigned courses. Pending or observed PAADs do **not** block a course's PAAC progression; each submission stores an immutable snapshot requiring both UAP and Program Direction conformities before becoming read-only.

```mermaid
stateDiagram-v2
    [*] --> BORRADOR : Draft
    BORRADOR --> ENVIADO_A_REVISION : Submitted
    ENVIADO_A_REVISION --> OBSERVADO : Observed
    OBSERVADO --> BORRADOR : Returned for edits
    ENVIADO_A_REVISION --> APROBADO_UAP : Approved by UAP
    ENVIADO_A_REVISION --> APROBADO_DIRECCION : Approved by Program Direction
    APROBADO_UAP --> APROBADO : Both conformities complete (Read-only)
    APROBADO_DIRECCION --> APROBADO : Both conformities complete (Read-only)
    APROBADO --> [*]
```

---

## Roles & Permissions

| Role | Scope & Responsibilities |
| --- | --- |
| **Docente (Instructor)** | Drafts personal PAAD (`Mi PAAD`); if designated course lead, edits the PAAC (Annex II), manages the teaching team, and submits to review. Resolves anchored field observations. |
| **UAP (Pedagogical Unit)** | Evaluates pedagogical coherence of PAAC and PAAD submissions, anchors field-level observations, and issues the Pedagogical Report (Annex III, Ord. 219/22). |
| **Dirección de Carrera (Program Direction)** | Evaluates disciplinary alignment, issues the Disciplinary Report (Annex IV), and formally elevates fully approved PAACs to the Departmental Council. |
| **Consejo Departamental (Departmental Council)** | Reviews elevated PAACs, assigns the official file (*expediente*) and resolution number, and triggers finalization + PDF archival. |
| **Administrador (Administrator)** | Provisions academic cycles, manages programs/curricula/assignments, assigns evaluating Program Direction for multi-program PAADs, and creates user accounts. |

---

## Key Engineering Decisions

- **Hybrid Relational + `JSONB` Schema:** Core academic entities, audit states, and permissions stay normalized in PostgreSQL tables, while regulation-specific PAAC/PAAD form payloads live in typed `JSONB` columns to accommodate ordinance revisions without brittle schema churn.
- **Field-Anchored Observations (`campoPath`):** Review remarks attach directly to exact form paths (e.g., assessment regime or methodology sections) and must be marked resolved in place before resubmission.
- **Immutable PAAD Snapshots & Decoupled Direction Ownership:** Every PAAD submission preserves a read-only snapshot requiring dual review, and exactly one Program Direction is designated as the evaluator per annual PAAD while secondary directions retain read-only visibility.
- **Atomic Finalization & Private S3 Archival:** Moving a PAAC to `FINALIZADO` generates PDFs (PAAC, approved team PAADs, Pedagogical, Disciplinary, and General reports) and commits the final status **only if** both S3/MinIO object upload and PostgreSQL checksum indexing succeed. Buckets remain private, and downloads route through authenticated Next.js endpoints.
- **Production Safety Guards:** Database seeding refuses to overwrite non-empty production databases unless explicitly overridden, and Docker setup scripts automatically generate cryptographic signing keys and storage credentials rather than shipping static defaults.

---

## My Role & Contributions

Within the 8-developer PPS team, my work focused on three areas:

### 1. Requirements Analysis with the UAP
- Participated in stakeholder elicitation sessions with UNLaR's Pedagogical Unit (UAP) to map university ordinances (Ord. HCS 171/2019, 219/2022, and 448/2011) into concrete system rules.
- Helped translate institutional governance requirements into the 5-role RBAC matrix, PAAC/PAAD separation rules, and the multi-instance approval lifecycle.

### 2. End-to-End QA & Workflow Validation
- Designed and executed an **end-to-end test matrix covering 23 core user flows** across all 5 institutional roles (`F01`–`F23`).
- Reproduced and documented **3 critical/medium workflow defects** prior to release:
  - **E01 (High):** Resubmission to review was allowed while anchored observations remained unresolved.
  - **E02 (High):** Favorable/full approval could be issued despite open observations.
  - **E03 (Medium):** New observations could still be appended after full approval was already granted.
- Verified the corresponding fixes through regression testing and validated the PAAC/PAAD separation workflows.

### 3. Technical & Architectural Documentation
- Authored the project's **comprehensive Technical Documentation** (522-line Markdown specification) as the technology-transfer artifact for UAP supervisors and future maintainers.
- Documented the layered Next.js architecture, Prisma/PostgreSQL ER model, PAAC and PAAD state machines, RBAC permission matrix, Server Actions and HTTP API catalog, S3/MinIO PDF archival flow, Docker deployment lifecycle, and technical-debt roadmap.
- Built a **Node.js documentation pipeline script** that converts the Markdown specification and rendered diagrams into a formatted institutional `.docx` deliverable.

---

## Outcomes & Lessons Learned

- **Clear boundary contracts prevent workflow bugs:** Most high-severity defects uncovered during QA stemmed from implicit state transitions (e.g., checking approval flags without validating open child observations). Explicit state invariants catch these early.
- **Separating shared vs. individual lifecycles unblocks real operations:** Decoupling personal PAAD reviews from course-level PAAC progression removed a major administrative bottleneck while preserving full institutional auditability.
- **Documentation as an engineering artifact:** Maintaining living architecture specs alongside a reproducible `.docx` build script made handover across a multi-developer academic team consistent and verifiable.

---

`case-study` · `nextjs` · `typescript` · `prisma` · `postgresql` · `rbac` · `workflow-engine` · `s3-minio` · `docker` · `qa-testing` · `technical-documentation`
