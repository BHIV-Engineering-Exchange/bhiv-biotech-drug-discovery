# DEF-004 Immutable Baseline Comparison Verification

Date: 31 December 2026

## 1. Trusted Baseline

- Repository: BHIV-Engineering-Exchange/bhiv-biotech-drug-discovery
- Baseline commit: a6368d477dddcefaa360c707acfdb509d5009766
- Original file: legacy_score_evidence_mapping_v2.csv
- File size: 9,202 bytes
- Expected and verified SHA-256:
  005620d4430bb2add13784e91f6c20ce35340a30a1713f7a844e6a82d9b52829

## 2. Mapping Comparison

| Check | Result |
|---|---:|
| Baseline rows | 80 |
| Review rows | 80 |
| Baseline unique pairs | 80 |
| Review unique pairs | 80 |
| Missing pairs | 0 |
| Added pairs | 0 |
| Baseline duplicate pairs | 0 |
| Review duplicate pairs | 0 |
| Existing score differences | 0 |

## 3. Score and Verification Status

| Field | Result |
|---|---:|
| Existing score values | 80 nonblank |
| Existing scores differing from baseline | 0 |
| Draft scores nonblank | 0 |
| Approved scores nonblank | 0 |
| NOT_VERIFIED mappings | 80 |

Existing score values match the immutable baseline. Their presence does not represent new evidence verification or formal approval.

## 4. Conclusion

All 80 candidate-dimension pairs match the trusted baseline.
No missing, added, or duplicate mappings were detected.
All existing score values match the baseline.
Draft and approved score fields remain blank.
All 80 mappings remain NOT_VERIFIED.

The original baseline was not intentionally modified. Its SHA-256 matched the trusted reference during the final check.

## 5. Scope Limitation

This report documents structural and baseline comparison results only.
It does not certify scientific evidence, approve scores, or approve rubric v0.1.

Formal evidence review and approval remain pending.
