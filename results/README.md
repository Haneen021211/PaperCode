# Results folder

| File | Content |
|---|---|
| `final_results.csv` | 12 models, seed-42 runs: accuracy, precision, recall, F1, AUC-ROC, PR-AUC, top-10% capture, confusion matrix |
| `ci_table.csv` | File-level bootstrap intervals, Static vs Combined |
| `sensitivity_table.csv` | Label-quality sensitivity (Logistic Regression) |
| `seed_runs.csv`, `seed_table.csv` | Ten-seed results for the neural network, Random Forest and Gradient Boosting |
| `effort_baseline_table.csv` | AUC-ROC, PR-AUC, top-10%, Recall@20%LOC and Popt for models and baselines |
| `baseline_comparison.csv` | Combined Logistic Regression versus baselines (bootstrap) |
| `algorithm_pairwise.csv` | Holm-adjusted pairwise AUC-ROC comparisons |
| `algorithm_per_snapshot_auc.csv` | AUC-ROC per test snapshot (input to the Friedman test) |

