# Structural & Technical Threat Model — Supplied Open Source Software (`ISO/IEC 18974 § 4.1.5`)

**Organization:** TITAN Capital Forensics LLC (Albuquerque, New Mexico, USA — D-U-N-S® `15-013-4411`)  
**Scope:** `titan-statutory-mcp-gate` (`v1.0.1`, PyPI) and `@titan-capital-forensics/statutory-cli` (`v0.2.1`, npm)  
**Last Reviewed:** `2026-11-30` · **Next Scheduled Review:** `2028-05-30` (or upon architectural change)

---

## 1. Trust Boundaries & Data Classification
- **Zero-Egress / Zero-PII Principle:** Both supplied packages operate strictly on stateless statutory applicability metadata, schema checklists, and public cryptographic signature verification. Neither package collects credentials, uploads sensitive financial/tax workpapers, or embeds third-party telemetry SDKs.
- **Trust Boundary:** Untrusted network responses (JSON-RPC payloads, HTTP streams, Ed25519 signatures) and untrusted CLI arguments cross into local process execution.

---

## 2. Structural & Technical Threat Matrix & Implemented Controls

| Threat ID | Threat Vector | Target Component | Implemented Mitigation | Verification / Regression Test |
| :--- | :--- | :--- | :--- | :--- |
| **`T-01`** | **Memory Exhaustion / Unbounded Response DoS** | HTTP/HTTPS MCP client (`statutory-cli` Node & Python) | Hard streaming response ceiling of **`<= 2 MiB`** enforced incrementally during chunk reads before JSON parsing. | `ci.yml` automated unit & boundary tests (`Node` + `Python` parity). |
| **`T-02`** | **Slowloris / Hung Socket Denial of Service** | Remote MCP transport (`statutory-cli`, `mcp-gate`) | Hard **`10s` wall-clock timeout** via `AbortController` (Node.js) and socket timeout (Python stdlib). | Deterministic exit code `3` verified in `ci.yml`. |
| **`T-03`** | **Cryptographic Seal Forgery / Signature Verification Bypass** | Ed25519 verification (`verify_seal` / CLI) | Strict RFC 8032 `Ed25519` verification (`node:crypto` / Python stdlib) pinned strictly against TITAN's published authority public key; malformed/tampered signatures fail closed with non-zero exit code. | Automated valid-signature & tampered-payload rejection tests in `ci.yml`. |
| **`T-04`** | **Transitive Supply-Chain Dependency Compromise** | npm & PyPI package trees | `@titan-capital-forensics/statutory-cli` maintains **`0` third-party runtime dependencies** (100% pure Node/Python stdlib); `titan-statutory-mcp-gate` maintains minimal pinned dependencies monitored via `dependabot.yml`, `scorecard.yml`, and `api.deps.dev/v3`. | CycloneDX 1.5 SBOMs archived in `compliance/sbom/`; `0` advisories verified `2026-11-30`. |
| **`T-05`** | **CI/CD Build Tampering & Package Impersonation** | Release pipelines (`publish-pypi.yml`, `publish-npm.yml`) | GitHub Actions OIDC Trusted Publishing (zero long-lived API secrets), SHA-pinned GitHub Actions, **PEP 740** PyPI attestation (`Rekor #4145000369`), and **SLSA v1** npm provenance (`Rekor #4145428782`). | Independently verifiable on `https://deps.dev`. |
| **`T-06`** | **Unintended License / Copyright Contamination** | Source & release bundles | Automated **FSFE REUSE 3.3** SPDX header linting in `ci.yml` + OpenChain `ISO/IEC 5230:2020` conformant review prior to release. | Passing `reuse-compliance` job in `ci.yml`. |
