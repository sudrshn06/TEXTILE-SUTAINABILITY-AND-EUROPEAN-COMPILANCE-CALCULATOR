# CHAKRA-AI — System Architecture

## 1. Architectural view

CHAKRA-AI is organized around a web interface, a FastAPI application layer, a persistence layer, deterministic sustainability logic, a separate ML diagnostic path, and evidence/signing workflows.

```mermaid
flowchart TB
    subgraph Client
        UI[HTML / Tailwind / JavaScript UI]
        VIS[Charts, maps and network visualizations]
    end

    subgraph Application["FastAPI application"]
        AUTH[Authentication and session handling]
        RBAC[RBAC and separation of duties]
        VALID[Validation and business rules]
        CALC[Deterministic sustainability calculations]
        ML[XGBoost diagnostic layer]
        EVID[Evidence and readiness workflow]
        SIGN[Ed25519 signing and revocation]
    end

    DB[(SQLite)]
    UI --> AUTH
    UI --> VIS
    AUTH --> RBAC
    RBAC --> VALID
    VALID --> CALC
    VALID --> ML
    VALID --> EVID
    EVID --> SIGN
    AUTH <--> DB
    RBAC <--> DB
    VALID <--> DB
    CALC --> DB
    ML --> DB
    EVID --> DB
    SIGN --> DB
```

## 2. Main logical components

| Component | Responsibility | Boundary |
|---|---|---|
| Web interface | Input capture, dashboards, evidence interaction | Presentation layer; must not be trusted for authorization |
| FastAPI application | API routing and server-side orchestration | Enforces validation and access checks |
| Authentication | Identity and session handling | Password storage and session security |
| RBAC | Role checks and separation of duties | Authorization must be enforced server-side |
| Sustainability calculations | Deterministic operational indicators | Must expose assumptions and calculation boundaries |
| XGBoost diagnostic | Relative risk tier and priority-stage diagnostics | Not the source of emissions or legal-compliance truth |
| Evidence workflow | Evidence completeness and readiness records | Readiness is not certification |
| Signing workflow | Ed25519 signatures and revocation support | Depends on secure key custody and verification |

## 3. Data and decision flow

1. A user submits factory or process information through the web interface.
2. The server authenticates the session and checks role permissions.
3. The application validates inputs and applies business rules.
4. Deterministic logic calculates the relevant operational indicators.
5. The diagnostic model may produce a relative risk tier and priority-stage suggestion.
6. Evidence checks produce a readiness-oriented record.
7. Authorized workflows may sign a record, with revocation support.
8. The dashboard presents results for human interpretation and action.

## 4. Critical separation of concerns

- **Measured / supplied inputs:** data entered or imported by the user.
- **Deterministic calculations:** calculations derived from defined inputs and documented factors.
- **ML diagnostics:** model-generated prioritization signals.
- **Evidence readiness:** checks about the presence and sufficiency of evidence under the application's rules.
- **Human decisions:** final operational or compliance decisions remain with qualified people.

This separation prevents model output from being mistaken for a measured footprint or a legal determination.
