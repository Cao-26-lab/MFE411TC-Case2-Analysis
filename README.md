MFE411TC Coursework 2 – Case 2: Production Cut Analysis

1. Project Overview

This project analyses the Production Cut dataset to investigate the relationship between manufacturing process parameters and production quality outcomes.

The project applies data analysis and machine learning techniques to identify influential process variables and evaluate their predictive performance.

2. Research Objectives

* Explore and assess the quality of the production dataset.
* Build a Logistic Regression baseline model.
* Develop a Random Forest classification model.
* Evaluate model performance using appropriate classification metrics.
* Identify influential process variables using feature importance and permutation importance.
* Conduct an ablation study to investigate the contribution of selected grinding-disc usage variables.
* Evaluate model robustness using stratified cross-validation.

3. Repository Contents

File	Description
MFE411TC_Case2_CW2_Submission.ipynb	Python notebook containing data analysis, model development, evaluation and interpretation
README.md	Project overview and execution instructions

4. Dataset

The analysis uses the Production Cut dataset (Cut.csv).

The raw dataset is not included in this public repository because of the coursework data governance and confidentiality requirements.

Place the authorised Cut.csv file in the same directory as the notebook before execution.

5. Requirements

The project uses Python and the following main libraries:

* pandas
* numpy
* matplotlib
* scikit-learn

Install the required libraries using:

pip install pandas numpy matplotlib scikit-learn

6. How to Run

1. Clone or download this repository.
2. Obtain the authorised Cut.csv dataset through the permitted course materials.
3. Place Cut.csv in the same directory as the notebook.
4. Open MFE411TC_Case2_CW2_Submission.ipynb using Jupyter Notebook or JupyterLab.
5. Run the notebook cells sequentially from top to bottom.

7. Methods

The notebook includes:

* Data loading and quality assessment
* Exploratory data analysis
* Group-based train-test splitting
* Logistic Regression
* Random Forest classification
* Classification performance evaluation
* Feature importance analysis
* Permutation importance
* Ablation study
* Stratified K-fold cross-validation

8. Reproducibility

The notebook contains the implementation and evaluation workflow. Random seeds are specified in the modelling and validation procedures where applicable.

Results should be verified by running the notebook with the authorised dataset and the specified Python libraries.

9. Data Governance

The dataset is used only for the MFE411TC coursework. Restricted raw data, confidential scenario documents and identifiable records must not be uploaded to this public repository.

10. Academic Integrity

This repository supports an individual coursework submission. All analytical decisions, interpretations and conclusions should be critically checked by the author. Any permitted generative AI assistance should be declared according to the university and module requirements.

Final Submission

The final coursework notebook is:

MFE411TC_Case2_CW2_Submission.ipynb

This notebook contains the complete analysis and model evaluation.
