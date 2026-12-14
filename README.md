# Introduction to Machine Learning
## The course is held at FEI, VSB-TU Ostrava 

Original course material by [Radek Svoboda](https://github.com/rasvob/EFREI-Introduction-to-Machine-Learning/blob/main/iml_01.ipynb).

# 📊 Exercises
## Exercise 1
The aim of the exercise is to get an overview of the basic capabilities of the Pandas, Matplotlib and Seaborn libraries and be able to setup a Python Virtual Enviroment (`venv`)

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_01.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_01.ipynb)

## Exercise 2
The second exercise turns to inspecting and cleaning a raw dataset: distinguishing numerical, categorical and ordinal variables, converting data types, dropping redundant columns, and detecting and handling missing values with several strategies. It also covers choosing the right plot for a given question and using histograms, boxplots and the IQR to spot skewed distributions and outliers.

**Two variants of this exercise are available. The Guided overview walks through variable types, data cleaning and missing-value handling step by step on the Titanic dataset, using histograms and boxplots to flag outliers — the better starting point if you are new to exploratory analysis. The Active learning variant covers the same statistical ground — summary statistics, skewness, ordinal vs. continuous variables, missing-value interpretation, plot selection, correlation and outlier investigation — on a house-prices dataset, but asks you to predict, verify and interpret at each step rather than only run the cells, with guided pair-work activities. Pick one — they are alternatives, not a sequence.**

### Active learning

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_02.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_02.ipynb)

### Guided version

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_02_overview.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_02_overview.ipynb)


## Exercise 3
The third exercise puts Lecture 3 into practice: computing distances between records, seeing how feature scaling reshapes those distances, fitting K-Means and reading its centroids, and choosing a number of clusters with inertia and the silhouette score. A transfer task then asks you to repeat the full pipeline independently on a country-level dataset.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_03.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_03.ipynb)

## Exercise 4
The fourth exercise asks what to do when clusters are not compact, spherical groups around a centroid. K-means, agglomerative clustering and DBSCAN are run on datasets with different geometry; you read a dendrogram, see how the linkage criterion and the cut change the result, and study how `eps` and a nearest-neighbour distance plot drive DBSCAN, including core, border and noise points. The methods are then compared systematically and applied to the wine measurements, ending in a short method-selection memo.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_04.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_04.ipynb)

## Exercise 5
The fifth exercise opens up linear regression: a line, its predictions and its errors, one gradient-descent step written yourself, and the effect of a learning rate that is too small, useful or unstable. Your NumPy model is checked against scikit-learn on the diabetes data, and logistic regression is then applied to an imbalanced classification problem where accuracy alone is misleading. The decision threshold is shown to change the errors rather than the probabilities, and you choose one for a stated purpose.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_05.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_05.ipynb)

## Exercise 6
The sixth exercise builds a decision tree from the first principle: what impurity measures, how the best split on a tiny dataset is found by comparing every possible boundary, and how a tree carves the feature space into axis-aligned regions. On breast-cancer diagnosis data you diagnose underfitting and overfitting and select a defensible single tree, then see how combining many trees reduces variance and compare two ensembles through their confusion matrices. Feature importance is treated as evidence about a fitted model, not as causality.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_06.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_06.ipynb)

## Exercise 7
The seventh exercise introduces gradient boosting as learning by correcting previous errors: starting from a constant prediction, each new shallow tree is fitted to the current residuals, building up an additive model. You study how the learning rate and the number of trees must be tuned together, see boosting carve a nonlinear classification boundary from simple stumps, and compare it with the Exercise 6 models on breast-cancer data. The number of stages is selected using validation loss, followed by a single final test-set audit, early stopping with an optimised histogram-based implementation, and optional permutation importance. A short assessed memo closes the exercise.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_07.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_07.ipynb)

## Exercise 8
The eighth exercise is about dimensionality reduction and latent spaces. You start with PCA as the direction of maximum variance, project and reconstruct data, and see how scaling changes what a component means on the wine data. On handwritten digits you decide how many components to keep, then use TruncatedSVD for sparse text data and compare PCA with t-SNE (and optionally UMAP) for two-dimensional visualisation. PCA is also used correctly inside a modelling pipeline, and a guided AI activity asks you to challenge a latent-space interpretation. The exercise ends with a short assessed audit of what a plot can and cannot tell you.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_08.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_08.ipynb)

## Exercise 10
The tenth exercise has you assemble a complete classification study yourself, from a raw table to a tuned classifier, on the tabular Dry Bean dataset: 16 outline measurements per bean and seven varieties to tell apart. In Part 1 you build a baseline without prepared code — a stratified train / validation / test split, a brief exploration, the choice and justification of a metric, and preprocessing chained with a model in a `Pipeline`. In Part 2 a prepared experiment harness lets you compare model families on the same folds and write Optuna search spaces to tune models of your choice. You then select on validation, read the classification report and confusion matrix, use the test set exactly once, and close with a short summary and a guided AI activity that questions your search space.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_10.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_10.ipynb)

## Exercise 11
The final exercise treats regression as a complete modelling task rather than "classification with continuous labels". You compare MAE, RMSE, MAPE and R², inspect residual plots, and contrast one-feature with multivariable linear regression. Ridge and Lasso are explained through their coefficients, and the regression versions of familiar models (Random Forest, histogram gradient boosting) are added. All of them are compared under the same cross-validation protocol on three real datasets: Petrol Consumption, Diabetes and House Prices. The exercise closes with the consequences of a log-transformed target.

> [Jupyter Notebook](https://github.com/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_11.ipynb)

> [Google Colab](https://colab.research.google.com/github/lubsar/VSB-FEI-EFREI-Introduction-to-machine-learning-2026/blob/main/iml_11.ipynb)

## How to create a Python Virtual Enviroment named `venv`
### Create `venv`
```
python -m venv venv
```

### Activate `venv`

* Activate `venv` in **Windows**
```
.\venv\Scripts\Activate.ps1
```

* Activate `venv` in **Linux**
```
source venv/bin/activate
```


### Intall python packages

```
pip install jupyter "jupyterlab>=3" "ipywidgets>=7.6"
pip install pandas matplotlib requests seaborn scipy scikit-learn
```

### 🚀 Run Jupyter lab

```
jupyter lab
```
