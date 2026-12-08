# Youth Risk for Substance Abuse & Family Dynamics: A Study in Chile

Capstone project, IDC 6940 Capstone in Data Science
**Author:** Andres Davila · **Instructor:** Dr. Ananda M. Mondal · **Mentor:** Dr. Zoran Bursac

## Overview

This study asks which individual, family, school and attitudinal factors identify Chilean students (ages 13–18) most likely to belong to a **high-risk substance use class**, and how well those factors explain change over time.

**Research questions**
1. What is the relationship between parental attitudes and youth behavior?
2. Do prevention programs show improvement in reducing consumption rates?
3. How do family dynamics relate to risk?

## Data

[SENDA](https://www.senda.gob.cl/) *Estudio Nacional de Drogas en Población Escolar* (ENPE): 12 biennial survey waves, 2001–2023, filtered to ages 13–18.

## Process

![Three-phase research workflow](<plots/Method Approach.png>)

1. **Exploration:** review of survey questions, summary statistics and EDA.
2. **Risk definition:** latent class analysis (LCA) on lifetime and past-30-day use of tobacco, alcohol and marijuana, giving low, moderate and high-risk classes.
3. **Modeling:** LASSO, Random Forest and XGBoost with survey weights, cross-validation tuning and out-of-time evaluation.

**Tools:** R / RStudio

## Results

### Lifetime substance use
Alcohol remains the most commonly tried substance, tobacco declines steadily, and marijuana rises from 2011 to 2015 before falling.

![Lifetime substance use, 2001–2023](<plots/Substance Use General.png>)

### High-risk class over time
The weighted share peaks in 2015 and falls to about 10% in 2023. It is higher among students aged 16–18 and those who see little or no risk in marijuana.

![High-risk share by year](<plots/High Risk Share General.png>)
![High-risk share by age, risk perception and sex](<plots/High Risk Share by Group.png>)

### Model performance
XGBoost scored highest (ROC AUC 0.818) and LASSO lowest (about 0.78).

![ROC curves, out-of-time test](<plots/ROC Scores.png>)
![Observed vs. predicted calibration](<plots/Observed vs. Predicted Scores Models.png>)

### Top predictors (relative importance)

| Rank | LASSO | Random Forest | XGBoost |
|---|---|---|---|
| 1 | Perceived risk of marijuana (57.8%) | Perceived risk of marijuana (32.8%) | Perceived risk of marijuana (52.8%) |
| 2 | Age (19.7%) | Mother's reaction to marijuana (9.7%) | Mother's reaction to marijuana (11.5%) |
| 3 | Drugs in school (8.7%) | Age (9.6%) | Age (9.5%) |
| 4 | Mother's reaction to marijuana (7.0%) | Father's reaction to marijuana (8.6%) | Father's reaction to marijuana (5.8%) |
| 5 | Drugs near school (3.9%) | Father's reaction to alcohol (6.6%) | Drugs in school (5.0%) |

### Interaction: risk perception × mother's reaction
High-risk share by survey response code. The highest cell is 62%, at the lowest risk-perception code.

![High-risk share by perceived risk and maternal reaction](<plots/Share by Reaction.png>)

## Key Takeaways

- Perceived risk of marijuana is the strongest predictor in all three models.
- Parental reactions to marijuana and age are also important.
- The models reproduced the decline through 2021 but did not follow it in 2023, suggesting the relationship between factors and use changed.
- These are **predictive associations, not causal effects**.

## Limitations

- Social protests (2011, 2019) and the COVID-19 pandemic affected data collection.
- Not all questions were asked consistently across waves.
- Survey weights were unavailable for 2005, 2009 and 2017.
- Responses are self-reported.

## Future Work

- Evaluate Chile's drug prevention programs.
- Compare with similar school surveys in Colombia and Uruguay.
