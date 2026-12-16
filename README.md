# CHAKRA-AI
## Textile Sustainability Intelligence & European Compliance Readiness

CHAKRA-AI is a decision-support platform designed to help textile manufacturers assess operational sustainability, understand environmental-performance signals, and organize evidence for evolving European product and supply-chain requirements.

The platform brings together factory-level operational inputs, emissions and water indicators, risk diagnostics, and compliance-readiness evidence in one workflow. It is intended to support structured assessment and decision-making—not to replace verified lifecycle assessment, legal advice, independent audits, or regulatory certification.

> **Positioning:** CHAKRA-AI is a sustainability intelligence and compliance-readiness tool. Its internal scores and machine-learning outputs are decision-support indicators, not official regulatory ratings or certifications.

---

## 1. The problem

Textile manufacturers face growing pressure to explain the environmental impact of production and demonstrate traceability across increasingly complex supply chains. In practice, relevant information can be fragmented across production records, energy bills, process data, supplier documents, and audit evidence.

This creates several challenges:

- Operational sustainability data is difficult to consolidate consistently.
- Energy-related emissions and process-level indicators need to be interpreted in context.
- Missing or weak evidence can make compliance preparation difficult.
- Teams need to distinguish measured data, estimates, assumptions, and model-generated diagnostics.
- European-facing product and supply-chain requirements create a need for better documentation and traceability.

CHAKRA-AI addresses these challenges through a consolidated assessment workflow with explicit evidence and decision boundaries.

## 2. What the platform does

- Consolidates factory and process-level sustainability inputs.
- Separates wet-process electricity and optional thermal-heat considerations.
- Uses an India-grid electricity emissions factor documented against the CEA CO2 Baseline Database.
- Presents operational indicators and an internal CHAKRA Score.
- Uses an XGBoost-based diagnostic engine to estimate relative-cohort risk and identify priority stages.
- Organizes evidence and readiness information for Digital Product Passport (DPP)-oriented workflows.
- Supports role-aware access, audit-oriented records, and signed readiness records.

The exact modules and availability depend on the current application configuration.

## 3. Assessment workflow

```mermaid
flowchart TD
    A[Factory / process inputs] --> B[Input validation]
    B --> C[Evidence and data-quality review]
    C --> D[Operational sustainability calculations]
    D --> E[Emissions and resource indicators]
    E --> F[CHAKRA-AI dashboard]
    F --> G[XGBoost diagnostic]
    G --> H[Relative risk tier and priority stage]
    C --> I[Compliance evidence review]
    I --> J[DPP-oriented readiness record]
    H --> K[Human review and action planning]
    J --> K
```

The workflow intentionally separates deterministic calculations and evidence checks from machine-learning diagnostics. Human review remains part of the decision process.

## 4. Sustainability calculation boundaries

### Electricity-related emissions

The project documentation identifies the **FY 2024–25 weighted-average Indian grid emission factor as 0.710 kg CO₂/kWh**, referenced to the Central Electricity Authority (CEA) CO2 Baseline Database, version 21.0.

The factor is used for the relevant electricity-related calculation pathway. Users should verify the applicable reporting year, geography, boundary, and source version before using any result in formal disclosures.

### Thermal energy

Wet-process electricity and optional thermal-heat inputs are treated as distinct operational considerations. They should not be conflated without an explicit, documented calculation method and appropriate activity data.

### Water

Water volume is reported as a resource indicator. It is **not automatically converted into CO₂ emissions**. Any water-related emissions claim would require an explicit boundary, treatment pathway, and defensible conversion factor.

### Internal score

The CHAKRA Score is an internal project KPI intended to summarize selected operational indicators. It is not an official government, EU, industry, or certification score.

## 5. Machine-learning decision engine

CHAKRA-AI documents an XGBoost-based diagnostic model. Its stated role is to:

- Estimate a relative risk tier against the model's reference cohort.
- Identify a priority production stage for operational attention.
- Support triage and investigation by users.

The model does **not** calculate the product carbon footprint, establish legal compliance, determine DPP eligibility, or decide CCTS eligibility. Deterministic rules and documented operational inputs remain separate from the model output.

Training documentation describes a hybrid, real-world-data-calibrated approach using published references and controlled augmentation. Internal holdout metrics should not be interpreted as proof of accuracy across all factories, production processes, or geographies.

## 6. Compliance-readiness and DPP evidence

The platform supports evidence organization and readiness-oriented workflows. A signed DPP/readiness record should be understood as a record of the information and checks represented by the application at the time of signing.

It is **not** an EU-issued passport, third-party verification, legal opinion, or certification of compliance. Regulatory applicability and required evidence must be checked against the relevant product category, market, delegated acts, and current legal requirements.

## 7. Security architecture

The project's security documentation describes the following controls:

- Server-side role-based access control (RBAC).
- Separation-of-duties controls for sensitive workflows.
- Argon2id password hashing.
- HttpOnly session cookies.
- CSRF protection and rate limiting.
- Factory-level data isolation.
- Ed25519 signatures and revocation support for signed records.

### Security architecture overview

```mermaid
flowchart TD
    U[User] --> W[Web interface]
    W --> S[FastAPI application]
    S --> A[Authentication]
    A --> R[Server-side RBAC]
    R --> P[Authorization and separation of duties]
    P --> V[Input validation and business rules]
    V --> D[(SQLite data store)]
    V --> M[Deterministic sustainability logic]
    V --> X[XGBoost diagnostic service]
    V --> E[Evidence and signing workflow]
    E --> K[Ed25519 signing key]
    E --> L[Audit / record history]
```

### Deployment considerations

The security documentation also identifies areas that require attention before production deployment, including inline JavaScript and CDN dependencies, SQLite deployment suitability, in-memory rate-limiter behavior, HTTPS/TLS configuration, and signing-key management.

A hardened student or hackathon implementation should not be described as independently penetration-tested or production-certified unless that work has actually been completed.

## 8. Technology stack

| Layer | Technologies documented |
|---|---|
| Frontend | HTML, Tailwind CSS, JavaScript |
| Backend | Python, FastAPI |
| Data storage | SQLite |
| Machine learning | XGBoost |
| Authentication | Argon2id-based password hashing and session controls |
| Signing | Ed25519 |
| Visualization / interface libraries | Chart.js, Leaflet, vis-network |
| Supporting utilities | jsPDF, QRCode.js |

## 9. Repository documentation

The project documentation includes:

- `DOMAIN_VERIFICATION.md` — calculation assumptions, source references, and domain boundaries.
- `IMPLEMENTATION_REPORT.md` — implementation notes and recorded verification results.
- `ML_DECISION_ENGINE.md` — machine-learning role, outputs, and boundaries.
- `SECURITY.md` — security controls and deployment limitations.
- `REAL_DATA_TRAINING.md` — model training approach and data-calibration notes.

These documents should be kept synchronized with the implementation as the project evolves.

## 10. Running the project

Use the repository's current setup instructions as the source of truth. In particular, review the README and environment configuration before running the application.

Typical local-development sequence:

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies listed by the project.
4. Configure the required environment variables and signing secrets.
5. Start the FastAPI application using the repository's documented entry point.
6. Open the frontend using the route or static-file configuration provided by the application.

Do not copy placeholder secrets into a deployed environment. Generate unique secrets and configure HTTPS, persistent storage, backups, and key-management controls appropriate to the deployment.

## 11. Verification

The implementation report records a historical verification snapshot, including 28 tests passing at the time of that report, Python compilation, frontend parsing, dependency checks, and no browser-console errors in the tested run.

These are **historical project-reported results**, not a claim that the current repository has been re-tested. Run the test suite again against the current commit before presenting those results as current.

## 12. Project scope and limitations

CHAKRA-AI is a decision-support prototype. Results depend on input quality, calculation boundaries, source versions, and the assumptions documented by the project.

Do not present the platform as:
- A substitute for a full, independently reviewed Life Cycle Assessment (LCA).
- An official EU Digital Product Passport issuer.
- A legal compliance determination or certification body.
- A guarantee of CCTS eligibility or regulatory acceptance.
- A universally validated factory-risk prediction system.

## 13. Suggested project presentation

**One-line description**

CHAKRA-AI is a textile sustainability intelligence platform that combines factory-level environmental indicators, evidence-aware compliance readiness, and explainable operational risk diagnostics.

**Interview explanation**

The project addresses the difficulty textile manufacturers face when consolidating sustainability data and preparing evidence for external requirements. It combines deterministic operational calculations with a separate XGBoost diagnostic layer, so the model helps prioritize investigation without being treated as the source of regulatory or emissions truth. The platform also incorporates role-aware access and signed readiness records, while documenting deployment limitations and the distinction between internal indicators and formal certification.

---

*Maintain this README alongside the implementation. Update technology versions, setup commands, test results, and regulatory references whenever the repository changes.*
