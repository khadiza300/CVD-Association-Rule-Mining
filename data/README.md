# Dataset

## Data Source

National Health and Nutrition Examination Survey (NHANES), 2017–2018.

The datasets are publicly available through the National Center for Health Statistics (NCHS), Centers for Disease Control and Prevention (CDC).

Official website:
https://wwwn.cdc.gov/nchs/nhanes/

## Required Dataset Files

| Filename | Description |
|---|---|
| ALQ_J.xpt | Alcohol Use |
| BMX_J.xpt | Body Measurements |
| BPX_J.xpt | Blood Pressure |
| CDQ_J.xpt | Cardiovascular Health |
| DEMO_J.xpt | Demographics |
| DIQ_J.xpt | Diabetes |
| DUQ_J.xpt | Drug Use |
| MCQ_J.xpt | Medical Conditions |
| SLQ_J.xpt | Sleep Disorders |
| TRIGLY_J.xpt | Triglycerides |
| TCHOL_J.xpt | Total Cholesterol |
| OCQ_J.xpt | Occupation |

## Dataset Setup

1. Visit the official NHANES website.
2. Select the 2017–2018 survey cycle.
3. Download the 12 required XPT files listed above.
4. Create a directory named `data/raw/` in the repository.
5. Place all downloaded XPT files in `data/raw/`.
6. Open `notebooks/cardiovascular_health_analysis.ipynb`.

## Data Preparation

- Data integration
- Data cleaning
- Missing data assessment
- Feature transformation
- Exploratory data analysis
- Transactional encoding for Apriori association rule mining

## Data Availability

Raw and processed datasets are not included in this repository. Researchers can obtain the original datasets directly from the official NHANES website.

## Ethical Considerations

This study uses publicly available, de-identified survey data for academic research.

## Limitations

The analysis is undergoing further refinement, particularly regarding structural missingness, survey sampling weights, cohort selection, class imbalance, visualization accuracy, and statistical validation.

The current notebook represents a preliminary research implementation and has not been independently validated.
