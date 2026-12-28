# Hi, I'm Ayush

I'm a cloud security and GRC engineer. I take a compliance requirement, like an ISO 27001 control, and turn it into Terraform, a policy that checks it, and a CI run that leaves proof for the auditor.

**Open to freelance and remote work.** Email [ayush@ayushcloud.dev](mailto:ayush@ayushcloud.dev), or find me on [LinkedIn](https://www.linkedin.com/in/ayush-yadav-5b8578364/) and [ayushcloud.dev](https://www.ayushcloud.dev/).

## What I can help with

- **Securing an AWS account:** logging, alarms, encryption and tightly limited access, all in Terraform.
- **Checking Terraform in pull requests:** risky changes get caught before they reach your cloud.
- **Getting ready for ISO 27001, SOC 2 or NIS2:** gap assessments and documents, plus the working controls behind them.

## Projects

- **[Ayka](https://github.com/Ayush-cloud06/Ayka-Secure-Technologies-GmbH)**: a gate that passes, fails or holds a Terraform plan for human approval, and saves the evidence. Built around a fictional German company, with its ISO 27001, SOC 2, NIS2 and GDPR documents. [See a sample report](https://github.com/Ayush-cloud06/Ayka-Secure-Technologies-GmbH/tree/main/docs/sample-evidence).
- **[Cloud Platform Control Plane](https://github.com/Ayush-cloud06/cloud-platform-control-plane)**: a Terraform module that secures a new AWS account, with audit logs, MFA-only admin roles and 15 CIS alarms.
- **[Cloud Policy Engine](https://github.com/Ayush-cloud06/Cloud-Policy-Engine)**: 28 tested OPA rules for AWS, each mapped to ISO 27001.
- **[Remediation Guardrails](https://github.com/Ayush-cloud06/aws-automated-remediation-guardrails)**: Lambda functions that close public S3 buckets and open SSH, with a dry run first.
- **[Compliance Automation](https://github.com/Ayush-cloud06/cloud-security-compliance-automation)**: a Python tool that audits IAM and S3 against 10 ISO 27001 controls.

All five are tested in CI with mock credentials or an AWS emulator, not in a production account. [More detail on each one](DETAILS.md).

## Certifications

- AWS Certified Security – Specialty · [Verify](https://cp.certmetrics.com/amazon/en/public/verify/credential/e51d5351ad844233b107bf2f45744e19)
- AWS Certified Solutions Architect – Associate · [Verify](https://cp.certmetrics.com/amazon/en/public/verify/credential/cc288d04e6cd40e89f87988c0d546b5d)
- ISO/IEC 27001:2022 Lead Implementer, TÜV SÜD · No. IN/62172/645925 · [View on LinkedIn](https://www.linkedin.com/in/ayush-yadav-5b8578364/details/certifications/)

## How I work

I design the controls, write the requirements and tests, and review every change. I use AI coding agents to build faster, and I check the numbers in my READMEs against CI.

**Tools:** AWS · Terraform · OPA/Rego · Python · GitHub Actions · Checkov · Microsoft Entra ID
