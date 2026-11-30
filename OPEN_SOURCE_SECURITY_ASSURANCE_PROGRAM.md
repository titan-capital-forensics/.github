# Open Source Security Assurance Program (ISO/IEC 18974:2023)

**Organization:** TITAN Capital Forensics LLC (New Mexico, USA — NM SOS Business ID `0008141707` · D-U-N-S® `15-013-4411`)  
**Headquarters:** Albuquerque, New Mexico, USA  
**Document Version:** `1.0.0`  
**Effective Date:** `2026-11-30`  
**Conformance Status:** `Self-Certified Conformant — OpenChain ISO/IEC 18974:2023 (Effective 2026-11-30)`  
**Next Scheduled Conformance Review (18-Month Cycle):** `2028-05-30` (or earlier upon material scope change)  
**External Security & Vulnerability Contact:** `audit@titancapitalforensics.com`  
**RFC 9116 Machine-Readable Security Pointer:** `https://titancapitalforensics.com/.well-known/security.txt`  
**OpenPGP Fingerprint:** `F38185B9E58B9AA560D9A0AC3DEEC6D7518051E1`  
**Official Website:** `https://titancapitalforensics.com`

---

## 1. Program Foundation (`ISO/IEC 18974 § 4.1`)

### 1.1 Open Source Security Assurance Policy (`§ 4.1.1`)
TITAN Capital Forensics LLC ("TITAN") maintains this formal Open Source Security Assurance Policy governing all open source software components used in, integrated with, or distributed as part of TITAN's Supplied Software. Every supplied software release MUST:
1. Maintain a complete, continuously updated inventory of all direct and transitive open source components exported as machine-readable **CycloneDX 1.5 SBOMs** prior to release.
2. Undergo automated detection for Known Vulnerabilities (CVEs, GitHub Security Advisories, OSV / `deps.dev`, and package-manager alerts) both pre-release and continuously post-release.
3. Pass continuous automated security testing (CI test suites, dependency/license checks, OpenSSF Scorecard, and static/parser-hardening gates) before any release tag is published.
4. Remediate or formally mitigate all Critical and High known vulnerabilities prior to distribution and record every triage decision — including when no action is required — in the permanent vulnerability tracking log (`compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md`).
5. Publish verifiable cryptographic build provenance (`PEP 740` / `SLSA v1` via Sigstore) alongside every public package release.

### 1.2 Policy Communication Procedure (`§ 4.1.1`)
This policy is published canonically in `https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md`, mirrored automatically to `https://gitlab.com/titan-capital-forensics/organization-profile`, and linked from the organization's `profile/README.md`, `SECURITY.md`, and `CONTRIBUTING.md`. All Program Participants MUST review and record dated acknowledgement of this policy and measurable role competency criteria in [`compliance/PARTICIPANT_COMPETENCE_AND_POLICY_ACKNOWLEDGEMENT_RECORD.md`](compliance/PARTICIPANT_COMPETENCE_AND_POLICY_ACKNOWLEDGEMENT_RECORD.md) upon onboarding and at every periodic review cycle.

### 1.3 Roles, Responsibilities, Competencies & Periodic Reviews (`§ 4.1.2`)
| Role | Assigned Participant | Core Security Assurance Responsibilities | Required Competencies | Assessed Competence Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Open Source Security Assurance Officer & Release Gatekeeper** | Shady Ismail (Founder & Managing Member) | Maintain this policy, operate vulnerability intake (`SECURITY.md` / `security.txt`), triage Known Vulnerabilities & CVEs, verify CycloneDX 1.5 SBOMs, enforce pre-release security testing, authorize releases, and conduct 18-month conformance reviews. | Software supply-chain security, CVE/CWE/CVSS assessment, CycloneDX SBOM generation, Sigstore/SLSA provenance, GitHub Security Advisories, deterministic parser hardening, OpenSSF Best Practices (`100%` `#17188`, `#17201`). | Active maintainer of `titan-statutory-mcp-gate v1.0.1` (`OpenSSF #17188` `100%` passing, `FSFE REUSE 3.3` compliant), `@titan-capital-forensics/statutory-cli v0.2.1` (zero-dependency SLSA v1), OWASP CycloneDX Tool Center listing, CISA Secure by Design Pledge signatory, and OpenChain ISO/IEC 5230:2020 conformant lead. |

- **Periodic Review & Alignment Procedure:** All processes, CI workflows, dependency scanners, and staffing assignments are reviewed at least every **18 months** (and upon every major release or new participant onboarding). Every review and process change is recorded as an immutable Git commit with changelog summary in `compliance/ISO-18974-2023-CONFORMANCE-RECORD.md`.

### 1.4 Program Participant Awareness (`§ 4.1.3`)
All Program Participants (currently the Founder & Managing Member, and any future contributor/contractor prior to commit access) are explicitly briefed on and acknowledge:
1. Where this policy and `SECURITY.md` are published (`github.com/titan-capital-forensics/.github`);
2. TITAN's open source security objectives (zero-egress execution, zero unpatched Critical/High CVEs at release, 100% SBOM & provenance coverage);
3. Their required contributions (running security CI, reporting suspected flaws immediately, updating SBOMs & vulnerability records); and
4. The implications of non-compliance (mandatory release hold, PR merge block via branch/CI gates, and formal remediation before publication).

### 1.5 Program Scope, Performance Metrics & Continuous Improvement Evidence (`§ 4.1.4`)
- **Explicit Scope:** All publicly distributed open source Supplied Software maintained under `https://github.com/titan-capital-forensics`:
  1. `titan-statutory-mcp-gate` (`v1.0.1`, PyPI, Apache-2.0)
  2. `@titan-capital-forensics/statutory-cli` (`v0.2.1`, npm, MIT)
  *(Internal private repositories and the following non-package/pre-distribution public repositories are explicitly **outside** the current v1.0 Supplied Software scope per ISO/IEC 18974 § 4.1.4: `.github` [governance documentation only], `tool-center` [unmodified upstream contribution fork of `CycloneDX/tool-center` for merged PR #211 retaining upstream `CC-BY-SA-4.0`], `homebrew-tap` [packaging formula definitions pointing strictly to scoped releases], and `titan-sheets-excel-addin` [preview Office.js manifest to be brought under full SBOM/ISO 18974 scope prior to commercial marketplace distribution].)*
- **Measurable Performance Metrics:**
  - `M1`: **100%** of Supplied Software releases accompanied by a CycloneDX 1.5 SBOM and Sigstore provenance attestation.
  - `M2`: **<= 2 business days** external vulnerability report acknowledgement; **<= 5 business days** triage; **<= 30 days** Critical/High remediation SLA.
  - `M3`: **0** unmitigated Critical or High Known Vulnerabilities at time of release (`0` verified via `deps.dev` on `2026-11-30`).
  - `M4`: **100%** passing automated security/CI workflows (pytest/Node parity, OpenSSF Scorecard, FSFE REUSE 3.3) on every push to `main`.
- **Continuous Improvement Evidence:** Immutable Git commit history, GitHub Actions run logs, OpenSSF Best Practices `#17188` records, and dated entries in `compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md`.

### 1.6 Security Assurance Verification & Operational Methods (`§ 4.1.5`)
1. **Structural & Technical Threat Identification:** Every Supplied Software component undergoes formal structural and technical threat modeling documented in [`compliance/THREAT_MODEL_SUPPLIED_OSS.md`](compliance/THREAT_MODEL_SUPPLIED_OSS.md) (covering zero-egress boundaries, `<= 2 MiB` streaming payload limits, `10s` wall-clock timeouts, strict RFC 8032 Ed25519 verification, transitive dependency elimination, and OIDC/Sigstore build hardening).
2. **Detecting Known Vulnerabilities:** Continuous automated scanning via **GitHub Dependabot Security Alerts**, **Google Open Source Insights (`api.deps.dev/v3`)**, **OpenSSF Scorecard**, and **OSV / PyPI / npm advisory checks**.
3. **Follow-Up on Identified Known Vulnerabilities:** Every alert is logged in `compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md`, scored for reachability and severity (CVSS/CWE), assigned a remediation owner, and tracked to patch or documented non-applicability.
4. **Communicating Known Vulnerabilities to Users:** Warranted vulnerabilities are communicated via **GitHub Security Advisories** (requesting official CVE IDs via GitHub CNA with CWE/CPE metadata for Critical/High issues per CISA Secure by Design alignment), package registry advisories/releases (`PyPI` / `npm`), `CHANGELOG.md`, and `https://titancapitalforensics.com`.
5. **Post-Release Known Vulnerability Monitoring:** Dependabot alerts and scheduled weekly OpenSSF Scorecard workflows run continuously on all released branches, supplemented by periodic `api.deps.dev/v3` checks for newly disclosed CVEs affecting released versions.
6. **Continuous & Repeated Pre-Release Security Testing:** Automated CI workflows (`ci.yml`, `scorecard.yml`, `publish-pypi.yml`, `publish-npm.yml`, and weekly `dependabot.yml`) execute full test suites, strict linting, SHA-pinned GitHub Actions hygiene, and provenance verification on every pull request and release tag.
7. **Pre-Release Risk Verification Gate:** No release tag may be published until CI is 100% green, zero Critical/High unmitigated CVEs exist in the SBOM, and provenance generation succeeds.
8. **Exporting Risk Information to Third Parties:** Machine-readable **CycloneDX 1.5 SBOMs** (`compliance/sbom/`) and our public **Known Vulnerabilities Tracking Log** (`compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md`) provide transparent, structured third-party risk disclosure; private advisories coordinate embargoed disclosure prior to public CVE publication.

---

## 2. Relevant Tasks Defined and Supported (`ISO/IEC 18974 § 4.2`)

### 2.1 External Vulnerability Inquiry Channel & Internal Response Procedure (`§ 4.2.1`)
- **Public Intake Channels (Monitored Daily):**
  1. GitHub Private Vulnerability Reporting (Security Advisories) enabled on all Supplied Software repositories under `https://github.com/titan-capital-forensics`.
  2. Direct monitored security email `audit@titancapitalforensics.com` (with published OpenPGP key `F38185B9E58B9AA560D9A0AC3DEEC6D7518051E1` and RFC 9116 `https://titancapitalforensics.com/.well-known/security.txt`).
- **Internal Response Procedure (`SECURITY.md`):**
  1. Log inquiry with receipt timestamp and issue tracking reference within **2 business days** and confirm receipt to reporter.
  2. Reproduce, classify severity/reachability (CWE/CVSS), and determine affected versions within **5 business days**.
  3. Develop and verify patch + regression test; coordinate disclosure timeline (target <= 30 days Critical/High, <= 90 days maximum coordinated embargo).
  4. Publish patched version, updated CycloneDX 1.5 SBOM, GitHub Security Advisory / CVE (when warranted), and record closure in `compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md`.

### 2.2 Effective Resourcing & Internal Security Assurance Assignments (`§ 4.2.2`)
- **Documented People & Functions:** Open Source Security Assurance Officer (Shady Ismail) holds executive authority, dedicated engineering time allocation, and corporate budget funding (including private CI infrastructure, Sigstore/OIDC trusted publishing pipelines, and zero-dependency architectural maintenance) sufficient to fulfill 100% of Program obligations.
- **Expertise Availability:** Direct founder-level expertise in formal verification, cryptographic signing (`Ed25519`, `COSE/SCITT`), SBOM/SLSA pipelines, and secure Python/Node/Rust engineering, supplemented by active participation in Linux Foundation OpenChain Global & APAC working groups and W3C Community Groups.
- **Internal Responsibility Assignment Procedure:** All Supplied Software repositories enforce code-owner review (`@shady-ismail-titan`), mandatory CI security checks, and explicit pre-release sign-off by the Security Assurance Officer before any public package upload.

---

## 3. Open Source Content Review & Approval (`ISO/IEC 18974 § 4.3`)

### 3.1 Continuous Open Source Component Recording & Archival (`§ 4.3.1`)
- Every Supplied Software release generates and archives a version-pinned **CycloneDX 1.5 JSON SBOM** in `https://github.com/titan-capital-forensics/.github/tree/main/compliance/sbom` alongside immutable release tags on GitHub, mirrored to GitLab (`gitlab.com/titan-capital-forensics`), and archived with permanent Sigstore Transparency Log entries (`Rekor`).

### 3.2 Known Vulnerability Detection, Resolution & Tracking Records (`§ 4.3.2`)
- The formal procedure in Section 1.6 and Section 2.1 governs detection and resolution of all Known Vulnerabilities across direct and transitive open source components.
- Every scan, advisory review, remediation action, or documented "no action required" verification is archived in [`compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md`](compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md).

---

## 4. Conformance Verification (`ISO/IEC 18974 § 4.4`)

- **Requirement Confirmation (`§ 4.4.1`):** Full clause-by-clause verification (`35 / 35` checkpoints satisfied) is documented and signed in [`compliance/ISO-18974-2023-CONFORMANCE-RECORD.md`](compliance/ISO-18974-2023-CONFORMANCE-RECORD.md).
- **18-Month Review Confirmation (`§ 4.4.2`):** Initial conformance audit completed on **`2026-11-30`**; next mandatory review scheduled no later than **`2028-05-30`**.
