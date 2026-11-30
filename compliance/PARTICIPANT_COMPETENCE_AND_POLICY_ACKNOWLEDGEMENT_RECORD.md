# Program Participant Competence Assessment & Policy Acknowledgement Record (`ISO/IEC 18974 § 4.1.1–4.1.3`)

**Organization:** TITAN Capital Forensics LLC (Albuquerque, New Mexico, USA — D-U-N-S® `15-013-4411`)  
**Policy Reference:** [`OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md`](../OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md)  
**Review Cycle:** 18 Months (Current Effective Date: `2026-11-30` · Next Mandatory Assessment: `2028-05-30`)

---

## 1. Role Competency Matrix (Measurable Operational Pass/Fail Criteria — `§ 4.1.2`)

| Competency ID | Domain | Measurable Pass/Fail Criterion | Verification Method |
| :--- | :--- | :--- | :--- |
| **`C-01`** | **Vulnerability Intake & Triage** | Able to classify incoming vulnerability reports using CVSS v3.1/v4.0 & CWE, enforce the 2-business-day acknowledgement / 5-business-day triage SLA, and publish a GitHub Security Advisory / CNA CVE request when warranted. | Verified active `SECURITY.md` VDP, RFC 9116 `security.txt`, OpenPGP key (`F38185B9E58B9AA560D9A0AC3DEEC6D7518051E1`), and GitHub Private Vulnerability Reporting enabled across 100% of Supplied Software repos. |
| **`C-02`** | **SBOM & Component Inventory** | Able to generate, validate, and archive valid CycloneDX 1.5 JSON SBOMs (`bomFormat: CycloneDX`) capturing direct and transitive open source packages for every release. | Verified valid CycloneDX 1.5 JSON artifacts committed under `compliance/sbom/` (`titan-statutory-mcp-gate-1.0.1.cdx.json`, `titan-statutory-cli-0.2.1.cdx.json`) and live OWASP CycloneDX Tool Center entry. |
| **`C-03`** | **Automated Supply-Chain Security & Provenance** | Able to configure and maintain Dependabot (`dependabot.yml`), OpenSSF Scorecard (`scorecard.yml`), OIDC Trusted Publishing, and Sigstore PEP 740 / SLSA v1 attestations. | Verified live passing GitHub Actions workflows, active `dependabot.yml` across both repos, and cryptographically verified attestations on Google `api.deps.dev/v3`. |
| **`C-04`** | **Structural Threat Modeling & Release Gating** | Able to conduct threat modeling against parser, network, timeout, and cryptographic boundaries (`THREAT_MODEL_SUPPLIED_OSS.md`) and block any release with unmitigated Critical/High CVEs. | Verified `THREAT_MODEL_SUPPLIED_OSS.md`, `KNOWN_VULNERABILITIES_TRACKING_LOG.md`, and `0` unmitigated advisories across all supplied packages. |

---

## 2. Participant Assessment & Policy Acknowledgement Ledger (`§ 4.1.1` & `§ 4.1.3`)

| Participant | Assigned Role | Assessed Criteria (`C-01..C-04`) | Assessment Date | Assessor / Method | Policy & Objectives Read & Acknowledged | Implications of Non-Compliance Acknowledged | Next Re-Assessment Due |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: | :---: |
| **Shady Ismail** (`@shady-ismail-titan`) | Open Source Security Assurance Officer & Release Gatekeeper | **PASS (`4/4`)** | `2026-11-30` | Direct artifact & CI verification against `C-01..C-04` | **YES (`2026-11-30`)** | **YES (`2026-11-30`)** — Release hold / CI block | `2028-05-30` |

---

## 3. Onboarding Procedure for Future Program Participants (`§ 4.1.1` & `§ 4.1.3`)
Before granting write/merge or release permissions on any Supplied Software repository to any future employee, contractor, or maintainer:
1. Deliver direct links to `OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md`, `OPEN_SOURCE_COMPLIANCE_PROGRAM.md`, `SECURITY.md`, and `THREAT_MODEL_SUPPLIED_OSS.md`.
2. Verify competence against applicable criteria (`C-01`–`C-04`) via documented artifact review or test PR.
3. Append a signed row to Section 2 above via Git commit recording acknowledgement of policy location, objectives, required contributions, and non-compliance release-hold implications.
