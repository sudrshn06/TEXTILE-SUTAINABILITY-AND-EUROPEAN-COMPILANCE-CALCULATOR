# CHAKRA-AI — Security Architecture

## 1. Security objectives

The application documents controls intended to protect user accounts, enforce role boundaries, isolate factory data, and preserve the integrity of signed readiness records.

## 2. Control architecture

```mermaid
flowchart TD
    REQ[Incoming request] --> TLS[HTTPS / TLS at deployment edge]
    TLS --> SESSION[HttpOnly session]
    SESSION --> AUTH[Authentication]
    AUTH --> HASH[Argon2id password verification]
    AUTH --> CSRF[CSRF validation]
    CSRF --> RATE[Rate limiting]
    RATE --> RBAC[Server-side RBAC]
    RBAC --> SOD[Separation-of-duties checks]
    SOD --> TENANT[Factory / tenant isolation]
    TENANT --> INPUT[Input validation]
    INPUT --> ACTION[Authorized business action]
    ACTION --> AUDIT[Record / audit history]
    ACTION --> SIGN[Ed25519 signing where applicable]
    SIGN --> REVOKE[Signature revocation / verification path]
```

## 3. Documented controls

| Control | Purpose |
|---|---|
| Argon2id | Password hashing resistant to common offline guessing attacks |
| HttpOnly sessions | Reduces direct JavaScript access to session cookies |
| CSRF protection | Mitigates cross-site request forgery in cookie-authenticated flows |
| Rate limiting | Restricts abusive request patterns |
| Server-side RBAC | Enforces authorization at the application boundary |
| Separation of duties | Prevents incompatible sensitive actions from being performed by one role where configured |
| Factory isolation | Restricts access to records belonging to other factories |
| Ed25519 | Provides digital signatures for supported records |
| Revocation support | Allows signed records to be marked as revoked under the application's workflow |

## 4. Threats and mitigations

| Threat | Relevant control | Residual consideration |
|---|---|---|
| Credential compromise | Argon2id, rate limiting, session controls | MFA and account recovery policy should be assessed |
| CSRF | CSRF protection | Validate every state-changing route |
| Privilege escalation | Server-side RBAC and separation of duties | Test every role/action combination |
| Cross-factory data exposure | Factory-level isolation | Add automated negative authorization tests |
| Record tampering | Ed25519 signatures | Secure private-key storage and rotation are essential |
| Abuse / request flooding | Rate limiting | In-memory limits do not coordinate across multiple workers |
| Transport interception | HTTPS/TLS at deployment edge | TLS must be correctly configured in the deployed environment |
| Frontend dependency compromise | Dependency review | CDN and inline-script exposure should be reduced for production |

## 5. Deployment hardening checklist

- [ ] Enforce HTTPS and secure cookie attributes in production.
- [ ] Store signing keys outside source control and restrict access.
- [ ] Define key rotation, backup, and revocation procedures.
- [ ] Use persistent, deployment-appropriate storage and backups.
- [ ] Replace or externally coordinate in-memory rate limiting for multi-worker deployments.
- [ ] Pin and review frontend dependencies; consider self-hosting critical assets.
- [ ] Apply a Content Security Policy compatible with the application.
- [ ] Review CORS, session expiry, cookie scope, and CSRF behavior.
- [ ] Add automated tests for role boundaries and factory isolation.
- [ ] Run dependency, static-analysis, and security testing on the release commit.
- [ ] Document incident response and audit-log retention.

## 6. Assurance statement

The controls above reflect the project's documented implementation and design. They do not establish that the application has undergone an independent penetration test, security audit, or formal certification. Production readiness requires deployment-specific verification.
