# OpenChain ISO/IEC 18974:2023 Self-Certification Conformance Record

**Organization:** TITAN Capital Forensics LLC (New Mexico, USA — NM SOS Business ID `0008141707` · D-U-N-S® `15-013-4411`)  
**Standard:** OpenChain Security Assurance Specification (`ISO/IEC 18974:2023` — Checklist Generation 2, Version 1, `2025-08-18`)  
**Program Scope:** All publicly distributed open source Supplied Software (`titan-statutory-mcp-gate v1.0.1` on PyPI; `@titan-capital-forensics/statutory-cli v0.2.1` on npm)  
**Assessment Date:** `2026-11-30`  
**Next Mandatory 18-Month Review:** `2028-05-30`  
**Attesting Officer:** Shady Ismail, Founder & Managing Member (`audit@titancapitalforensics.com`)  
**Result:** **`35 / 35` Checkpoints Verified YES (Self-Certified Conformant)**

---

## Clause-by-Clause Conformance Verification Matrix (`35 / 35`)

| # | Clause | Official OpenChain ISO/IEC 18974:2023 Requirement | Status | Primary Verifiable Evidence |
| :-: | :--- | :--- | :---: | :--- |
| 01 | `4.1.1` | Documented policy governing open source security assurance of Supplied Software | **YES** | `OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md` (§ 1.1) |
| 02 | `4.1.1` | Documented procedure to communicate existence of policy to all Program Participants | **YES** | `OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md` (§ 1.2) + signed acknowledgement log in `PARTICIPANT_COMPETENCE_AND_POLICY_ACKNOWLEDGEMENT_RECORD.md` |
| 03 | `4.1.2` | Identified roles and responsibilities affecting Program performance and effectiveness | **YES** | `OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md` (§ 1.3) |
| 04 | `4.1.2` | Identified and documented competencies required for each role | **YES** | Measurable pass/fail criteria `C-01..C-04` in `PARTICIPANT_COMPETENCE_AND_POLICY_ACKNOWLEDGEMENT_RECORD.md` |
| 05 | `4.1.2` | Identified and documented list of Program Participants and how they fill roles | **YES** | `OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md` (§ 1.3 — Shady Ismail, Security Assurance Officer) |
| 06 | `4.1.2` | Documented assessed competence for each Program Participant | **YES** | Dated `4/4 PASS` assessment table (`2026-11-30`) in `PARTICIPANT_COMPETENCE_AND_POLICY_ACKNOWLEDGEMENT_RECORD.md` |
| 07 | `4.1.2` | Method to document periodic reviews and changes made to processes | **YES** | Immutable Git commit history + dated entries in this Conformance Record |
| 08 | `4.1.2` | Method to verify processes align with current company best practices and staff assignments | **YES** | Mandatory 18-month & material-change review procedure (§ 1.3) |
| 09 | `4.1.3` | Program Participants aware of open source security assurance policy and where to find it | **YES** | Canonical `.github` publication + mandatory onboarding acknowledgement (§ 1.4) |
| 10 | `4.1.3` | Program Participants aware of relevant open source objectives | **YES** | Documented zero-egress, zero-Critical-CVE, 100%-SBOM objectives (§ 1.4–1.5) |
| 11 | `4.1.3` | Program Participants aware of contributions expected for Program effectiveness | **YES** | Documented participant responsibilities (§ 1.4) |
| 12 | `4.1.3` | Program Participants aware of implications of failing to follow Program requirements | **YES** | Mandatory release hold / CI merge block documented in § 1.4 |
| 13 | `4.1.4` | Written statement clearly defining scope and limits of the Program | **YES** | Explicit Supplied Software scope statement (§ 1.5) |
| 14 | `4.1.4` | Set of metrics to measure Program performance | **YES** | Quantified KPIs `M1`–`M4` (§ 1.5) |
| 15 | `4.1.4` | Documented Evidence from each review, update, or audit demonstrating continuous improvement | **YES** | Git history, CI run logs, OpenSSF `#17188`, `KNOWN_VULNERABILITIES_TRACKING_LOG.md` |
| 16 | `4.1.5` | Method to identify structural and technical threats to Supplied Software | **YES** | Published threat matrix (`T-01..T-06`) in `compliance/THREAT_MODEL_SUPPLIED_OSS.md` |
| 17 | `4.1.5` | Method for detecting existence of Known Vulnerabilities in Supplied Software | **YES** | Dependabot + `api.deps.dev/v3` + OpenSSF Scorecard + OSV/PyPI/npm checks (§ 1.6.2) |
| 18 | `4.1.5` | Method for following up on identified Known Vulnerabilities | **YES** | Triage SLA & tracking log workflow (§ 1.6.3 & `SECURITY.md`) |
| 19 | `4.1.5` | Method to communicate identified Known Vulnerabilities to customer base when warranted | **YES** | GitHub Security Advisories / CVE CNA + PyPI/npm + `CHANGELOG.md` (§ 1.6.4) |
| 20 | `4.1.5` | Method for analyzing Supplied Software for newly published Known Vulnerabilities post-release | **YES** | Continuous Dependabot + scheduled weekly OpenSSF Scorecard + periodic `deps.dev` audits (§ 1.6.5) |
| 21 | `4.1.5` | Method for continuous and repeated Security Testing applied before release | **YES** | Active `ci.yml`, `scorecard.yml`, `dependabot.yml`, `publish-pypi.yml` / `publish-npm.yml` across both repos |
| 22 | `4.1.5` | Method to verify identified risks have been addressed before release | **YES** | Mandatory pre-release CI + zero-Critical/High-CVE + Sigstore gate (§ 1.6.7) |
| 23 | `4.1.5` | Method to export information about identified risks to third parties as appropriate | **YES** | Public CycloneDX 1.5 SBOMs (`compliance/sbom/`) + `KNOWN_VULNERABILITIES_TRACKING_LOG.md` + GitHub Advisories (§ 1.6.8) |
| 24 | `4.2.1` | Method allowing third parties to make Known or Newly Discovered Vulnerability inquiries | **YES** | GitHub Private Vulnerability Reporting + `audit@titancapitalforensics.com` + RFC 9116 `security.txt` + OpenPGP key (`SECURITY.md`) |
| 25 | `4.2.1` | Internal documented procedure for responding to third-party vulnerability inquiries | **YES** | `SECURITY.md` § 2 & `OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md` § 2.1 (2d ack / 5d triage / 30d fix) |
| 26 | `4.2.2` | Documented people, group, or functions related to the Program | **YES** | `OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md` § 1.3 & § 2.2 |
| 27 | `4.2.2` | Identified Program roles properly staffed and adequate funding provided | **YES** | Executive staffing & CI/infrastructure budget commitment (§ 2.2) |
| 28 | `4.2.2` | Expertise available to address identified Known Vulnerabilities | **YES** | Documented security engineering expertise & OpenChain/W3C participation (§ 2.2) |
| 29 | `4.2.2` | Documented procedure assigning internal responsibilities for Security Assurance | **YES** | Code-owner & mandatory release-officer gate (§ 2.2) |
| 30 | `4.3.1` | Documented procedure ensuring all Open Source Software is continuously recorded & archived across lifecycle | **YES** | CycloneDX 1.5 SBOM generation & archival per release (§ 3.1) |
| 31 | `4.3.1` | Open source component records for Supplied Software demonstrating procedure was followed | **YES** | `compliance/sbom/titan-statutory-mcp-gate-1.0.1.cdx.json` & `compliance/sbom/titan-statutory-cli-0.2.1.cdx.json` |
| 32 | `4.3.2` | Documented procedure for handling detection and resolution of Known Vulnerabilities in OSS components | **YES** | `OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md` § 1.6, § 2.1, § 3.2 |
| 33 | `4.3.2` | Open source component records tracking identified Known Vulnerabilities and actions taken (including no action required) | **YES** | `compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md` (verified `0` advisories on `2026-11-27` & `2026-11-30`) |
| 34 | `4.4.1` | Documentation confirming Program meets all requirements of ISO/IEC 18974:2023 | **YES** | This signed `35/35` Conformance Record |
| 35 | `4.4.2` | Documentation confirming Program conformance reviewed within the last 18 months | **YES** | Reviewed `2026-11-30`; next scheduled review `2028-05-30` |

---

## Process Review, Alignment & Continuous Improvement Change Log (`ISO/IEC 18974 § 4.1.2 & § 4.1.4`)

| Review Date | Audit Scope | Findings Identified | Corrective Actions Implemented & Verified |
| :---: | :--- | :--- | :--- |
| `2026-11-30` | Pre-Certification Adversarial Audit (`35/35` clauses + live GitHub API & `deps.dev` check) | (1) GitHub Private Vulnerability Reporting was `disabled` on `titan-statutory-cli`; (2) neither repo had `.github/dependabot.yml`; (3) `titan-statutory-cli` lacked `scorecard.yml`; (4) workflow filename reference needed exact alignment (`publish-pypi.yml` / `publish-npm.yml`); (5) needed dedicated measurable competence/acknowledgement log and structural threat model artifacts. | (1) Enabled Private Vulnerability Reporting via GitHub API on `titan-statutory-cli` (verified `enabled: true` on 2/2 repos); (2) committed weekly `.github/dependabot.yml` to both repos; (3) added SHA-pinned `scorecard.yml` to `titan-statutory-cli`; (4) corrected workflow filenames; (5) published `PARTICIPANT_COMPETENCE_AND_POLICY_ACKNOWLEDGEMENT_RECORD.md` and `THREAT_MODEL_SUPPLIED_OSS.md`. |

---

## Attestation
I attest on behalf of **TITAN Capital Forensics LLC** that all `35 / 35` requirements of the **OpenChain Security Assurance Specification (`ISO/IEC 18974:2023`)** have been genuinely implemented, verified against primary build and advisory evidence, and satisfied as of **`2026-11-30`**.

- **Signed:** Shady Ismail — Founder & Managing Member, TITAN Capital Forensics LLC
- **Date:** `2026-11-30`
