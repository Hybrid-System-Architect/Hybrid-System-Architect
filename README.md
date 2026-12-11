# HYB Systems — Public Reference Implementations, Audit Harnesses & Receipt Verifiers

Independent systems architecture focused on zero-dependency deterministic verification, post-quantum cryptographic conformance, software supply-chain envelopes, exact rational arithmetic, and adversarial AI/agent assurance.

- **Wire-Level Field Audit (Dec 2026):** [The Lattice Held. The Bytes Didn't.](https://dev.to/hybridsystemarchitect/the-lattice-held-the-bytes-didnt-2d4i) — auditing 2,950 artifacts across 25 implementers in the IETF Hackathon PQC snapshot (187 RFC/X.690-violating files across 12 implementers).
- **Commercial Licensing, White-Label OEM & IP Inquiries:** `hybridarchitect@proton.me` · **X:** [@hybridboundary](https://x.com/hybridboundary)

---

## 1. Executable Standard-Library Reference Implementations & Conformance Tools (Apache-2.0)

| Repository | Public Implementation & Fixture Scope | Documented Differential Checks |
| :--- | :--- | :--- |
| **[`pqc2027-stdlib-conform`](https://github.com/Hybrid-System-Architect/pqc2027-stdlib-conform)** | Pure CPython stdlib PQC reference & conformance CLI covering DER/ASN.1, ML-KEM & ML-DSA operations, X.509 certificates, and CMS envelopes (FIPS 203/204, RFC 9881, RFC 9935, RFC 9936, RFC 10073) + `77` newly generated fixtures (`78` manifest cases) | `1,009 / 1,009` external checks (Wycheproof, NIST ACVP `sigVer`, RFC 10073, OpenSSL 4.1.1) + `78 / 78` self-tests |
| **[`supplychain-envelope-stdlib`](https://github.com/Hybrid-System-Architect/supplychain-envelope-stdlib)** | Pure CPython stdlib reference & CLI for C2SP signed-note checkpoints, RFC 9162 Merkle proof generation/verification, CBOR, `COSE_Sign1`, DSSE, and RFC 8785 JCS + `61` newly generated fixtures (`74` manifest cases) | `350 / 350` differential checks vs. `pyca/OpenSSL` + `74 / 74` self-tests |

---

## 2. Public Evidence Harnesses & Read-Only Receipt Verifiers (MIT / ISC with Publication Scope)

| Repository | Public Scope |
| :--- | :--- |
| **[`hyb-float64-finance-proofs`](https://github.com/Hybrid-System-Architect/hyb-float64-finance-proofs)** | Standalone exact-rational vs. IEEE-754 `binary64` certificate verifier (`8` newly authored public math obligations + historical solver/Z3 reference summaries) |
| **[`hyb-security-blindspots`](https://github.com/Hybrid-System-Architect/hyb-security-blindspots)** | `53` standalone synthetic Python defect/control witness files for unenforced security decisions + aggregate pre-v1.2.1 historical telemetry (`historical_reference.json`) |
| **[`hyb-pqc-interop-vectors`](https://github.com/Hybrid-System-Architect/hyb-pqc-interop-vectors)** | RFC-derived public PQC encoding & environment conformance witnesses (`seed` / `expandedKey` / `both`) + historical interoperability summaries |
| **[`hyb-sloss-public-verifier`](https://github.com/Hybrid-System-Architect/hyb-sloss-public-verifier)** | Verifier for signed `HYB-Sloss` scorecards, portable seals, and selective Merkle multiproofs (includes standalone `fixed-synthetic-contract/echo` scorecard evidence) |
| **[`hyb-sloss-guard-public-verifier`](https://github.com/Hybrid-System-Architect/hyb-sloss-guard-public-verifier)** | Verifier for signed `hyb-sloss-guard-receipt/1` runtime receipts with synthetic test-signing helpers |

---

## 3. Public / Private Commercial Asset Boundary

- **Public Open-Source Layer:** Grants apply strictly to the published code, newly generated synthetic fixtures, and evidence artifacts inside each repository under its respective `Apache-2.0`, `MIT`, or `ISC` license.
- **Separate Commercial Portfolio (Off-GitHub):** The full commercial `HYB Systems` `13`-engine enterprise portfolio and the separately maintained `HYB-Metra v1.2.1` RLVR/evaluation corpus (`22,716` deduplicated vectors, including `3,032` sealed strict-blind holdouts; distinct from the earlier aggregate pre-v1.2.1 telemetry counters in `hyb-security-blindspots`) are maintained privately off-GitHub and licensed or transferred directly via `hybridarchitect@proton.me`.
