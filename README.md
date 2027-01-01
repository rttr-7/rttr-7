<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Amay Chivate. Information security, GRC and ISO/IEC 27001." width="100%">
</picture>

I work in information security governance, risk and compliance (GRC). My work covers risk assessment, ISO/IEC 27001 documentation, internal audit, vulnerability assessment and access control.

I completed the ISO/IEC 27001:2022 Lead Auditor course with **TÜV NORD (CQI/IRCA certified)**. [View the certificate](https://rttr-7.github.io/iso27001-grc-portfolio/amay-chivate-iso27001-lead-auditor-certificate.pdf).

**[Visit my portfolio: rttr-7.github.io](https://rttr-7.github.io)** for case studies of my open source, ISO/IEC 27001 and NIST CSF 2.0 work.

---

## How I approach risk

- **A risk needs an owner and a date.** A risk register entry without a named owner and a review date is a note, not a control.
- **Score it before and after treatment.** Showing the residual score is the only way to show that a control changed anything.
- **Every control decision needs a reason.** Each Annex A control is included or excluded for a stated risk, legal or contractual reason, and the evidence is kept.
- **Audit findings need a root cause.** A nonconformity is closed when the cause is fixed, not when the symptom goes away.
- **Report in business terms.** Management decides on cost, impact and deadlines, so the report gives those first.

---

## What I work on

- **Risk management (ISO/IEC 27005).** Risk identification, 5x5 likelihood and impact scoring, risk appetite, treatment plans and residual-risk sign-off.
- **ISMS documentation (ISO/IEC 27001:2022).** Scope, context and interested parties, policies, and the Statement of Applicability.
- **Control selection (Annex A and ISO/IEC 27002).** Mapping controls to risks and to legal and contractual requirements.
- **Internal audit (ISO 19011 and ISO/IEC 27007).** Audit plans, sampling, clause checklists, nonconformity grading and corrective actions.
- **Regulatory and contractual mapping.** CCPA/CPRA, GLBA, and security requirements passed down by bank customers.
- **Security operations.** Vulnerability assessment, patch coordination and user access reviews.

---

## Featured work

### Open source

**[Prowler](https://github.com/prowler-cloud/prowler)**: an open-source security platform that checks cloud and SaaS environments against compliance frameworks.

- Fixed compliance reports that left out failing repositories. GitHub workflow scan failures were filed under check IDs that no framework maps, so CIS Controls 8.1 requirement 16.12 showed only the repositories that passed. Failing repositories now appear too. Merged in [#14132](https://github.com/prowler-cloud/prowler/pull/14132).

**[Clevis](https://github.com/nazarli-shabnam/clevis)**: a GitHub security and analytics dashboard that maps its checks to ISO/IEC 27001 Annex A, SOC 2 and CIS Controls.

- Added the list of who has access to Clevis to the audit evidence export, to support user access reviews. Merged in [#2506](https://github.com/nazarli-shabnam/clevis/pull/2506).
- Added an open-alert snapshot to the audit evidence export. For each repository it shows the open critical and high alerts, the age of the oldest one and how many are past their remediation deadline (SLA). Merged in [#2507](https://github.com/nazarli-shabnam/clevis/pull/2507).
- Recorded the scoring policy in the same export, so auditors can see which repositories are excluded, whether hygiene checks count and what the target score is. Merged in [#2505](https://github.com/nazarli-shabnam/clevis/pull/2505).
- Added SHA-256 hashes to the audit evidence export, so auditors can detect files changed after export. The manifest's hash is recorded in the audit log, outside the bundle. Merged in [#2457](https://github.com/nazarli-shabnam/clevis/pull/2457).
- Fixed the bulk remediation previews, which promised changes to archived (read-only) repositories that would then fail. They now report those repositories correctly. Merged in [#2423](https://github.com/nazarli-shabnam/clevis/pull/2423).

### [ISO/IEC 27001:2022 implementation case study](https://github.com/rttr-7/iso27001-grc-portfolio)

A full information security management system (ISMS) for Halcyon Ledger, a fictional payments software company with 210 staff. The case study follows the company from no ISMS to certification in 11 months.

| Document | What it shows |
| --- | --- |
| [Risk register and treatment plan](https://github.com/rttr-7/iso27001-grc-portfolio/blob/HEAD/01-iso27001-isms-implementation/06-risk-register-and-treatment-plan.md) | 12 significant risks scored, treated and scored again |
| [Statement of Applicability](https://github.com/rttr-7/iso27001-grc-portfolio/blob/HEAD/01-iso27001-isms-implementation/07-statement-of-applicability.md) | A decision and reason for each of the 93 Annex A controls |
| [Internal audit report](https://github.com/rttr-7/iso27001-grc-portfolio/blob/HEAD/01-iso27001-isms-implementation/08-internal-audit-checklist.md) | Findings, root causes and corrective actions |
| [Management review report](https://github.com/rttr-7/iso27001-grc-portfolio/blob/HEAD/01-iso27001-isms-implementation/09-management-review-report.md) | Results, decisions and budget requests for senior management |

**Results:** all 12 significant risks brought within risk appetite. 91 of 93 controls applied, with 2 exclusions justified and evidenced. The internal audit found 0 major and 3 minor nonconformities, and all 3 were closed with root cause analysis.

**[Open the interactive dashboard](https://rttr-7.github.io/iso27001-grc-portfolio/)** to see the risk heat map before and after treatment, the control set and the audit results.

---

## Standards and tools

**Standards:** ISO/IEC 27001:2022 · ISO/IEC 27002 · ISO/IEC 27005 · ISO 19011 · ISO/IEC 27007

### Languages and databases

<p>
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"> <img src="https://img.shields.io/badge/BigQuery-4285F4?style=for-the-badge&logo=googlebigquery&logoColor=white" alt="BigQuery"> <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge" alt="PowerShell"> <img src="https://img.shields.io/badge/KQL-0078D4?style=for-the-badge" alt="KQL"> <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash">
</p>

### Analytics and reporting

<p>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge" alt="Power BI"> <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel"> <img src="https://img.shields.io/badge/Looker%20Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white" alt="Looker Studio">
</p>

### Version control

<p>
  <img src="https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>

---

## Connect with me

<p>
  <a href="https://rttr-7.github.io/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a> <a href="https://www.linkedin.com/in/amay-chivate-557566201/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge" alt="LinkedIn"></a>
</p>

---

<sub>Halcyon Ledger is a fictional company and all of its data is simulated. Nothing in these repositories comes from an employer or a client.</sub>
