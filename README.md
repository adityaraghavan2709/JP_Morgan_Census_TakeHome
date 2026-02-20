# Income Prediction and Customer Segmentation Analysis

This repository contains a comprehensive end-to-end data science pipeline focused on predicting high-income earners and segmenting customer populations using the US Census Bureau dataset (1994–1995). The project explores advanced feature engineering, imbalanced classification strategies, and unsupervised clustering to drive marketing insights.

## Project Overview

The objective was twofold:

1. **Classification:** Build a robust model to identify individuals earning >$50k annually (a highly imbalanced 92/8 split).
2. **Segmentation:** Uncover distinct consumer personas using unsupervised learning to assist in targeted retail marketing.

## Key Technical Methodologies

### 1. Data Engineering & Preprocessing

* **Weight of Evidence (WoE) Encoding:** Implemented for high-cardinality categorical features (e.g., occupation, industry) to map them to statistical risk without increasing dimensionality.
* **Log-Binary Transformations:** Handled extreme skewness in financial variables (capital gains, dividends) by combining binary presence flags with log-scaled magnitudes.
* **Feature Pruning:** Utilized a consensus-based approach (Mutual Information, Chi-Squared, ANOVA, and Extra Trees) to remove 12 low-signal features, including migration codes and temporal variables.

### 2. Imbalanced Classification (Iteration 1 & 2)

* **The Big Three Boosters:** Evaluated **XGBoost, LightGBM, and CatBoost** with cost-sensitive weighting.
* **Ensemble Stacking:** Developed a Champion Stacking Ensemble using a Logistic Regression meta-learner to blend the mathematical biases of base boosters.
* **Resampling:** Applied **SMOTE-Tomek** to synthesize minority samples and remove borderline overlaps, achieving a peak **Precision of 0.65**.
* **Optimization:** Utilized **Optuna** for Bayesian hyperparameter tuning and custom Precision-Recall thresholding to move beyond the default 0.50 cutoff.

### 3. Customer Segmentation (K-Means)

* **Dimensionality Reduction:** Used **PCA (3 components)** to explain ~74% of variance while enabling visual cluster validation.
* **Clustering:** Settled on **k=4** based on Silhouette Analysis (0.4468) and business interpretability.
* **Personas:** Identified a High-Value Established segment (Cluster 3) with a **36% income probability**—over 5x the likelihood of the mainstream labor force.

## Final Results summary

| Metric | Champion Stacking Ensemble | Tuned XGBoost |
| --- | --- | --- |
| **F1-Score** | **0.6294** | 0.6288 |
| **Precision** | 0.59 | 0.62 |
| **Recall** | **0.65** | 0.61 |
| **Optimal Threshold** | 0.4039 | 0.8300 |

## Repository Structure

* `Classification Models.ipynb`: Iterative testing of boosting, bagging, and linear models.
* `Segmentation Model.ipynb`: PCA and K-Means pipeline for customer persona generation.
* `WOE Encoding.ipynb`: Specialized encoding experiments for high-cardinality features.
* `Consensus Scores.xlsx`: Quantitative feature ranking results.
* `JP Morgan Take Home Assessment Applied AI.pdf`: Formal summary of findings and strategic recommendations.

## Performance Reflection

The project identified a persistent **F1-Score plateau at ~0.63**. This suggests that while algorithmic optimization is exhausted, future gains require deeper domain expertise to resolve ambiguities in categorical features (such as "Not in Universe" entries) or the integration of household-level data to link youth demographics to primary earners.

## AI Disclosure

Large Language Models (LLMs) were utilized strictly for contextual research, code prototyping efficiency, and editorial refinement. **All analytical insights, strategic conclusions, and persona definitions are original work and the result of human-centric data analysis.**
