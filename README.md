# Beyond Single Risk Factors: Apriori-Based Pattern Mining of Cardiovascular Disease in U.S. Adults

**Authors:** Khadiza Tul Kobra and Md Sharuf Hossain

**Affiliations:** Illinois Institute of Technology and Loyola University Chicago

**Research Status:** Manuscript in Preparation

## Research Overview

This research investigates the co-occurrence of demographic, clinical, and lifestyle factors associated with cardiovascular disease (CVD) using the National Health and Nutrition Examination Survey (NHANES) 2017–2018 dataset.

The study applies frequent pattern mining and association rule mining to discover interpretable relationships between cardiovascular conditions and associated risk factors.

## Research Objectives

- Investigate combinations of cardiovascular risk factors.
- Explore relationships between clinical and lifestyle attributes.
- Apply the Apriori algorithm to discover frequent itemsets.
- Evaluate association rules using support, confidence, and lift.
- Investigate the impact of missing data and class imbalance on association rule discovery.

## Dataset

The study uses publicly available NHANES 2017–2018 data provided by the Centers for Disease Control and Prevention (CDC).

The selected variables include:

- Demographic characteristics
- Body Mass Index (BMI)
- Blood pressure
- Cholesterol
- Diabetes
- Alcohol consumption
- Marijuana use
- Sleep patterns
- Cardiovascular disease diagnoses

Official dataset: [NHANES](https://wwwn.cdc.gov/nchs/nhanes/)

## Methodology

1. Data collection and integration
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Feature transformation and discretization
5. Apriori-based frequent pattern mining
6. Association rule generation
7. Evaluation using support, confidence, and lift
8. Interpretation and analysis of limitations

## Repository Structure

```text
CVD-Association-Rule-Mining/
├── data/              # Dataset documentation
├── notebooks/         # Research notebooks
├── src/               # Source code
├── figures/           # Research visualizations
├── results/           # Experimental results
├── manuscript/        # Manuscript information
├── requirements.txt   # Python dependencies
├── CITATION.cff       # Citation information
├── .gitignore
└── README.md
```

## Research Status

This research is currently in progress. The manuscript, preprocessing pipeline, statistical validation, and experimental results are undergoing further refinement.

The findings are preliminary and have not undergone formal peer review.

## Ethics Statement

This research uses publicly available, de-identified NHANES data. The findings are intended for academic research and should not be interpreted as clinical recommendations.

## Authors

- Khadiza Tul Kobra — Illinois Institute of Technology
- Md Sharuf Hossain — Loyola University Chicago

## Acknowledgments

The authors acknowledge the Centers for Disease Control and Prevention (CDC) and the National Center for Health Statistics (NCHS) for providing the NHANES dataset.

## Installation

### Prerequisites

- Python 3
- Git
- Jupyter Notebook

### Environment Setup

Create a Python virtual environment:

    python3 -m venv .venv

Activate the virtual environment on Linux or WSL:

    source .venv/bin/activate

Install the required Python dependencies:

    pip install -r requirements.txt

## Running the Notebook

1. Download the required NHANES 2017–2018 datasets.
2. Follow the dataset preparation instructions in [data/README.md](data/README.md).
3. Place the required XPT files in `data/raw/`.
4. Launch Jupyter Notebook:

       jupyter notebook

5. Open `notebooks/cardiovascular_health_analysis.ipynb`.
6. Execute the notebook cells sequentially.

## Research Implementation

The notebook includes:

- Integration of 12 NHANES dataset files
- Data preprocessing and feature transformation
- Exploratory data analysis
- Transactional data encoding
- Apriori frequent itemset mining
- Association rule generation
- Support, confidence, and lift evaluation
- Research visualization

## Current Limitations

The current notebook represents a preliminary exploratory implementation.

Ongoing research improvements include:

- Adult cohort selection and validation
- Structural missingness and survey skip-pattern handling
- Missing data treatment
- Class imbalance assessment
- NHANES survey sampling weights
- Visualization accuracy
- Statistical significance testing
- Reproducibility and robustness evaluation

The current implementation has not been fully validated or tested end-to-end following the repository setup changes.

## Manuscript Availability

The manuscript is currently in preparation and is not included in this repository. Further information is available in [manuscript/README.md](manuscript/README.md).

## Citation

Citation information is provided in [CITATION.cff](CITATION.cff).
