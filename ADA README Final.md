# 2023 National YRBS: Sleep Duration and Poor Current Mental Health

## Research question
Among U.S. high school students represented in the 2023 national Youth Risk Behavior Survey, is obtaining at least 8 hours of sleep on an average school night associated with poor current mental health?

## Analysis plan
- Exposure: at least 8 hours of sleep (Q85: 8, 9, or 10+ hours) versus fewer than 8 hours.
- Outcome: poor current mental health (Q84: most of the time or always) versus not poor (never, rarely, or sometimes).
- Covariates: sex (Q2), grade (Q3), and race/ethnicity (RACEETH).
- Descriptive analysis: unweighted counts and survey-weighted percentages.
- Bivariate analysis: Rao-Scott adjusted chi-square test.
- Regression: survey-weighted binary logistic regression with unadjusted and adjusted models.
- Survey design: WEIGHT, STRATUM, and PSU.

## Important age limitation
The CDC 2023 national YRBS age question (Q1) has a response category "18 years or older." The public-use file does not separate respondents who are exactly 18 from those who are 19 or older. Therefore, an exact 14–18-only analytic sample cannot be constructed from Q1. The supplied script includes Q1 categories for ages 14, 15, 16, 17, and "18 or older." In the paper, accurately describe this as ages 14 and older within the available Q1 categories, and disclose the limitation. Do not claim that all included participants are exactly age 14–18.

## Data file setup
Place the supplied SPSS file here and rename it:

`data/raw/yrbs2023.sav`

The analysis script expects these CDC variables:
- `Q1`: age
- `Q2`: sex
- `Q3`: grade
- `Q84`: current mental health
- `Q85`: sleep duration
- `RACEETH`: race/ethnicity
- `WEIGHT`: survey weight
- `STRATUM`: sampling stratum
- `PSU`: primary sampling unit

The script uses the original question variables Q84 and Q85 to create the binary outcome and exposure. The CDC's derived variables QN84 and QN85 can be used as a cross-check.

## Run the analysis
1. Install R and RStudio.
2. Open this project folder in RStudio.
3. Place `yrbs2023.sav` in `data/raw/`.
4. Open `R/01_analysis.R`.
5. Run the full script.
6. Review:
   - `outputs/tables/sample_flow.csv`
   - `outputs/tables/table1_weighted_descriptives.csv`
   - `outputs/tables/survey_adjusted_chisquare.csv`
   - `outputs/tables/logistic_regression_ORs.csv`
   - `outputs/tables/vif_diagnostics.csv`
   - `outputs/figures/`

## Interpreting the models
The outcome is poor current mental health (yes=1). The sleep reference group is fewer than 8 hours. Thus, the odds ratio for `8+ hours` compares the odds of poor current mental health among students reporting at least 8 hours of sleep with the odds among students reporting fewer than 8 hours.

- OR < 1: lower odds of poor mental health in the 8+ hour group.
- OR > 1: higher odds of poor mental health in the 8+ hour group.
- OR = 1: no difference in odds.
- Use the 95% confidence interval and p-value when assessing statistical evidence.
- This is cross-sectional observational analysis; do not describe associations as causal effects.


## CDC documentation
2023 YRBS Data User's Guide:
https://www.cdc.gov/yrbs/media/pdf/2023/2023_National_YRBS_Data_Users_Guide508.pdf

CDC national YRBSS data and documentation:
https://www.cdc.gov/yrbs/data/national-yrbs-datasets-documentation.html
