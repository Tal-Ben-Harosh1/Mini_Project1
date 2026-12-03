# Mini-Project #1: From Data Generation to Scientific Analysis

**Course:** Neuroscience Data Analysis with Python  
**Due Date:** 03 December 2026  

## Repository Structure

```text
Mini_Project1/
├── README.md
├── requirements.txt
├── laptop-price-dataset.csv
├── Q1_neural_spikes.ipynb
├── Q2_laptop_analysis.ipynb
├── AI_USAGE.md
└── figures/
```

## Overview

- **Q1 (`Q1_neural_spikes.ipynb`):** Modeling and analyzing neural spike patterns (Regular, Irregular, and Bursting neurons) using biologically grounded inter-spike interval (ISI) models with a 2 ms physiological refractory period, 6 validation checks, and 30-realization stability analysis.
- **Q2 (`Q2_laptop_analysis.ipynb`):** Exploratory data analysis of `laptop-price-dataset.csv` — full pandas data audit, text normalization & duplicate-spec averaging, OS standardization & `Storage type` extraction, 4 analytical investigations (RAM vs. Price, legacy `Windows 7`/`Mac OS X`, student-buyer preference model & U-shaped Weight–Price curve, and non-obvious price categories + brand markup residuals), outlier sensitivity analysis, and a concise market report.
- **AI Documentation (`AI_USAGE.md`):** Log of AI assistance, verification steps, and modeling/analytical decisions made during the project.

## Running the Notebooks

Install dependencies in a clean Python environment:

```bash
pip install -r requirements.txt
```

Then launch Jupyter and run each notebook from top to bottom:

```bash
jupyter notebook
```
