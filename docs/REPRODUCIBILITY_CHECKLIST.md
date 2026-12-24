# Reproducibility Checklist

Use this checklist when preparing a fresh checkout, reviewing a change, or regenerating the Sales Performance Dashboard outputs.

## Environment

- [ ] Use a supported Python 3 version.
- [ ] Create and activate a virtual environment.
- [ ] Install dependencies from `requirements.txt`.
- [ ] Keep local credentials and environment-specific settings out of Git.

## Data preparation

- [ ] Confirm the expected input dataset is present in the documented data directory.
- [ ] Preserve an untouched copy of the source data.
- [ ] Run the cleaning and exploratory analysis workflow from the repository root.
- [ ] Check row counts before and after cleaning.
- [ ] Review missing values, duplicate records, and data types.
- [ ] Confirm derived columns follow the definitions in the data dictionary.

## KPI validation

- [ ] Recalculate KPIs from the cleaned data.
- [ ] Compare calculated values with `docs/expected_kpis.json`.
- [ ] Investigate differences instead of silently changing expected values.
- [ ] Confirm SQL and Power BI use the same metric definitions.
- [ ] Check currency, date, and percentage formatting.

## Dashboard review

- [ ] Verify filters update all dependent visuals.
- [ ] Check that category and time-period labels are readable.
- [ ] Confirm empty or filtered datasets do not produce misleading charts.
- [ ] Review totals against the source data.

## Final verification

Run the project's validation script from the repository root:

```bash
python scripts/run_tests.py
```

- [ ] Record the test result and any known limitations.
- [ ] Update documentation when a KPI definition or data assumption changes.
- [ ] Commit only source files and intentional deliverables; exclude caches, virtual environments, and temporary exports.

A reproducible result should be traceable from source data through cleaning, KPI calculation, SQL queries, and dashboard visuals.
