<p align="center">
  <img src="https://raw.githubusercontent.com/Cadence-Continuity-Inc/.github/main/assets/cci-banner.png" alt="Cadence Continuity Incorporated - Continuity requires proof, not promise." width="760" />
</p>

## Open Verification & Continuity Tooling

**Cadence Continuity Inc.** builds offline, zero-dependency, synthetic verification suites for persistent AI agent identity, authority boundaries, citation provenance, and behavioral regression testing.

### Public Repositories (100% Synthetic, Zero External Dependencies)

| Repository | License | Focus |
| --- | --- | --- |
| [`cadence-aaif-verify`](https://github.com/Cadence-Continuity-Inc/cadence-aaif-verify) | BSD-3-Clause | Offline synthetic verification fixtures (`C1` to `C13d`) and dual-field tamper controls for AAIF `wg-identity-trust` operational viewpoint scenarios, including multi-hop delegation, originator-authority liveness, early revocation, and User/SE/Operations change separation |
| [`atlas-retrieval-bench`](https://github.com/Cadence-Continuity-Inc/atlas-retrieval-bench) | MIT | Synthetic Python 3.10+ benchmarks for sentence-to-paragraph retrieval, order-invariant citation provenance (with fail-closed split-brain conflict quarantine), and bounded `int8`/`int4` document-vector rescoring |
| [`continuity-regression-eval`](https://github.com/Cadence-Continuity-Inc/continuity-regression-eval) | MIT | Synthetic Python 3.10+ evaluation harness for paired model-migration behavioral regressions, insufficient-evidence abstention, and restart-boundary permission gating with canonical SHA-256 receipts |
| [`cadence-recovery-bench`](https://github.com/Cadence-Continuity-Inc/cadence-recovery-bench) | MIT | Synthetic Python 3.10+ reference decision tables and 21 worked crash/restart recovery fixtures (`R01` to `R21`, 53 cases) across a 6-rung recovery ladder with pluggable adapter hooks |

### Principles

- **Open the door, protect the house:** Public verification harnesses and synthetic fixtures remain strictly separated from private histories, credentials, and proprietary runtime systems.
- **Fail closed on ambiguity:** Conflicting provenance, expired originator authority, unknown policy checks, and unverified restarts refuse execution rather than guessing.
- **Reproducible receipts:** Every published suite runs offline with standard Python 3.10+ and produces deterministic canonical JSON digests.

Website: [cadence-continuity.com](https://cadence-continuity.com)
