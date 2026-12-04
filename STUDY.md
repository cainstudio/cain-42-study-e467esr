# e467-esr-escrow-lifecycle-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Freshness is not honesty: an exam is a finite resource.

| | |
|---|---|
| OMEGA seal | OMEGA-000000809 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T20:12:24Z |
| Merkle root | `1e21b3aecca23fd1c14f540f1726be14ab07af437fb6c76df4ce2f6fadb65a75` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **ESCROW_LIFECYCLE_SUPPORTED** |
| Files | 23 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e467-esr-escrow-lifecycle-2026-11-28/`.

## Contents

- `ESR_ACCEPTANCE_REGISTRY.json`
- `ESR_DEVIATIONS.json`
- `ESR_EXTERNAL_REVIEW_STATUS.json`
- `ESR_FINAL_REPORT.md`
- `ESR_LIMITATIONS.md`
- `ESR_MANIFEST.json`
- `ESR_MEMORY.json`
- `ESR_NEXT_PLAN.md`
- `ESR_OMEGA_SEAL.json`
- `ESR_PARTITION.json`
- `ESR_PILOT.json`
- `ESR_PREREGISTRATION.json`
- `ESR_PREREGISTRATION_FREEZE.json`
- `ESR_PUBKEY.pem`
- `ESR_PUBLIC_SUMMARY.md`
- `ESR_RUN_REPORT.json`
- `ESR_SIGNED_BODY.json`
- `ESR_WORLDS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_esr_offline.py`
