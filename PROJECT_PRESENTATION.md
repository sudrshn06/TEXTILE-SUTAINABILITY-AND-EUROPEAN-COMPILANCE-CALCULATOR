# CHAKRA-AI — Project Presentation Notes

## 30-second pitch

CHAKRA-AI is a textile sustainability intelligence platform built to help manufacturers consolidate operational environmental data and organize evidence for European-facing compliance readiness. It combines deterministic sustainability indicators with a separate XGBoost diagnostic engine that highlights relative risk and priority production stages. The platform also documents role-based access, factory-level isolation, and signed readiness records.

## 2-minute explanation

Textile manufacturers often manage energy, water, process, and supplier evidence across disconnected records. That makes it difficult to understand operational performance and prepare traceable documentation.

CHAKRA-AI provides a consolidated workflow. Factory and process inputs are validated by the backend, then deterministic logic calculates relevant operational indicators. Electricity-related emissions use a documented grid factor and defined boundaries; water is kept as a separate resource indicator rather than being converted automatically into carbon emissions.

A separate XGBoost diagnostic layer estimates relative risk and suggests which production stage deserves attention. We deliberately keep that model separate from the calculation and compliance logic: it does not calculate the footprint or determine legal eligibility. The platform also supports evidence-oriented readiness workflows and Ed25519-signed records.

The security design includes server-side RBAC, separation of duties, Argon2id password hashing, HttpOnly sessions, CSRF protection, rate limiting, factory isolation, and signature revocation support. The project documents remaining deployment considerations rather than claiming formal certification.

## Strong technical discussion points

1. **Separation of deterministic and probabilistic logic:** calculation outputs and model diagnostics have different authority.
2. **Evidence-aware design:** the system treats missing evidence as a readiness issue rather than silently assuming compliance.
3. **Security boundaries:** authorization is enforced server-side, with factory isolation and role-aware workflows.
4. **Integrity:** Ed25519 signatures support verification of signed records, subject to key-management controls.
5. **Responsible claims:** internal scores, model diagnostics, and readiness records are not represented as official certification.

## Claims to avoid

- “The AI calculates the legally valid carbon footprint.”
- “The platform certifies EU compliance.”
- “The model is accurate for every textile factory.”
- “The application is production-secure / penetration-tested” unless independently verified.
- “The CHAKRA Score is an official sustainability rating.”
