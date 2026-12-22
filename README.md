# Modeling Poison Survival

A two-factor ANOVA examining whether average survival time differs by poison type (3 levels) and treatment type (4 levels). The design is balanced, with 4 subjects per combination (48 total).

## Data
`poisons.csv` contains:
- `time`: survival time (response)
- `poison`: poison type, 1 to 3 (Factor A)
- `treat`: treatment type, A to D (Factor B)

## Methods
- Summary statistics and exploratory plots (histograms, boxplot, interaction plot)
- Two-factor ANOVA with an interaction term. The interaction was not significant (F = 1.87, p = 0.11), so the additive model was used.
- Main-effect tests for poison and treatment
- Diagnostics: Shapiro-Wilk test for normality, Brown-Forsythe test for equal variance, and outlier detection using studentized residuals
- Box-Cox transformation (Shapiro-Wilk optimization) to satisfy ANOVA assumptions
- Bonferroni simultaneous confidence intervals on marginal means

## Key Results
- The poison-by-treatment interaction is not significant.
- Both poison type and treatment type have significant main effects on survival time.
- Treatments B and D yield higher average survival times than Treatment A.
- Poison 3 has the lowest survival times, and Poisons 1 and 3 each differ significantly from the other poison types.
- The original residuals violate normality and constant variance. The Box-Cox transformation corrects both without removing the outlier.
