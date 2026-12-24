# Git workflow practice

This guide records the recommended contribution workflow for the sales analytics project.

1. Update local `main` from `origin` before starting work.
2. Create a focused feature branch for one task.
3. Make a small, reviewable change to code or documentation.
4. Run the relevant data-quality checks and inspect `git diff`.
5. Stage only intended files and write a descriptive commit message.
6. Push the feature branch and open a pull request against `main`.
7. Review the changed files, address feedback, and verify checks.
8. Merge only after the pull request is approved and mergeable.
9. Pull the updated `main` and remove the merged feature branch.

For this analytics project, validate dataset paths, KPI definitions, and reproducibility instructions whenever related files change.
