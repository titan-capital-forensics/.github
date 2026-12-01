# TITAN Capital Forensics LLC

**Deterministic Verification & Cryptographic Audit Infrastructure**  
Albuquerque, New Mexico, USA (NM SOS Business ID `0008141707` · D-U-N-S® `15-013-4411`) · [titancapitalforensics.com](https://titancapitalforensics.com) · [Security Policy](https://github.com/titan-capital-forensics/.github/blob/main/SECURITY.md)

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17188/badge)](https://www.bestpractices.dev/en/projects/17188)
[![OpenSSF Scorecard](https://img.shields.io/ossf-scorecard/github.com/titan-capital-forensics/titan-statutory-mcp-gate?label=openssf%20scorecard)](https://scorecard.dev/viewer/?uri=github.com/titan-capital-forensics/titan-statutory-mcp-gate)
[![REUSE 3.3](https://img.shields.io/badge/REUSE%203.3-compliant-brightgreen.svg)](https://api.reuse.software/info/github.com/titan-capital-forensics/titan-statutory-mcp-gate)
[![OpenChain ISO/IEC 5230:2020](https://img.shields.io/badge/OpenChain-ISO%2FIEC%205230%3A2020%20Conformant-006699.svg)](https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_COMPLIANCE_PROGRAM.md)
[![OpenChain ISO/IEC 18974:2023](https://img.shields.io/badge/OpenChain-ISO%2FIEC%2018974%3A2023%20Conformant-006699.svg)](https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md)
[![PyPI](https://img.shields.io/pypi/v/titan-statutory-mcp-gate?label=PyPI&color=1f5e4b)](https://pypi.org/project/titan-statutory-mcp-gate/)
[![npm](https://img.shields.io/npm/v/@titan-capital-forensics/statutory-cli?label=npm&color=1f5e4b)](https://www.npmjs.com/package/@titan-capital-forensics/statutory-cli)

<p align="left"><a href="https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_COMPLIANCE_PROGRAM.md"><img src="https://raw.githubusercontent.com/titan-capital-forensics/.github/main/assets/openchain-iso5230-2020-badge.png" alt="OpenChain ISO/IEC 5230:2020 Self-Certified Conformant" height="80" /></a>&nbsp;&nbsp;<a href="https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md"><img src="https://raw.githubusercontent.com/titan-capital-forensics/.github/main/assets/openchain-iso18974-2023-badge.png" alt="OpenChain ISO/IEC 18974:2023 Self-Certified Conformant" height="80" /></a></p>

---

## Engineering Principles

- **Local-First, Customer-Controlled Execution:** Browser and CLI verification engines run locally inside customer-controlled infrastructure with strict zero-egress defaults (`CSP: connect-src 'none'`). MCP and Office add-in integrations connect exclusively to local or customer-designated endpoints.
- **Deterministic Verification:** Exact fixed-point `BigInt` statutory arithmetic, RFC 8785 canonical JSON, SHA-256 Merkle inclusion trails, Ed25519 digital signatures, and Z3 SMT invariant checking.
- **Open-Source Supply-Chain Governance:** Self-certified under OpenChain [ISO/IEC 5230:2020](https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_COMPLIANCE_PROGRAM.md) (`34/34` license compliance) and [ISO/IEC 18974:2023](https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md) (`35/35` security assurance), paired with CycloneDX SBOMs, FSFE REUSE 3.3 SPDX verification, SLSA Level 3 provenance, and keyless Sigstore Cosign attestations.

---

## Public Open-Source Repositories & Live Verification

| Repository | Package / Distribution | License | Independent Assurance & Provenance | Scope |
| :--- | :--- | :--- | :--- | :--- |
| [`titan-statutory-mcp-gate`](https://github.com/titan-capital-forensics/titan-statutory-mcp-gate) | PyPI (`titan-statutory-mcp-gate`) | Apache-2.0 | [Passing `#17188`](https://www.bestpractices.dev/en/projects/17188) · [Scorecard `8.2/10`](https://scorecard.dev/viewer/?uri=github.com/titan-capital-forensics/titan-statutory-mcp-gate) · [REUSE 3.3](https://api.reuse.software/info/github.com/titan-capital-forensics/titan-statutory-mcp-gate) · SLSA L3 · PyPI PEP 740 | Deterministic statutory verification MCP server with PEP 740 provenance & CycloneDX SBOMs |
| [`titan-statutory-cli`](https://github.com/titan-capital-forensics/titan-statutory-cli) | npm (`@titan-capital-forensics/statutory-cli`) | MIT | [Passing `#17353`](https://www.bestpractices.dev/en/projects/17353) · [Scorecard `8.2/10`](https://scorecard.dev/viewer/?uri=github.com/titan-capital-forensics/titan-statutory-cli) · [REUSE 3.3](https://api.reuse.software/info/github.com/titan-capital-forensics/titan-statutory-cli) · SLSA L3 · npm SLSA v1 | Zero-dependency statutory compliance CLI (Node.js & Python parity) with SLSA v1 provenance |
| [`titan-sheets-excel-addin`](https://github.com/titan-capital-forensics/titan-sheets-excel-addin) | Office.js Add-in | Apache-2.0 | [Scorecard `7.0/10`](https://scorecard.dev/viewer/?uri=github.com/titan-capital-forensics/titan-sheets-excel-addin) · CodeQL SAST · PVR | Spreadsheet bridge connecting Excel workbooks to local or customer-hosted MCP verification endpoints |
| [`homebrew-tap`](https://github.com/titan-capital-forensics/homebrew-tap) | `brew tap titan-capital-forensics/tap` | Apache-2.0 | [Scorecard `7.1/10`](https://scorecard.dev/viewer/?uri=github.com/titan-capital-forensics/homebrew-tap) · CodeQL SAST · PVR | Official macOS and Linux Homebrew distribution formulas |

Commercial statutory verification suites across US tax/customs, EU CBAM/EUDR/GDPR, HIPAA Safe Harbor, GCC tax/ICV, and cryptographic audit workflows are documented at [titancapitalforensics.com](https://titancapitalforensics.com).

---

## Verified Standards, Governance & Registries

- **Supply-Chain & Vulnerability Assurance:** OpenSSF Best Practices ([`#17188`](https://www.bestpractices.dev/en/projects/17188) · [`#17353`](https://www.bestpractices.dev/en/projects/17353)) · OpenSSF Scorecard ([`mcp-gate 8.2`](https://scorecard.dev/viewer/?uri=github.com/titan-capital-forensics/titan-statutory-mcp-gate) · [`cli 8.2`](https://scorecard.dev/viewer/?uri=github.com/titan-capital-forensics/titan-statutory-cli)) · [FSFE REUSE 3.3 SPDX](https://api.reuse.software/info/github.com/titan-capital-forensics/titan-statutory-mcp-gate) · [Google `deps.dev` PyPI PEP 740](https://deps.dev/pypi/titan-statutory-mcp-gate) · [Google `deps.dev` npm SLSA v1](https://deps.dev/npm/%40titan-capital-forensics%2Fstatutory-cli) · [Vulnerability Disclosure Policy (`SECURITY.md`)](https://github.com/titan-capital-forensics/.github/blob/main/SECURITY.md)
- **OpenChain & SBOM Conformance:** [OWASP CycloneDX Official Tool Center (`PR #211`)](https://cyclonedx.org/tool-center/#toolCard-titan_capital_forensics_suite) · [ISO/IEC 5230:2020 Compliance Program](https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_COMPLIANCE_PROGRAM.md) ([`34/34` Record](https://github.com/titan-capital-forensics/.github/blob/main/compliance/ISO-5230-2020-CONFORMANCE-RECORD.md)) · [ISO/IEC 18974:2023 Security Assurance Program](https://github.com/titan-capital-forensics/.github/blob/main/OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md) ([`35/35` Record](https://github.com/titan-capital-forensics/.github/blob/main/compliance/ISO-18974-2023-CONFORMANCE-RECORD.md))
- **Standards Bodies & Open Research:** [W3C (`DPVCG` · `WebAssembly CG` · `AI Agent Protocol CG`)](https://www.w3.org/users/180888/) · [Content Authenticity Initiative (`CAI` Member)](https://contentauthenticity.org/) · [ORCID (`0009-0005-3920-2333`)](https://orcid.org/0009-0005-3920-2333) · [CERN Zenodo Technical Specifications](https://zenodo.org/search?q=%22TITAN%20Capital%20Forensics%22) · [Keyoxide OpenPGP (`Ed25519`)](https://keyoxide.org/F38185B9E58B9AA560D9A0AC3DEEC6D7518051E1)
- **Package, Agent & Mirror Registries:** [PyPI (`titan-statutory-mcp-gate`)](https://pypi.org/project/titan-statutory-mcp-gate/) · [PyPI (`scitt-time-anchor`)](https://pypi.org/project/scitt-time-anchor/) · [npm (`@titan-capital-forensics/statutory-cli`)](https://www.npmjs.com/package/@titan-capital-forensics/statutory-cli) · [VS Code Marketplace](https://marketplace.visualstudio.com/publishers/titan-capital-forensics) · [Open VSX](https://open-vsx.org) · [JetBrains Marketplace](https://plugins.jetbrains.com/vendor/titan-capital-forensics) · [Mozilla AMO](https://addons.mozilla.org/en-US/firefox/user/20367038/) · [Official MCP Registry](https://registry.modelcontextprotocol.io) · [Glama MCP](https://glama.ai/mcp/servers/titan-capital-forensics/titan-statutory-mcp-gate) · [Canonical A2A Card (`/.well-known/agent-card.json`)](https://titancapitalforensics.com/.well-known/agent-card.json) · [GitLab Official Mirror](https://gitlab.com/titan-capital-forensics)
