# EdTech Backend Engineering Case Study

> Building reliable, secure and maintainable backend systems through automated testing, database engineering and CI/CD.

## Overview

This case study documents my engineering contributions to a collaborative educational technology backend platform.

The project focused on improving application reliability, database integrity, authentication, automated testing and continuous integration within an existing Python backend architecture.

## My Role

**Backend Software Engineering — Testing, Reliability & DevOps**

I contributed to the design, implementation and verification of backend reliability improvements while collaborating with other developers and addressing technical peer review feedback.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| Backend | FastAPI, REST APIs |
| ORM | SQLAlchemy, AsyncIO |
| Database | PostgreSQL, SQLite |
| Authentication | Supabase, JWT, RBAC |
| Migrations | Alembic |
| Testing | Pytest, pytest-asyncio |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Security | Bandit, Trivy, Grype |
| Code Quality | Ruff |
| Version Control | Git, GitHub |

## Engineering Contributions

### 1. Asynchronous Database Testing

- Implemented unified asynchronous database test fixtures.
- Supported SQLite and PostgreSQL testing environments.
- Improved database isolation and resource cleanup.
- Validated model persistence and database constraints.
- Tested concurrent transactions and rollback behavior.

### 2. Authentication and Authorization

- Strengthened role-based access control verification.
- Tested missing, malformed, expired and invalid authentication tokens.
- Validated authorization boundaries between different user roles.
- Verified consistency between token claims and database roles.

### 3. Database Migration Reliability

- Investigated inconsistent historical migration operations.
- Corrected duplicate schema creation and incomplete downgrade logic.
- Verified fresh database creation and schema reconstruction.
- Validated migration consistency against ORM metadata.
- Integrated migration lifecycle verification into CI/CD.

### 4. CI/CD and Security Automation

- Configured automated testing across multiple database backends.
- Implemented application coverage enforcement.
- Integrated static security analysis and vulnerability scanning.
- Automated container image validation.
- Configured Software Bill of Materials generation.
- Published automated testing and migration artifacts.

### 5. Collaborative Software Engineering

- Addressed technical peer review feedback.
- Separated unrelated development milestones into focused changes.
- Maintained reproducible development and testing environments.
- Documented engineering decisions and known limitations.
- Delivered changes that passed remote CI and security checks.

## Engineering Outcomes

- Exceeded the required application test coverage threshold.
- Successfully validated both SQLite and PostgreSQL test suites.
- Verified the complete database migration lifecycle.
- Passed automated CI and security scanning jobs.
- Improved pull request reviewability through focused scope management.

## Conceptual CI/CD Workflow

```mermaid
flowchart TD
    A[Pull Request] --> B[Code Quality Checks]
    B --> C[Database Migration Validation]
    C --> D[SQLite Tests]
    C --> E[PostgreSQL Tests]
    D --> F[Coverage Gate]
    E --> F
    F --> G[Docker Build]
    G --> H[Security Scanning]
    H --> I[Peer Review and Merge Readiness]
```

## Key Engineering Principles

- Secure by design
- Reproducible testing
- Database integrity
- Automated quality gates
- Least-privilege authorization
- Maintainable software architecture
- Continuous improvement
- Collaborative code review

## Lessons Learned

This experience reinforced that reliable software engineering extends beyond implementing application features.

Working with an existing codebase requires understanding architectural decisions, identifying technical inconsistencies, managing development scope, validating security controls and ensuring that changes remain reproducible across environments.

Automated verification and clear technical documentation are essential for maintaining confidence in software changes.

## Confidentiality Notice

This repository is an independently authored engineering portfolio case study.

It does not contain proprietary application source code, internal datasets, credentials or confidential business information.

Technical descriptions and conceptual diagrams are provided for professional and educational purposes.

## About the Author

**Anand Pusarla**

Backend Software Engineering | Python | Cloud & DevOps

[GitHub Profile](https://github.com/apusarla)
Backend Software Engineering | Python | Cloud & DevOps

[GitHub Profile](https://github.com/apusarla)
