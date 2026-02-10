# Math or Mouse Skills

This repository provides the code for implementing the predictive model built for the [2019 NAEP Data Mining Competition](https://sites.google.com/view/dataminingcompetition2019/home?authuser=0). The goal of the competition is to analyze student test-taking behavior from the Nation's Report Card (NAEP) and predict whether a student is an efficient or inefficient test-taker based on their logged actions.

## Accessing the Data

1. **Sign up for data access** at the [competition dataset page](https://sites.google.com/view/dataminingcompetition2019/dataset?authuser=0).
2. Download all six CSV files:
   - `data_a_train.csv` — Logged actions from Block A for training set students
   - `data_train_label.csv` — Efficiency labels for training set students
   - `data_a_hidden_10.csv` — Hidden set actions (first 10 minutes)
   - `data_a_hidden_20.csv` — Hidden set actions (first 20 minutes)
   - `data_a_hidden_30.csv` — Hidden set actions (full 30 minutes)
   - `hidden_label.csv` — Student IDs for the hidden set
3. Create a folder called **`NAEP 2018 Coding Mining Contest Data`** in the project root directory.
4. Place all six downloaded CSV files into that folder.

Your project directory should look like this:

```
Math-or-Mouse-Skills/
├── NAEP 2018 Coding Mining Contest Data/
│   ├── data_a_train.csv
│   ├── data_train_label.csv
│   ├── data_a_hidden_10.csv
│   ├── data_a_hidden_20.csv
│   ├── data_a_hidden_30.csv
│   └── hidden_label.csv
├── File 1) First PCA results.Rmd
├── File 2) Feature Engineering and Unsupervised Learning.Rmd
├── File 3) Tree-Based Models.Rmd
└── README.md
```

## Analysis Pipeline

Run the R Markdown files **in order** — each file builds on outputs from the previous one:

| File | Description |
|------|-------------|
| **File 1) First PCA results.Rmd** | Loads the raw NAEP data, performs initial exploration, and runs Principal Component Analysis (PCA) using Gaussian Mixture Models (GMM) for clustering. |
| **File 2) Feature Engineering and Unsupervised Learning.Rmd** | Engineers behavioral features from the action logs (timing, response patterns, etc.), applies unsupervised learning techniques, and exports standardized feature sets for modeling. |
| **File 3) Tree-Based Models.Rmd** | Reads the standardized features produced by File 2 and trains tree-based classifiers (decision trees, random forests) to predict student efficiency. |

## Requirements

This project uses R. Install the following packages:

```r
install.packages(c(
  "tidyverse", "lubridate", "ltm", "ggplot2", "corrplot",
  "patchwork", "tidytext", "FactoMineR", "factoextra",
  "gridExtra", "mclust", "ggrepel", "reshape2", "viridis",
  "caret", "vip", "rpart.plot", "randomForest", "gt",
  "pROC", "stringr", "readr"
))
```
