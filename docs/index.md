# Exploring Public Health Data: NHANES and CDC

**Author:** Wendi Yang

**Course:** BST260, Harvard T.H. Chan School of Public Health, Fall 2026

## Project Overview

This project uses reproducible statistical analysis and visualization to
investigate two public health datasets.

## Analysis 1: BMI and Systolic Blood Pressure

This analysis examines the association between BMI and systolic blood
pressure among adults aged 20 and older using NHANES data.

### Key Findings

- The analytical sample contains 6,919 observations.
- A five-unit increase in BMI is associated with a 1.62 mmHg increase in
  systolic blood pressure before adjustment.
- After adjusting for age and sex, the estimated association decreases
  to 1.37 mmHg.
- R-squared increases from 0.016 to 0.199 after adjustment.

![Annual reported waterborne outbreaks,
1971–2023](reference/figures/annual-waterborne-outbreaks.png)[View the
full NHANES
analysis](https://WendiYang7.github.io/finalproject/articles/nhanes.md)

## Analysis 2: Waterborne Disease Outbreaks

This analysis examines temporal, geographic, and exposure-related
patterns in CDC waterborne outbreak surveillance data.

### Key Findings

- 3,106 distinct waterborne records were identified from 1971 to 2023.
- A total of 654,593 illnesses were documented.
- The median reported outbreak size was nine illnesses.
- Drinking water and treated recreational water were the most frequently
  reported individual exposure categories.
- The highest annual outbreak count occurred in 2018, with 163 reported
  outbreaks.

[View the full waterborne
analysis](https://WendiYang7.github.io/finalproject/articles/waterborne.md)
\## Data Sources

- [NHANES dataset from the NHANES R
  package](https://cran.r-project.org/package=NHANES)
- [CDC National Outbreak Reporting System
  data](https://data.cdc.gov/d/5xkq-dg7x)

## Limitations

The NHANES analysis uses educationally resampled, cross-sectional data
without complex survey weighting. Results describe associations rather
than causal relationships.

The CDC analysis is subject to underreporting, missing illness counts,
and changes in surveillance practices. Reported counts do not represent
population-adjusted incidence rates.

## Reproducibility

Both analyses include reproducible R code, visualizations, statistical
summaries, and interpretations.

[Original project
proposal](https://WendiYang7.github.io/finalproject/articles/proposal.md)

## AI Assistance

ChatGPT assisted with project planning, R code development,
troubleshooting, interpretation, and documentation. Numerical results
were obtained by executing R code on the datasets.
