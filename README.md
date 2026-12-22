# BHIV Biotech — TB Drug Discovery Candidate Intelligence

Python pipeline for TB candidate compound registry loading, completeness checks, provenance mapping, v1/v2 scoring, and JSON schema validation.

## Runtime & Dependencies

- **Python:** `>=3.10`
- **Runtime dependencies:** None (Python standard library only).
- **Test / schema-validation dependency:** `jsonschema>=4.23.0` (listed in `requirements.txt` and `pyproject.toml` `[test]` extra).

## Clean Installation

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install ".[test]"
```

Or with `requirements.txt`:

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Running Tests

```powershell
.venv\Scripts\python.exe test_suite.py
```

**Known baseline note (DEF-004):** `TEST-13` currently fails (`complete: 0`) because committed `candidate_records_with_provenance.json` does not include `score.score_inputs`.
