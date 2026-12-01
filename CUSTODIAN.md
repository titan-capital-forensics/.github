<!--
SPDX-FileCopyrightText: 2026 TITAN Capital Forensics LLC
SPDX-License-Identifier: Apache-2.0
-->

# Cryptographic Custodian Role (Independent Release Co-Verifier)

## Purpose
A **Cryptographic Custodian** provides independent, third-party verification that published release artifacts match the public Git tag bit-for-bit and pass cryptographic provenance checks — strengthening supply-chain trust without requiring ongoing feature development or repository write permissions.

## Scope & Security Boundaries
- **Time Commitment:** ~15–30 minutes per minor/major release.
- **Permissions Required:** **None.** Custodians hold **zero** merge rights, write permissions, CI secret access, or organization membership privileges.
- **Independence Requirement:** Must be an independent individual using their own verified OpenPGP key (distinct from TITAN Capital Forensics LLC corporate keys).

## Verification Workflow
For any flagship repository (`titan-statutory-mcp-gate`, `titan-statutory-cli`):

1. Clone the repository on a clean local or container environment.
2. Execute the repository's zero-dependency verification script against the target tag:
   ```bash
   ./scripts/verify-release.sh vX.Y.Z --sign YOUR_GPG_KEY_ID
   ```
3. The script deterministically verifies:
   - Git tag resolution and tag signature status;
   - Exact SHA-256 parity between `<TAG>-source.tar.gz` and `SHA256SUMS.txt`;
   - File-by-file content parity between `git archive` of the tag and the extracted release archive;
   - SLSA Build Level 3 `.intoto.jsonl` DSSE provenance subject digest match;
   - Keyless Sigstore Cosign `.sigstore.json` bundle verification against GitHub Actions OIDC identity.
4. Publish the generated `<TAG>-custodian-attestation.txt` and detached `<TAG>-custodian-attestation.txt.asc` signature on the corresponding GitHub Release discussion or via Pull Request.

## How to Volunteer
Open an issue titled `Custodian Nomination: <your-handle>` in the target repository linking your public OpenPGP key fingerprint (e.g., via `keys.openpgp.org` or GitHub verified GPG keys).
