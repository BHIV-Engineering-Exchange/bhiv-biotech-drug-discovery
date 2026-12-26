# DEF-004 Legacy Score Injection — Verification Report

## 1. Verification Details

- **Project:** BHIV Biotech Drug Discovery
- **Issue:** DEF-004 — Legacy Score Injection
- **Verification date:** 26 December 2026
- **Repository:** BHIV Biotech Drug Discovery
- **Baseline branch:** `main`
- **Baseline commit:** `a6368d477dddcefaa360c707acfdb509d5009766`
- **Verification environment:** Python 3.10.8
- **Verification scope:** Local repository inspection and automated testing

## 2. Changes Made

Three implementation files were modified, and this verification report was added.

### 2.1 `candidate_provenance.py`

- Renamed historical score mapping to `LEGACY_HISTORICAL_SCORES`.
- Retained historical values for audit and reference purposes only.
- Removed automatic injection of historical scores into candidate records during provenance mapping.
- Preserved independently supplied score inputs.
- Removed `score` from provenance `derived_fields`.
- Updated the transformation description to clarify that provenance mapping does not generate scoring inputs.

### 2.2 `schema/candidate_record.schema.json`

- Updated the score-field description.
- Clarified that optional score inputs must be independently supported.
- Explicitly stated that historical legacy values must not be used to generate operational scoring inputs.
- Preserved the optional nature of the score field.

### 2.3 `test_suite.py`

- Added TEST-20: `test_20_provenance_does_not_inject_legacy_scores()`.
- Verified that provenance generation does not automatically inject historical scores into real candidate records.
- Verified that generated records do not contain automatically created score inputs.
- Verified that independently supplied score inputs are preserved.
- Verified that `score` is not included in provenance `derived_fields`.

## 3. Verification Results

The following checks were completed locally.

| Verification | Result |
|---|---|
| Automated test suite | PASS — 20/20 |
| Schema JSON parsing | PASS |
| Score field remains optional | PASS |
| Provenance record generation | PASS — 10 records |
| Automatic legacy score injection | PASS — 0 records injected |
| Generated records containing provenance | PASS — 10 records |
| Original candidate JSON files unchanged | PASS |
| Git whitespace validation | PASS |

### Test outcome

- Total automated tests: 20
- Passed: 20
- Failed: 0

TEST-20 specifically verifies that historical score values are not automatically inserted into candidate records during provenance generation.

## 4. GitHub Actions Verification

The repository CI workflow uses Python 3.12.

GitHub Actions validation for Pull Request #4 completed successfully.

- Workflow job: `python-tests`
- Result: **PASSED**
- All displayed workflow steps completed successfully.

### CI warning

GitHub Actions reported one non-blocking warning:

- `actions/checkout@v4` targets Node.js 20.
- `actions/setup-python@v5` targets Node.js 20.
- GitHub is deprecating Node.js 20 and forcing these actions to run on Node.js 24.

This warning did not cause the Python test workflow to fail. It is recorded as a separate CI-maintenance consideration.

## 5. DEF-004 Status and Limitations

**DEF-004 remains DEFERRED.**

This remediation addresses automatic legacy score injection during provenance mapping. It does not establish:

- Approval of the 0 to 5 scoring rubric.
- Verification of the 80 candidate-dimension evidence mappings.
- Scientific validation of candidate scores.
- Production BIQOS integration.
- Independent validation of all historical scoring values.

Real candidate scoring must remain incomplete until the required evidence and approval conditions are satisfied.

Historical manually assigned scores must not be treated as independently verified operational scoring inputs.

## 6. Repository and Pull Request Status

- Remediation commit: `42a7462`
- Feature branch: `fix/def004-prevent-legacy-score-injection`
- Pull Request: #4
- Pull Request status: Open
- Merge status: Not merged into `main`

The remediation and verification report have been committed and pushed to the feature branch.

## 7. Conclusion

The local remediation passed all 20 automated tests and the additional provenance integrity checks.

GitHub Actions validation also passed through the `python-tests` job. One non-blocking Node.js deprecation warning was reported.

The changes prevent historical legacy scores from being automatically inserted as operational scoring inputs during provenance mapping.

DEF-004 remains deferred pending completion of the required evidence mapping, scoring rubric approval, and outstanding review conditions.

The implementation is submitted for further review and approval. Production BIQOS integration and scientific validation are not claimed by this verification.