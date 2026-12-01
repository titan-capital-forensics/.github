<!--
SPDX-FileCopyrightText: 2026 TITAN Capital Forensics LLC
SPDX-License-Identifier: Apache-2.0
-->

# Governance — TITAN Capital Forensics LLC Open Source

## 1. Current Maintainer Model & Transparency
Public repositories under `titan-capital-forensics` are maintained by **TITAN Capital Forensics LLC** (Albuquerque, New Mexico, USA).
As of **2026-12-01**, the active maintainer bus factor is **`1`** (Lead Maintainer: Shady Ismail, `@shady-ismail-titan`). We publish this status transparently and actively follow the roadmap below to transition ethically to **`>= 2` independent maintainers** without synthetic or affiliated duplicate accounts.

## 2. Decision-Making & Release Standards
- All changes to protected `main` branches pass automated CI, static analysis (`CodeQL` / `Ruff` / `Bandit`), dependency hash verification, and licensing verification (`FSFE REUSE 3.3`).
- Official releases publish deterministic source archives, `SHA256SUMS.txt`, keyless **Sigstore Cosign** bundles (`.sigstore.json`), and **SLSA Build Level 3** provenance (`.intoto.jsonl`).
- Open-source license and security assurance processes conform to **OpenChain ISO/IEC 5230:2020** and **OpenChain ISO/IEC 18974:2023** (self-certified).

## 3. Earned Maintainer Ladder (`bus_factor = 1 -> >= 2`)
We separate low-friction verification from full merge authority:

1. **Contributor:** Opens issues or Pull Requests with Developer Certificate of Origin (`Signed-off-by`) compliance.
2. **Cryptographic Custodian (`CUSTODIAN.md`):** An independent community peer who reproduces release archives in a clean room (~30 min/release) and publishes detached OpenPGP verification receipts. **Zero repository write or organization admin rights.**
3. **Co-Maintainer (Merge Authority):** Earned strictly through sustained, public technical contribution:
   - At least **5 non-trivial merged Pull Requests** across at least **90 calendar days**, AND
   - Public review participation on at least **3 issues or PRs**, AND
   - Distinct organizational affiliation (independent of the Lead Maintainer) to ensure genuine bus-factor resilience.
   - Granted scoped `CODEOWNERS` review authority first (e.g., `tests/`, `docs/`, or `spec/`), then full repository write rights after unanimous maintainer confirmation.

## 4. Bus-Factor Continuity & Succession Protocol
- **Planned Absence (`> 14 days`):** Lead Maintainer posts a pinned notice in the repository issue tracker naming an interim point of contact (once a Co-Maintainer is active).
- **Unplanned Unavailability (`> 30 days`):** If the Lead Maintainer is unreachable for more than 30 consecutive days:
  1. Active Co-Maintainers (if present) assume release and security triage authority by simple majority.
  2. While `bus_factor = 1`, all public repositories remain permissively licensed (`Apache-2.0` or `MIT`), continuously archived in **UNESCO Software Heritage** (`ISO/IEC 18670:2025`) and **CERN Zenodo** with permanent DOIs, enabling immediate community forking without lock-in.
  3. **Access Continuity:** Organization owner credentials, recovery codes, and corporate OpenPGP revocation certificates are stored in encrypted offline custody managed by TITAN Capital Forensics LLC corporate officers to ensure legal handoff if required.

## 5. Developer Certificate of Origin (DCO)
All human-authored commits require a `Signed-off-by: Real Name <email>` trailer (`git commit -s`), attesting to the **Developer Certificate of Origin v1.1** (`https://developercertificate.org/`). Automated dependency-update bots (`dependabot[bot]`, `renovate[bot]`) are exempt from manual sign-off trailers.

## 6. Security & Coordinated Disclosure (PSIRT)
Private vulnerability reports are handled per [SECURITY.md](SECURITY.md) via GitHub Security Advisories or OpenPGP-encrypted email to `audit@titancapitalforensics.com` (Key ID `3DEEC6D7518051E1`).

> **OpenSSF Best Practices Disclosure:** Active repositories currently hold **Passing** badges (`bus_factor = 1`). TITAN Capital Forensics LLC does **not** claim OpenSSF Silver or Gold certification until all Silver requirements—including `>= 2` independent maintainers—are formally verified.
