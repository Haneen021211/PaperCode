# PaperCode
# Time-Ordered File-Level Software Defect Risk Prediction Using Static and Process Metrics: Evidence from Apache Tomcat and Maven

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
2. Choose Runtime, Run all, or run the cells from top to bottom in a fresh runtime. Section 3 (static metrics) takes 10 to 20 minutes. Section 9 (Maven) is optional and takes 15 to 25 minutes.
3. Results and models are saved to `MyDrive/GP/` on Google Drive: `final_results.csv`, `ci_table.csv`, `sensitivity_table.csv`, `fig_roc_pr.png`, and `model/*.joblib`.
4. To show the interface without rerunning everything, run `GP_Demo_Only.ipynb`. It needs `defect_static.joblib`, `defect_combined.joblib`, `defect_type.joblib` and `meta.joblib` in `MyDrive/GP/model/`.

The notebook clones Apache Tomcat and Apache Maven from GitHub. Because those projects keep changing, a rerun can give slightly different values from the paper. Ranking measures (AUC-ROC, PR-AUC, top-10% capture) change very little; threshold-based values (precision, recall, F1, confusion matrix) change more.

## Method in brief

- **Data:** 28 release snapshots of Tomcat 9.0.x (2018 to 2026), 49,508 file-snapshot records.
- **Label:** a file is positive when a retained bug-fix commit touches it in the next 183 days. Fix commits are found with commit-message rules, so labels are noisy.
- **Features:** 21 static code metrics (Lizard and regex counts) and 10 process metrics (commits, authors, churn, age, previous fixes). Process features use only commits dated on or before the snapshot.
- **Split:** chronological train, validation and test, with two overlapping snapshots excluded.
- **Models:** Logistic Regression, SVM, neural network, Decision Tree, Random Forest and Gradient Boosting, each on the Static and Combined feature sets.
- **External check:** the Tomcat-trained models are applied to Apache Maven without retraining.

## Main results (test set, final run)

| Model | AUC-ROC | PR-AUC | Defects in top 10% of files |
|---|---|---|---|
| Combined Logistic Regression | 0.834 | 0.246 | 49.9% |
| Static Logistic Regression | 0.827 | 0.225 | 46.0% |
| Maven, Combined (9 snapshots, no retraining) | 0.822 | 0.382 | 41.5% |

Lines of code alone gives AUC-ROC 0.812. See the paper for all twelve models, confidence intervals and the sensitivity analysis.

## Known limitations

- Defect labels come from commit messages, not from verified bug reports.
- The defect-type classifier (Functional, Performance, Security) is weak and is shown only as a low-confidence hint.
- Training uses one project (Tomcat), with Maven as the only external check.
- A manual label audit was prepared but not completed.

## Using the interface on your own code

Upload a `.java` file or a `.zip` project, or paste a public GitHub URL. A GitHub "Download ZIP" has no `.git` folder, so it uses the Static model only. Paste the repository URL (or zip a clone made with `git clone`) to use the Combined model.

## Citation

If you use this code, please cite the paper. Replace this line with the final reference and, if you create a release with Zenodo, the DOI.

## Licence

MIT. See `LICENSE`. Apache Tomcat and Apache Maven are separate projects under the Apache License 2.0; this repository contains none of their source code.
