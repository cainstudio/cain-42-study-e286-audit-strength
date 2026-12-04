# e286-audit-strength-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000241 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T14:58:55Z |
| Merkle root | `9135a07774742a99063637cdfd115991901a900cd707fe7b032f093a7725bfe3` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **AUDIT_STRENGTH_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e286-audit-strength-2026-11-25/`.

## Contents

- `E286_ACCEPTANCE_REGISTRY.json`
- `E286_ANALYSIS_CORRECTION.json`
- `E286_EXTERNAL_REVIEW_STATUS.json`
- `E286_FINAL_REPORT.md`
- `E286_LIMITATIONS.md`
- `E286_MANIFEST.json`
- `E286_NEXT_PLAN.md`
- `E286_OMEGA_SEAL.json`
- `E286_PREREGISTRATION.json`
- `E286_PREREGISTRATION_FREEZE.json`
- `E286_PUBLIC_SUMMARY.md`
- `E286_RUN_REPORT.json`
- `E286_SALT_REVEALED.json`
- `E286_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e286_offline.py`
