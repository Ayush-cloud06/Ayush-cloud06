<div align="center">

# Ayush Kumar Yadav

**Cloud Security & GRC Engineer**<br>
AWS · Terraform · Policy-as-Code · ISO/IEC 27001

Asansol, India · Remote · Open to freelance and contract work<br>
[ayush@ayushcloud.dev](mailto:ayush@ayushcloud.dev) · [ayushcloud.dev](https://www.ayushcloud.dev/) · [LinkedIn](https://www.linkedin.com/in/ayush-yadav-5b8578364/)

</div>

---

I turn compliance requirements into Terraform, OPA/Rego policies and CI gates that leave audit evidence behind. I hold **AWS Certified Security – Specialty**, **ISO/IEC 27001:2022 Lead Implementer (TÜV SÜD)** and **AWS Solutions Architect – Associate**.

**What I can help with:** AWS security baselines in Terraform · policy-as-code gates for pull requests · ISO 27001, SOC 2 and NIS2 readiness work that is backed by working controls, not only documents.

## Featured project

### [Ayka Secure Technologies GmbH](https://github.com/Ayush-cloud06/Ayka-Secure-Technologies-GmbH): compliance-as-code for a simulated EU SaaS company

> [!NOTE]
> Ayka is a fictional 24-person SaaS company in Stuttgart, used as a case study. Each part below is labelled with its real status: **runs in CI**, **designed** (Terraform written and validated, never deployed), or **documented** (draft GRC records).

```mermaid
flowchart LR
    PR[Pull request] --> P[terraform plan<br/>mock credentials]
    P --> S[Checkov · OPA · tfsec]
    S --> E[Evaluator<br/>38 controls]
    E -->|any HIGH| F[Fail]
    E -->|any MEDIUM| A[Human approval]
    E -->|LOW only| OK[Pass]
    E --> EV[(Checksummed<br/>evidence bundle)]
```

#### DevSecOps pipeline · `runs in CI`

- **Policy gate on every pull request.** Checkov and OPA/conftest read the Terraform plan JSON, and tfsec reads the source. A Python evaluator maps every finding to one of **38 controls**, which reference **16 ISO/IEC 27001:2022 Annex A controls** and SOC 2 criteria.
- **Three-way, fail-closed decision.** HIGH fails the build. MEDIUM holds the (simulated) apply at a GitHub environment until a human approves. LOW passes. Missing, malformed or empty scanner output counts as a failure, and an unmapped finding defaults to MEDIUM so a person always reviews it.
- **Proof that the gate catches problems.** A deliberately insecure workload (public S3, open SSH, IMDSv1, no encryption, open NACL) has to fail with specific controls reported by specific tools, otherwise CI goes red.
- **Audit evidence from every run.** Each run produces a bundle: the plan, raw scanner JSON, a Markdown report, and a manifest that records the commit, tool versions and SHA-256 hashes of the mapping, the evaluator and every Rego file. The apply step re-checks those hashes before it runs.
- **Exceptions with accountability.** Every waived finding needs a reason, an owner and an expiry date, and it still shows up in the report.
- **A hardened pipeline.** Tools are pinned by checksum and actions by commit SHA. The token is read-only, CI holds no cloud credentials, gate logic is covered by CODEOWNERS, and `main` requires 5 passing checks.
- **Tested end to end.** CI runs 131 Python tests (849 cases once parametrised) and 37 Rego tests. I found and fixed a wrapper bug that silently dropped every tfsec finding, then added a test so it can't come back.

#### Identity & access · `designed`

- **Joiner-to-access chain in Terraform.** An HR dataset feeds Microsoft Entra ID users and department/tier groups. SCIM provisions them into AWS IAM Identity Center, and tiered permission sets lead into cross-account IAM roles.
- **Tiered privilege.** Three permission sets (Platform-Admin, Tier1-Ops, Tier2-Workload) with 8-hour sessions and a 1-hour session for high-privilege work. Entra Conditional Access policies require MFA for Tier 0 and block legacy authentication.
- **ABAC and escalation control.** Department isolation compares `aws:PrincipalTag/Department` with `aws:ResourceTag/Department`, with mandatory tagging and permission boundaries to block privilege escalation.
- **AWS Organizations guardrails.** Security, Infrastructure and Workloads OUs, with SCPs that stop CloudTrail from being disabled, deny root-user activity and restrict Regions. Break-glass roles come with a written procedure.

#### GRC · `documented`

- **ISO/IEC 27001:2022 ISMS.** Scope, information security policy, risk methodology and criteria, a register of **13 risks** scored 5×5 (inherent, current and target), plus a treatment plan and an acceptance log. One control (A.8.24, S3 encryption) is traced end to end: risk → requirement → Terraform → test → CI evidence.
- **SOC 2.** System description, Trust Services Criteria scoping (Security, Availability and Confidentiality in scope; Processing Integrity and Privacy out, with reasons), control matrix and 7 policies. The readiness assessment concludes the company is **not ready for a Type I** and explains why.
- **NIS2.** Applicability assessment under Germany's NIS2UmsuCG/BSIG: with 24 staff, Ayka is below the threshold but still inherits NIS2 duties through customers' supply-chain requirements. Includes an Art. 21 gap assessment and an Art. 23 incident-reporting procedure.
- **GDPR.** Art. 30 record of processing, Art. 28 processor register, and Art. 32 measures for identity and segregation of duties. I found that the region SCP allowed `ap-south-1`, which contradicted the EU data-residency target. I logged it as a risk, then moved every Terraform root and the SCP to `eu-central-1` and recorded the change in an ADR.

## Other projects

### [Cloud Platform Control Plane](https://github.com/Ayush-cloud06/cloud-platform-control-plane) · Terraform module

- Hardens a bare AWS account in one `apply`:
  - MFA-gated, role-only IAM.
  - A permission boundary that denies all IAM actions and denies disabling CloudTrail, GuardDuty or Config.
  - Multi-region CloudTrail with KMS, log validation and optional S3 Object Lock.
  - 15 alarms for CIS AWS Foundations v3.0.0 controls 4.1–4.15.
- Every control maps to CIS, ISO 27001 and NIST CSF with an evidence command an auditor can run. CI runs 27 `terraform test` cases against a mocked provider, plus Checkov → SARIF, TFLint and gitleaks.

### Policy-as-code toolkit · three repos that work together

| Project | Where it acts | What it does |
| :-- | :-- | :-- |
| [Cloud Policy Engine](https://github.com/Ayush-cloud06/Cloud-Policy-Engine) | Before deploy | OPA/Rego library: 23 rules for Terraform plans and 5 for runtime inventory snapshots, each mapped to ISO 27001 Annex A, with a fail-closed pass / warn / fail decision. 76 Rego tests and a 95% coverage gate in CI. |
| [Cloud Security & Compliance Automation](https://github.com/Ayush-cloud06/cloud-security-compliance-automation) | At runtime | Python (boto3) CLI that audits IAM and S3 against 10 ISO 27001 controls, writes JSON/CSV/Markdown evidence with a SHA-256 manifest, and offers one allow-listed, dry-run-first remediation. 46 tests, ≥90% coverage enforced. |
| [AWS Automated Remediation Guardrails](https://github.com/Ayush-cloud06/aws-automated-remediation-guardrails) | After a finding | Terraform stack: AWS Config findings trigger dry-run-first Lambda fixes (S3 public access block, revoke internet SSH) and an alert when a root access key is created. Plans go through the Policy Engine in CI, and an insecure workload has to fail with 10 named findings. |

## How I build

I design the controls, write the requirements and tests, and review and verify every change. I use AI coding agents to implement faster, and I check every claim in these READMEs against CI output, so the numbers above are the ones the pipelines report.

## Technical skills

| | |
| :-- | :-- |
| **AWS** | IAM, Identity Center, Organizations & SCPs, CloudTrail, CloudWatch, Config, GuardDuty, Security Hub, KMS, S3, EventBridge, Lambda, SNS, Firehose |
| **Identity** | Microsoft Entra ID, SCIM, Conditional Access, RBAC & ABAC, permission boundaries, break-glass access |
| **IaC & CI/CD** | Terraform (modules, feature flags, `terraform test`, TFLint), GitHub Actions, OIDC federation, environments & rulesets |
| **Policy & scanning** | OPA/Rego (conftest), Checkov, tfsec, Prowler, gitleaks |
| **GRC** | ISO/IEC 27001:2022, SOC 2 (TSC), NIS2 / BSIG, GDPR, CIS AWS Foundations, NIST CSF 2.0 |
| **Languages** | Python (boto3, pytest, moto), Bash, HCL, Rego · Docker (basic) |

## Certifications

| Certification | Issuer | Date |
| :-- | :-- | :-- |
| AWS Certified Security – Specialty (SCS-C03) | Amazon Web Services · [Verify](https://cp.certmetrics.com/amazon/en/public/verify/credential/e51d5351ad844233b107bf2f45744e19) | Nov 2026 · valid to Nov 2029 |
| ISO/IEC 27001:2022 Lead Implementer | TÜV SÜD · Cert. No. IN/62172/645925 · [View on LinkedIn](https://www.linkedin.com/in/ayush-yadav-5b8578364/details/certifications/) | Sep 2026 |
| AWS Certified Solutions Architect – Associate | Amazon Web Services · [Verify](https://cp.certmetrics.com/amazon/en/public/verify/credential/cc288d04e6cd40e89f87988c0d546b5d) | Jul 2026 · valid to Jul 2029 |
