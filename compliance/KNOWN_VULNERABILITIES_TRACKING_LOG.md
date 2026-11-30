# Open Source Known Vulnerabilities Tracking Log (`ISO/IEC 18974 § 4.3.2`)

**Organization:** TITAN Capital Forensics LLC (Albuquerque, New Mexico, USA — D-U-N-S® `15-013-4411`)  
**Scope:** All Supplied Open Source Software (`titan-statutory-mcp-gate`, `@titan-capital-forensics/statutory-cli`)  
**Policy Reference:** [`OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md`](../OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md)

This permanent log records all periodic and release-gate Known Vulnerability scans, external vulnerability reports, and remediation decisions — explicitly including scans where **zero vulnerabilities were detected and no remediation action was required**, per ISO/IEC 18974:2023 § 4.3.2.

---

## Live Vulnerability Assessment & Action Ledger

| Review Date (UTC) | Supplied Software & Version | Runtime Dependencies | Verification Sources | Known Vulnerabilities Found | Action Taken | Reviewer |
| :--- | :--- | :---: | :--- | :---: | :--- | :--- |
| `2026-11-27` | `titan-statutory-mcp-gate` `v1.0.1` (PyPI, Apache-2.0) | Minimal Python stdlib / pinned MCP runtime (SBOM archived) | GitHub Dependabot, OpenSSF Scorecard (`Run #45965929630`), Google `deps.dev` (`PEP 740` Sigstore Log `#4145000369`), CycloneDX 1.5 SBOM | `0` | **No remediation action required.** Release cleared and published with Sigstore attestation. | Shady Ismail |
| `2026-11-27` | `@titan-capital-forensics/statutory-cli` `v0.2.1` (npm, MIT) | `0` third-party runtime dependencies (pure Node.js / Python stdlib) | GitHub Dependabot, Google `deps.dev` (`SLSA v1` Sigstore Log `#4145428782`), CycloneDX 1.5 SBOM | `0` | **No remediation action required.** Zero-dependency architecture eliminates transitive npm/PyPI CVE surface; release cleared. | Shady Ismail |
| `2026-11-30` | `titan-statutory-mcp-gate` `v1.0.1` (PyPI) | Verified unchanged (`sbom/titan-statutory-mcp-gate-1.0.1.cdx.json`) | Live `api.deps.dev/v3` advisory query (`advisoryKeys: 0`), GitHub Actions CI (`Run #46431370043` GREEN), OpenSSF Scorecard (`Run #46431370318` GREEN) | `0` | **No action required.** Post-release continuous monitoring check confirmed `0` newly disclosed CVEs. | Shady Ismail |
| `2026-11-30` | `@titan-capital-forensics/statutory-cli` `v0.2.1` (npm) | `0` runtime dependencies (`sbom/titan-statutory-cli-0.2.1.cdx.json`) | Live `api.deps.dev/v3` advisory query (`advisoryKeys: 0`), GitHub Dependabot (`0` open alerts) | `0` | **No action required.** Post-release continuous monitoring check confirmed `0` newly disclosed CVEs. | Shady Ismail |

---

## External Vulnerability Inquiries Log (`ISO/IEC 18974 § 4.2.1`)
- **Total external reports received (`2026-11-27` – `2026-11-30`):** `0` (channels monitored: GitHub Private Vulnerability Reporting & `audit@titancapitalforensics.com`).
