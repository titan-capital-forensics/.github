# TITAN Capital Forensics LLC — Enterprise Security & Procurement Trust Center

**Legal Entity:** TITAN Capital Forensics LLC (Albuquerque, New Mexico, USA — NM SOS Business ID `0008141707` | D-U-N-S® `15-013-4411` | UNGM `#1299169` | Microsoft Partner Seller ID `97662670`)  
**Security & Procurement Contact:** `audit@titancapitalforensics.com`  
**OpenPGP Authority Fingerprint:** `F38185B9E58B9AA560D9A0AC3DEEC6D7518051E1` ([Public Key](https://titancapitalforensics.com/.well-known/pgp-key.txt) | [Keyoxide Proof](https://keyoxide.org/F38185B9E58B9AA560D9A0AC3DEEC6D7518051E1))  
**Scope Statement:** Statements below apply strictly to public software releases and endpoints operated by TITAN Capital Forensics LLC under `github.com/titan-capital-forensics` and `titancapitalforensics.com`.

---

## 1. Security & Assurance Verification Table (Tier 1–3 Proofs Only)

| Control Domain | Standard / Mechanism | Exact Scope & Legal Precision | Verification Evidence / Registry |
| :--- | :--- | :--- | :--- |
| **OSS License Governance** | **OpenChain ISO/IEC 5230:2020** | Self-certified organizational open-source license compliance program (process conformance, not a third-party per-release product audit) | [`OPEN_SOURCE_COMPLIANCE_PROGRAM.md`](./OPEN_SOURCE_COMPLIANCE_PROGRAM.md) / [`ISO-5230-2020-CONFORMANCE-RECORD.md`](./compliance/ISO-5230-2020-CONFORMANCE-RECORD.md) |
| **OSS Security Assurance** | **OpenChain ISO/IEC 18974:2023** | Self-certified organizational open-source security assurance program; conformance record linked alongside | [`OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md`](./OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md) / [`ISO-18974-2023-CONFORMANCE-RECORD.md`](./compliance/ISO-18974-2023-CONFORMANCE-RECORD.md) |
| **Machine-Readable Advisories** | **OASIS CSAF 2.0 Trusted Provider** | Directory + RFC 8322 ROLIE feed + SHA-256/SHA-512 + OpenPGP `.asc`; validated with German BSI `csaf_checker` | [`/.well-known/csaf/provider-metadata.json`](https://titancapitalforensics.com/.well-known/csaf/provider-metadata.json) |
| **Exploitability (VEX)** | **OpenVEX v0.2.0** | Signed vendor VEX baseline for public releases | [`/.well-known/openvex/titan-statutory-suite.openvex.json`](https://titancapitalforensics.com/.well-known/openvex/titan-statutory-suite.openvex.json) |
| **Coordinated Disclosure** | **RFC 9116 + disclose.io Safe Harbor** | OpenPGP-signed `security.txt` + full `disclose.io` Core Terms Safe Harbor VDP | [`/.well-known/security.txt`](https://titancapitalforensics.com/.well-known/security.txt) / [`SECURITY.md`](./SECURITY.md) |
| **Package Provenance** | **PyPI PEP 740 & npm SLSA v1** | Cryptographic OIDC Trusted Publishing provenance on published releases | [PyPI `titan-statutory-mcp-gate`](https://pypi.org/project/titan-statutory-mcp-gate/) / [npm `@titan-capital-forensics/statutory-cli`](https://www.npmjs.com/package/@titan-capital-forensics/statutory-cli) |
| **Repository Security Posture** | **OpenSSF Scorecard & Best Practices** | Public automated supply-chain checks (`>= 8.0/10`) + OpenSSF Best Practices Passing + OpenSSF Allstar | [Best Practices #17188](https://www.bestpractices.dev/projects/17188) / [Best Practices #17353](https://www.bestpractices.dev/projects/17353) |
| **Deterministic Builds & SBOM** | **Dual-Build `diffoscope == 0` + CycloneDX 1.5** | CI executes two independent builds (`SOURCE_DATE_EPOCH` + wall-clock skew) verified to zero byte delta with artifact-bound CycloneDX 1.5 SBOMs | [`reproducible-rigor.yml` (`mcp-gate`)](https://github.com/titan-capital-forensics/titan-statutory-mcp-gate/blob/main/.github/workflows/reproducible-rigor.yml) / [`reproducible-rigor.yml` (`cli`)](https://github.com/titan-capital-forensics/titan-statutory-cli/blob/main/.github/workflows/reproducible-rigor.yml) |
| **Cryptographic & Formal Tests** | **RFC 8032 / NIST FIPS 180-4 / Wycheproof-class + TLA+ TLC** | *Not FIPS 140-2/140-3 or NIST CMVP/ACVP lab-validated.* Tested offline against vendored RFC 8032, NIST FIPS 180-4 (ACVP-format), and Wycheproof-class vectors (including Ed25519 `S+L` malleability rejection) plus exhaustive TLA+ TLC fail-closed model checking | [`test_crypto_vectors.py`](https://github.com/titan-capital-forensics/titan-statutory-mcp-gate/blob/main/tests/test_crypto_vectors.py) / [`FailClosedGate.tla`](https://github.com/titan-capital-forensics/titan-statutory-mcp-gate/blob/main/formal/FailClosedGate.tla) |
| **Transport & Email Hardening** | **HSTS Preload, MTA-STS `enforce`, TLS-RPT, DNSSEC** | Verified MDN HTTP Observatory `A+` (`125/100`) & `internet.nl` (`95%`) on `titancapitalforensics.com` | `https://titancapitalforensics.com` |

---

## 2. Local-First Zero-Egress Data-Flow Boundary & Subprocessors

```text
+----------------------------------------------------------------------+
|  CUSTOMER TRUST BOUNDARY (Local Workstation / Air-Gapped CI Runner)  |
|                                                                      |
|  [Local Files / Workpapers / JSON-RPC Input]                         |
|           |                                                          |
|           v                                                          |
|  [titan-statutory-cli / titan-statutory-mcp-gate (Offline Engine)]   |
|    - Deterministic statutory validation                              |
|    - Local Ed25519 / SHA-256 verification                            |
|    - Zero outbound telemetry, zero cloud AI API calls, zero cookies  |
|           |                                                          |
|           v                                                          |
|  [Local Signed Evidence / JSON Output -> Customer Storage]           |
+----------------------------------------------------------------------+
         X  NO CUSTOMER WORKPAPER DATA CROSSES THIS BOUNDARY  X
```

- **Subprocessors (Offline CLI & MCP Verification Engines):** **None (`0`)**. Offline verification executes strictly inside the customer's local process boundary.
- **Air-Gap Verification Footnote:** *Zero-egress execution applies to offline CLI/MCP verification builds as of `2026-12-01`. Customers operating in air-gapped environments can independently verify zero network sockets via OS firewall policy or `docker run --network=none`.*
- **Commercial Checkout:** Commercial invoicing and payment processing are handled exclusively via third-party PCI-DSS Level 1 certified hosted checkout providers; TITAN Capital Forensics LLC never handles, transmits, or stores cardholder data.

---

## 3. Enterprise Procurement & Vendor Risk Package

Vendor-risk and procurement teams may request standard security documentation by emailing `audit@titancapitalforensics.com` (PGP encryption optional):

- **Direct Pre-Sales Artifacts (No NDA Required):** Standard **SIG Lite** / **CSA CAIQ-Lite** questionnaire responses, zero-subprocessor architecture statement, OpenChain ISO 5230 & 18974 conformance records, CycloneDX 1.5 SBOMs, and OpenVEX v0.2.0 baseline.
- **Under Mutual NDA (Vendor Onboarding):** Confidential internal architecture details, New Mexico LLC Certificate of Organization (`0008141707`), D-U-N-S® (`15-013-4411`) confirmation, and W-9 / bank remittance package.

---

## 4. Assurance & Certification Roadmap

TITAN Capital Forensics LLC publishes only verifiable controls currently in operation and never claims unattained certifications:
- **Live Today:** Tier 1–2 cryptographic and reproducible build verification (`diffoscope == 0`, PEP 740, npm SLSA v1, TLA+ TLC), OpenChain ISO/IEC 5230:2020 & 18974:2023 self-certified process conformance, OASIS CSAF 2.0 Trusted Provider, OpenVEX v0.2.0, and RFC 9116 PGP-signed `security.txt`.
- **Native OS Binary Signing (As Native Desktop Binaries Ship):** Apple Developer Notarization (`xcrun notarytool` + `stapler`) for macOS binaries and Microsoft Trusted Signing / Authenticode for Windows binaries.
- **External Third-Party Attestations:** `SOC 2 Type I` (Security criteria) and/or narrow-scope `ISO/IEC 27001` (with independent Clause 9.2 internal audit separation) are sequenced on TITAN's commercial assurance roadmap as enterprise deployments expand.
