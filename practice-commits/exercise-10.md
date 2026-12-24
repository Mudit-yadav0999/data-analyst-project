# Git Practice Exercise 10: Ignore temporary exports

> AI-generated practice material for a college Git workflow task; examples are tailored to a data analytics project.

## Objective
Add a pattern for temporary CSV exports to .gitignore.

## Suggested commands
```bash
echo *.tmp.csv >> .gitignore; git status
```

## Expected result
Matching temporary exports are ignored.

## Analytics reflection
Record which dataset, cleaning rule, KPI, or visualization would be affected. Do not commit private or sensitive source data.
