# Security & Coordinated Vulnerability Disclosure Policy (VDP)

**Organization:** TITAN Capital Forensics LLC (Albuquerque, New Mexico, USA — NM SOS Business ID `0008141707`)  
**RFC 9116 Machine-Readable Pointer:** `https://titancapitalforensics.com/.well-known/security.txt`  
**OASIS CSAF 2.0 Trusted Provider:** `https://titancapitalforensics.com/.well-known/csaf/provider-metadata.json`  
**OpenVEX v0.2.0 Baseline:** `https://titancapitalforensics.com/.well-known/openvex/titan-statutory-suite.openvex.json`  
**Security Contact:** `audit@titancapitalforensics.com`  
**OpenPGP Authority Key:** `https://titancapitalforensics.com/.well-known/pgp-key.txt`  
**OpenPGP Authority Fingerprint:** `F38185B9E58B9AA560D9A0AC3DEEC6D7518051E1` (`https://keyoxide.org/F38185B9E58B9AA560D9A0AC3DEEC6D7518051E1`)

---

## 1. Reporting a Vulnerability
We welcome good-faith security research on all public repositories, packages (`titan-statutory-mcp-gate`, `titan-statutory-gate`), and endpoints operated by TITAN Capital Forensics LLC.

- **Preferred Channel (Repositories):** Use GitHub **Private Vulnerability Reporting** (Security Advisories) directly on the affected repository under `https://github.com/titan-capital-forensics`.
- **Direct Email Channel:** Email `audit@titancapitalforensics.com` (optionally encrypted with our published OpenPGP key at `https://titancapitalforensics.com/.well-known/pgp-key.txt`).

Please include:
1. Affected package/repository version or endpoint URL;
2. Clear reproduction steps or proof-of-concept; and
3. Assessment of potential security impact.

---

## 2. Response & Disclosure Timeline
- **Acknowledgement:** Within **2 business days** (guaranteed initial response within **14 calendar days**).
- **Triage & Assessment:** Within **5 business days**.
- **Remediation & Coordinated Disclosure:** Target fix within **30 days** for Critical/High findings and **90 days** maximum coordinated disclosure window.
- **CVE Transparency (ISO/IEC 29147 & CVE Program Alignment):** For any Critical or High severity vulnerability requiring user action or showing active exploitation, TITAN will request a CVE identifier via GitHub Security Advisories (CNA) containing accurate **CWE** and **CPE** metadata.
- **Machine-Readable Advisories & VEX (OASIS CSAF 2.0 & OpenVEX v0.2.0):** Security advisories and vulnerability exploitability statuses are published via our BSI `csaf_checker`-verified **OASIS CSAF 2.0 Trusted Provider** (`https://titancapitalforensics.com/.well-known/csaf/provider-metadata.json`, RFC 8322 ROLIE feed + directory listing + SHA-256/SHA-512 + OpenPGP `.asc` signatures) and our signed **OpenVEX v0.2.0** baseline (`https://titancapitalforensics.com/.well-known/openvex/titan-statutory-suite.openvex.json`).

---

## 3. Safe Harbor (disclose.io Core Terms)
TITAN Capital Forensics LLC authorizes good-faith security research on its public software and endpoints strictly in accordance with this policy. When conducting vulnerability research according to this policy, we consider such research to be:

- **Authorized** in view of any applicable anti-hacking laws, including the Computer Fraud and Abuse Act (CFAA), and we will not initiate or support legal action against you for accidental, good-faith violations of this policy;
- **Authorized** in view of any relevant anti-circumvention laws, including the Digital Millennium Copyright Act (DMCA), and we will not bring a claim against you for circumvention of technology controls;
- **Exempt** from restrictions in our Terms of Service or Acceptable Use Policy that would interfere with conducting security research, and we waive those restrictions on a limited basis for work done under this policy; and
- **Lawful, helpful to the overall security of the Internet, and conducted in good faith.**

If legal action is initiated by a third party against you in connection with activities conducted in good faith under this policy, TITAN Capital Forensics LLC will take steps to make it known that your actions were conducted in compliance with this policy.

To remain within Safe Harbor, researchers must:
- Make a good-faith effort to avoid privacy violations, service disruption, denial-of-service, social engineering, or destruction/alteration of data;
- Report discovered vulnerabilities promptly through the official channels listed in Section 1; and
- Allow reasonable time for remediation (coordinated 90-day disclosure window) before public disclosure.

*Note: This is a coordinated Vulnerability Disclosure Policy (VDP); financial bug bounties and swag are not currently offered.*

---

## 4. Open Source License Compliance Inquiries
Third-party inquiries regarding open source licenses, attribution, or SBOM records under our OpenChain ISO/IEC 5230:2020 program may also be directed to `audit@titancapitalforensics.com` (see [`OPEN_SOURCE_COMPLIANCE_PROGRAM.md`](./OPEN_SOURCE_COMPLIANCE_PROGRAM.md)).

---

## Open Source Security Assurance Program (`ISO/IEC 18974:2023`)
- **Policy & Procedures:** [`OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md`](OPEN_SOURCE_SECURITY_ASSURANCE_PROGRAM.md)
- **Structural Threat Model:** [`compliance/THREAT_MODEL_SUPPLIED_OSS.md`](compliance/THREAT_MODEL_SUPPLIED_OSS.md)
- **Known Vulnerabilities Tracking Log:** [`compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md`](compliance/KNOWN_VULNERABILITIES_TRACKING_LOG.md)
- **35/35 Conformance Record:** [`compliance/ISO-18974-2023-CONFORMANCE-RECORD.md`](compliance/ISO-18974-2023-CONFORMANCE-RECORD.md)

---

## 5. Enterprise Trust Center & Cryptographic Build Verification
- **Enterprise Security & Procurement Trust Center (Tier 1–3 Proofs, Zero-Egress DFD, NDA Procurement Pack):** [`TRUST_CENTER.md`](./TRUST_CENTER.md)
- **Deterministic Builds & SBOMs:** Public releases run dual independent builds (`SOURCE_DATE_EPOCH` + wall-clock skew) verified to zero byte delta via `diffoscope` alongside deterministic CycloneDX 1.5 SBOMs bound to artifact SHA-256 digests.
- **Cryptographic Vector Testing & Formal Verification:** *Not FIPS 140-2/140-3 or NIST CMVP/ACVP lab-validated.* Public verification components are tested offline against vendored RFC 8032, NIST FIPS 180-4 (ACVP-format), and Wycheproof-class negative vectors alongside scoped TLA+ TLC fail-closed model checking.
