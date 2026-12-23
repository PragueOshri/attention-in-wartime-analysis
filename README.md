# Attention in Wartime: Data Analysis

Data analysis for my master's thesis in neuroscience at Bar-Ilan University. It explores how war-related events and mental state affect attention performance.

## Data

149 participants answered an online questionnaire, and 136 were included in the attention-task analysis.

**Online questionnaire**
- Demographics
- War experiences
- DASS: depression, anxiety and stress
- PCL: PTSD symptoms
- Brief COPE: problem-focused, emotion-focused and avoidant coping
- ASRS: ADHD self-report scale

**Computerized attention task (ANT, attention network task)**
- Reaction time and accuracy
- Phasic alertness and executive control

## Notebooks

| Notebook | What it does |
|---|---|
| `dataset.ipynb` | Cleans and merges the raw data, and computes questionnaire and task scores |
| `Univariate.ipynb` | Distribution of each measure |
| `Bivariate.ipynb` | Correlations and group comparisons between pairs of measures, corrected for multiple comparisons |
| `Multivariate.ipynb` | Factor analysis to reduce the number of measures |

A hierarchical regression was run in separate statistical software and is not included in the code.

## Privacy

This repository contains code and group-level results only. Raw data, participant codes and individual records are not published, so the notebooks cannot be run without the private files.

## Example figures

![War experience distributions](figures/war_experience.png)

![Mental health distributions](figures/mental_health.png)

## Tools

Python: pandas, NumPy, SciPy, Matplotlib, Seaborn, factor_analyzer
