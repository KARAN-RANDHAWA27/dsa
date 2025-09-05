# Beginner Data Science Coursebook (8 Weeks)

Author: Instructor

Last Updated: September 04, 2025

This coursebook is designed for very beginners. Each module includes clear theory, worked examples, weekly coding practice, numerical/statistical problems, visuals, and a mini project using the provided sample datasets in the `ds_course_assets` folder.

## How to Use This Coursebook

- Read the theory and note down definitions and formulas.
- Recreate the visuals by running the plotting code (Matplotlib).
- Attempt practice problems before looking at solutions.
- Complete the mini project each week using the provided CSVs.
- Ask students to submit a short reflection: what worked, what didn’t, what to revise.

# Module 1 — Python Basics for Data Science (Week 1)

## Learning Objectives

- Understand Python syntax: variables, data types, conditionals, loops, functions.
- Use core data structures: lists, tuples, sets, dictionaries.
- Handle files and exceptions safely.

## Theory (Beginner Friendly)

**Variables & Types:** Python is dynamically typed. Common types: `int`, `float`, `str`, `bool`. Use `type(x)` to inspect. **Conditionals:** `if/elif/else` control flow. **Loops:** `for` iterates sequences; `while` repeats while a condition holds. **Functions:** Define reusable blocks with `def`. Return values with `return`. Docstrings `"""..."""` explain purpose.

**Data Structures:** **List** (ordered, mutable), **Tuple** (ordered, immutable), **Set** (unordered, unique elements), **Dict** (key-value map). Choose based on mutability, order, and access patterns.

**File I/O & Exceptions:** Use context manager `with open(...) as f:`. Catch errors with `try/except/else/finally`. Raise with `raise ValueError('msg')`.

## Worked Examples

1) Function to compute factorial (iterative & recursive). 2) Parse a text file and count word frequencies (dictionary). 3) Validate user input with exceptions.

## Weekly Practice — Python Programming

Solve without using external libraries unless specified.

- Write a function that returns the nth Fibonacci number (iterative).
- Given a list of integers, return a new list with only primes.
- Implement a function `flatten(nested_list)` that flattens arbitrarily nested lists.
- Read a file and compute: number of lines, words, and average word length.
- Create a function `unique_count(s)` that returns counts of unique characters (use `dict`).
- Write a function `grade(scores_dict)` that maps name→score to name→letter-grade using thresholds.

## Mini Project — Basic Calculator & Student Grade System

**Part A (Calculator):** Implement a CLI calculator that supports +, −, ×, ÷, power, and memory store/recall, with graceful error handling (divide by zero).

**Part B (Grades):** Read a CSV of student scores (create your own or adapt `students.csv`). Compute: average, median, top N, grade distribution, and export a report to CSV.

# Module 2 — Data Handling with Python (Week 2)

## Learning Objectives

- Manipulate arrays efficiently with NumPy (indexing, slicing, broadcasting).
- Work with Pandas Series/DataFrames (load CSV/Excel, select/filter/group/merge).
- Clean data: handle missing values, duplicates, and outliers.
- Transform data: sorting, renaming, computed columns.

## Theory

**NumPy:** N-dimensional arrays (`ndarray`), vectorized arithmetic, boolean masks, broadcasting for shape alignment. Key: `np.array`, `np.arange`, `reshape`, `axis`, `dtype`.

**Pandas:** Core objects are **Series** (1D) and **DataFrame** (2D table). Use `read_csv`, `info`, `describe`, `loc/iloc`, `groupby`, `agg`, `merge`, `concat`. Missing data via `isna`, `fillna`, `dropna`. Duplicates with `drop_duplicates`.

**Outliers:** Detect via IQR (Q3−Q1) or z-score. Treat by capping, filtering, or robust statistics.

## Worked Examples

1) Using `sales.csv`, compute daily revenue and monthly totals. 2) Merge two small DataFrames and resolve key mismatches. 3) Replace missing values using mean/median and compare impact on summary stats.

## Weekly Practice — NumPy & Pandas

- Create a 5×5 matrix with 1s on the border and 0 inside (without loops).
- Given a Series of temperatures, compute 7-day rolling mean and detect spikes (> mean + 2*std).
- From `sales.csv`, compute revenue by region and product, and the top-3 revenue days.
- Load a CSV with missing values; try `dropna` vs `fillna` and explain the trade-offs.
- Demonstrate broadcasting by adding a 1D array to each row of a 2D array.

## Mini Project — Analyze a Sales Dataset

Use the provided dataset: `sales.csv`. Tasks: 1) Clean missing/duplicate rows. 2) Feature: revenue = units×price. 3) Group by region/product. 4) Plot daily revenue trend. 5) Export a clean CSV and a short insights report.

# Module 3 — Data Visualization (Week 3)

## Learning Objectives

- Create basic plots with Matplotlib (line, bar, scatter, pie).
- Use Seaborn-like aesthetics via Matplotlib settings (or Seaborn if allowed).
- Build interactive charts with Plotly.
- Select the right chart for the data.

## Theory & Best Practices

Always label axes and units; add titles and legends. Prefer simple visuals. Avoid misleading scales. Use consistent colors and annotate insights.

## Worked Examples

1) From `sales.csv`, line plot of daily revenue. 2) Bar chart: revenue by region. 3) Scatter: units vs price colored by product.

## Weekly Practice — Visualization

- Plot histogram of `students.csv` math scores and annotate mean/median.
- Create a boxplot of revenue by region and discuss outliers.
- Build a scatter+trendline plot for `Area` vs `Price` in house prices.
- Use Plotly to create an interactive line chart of COVID cases over time.

## Mini Project — Visualize COVID-19 Data

Use `covid_small.csv` to: 1) Plot cases & deaths over time. 2) Compare countries. 3) Create an interactive Plotly figure. 4) Write 3 takeaways based on visuals.

# Module 4 — Statistics & Probability for DS (Week 4)

## Learning Objectives

- Compute and interpret mean, median, mode, variance, standard deviation.
- Understand probability basics and key distributions (normal, binomial, Poisson).
- Distinguish correlation vs causation and compute correlation coefficients.

## Theory with Key Formulas

**Mean:** \(\bar{x} = \frac{1}{n}\sum x_i\). **Variance (sample):** \(s^2 = \frac{1}{n-1}\sum (x_i-\bar{x})^2\). **Std dev:** \(s=\sqrt{s^2}\). **Covariance:** \(\text{Cov}(X,Y)=\frac{1}{n-1}\sum (x_i-\bar{x})(y_i-\bar{y})\). **Correlation:** \(r = \frac{\text{Cov}(X,Y)}{s_X s_Y}\).

**Binomial:** \(X\sim \text{Bin}(n,p)\), \(P(X=k)=\binom{n}{k} p^k (1-p)^{n-k}\). **Poisson:** \(X\sim \text{Poi}(\lambda)\), \(P(X=k)=e^{-\lambda} \lambda^k/k!\). **Normal:** \(X\sim\mathcal{N}(\mu,\sigma^2)\).

## Worked Numerical Examples (with Solutions)

1) Given math scores, compute mean/median/mode and compare. 2) If \(n=10\) and \(p=0.3\), compute \(P(X\ge 4)\) for Binomial. 3) Compute correlation between hours_studied and math_score in `students.csv`.

## Weekly Practice — Stats

- Derive the z-score for each student's math score and interpret top/bottom 5%.
- Simulate 1000 Poisson(λ=3) samples and compare empirical mean/variance.
- Prove that correlation is scale-invariant (algebraic sketch).

## Mini Project — Analyze Students’ Performance

Use `students.csv`. Tasks: 1) Summary stats by gender. 2) Correlations matrix. 3) Simple regression of math_score ~ hours_studied. 4) Write a 1-page interpretation.

# Module 5 — Machine Learning Introduction (Week 5)

## Learning Objectives

- Understand the ML pipeline: data → train → evaluate → deploy.
- Differentiate supervised, unsupervised, and reinforcement learning.
- Implement Linear & Multiple Regression; Logistic Regression; Decision Tree classification.

## Theory & Statistical Intuition

**Linear Regression:** Model \(y=\beta_0+\beta_1 x+\varepsilon\). Estimate by Ordinary Least Squares minimizing SSE. Closed-form for simple regression: \(\hat{\beta}_1=\frac{\text{Cov}(X,Y)}{\text{Var}(X)}\), \(\hat{\beta}_0=\bar{y}-\hat{\beta}_1\bar{x}\). Assumptions: linearity, independence, homoscedasticity, normal errors.

**Logistic Regression:** For classification with \(y\in\{0,1\}\). Model \(P(y=1|x)=\sigma(\beta_0+\beta^\top x)\), where \(\sigma(z)=1/(1+e^{-z})\). Train by maximizing log-likelihood (equivalently minimizing cross-entropy). Decision boundary where probability=0.5.

**Decision Tree (Gini/Entropy):** Recursively split features to maximize purity gain. Gini: \(1-\sum p_k^2\). Entropy: \(-\sum p_k\log p_k\). Use pre/pruning to reduce overfitting.

## Visuals

- Linear regression fit & residuals: see `linear_regression.png`.
- Sigmoid curve: see `logistic_sigmoid.png`.

## Worked Numerical Problems (with Solutions)

1) Given points (1,2), (2,3), (3,5): compute \(\hat{\beta}_1,\hat{\beta}_0\) by hand. 2) For logistic regression with score \(z=\beta_0+\beta_1 x\) and \(\beta_0=-2,\beta_1=0.5\), compute probability at \(x=6\). 3) Compute Gini and Entropy for a split with class counts [12, 4].

## Weekly Practice — ML Basics

- Train linear regression on `house_prices_small.csv`; report RMSE on a holdout set.
- Train logistic regression on a synthetic dataset; plot precision-recall curve.
- Build a shallow decision tree on `titanic_small.csv` and report accuracy.

## Mini Project — Predict House Prices

Use `house_prices_small.csv`. Steps: 1) Split train/test. 2) EDA. 3) Train Linear/Tree models. 4) Evaluate with MAE/RMSE. 5) Error analysis and feature importance (tree).

# Module 6 — Advanced ML (Week 6)

## Learning Objectives

- Understand Random Forests, SVM, KNN.
- Perform Unsupervised Learning with K-Means and PCA.
- Select and interpret evaluation metrics (accuracy, precision, recall, F1).

## Theory & Intuition

**Random Forest:** Ensemble of decision trees trained on bootstrapped samples and feature subsets; reduces variance and overfitting. **SVM:** Maximize margin between classes with support vectors; kernel trick for non-linear boundaries. **KNN:** Classify based on majority vote among nearest neighbors; sensitive to scaling and k.

**K-Means:** Partition into k clusters by minimizing within-cluster SSE; sensitive to initialization. **PCA:** Orthogonal linear transformation maximizing variance along components; useful for dimensionality reduction.

## Visuals

- K-Means clustering: see `kmeans.png`.
- SVM decision boundary & margins: see `svm_margin.png`.
- PCA variance explained: see `pca_variance.png`.
- Confusion matrix example: see `confusion_matrix.png`.

## Worked Numerical Problems (with Solutions)

1) Given 1D points and k=2, perform two iterations of K-Means by hand. 2) For a binary classifier with TP=50, FP=10, FN=15, TN=25, compute accuracy, precision, recall, and F1. 3) For a covariance matrix, compute eigenvalues (sketch) and proportion of variance per PC.

## Weekly Practice — Advanced ML

- Train RandomForestClassifier on `titanic_small.csv`; tune n_estimators and max_depth.
- Train SVM with standardization; compare linear vs RBF kernels on a synthetic dataset.
- Run PCA on `customers.csv` and plot first two PCs; cluster with KMeans and compare silhouettes.

## Mini Project — Customer Segmentation (K-Means)

Use `customers.csv`. Steps: 1) Scale features. 2) Choose k via elbow/silhouette. 3) Interpret clusters (age, income, spending). 4) Marketing recommendations.

# Module 7 — End-to-End Project (Week 7)

## Learning Objectives

- Build a preprocessing pipeline (clean → split → scale).
- Train ML models with Scikit-Learn and evaluate via cross-validation.
- Perform hyperparameter tuning with GridSearchCV.

## Project — Titanic Survival Prediction

Dataset: `titanic_small.csv` (synthetic). Targets: Survived (0/1). Tasks: 1) EDA and feature engineering (encode Sex/Embarked). 2) Pipeline(StandardScaler + model). 3) Cross-validation (k=5). 4) Hyperparameter tuning (logistic/forest). 5) Final metrics and error analysis.

## Deliverables

- Notebook with clean, reproducible code and comments.
- Model comparison table (baseline vs tuned).
- Confusion matrix and classification report.
- One-page write-up: approach, results, limitations, next steps.

# Module 8 — Final Project + Career Prep (Week 8)

## Capstone — Choose One

- Sentiment Analysis (Twitter-like dataset): text preprocessing, vectorization (TF-IDF), logistic regression/linear SVM, metrics (F1, ROC AUC).
- Sales Forecasting (time-series basics): resampling, decomposition, baseline (naïve), train/test split, MAE/MAPE.
- Loan Default Prediction: class imbalance handling (class weights/SMOTE), tree ensembles, PR curves.

## Career Prep

- Build a portfolio repo with notebooks and READMEs.
- Prepare a concise resume section with 2–3 quantified project bullets.
- Practice common DS interview questions (stats, ML, pandas).
- Contribute to an open dataset analysis or a small Kaggle competition.

## Assessment Rubric (Capstone)

- Data understanding & problem framing (20%)
- Code quality & reproducibility (20%)
- Modeling & evaluation (30%)
- Communication & insights (30%)

# Appendix — Suggested Weekly Assignments & Solutions Outline

## Module 1 (Solutions Outline)

Fibonacci: iterative uses two accumulators; prime filter uses trial division up to sqrt(n); flatten uses recursion.

## Module 4 (Worked Binomial Example)

For n=10, p=0.3: P(X≥4)=1−∑_{k=0}^3 C(10,k) p^k (1−p)^{10−k}. Compute numerically in code.

## Module 5 (Linear Regression by Hand)

Compute means x̄,ȳ, then slope = Cov/Var, intercept = ȳ − slope·x̄. Check with sklearn.

## Datasets Provided

- sales.csv
- students.csv
- covid_small.csv
- titanic_small.csv
- customers.csv
- house_prices_small.csv

## Figures Provided

- linear_regression.png
- logistic_sigmoid.png
- kmeans.png
- svm_margin.png
- pca_variance.png
- confusion_matrix.png

