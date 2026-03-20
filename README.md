# Experimental Design Analysis

A thorough analysis project that aims to demonstrate a variety of facets of experimental design through the analysis of real experimental datasets in R.

## Overview

This project showcases mastery of core concepts in experimental design and statistical analysis. Each section uses real datasets to illustrate best practices in designing experiments, analysing results, and communicating findings clearly.

## Topics Covered

### 1. Comparing Two Treatments
- **t-test**: Parametric comparison of means between two independent or paired groups.
- **Randomization Test**: Non-parametric permutation-based approach for comparing two treatments when distributional assumptions may not hold.

### 2. Power and Sample Size Calculations
- Determining the minimum sample size required to detect a meaningful effect at a specified significance level and power.
- Exploring the relationship between effect size, sample size, significance level (α), and statistical power (1 − β).

### 3. Comparing More Than Two Treatments
- **One-Way ANOVA**: Testing for differences in means across three or more treatment groups.
- **Randomized Block Designs (RBD)**: Controlling for a known source of variability by grouping experimental units into blocks before assigning treatments.
- **Latin Square Designs**: Simultaneously controlling for two sources of nuisance variation (rows and columns) while estimating treatment effects.

### 4. Factorial Designs at Two Levels (2ᵏ)
- Full and fractional 2ᵏ factorial designs for studying the main effects and interactions of *k* two-level factors.
- Analysis of main effects, two-factor interactions, and higher-order interactions.
- Normal probability plots and half-normal plots for effect screening.

### 5. Clear and Concise Reporting of Findings
- Structured presentation of hypotheses, assumptions, test statistics, p-values, and confidence intervals.
- Visualisations (boxplots, interaction plots, residual diagnostics) to support conclusions.
- Plain-language summaries of statistical results for a general audience.

## Repository Structure

```
experimental_design_analysis/
├── README.md          # Project overview (this file)
└── ...                # R scripts and datasets to be added
```

## Getting Started

### Prerequisites
- **R** (≥ 4.0.0)
- Recommended packages: `tidyverse`, `agricolae`, `FrF2`, `pwr`, `emmeans`

### Running the Analyses
Open the relevant R script for each topic and source it, or work through the code interactively in RStudio.

## License

This project is licensed under the terms found in the [LICENSE](LICENSE) file.