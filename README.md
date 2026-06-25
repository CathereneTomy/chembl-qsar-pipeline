# QSAR Modeling Pipeline Using ChEMBL Bioactivity Data

## Overview

This repository contains Jupyter notebooks for:

1. Extracting and curating bioactivity data from ChEMBL using UniProt identifiers.
2. Identifying suitable assay datasets for QSAR model development.
3. Building fingerprint-based QSAR models using multiple molecular fingerprint representations.
4. Optimizing model performance through Bayesian hyperparameter optimization.
5. Generating predictions for new molecules using the trained models.

---

## Repository Structure

```text
├── chembl_data_extraction.ipynb
├── fp_based_qsar.ipynb
└── README.md
```

---

# 1. ChEMBL Data Extraction

**Notebook:** `chembl_data_extraction.ipynb`

This notebook automates the retrieval and preparation of bioactivity data from the ChEMBL database.

## Features

### Target-Based Data Extraction

* Retrieves bioactivity data for a protein target using its **UniProt ID**.
* Identifies the corresponding **ChEMBL Target ID**.
* Extracts all available bioactivity records associated with the target.
* Displays available bioactivity types such as:

  * IC50
  * Ki
  * EC50
  * Kd
  * Other available assay endpoints
* Reports the number of entries available for each bioactivity type.
* Allows the user to select a bioactivity type of interest.
* Saves the selected dataset as a CSV file for downstream analysis.

---

### Assay Extraction and Selection

To identify the most suitable assay dataset for QSAR modeling:

* Records are grouped according to their **Assay ChEMBL ID**.
* Bioactivity values are converted into their corresponding **log-transformed potency values**:

  * pIC50
  * pKi
  * pEC50
  * etc.
* Assays are ranked based on the number of unique compounds available.
* The top 10 assays are summarized with:

  * Number of molecules
  * Highest potency
  * Lowest potency
  * Average potency

These statistics help identify robust and data-rich assays suitable for QSAR model development.

---

# 2. Fingerprint-Based QSAR Modeling

**Notebook:** `fp_based_qsar.ipynb`

This notebook builds and optimizes Random Forest QSAR models using multiple molecular fingerprint representations.

## Molecular Fingerprints

The following fingerprints are generated:

* ECFP4 (Extended Connectivity Fingerprints)
* MACCS Keys
* Pharmacophore (PH) Fingerprints

---

## Feature Set Combinations

Models are trained using individual and combined fingerprint representations:

### Individual Fingerprints

* ECFP4
* MACCS
* PH

### Combined Fingerprints

* ECFP4 + MACCS
* ECFP4 + PH
* MACCS + PH
* ECFP4 + MACCS + PH

---

## Model Development

For each fingerprint combination:

1. Features are generated and prepared.
2. A Random Forest Regressor is trained.
3. Model performance is evaluated using regression metrics.
4. All fingerprint combinations are ranked according to predictive performance.

---

## Bayesian Hyperparameter Optimization

* The top three performing models are selected.

* Bayesian Optimization (`BayesSearchCV`) is applied to optimize Random Forest hyperparameters.

* Hyperparameters such as:

  * Number of trees
  * Maximum tree depth
  * Feature sampling ratio
  * Minimum leaf size
  * Splitting criterion

  are automatically optimized.

* The best-performing optimized model is saved for future use.

---

## Prediction on New Molecules

The notebook also provides code for:

* Loading the saved model.
* Generating fingerprints for new molecules.
* Predicting biological activity values for external datasets.
* Exporting prediction results for further analysis.

---

# Workflow Summary

```text
UniProt ID
    ↓
ChEMBL Data Extraction
    ↓
Bioactivity Type Selection
    ↓
Assay Ranking & Selection
    ↓
Data Curation
    ↓
Fingerprint Generation
    ↓
Random Forest QSAR Models
    ↓
Model Comparison
    ↓
Bayesian Optimization
    ↓
Best Model Selection
    ↓
Prediction on New Molecules
```

---

# Applications

* QSAR Model Development
* Virtual Screening
* Hit Identification
* Lead Optimization
* Structure–Activity Relationship Analysis
* Bioactivity Prediction
