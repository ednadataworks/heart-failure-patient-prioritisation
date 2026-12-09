# heart-failure-patient-prioritisation

Jamovi · Logistic Regression · Healthcare Analytics · Clinical Prioritisation

An exploratory research and analytics project investigating how routine clinical measurements can help identify high-risk heart failure patients and prioritise follow-up when hospital capacity is limited.

## Project Overview

This pilot research project examines clinical predictors of mortality in heart failure patients and explores how hospitals with constrained follow-up capacity can rank patients by risk. The quantitative analysis uses a binomial logistic regression in Jamovi on the UCI Heart Failure Clinical Records dataset, complemented by structured interview analysis and literature review.

The analysis includes:
- Exploring patient characteristics and clinical measurements across 299 heart failure records
- Excluding follow-up duration (`time`) to prevent data leakage when predicting mortality risk upstream
- Estimating a binomial logistic regression in Jamovi to identify statistically significant predictors ($p < 0.05$)
- Structuring qualitative insights from clinical role interviews around capacity constraints, triage criteria, and tool adoption
- Formulating practical recommendations aligned with UN Sustainable Development Goals (SDG 3, SDG 8, SDG 9, and SDG 10)

## Data

The quantitative analysis uses the **Heart Failure Clinical Records** dataset from the UCI Machine Learning Repository (299 heart failure patients, 13 variables, 96 recorded deaths during follow-up / 32%).

Key clinical variables examined include:
- `age`
- `ejection_fraction`
- `serum_creatinine`
- `serum_sodium`
- `anaemia`, `diabetes`, `high_blood_pressure`, `smoking`, `sex`, `platelets`, `creatinine_phosphokinase`
- Outcome: `DEATH_EVENT` (follow-up duration `time` excluded from the predictive model to avoid outcome leakage)

## Key Insights & Methodology

- **Significant predictors:** `age`, `ejection_fraction`, and `serum_creatinine` stand out as key routine indicators associated with mortality risk in the final model ($p < 0.05$).
- **Risk-based prioritisation:** Ranking patients by risk rather than relying solely on available appointment slots helps target high-risk individuals earlier (e.g., anticipating 62.5% of deaths / 60 of 96 when prioritising the top 30% highest-risk patients).
- **Operational & clinical adoption:** Clinicians emphasize automatic calculation within existing workflows, clear explanations rather than a "black box," and keeping final clinical judgment with the physician.
- **Limitations:** Small single-center sample (299 patients, 2015), `DEATH_EVENT` covering the full follow-up window rather than an exact 90-day horizon, in-sample evaluation, simulated interviews, and missing real-world factors such as medication adherence and social support.

## Project Output

The repository includes:
- `heart_failure_follow_up_presentation.pptx`: Slide deck presenting the research question, literature context, Jamovi regression results, interview themes, recommendations, and limitations
- `heart_failure_follow_up_jamovi.omv`: Jamovi file containing descriptive statistics and binomial logistic regression analyses
- `heart_failure_clinical_records.csv` *(optional)*: Source dataset from the UCI Machine Learning Repository
- `heart_failure_research_notes.docx` *(optional)*: Research notes, interview guide, and preparatory documentation

## Tools & Skills

Jamovi · Binomial Logistic Regression · Literature Review · Qualitative Coding · Healthcare Operations · Data Storytelling

## Project Context

Academic pilot research project completed as part of Research Methods within my MSc in Artificial Intelligence & Business Analytics at TBS Education (Group 1).
```[cite: 1, 2, 3]

Si vous le souhaitez, dites-moi si vous voulez ajuster une section (par exemple les chiffres exacts du modèle Jamovi final ou la liste des fichiers inclus) et je mettrai le texte à jour.
