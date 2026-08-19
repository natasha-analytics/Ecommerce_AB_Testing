# E-Commerce A/B Testing & Conversion Analysis

## Project Overview

This project analyzes an e-commerce A/B testing experiment to determine
whether a treatment experience improves user conversion compared with
a control experience.

## Business Problem

An e-commerce company wants to determine whether a new user experience
should replace the existing experience.

## Objectives

- Analyze and clean the experimental dataset
- Compare Control and Treatment groups
- Calculate conversion rates
- Perform statistical A/B testing
- Analyze user segments
- Evaluate purchase/revenue impact
- Provide a business recommendation

## Dataset

Source: Kaggle

The dataset contains user-level experimental and behavioral information.

## Analysis

### Data Cleaning

- Missing-value analysis
- Duplicate detection
- Data-type validation
- Outlier investigation

### Exploratory Data Analysis

- Conversion analysis
- Device analysis
- Demographic analysis
- Engagement analysis
- Revenue analysis
- Time-based trends

### A/B Testing

A Chi-Square test was used to evaluate whether the difference in
conversion between Control and Treatment was statistically significant.

Significance level:

α = 0.05

## Key Findings

The Treatment group achieved a **17.95% conversion rate** compared with **11.87%** for Control, resulting in a **51.2% relative uplift** (+6.08 percentage points). The Chi-Square test confirmed the difference was statistically significant (**χ² = 2141.11, p < 0.001**).

## Business Recommendation

**Recommend the Treatment variant** based on its significantly higher conversion performance. Monitor post-rollout performance and evaluate revenue, retention, AOV, and profit before full-scale implementation.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook
- Git & GitHub

## Project Structure

Ecommerce_AB_Testing/
│
├── data/
├── notebook/
├── visuals/
├── README.md
└── requirements.txt
