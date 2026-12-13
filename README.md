# Time-Ordered File-Level Software Defect Risk Prediction (Apache Tomcat and Maven)

Code for the graduation project and paper *Time-Ordered File-Level Software Defect Risk Prediction Using Static and Process Metrics: Evidence from Apache Tomcat and Maven*, Department of Computer Science, Faculty of Mathematical Sciences and Informatics, University of Khartoum.

The system ranks Java files by the risk that they will be touched by a bug-fix commit in the next 183 days. It is a prioritisation aid for code review and testing. It does not confirm that a file contains a defect.

## What is in this repository

| Path | Purpose |
|---|---|
| `notebooks/GP_Bug_Prediction_Notebook.ipynb` | Full pipeline: data collection, labelling, metrics, training, evaluation, final models, defect-type classifier, Gradio interface, Maven validation |
| `notebooks/GP_Demo_Only.ipynb` | Loads the saved models and starts the web interface. No retraining |
| `results/` | Small result files and figures (see below) |
| `requirements.txt` | Python libraries |

## How to run (Google Colab)

1. Open `GP_Bug_Prediction_Notebook.ipynb` in Google Colab (File, Upload notebook).
2. Choose Runtime, Run all, or run the cells from top to bottom in a fresh runtime. Section 3 (static metrics) takes 10 to 20 minutes. The seed-stability cell (10 seeds) adds roughly as long again as the main model run; set `N_SEEDS = 5` for a faster check. Section 9 (Maven) is optional and takes 15 to 25 minutes.
3. Results and models are saved to `MyDrive/GP/` on Google Drive (the last section of the notebook): the CSV files listed in `results/README.md`, `fig_roc_pr.png`, and `model/*.joblib`.
4. To show the interface without rerunning everything, run `GP_Demo_Only.ipynb`. It needs `defect_static.joblib`, `defect_combined.joblib`, `defect_type.joblib` and `meta.joblib` in `MyDrive/GP/model/`.

The notebook clones Apache Tomcat and Apache Maven from GitHub. Because those projects keep changing, a rerun can give slightly different values from the paper. Ranking measures (AUC-ROC, PR-AUC, top-10% capture) change very little; threshold-based values (precision, recall, F1, confusion matrix) change more.

## Where each paper table comes from

| Paper item | Notebook cell | Saved file |
|---|---|---|
| Table 2 (12 models; stochastic models as mean ± sd over 10 seeds) | Section 5 model loop and the *Seed stability* cell | `final_results.csv`, `seed_table.csv`, `seed_runs.csv` |
| Table 3 (file-level bootstrap intervals) | Section 5 confidence-interval cell | `ci_table.csv` |
| Table 4 (label sensitivity) | same cell | `sensitivity_table.csv` |
| Table 5 (effort-aware measures and baselines) | *Effort-aware evaluation and simple baselines* cell | `effort_baseline_table.csv`, `baseline_comparison.csv` |
| Pairwise algorithm tests, Friedman test, label-window gap check | *Statistical comparison of the algorithms* cell | `algorithm_pairwise.csv`, `algorithm_per_snapshot_auc.csv` |
| Risk bands and calibration | Section 6 | printed output |
| Defect-type classifier | Section 7 | printed output |
| Maven validation | Section 9 | `external_dataset.csv` |

The three evaluation cells that follow the main model run (seeds, effort/baselines, algorithm comparison) must be run in that order, after the confidence-interval cell, because they reuse its variables.

## Method in brief

- **Data:** 28 release snapshots of Tomcat 9.0.x (2018 to 2026), 49,508 file-snapshot records.
- **Label:** a file is positive when a retained bug-fix commit touches it in the next 183 days. Fix commits are found with commit-message rules, so labels are noisy.
- **Features:** 21 static code metrics (Lizard and regex counts) and 10 process metrics (commits, authors, churn, age, previous fixes). Process features use only commits dated on or before the snapshot.
- **Split:** chronological train, validation and test, with two overlapping snapshots excluded.
- **Models:** Logistic Regression, SVM, neural network, Decision Tree, Random Forest and Gradient Boosting, each on the Static and Combined feature sets. The neural network, Random Forest and Gradient Boosting are repeated with ten random seeds.
- **Evaluation:** AUC-ROC, PR-AUC, top-10% capture, effort-aware Recall@20%LOC and Popt, file-level (cluster) bootstrap intervals, simple baselines (LOC only, LOC + past fixes, process metrics only), Holm-adjusted pairwise tests and a Friedman test.
- **External check:** the Tomcat-trained models are applied to Apache Maven without retraining.

## Main results (test set, final run)

| Model | AUC-ROC | PR-AUC | Defects in top 10% of files |
|---|---|---|---|
| Combined Logistic Regression | 0.834 | 0.246 | 49.9% |
| Static Logistic Regression | 0.827 | 0.225 | 46.0% |
| Maven, Combined (9 snapshots, no retraining) | 0.822 | 0.382 | 41.5% |

Lines of code alone gives AUC-ROC 0.812. The stochastic models (neural network, Random Forest, Gradient Boosting) reach 0.822 to 0.825 averaged over ten seeds, and differences among the four best models are not statistically significant. See the paper for all twelve models, intervals, baselines and the sensitivity analysis.

## Known limitations

- Defect labels come from commit messages, not from verified bug reports.
- The defect-type classifier (Functional, Performance, Security) is weak and is shown only as a low-confidence hint.
- Training uses one project (Tomcat), with Maven as the only external check.
- Label windows of consecutive snapshots overlap, so the same fix can label a file in several snapshots.
- A manual label audit was prepared but not completed.

## Using the interface on your own code

Upload a `.java` file or a `.zip` project, or paste a public GitHub URL. A GitHub "Download ZIP" has no `.git` folder, so it uses the Static model only. Paste the repository URL (or zip a clone made with `git clone`) to use the Combined model.

## Citation

If you use this code, please cite the paper. Replace this line with the final reference and, if you create a release with Zenodo, the DOI.

## Licence

MIT. See `LICENSE`. Apache Tomcat and Apache Maven are separate projects under the Apache License 2.0; this repository contains none of their source code.
