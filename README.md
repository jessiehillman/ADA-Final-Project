# ADA Final Project: Association Between School-Night Sleep Duration and Poor Mental Health Among U.S. High School Students

## Project Description

This project examines the association between school-night sleep duration and poor current mental health among U.S. high school students aged 14–18 using data from the 2023 Youth Risk Behavior Surveillance System (YRBSS). School-night sleep duration is categorized as obtaining at least eight hours of sleep versus obtaining fewer than eight hours. Poor current mental health is defined as reporting that mental health was not good most of the time or always during the past 30 days.

The analysis has two primary objectives:

1. Determine whether obtaining at least eight hours of sleep on an average school night is associated with poor current mental health among U.S. high school students aged 14–18.
2. Determine whether the association between sleep duration and poor current mental health remains after adjusting for sex, grade level, and race/ethnicity.

This observational, cross-sectional plans for the complex survey design of the YRBSS, including sampling weights, strata, and primary sampling units (PSUs). Complete case analysis is used to exclude participants with missing or invalid responses for the variables in the analysis

## Files Included

| **File** | **Description** |
|---|---|
| `ADA FInal Project README.Rmd` | R Markdown file containing data cleaning, variable recoding, descriptive statistics, statistical analysis, tables, and figures |
| `ADA README Final.md` | Markdown version of the final project analysis |
| `yrbs2023.sav` | Original 2023 national YRBS dataset in SPSS format |
| `YRBSS Final Analysis` | Figures and graphs generated from the analysis |
| `README.md` | Project description, data source, analytical methods, and reproducibility instructions |

## Data Source

2023 National Youth Risk Behavior Survey (YRBS), conducted by the Centers for Disease Control and Prevention (CDC).

https://www.cdc.gov/yrbs/data/index.html

"The YRBS is a nationally representative, school-based survey that collects information on health-related behaviors and experiences among U.S. high school students in grades 9–12. The survey uses a complex sampling design to produce nationally representative estimates." (Center for Disease Control and Prevention, 2024).

The original dataset is publicly available and is included in this repository in SPSS (`.sav`) format. It can be downloaded and opened in SPSS or imported into R using the `haven` package.

## Study Population

The study population consists of respondents to the 2023 national YRBS who meet the following inclusion criteria:

- Between 14 and 18 years of age.
- Enrolled in grades 9–12.
- Valid responses for school-night sleep duration and current mental health.
- Valid responses for sex, grade level, and race/ethnicity.
- Valid survey design information required for weighted analyses.

Participants with missing or invalid responses for the variables used were excluded from the analysis.

## Variable Definitions

| **Variable** | **Role** | **Definition** |
|---|---|---|
| School-night sleep duration | Independent variable | Fewer than 8 hours versus 8 or more hours of sleep on an average school night |
| Poor current mental health | Dependent variable | Mental health was not good most of the time or always during the past 30 days |
| Sex | Covariate | Self-reported sex |
| Grade level | Covariate | 9th, 10th, 11th, or 12th grade |
| Race/ethnicity | Covariate | Race and ethnicity categories based on YRBS survey documentation |
| Age | Inclusion criterion and descriptive variable | Respondents aged 14–18 years |
| Survey weight | Survey design variable | Accounts for sampling probabilities and survey nonresponse |
| Stratum | Survey design variable | Accounts for stratification in the sampling design |
| PSU | Survey design variable | Accounts for clustering in the sampling design |

Responses of never, rarely, or sometimes to the current mental health question are categorized as not meeting the criteria for poor current mental health.

## What the Code Does

### 1. Load Packages and Import Data

- Loads the R packages required for data management, statistical analysis, survey-weighted analysis, and visualization.
- Imports the original 2023 national YRBS dataset into R.
- Examines variable names, labels, coding, and missing values.

### 2. Data Cleaning and Variable Recoding

- Selects the variables relevant to the research objectives.
- Restricts the study population to students aged 14–18.
- Recodes school-night sleep duration into two categories:
  - Insufficient sleep: fewer than eight hours.
  - Sufficient sleep: eight or more hours.
- Recodes current mental health into a binary outcome:
  - Poor current mental health.
  - Does not meet the criteria for poor current mental health.
- Recodes demographic characteristics into categorical variables.
- Identifies missing and invalid responses.
- Applies inclusion and exclusion criteria to establish the final analytic sample.

### 3. Complex Survey Design

- Establishes the survey design using the YRBS sampling weights, strata, and primary sampling units.
- Accounts for the complex sampling design when estimating population characteristics and associations.
- Produces survey-weighted estimates representative of the valid U.S. high school student population.

### 4. Descriptive Statistics

- Summarizes the demographic characteristics of the analytic sample.
- Reports frequencies and survey-weighted percentages for age, sex, grade level, race/ethnicity, sleep duration, and current mental health.
- Examines the distribution of participant characteristics.
- Generates descriptive tables and figures.

### 5. Bivariate Analysis

- Examines the association between school-night sleep duration and poor current mental health.
- Compares the weighted prevalence of poor current mental health among students with sufficient and insufficient sleep.
- Uses survey-adjusted statistical testing to assess the association between categorical variables.

### 6. Binary Logistic Regression

Survey-weighted binary logistic regression models are used to address the two primary research objectives.

- **Model 1 (Unadjusted):** Examines the association between school-night sleep duration and poor current mental health without adjusting for demographic characteristics.
- **Model 2 (Adjusted):** Examines the association between school-night sleep duration and poor current mental health after adjusting for sex, grade level, and race/ethnicity.

Regression results are reported using odds ratios (ORs), 95% confidence intervals (CIs), and p-values.

### 7. Model Assumptions and Diagnostics

- Assesses multicollinearity among independent variables.
- Examines sample sizes across predictor and outcome categories.
- Accounts for clustering and the lack of independence associated with the complex survey design.
- Evaluates missingness and reports the final analytic sample size.
- Considers potential limitations when interpreting the regression results.

### 8. Tables and Figures

The analysis generates tables and figures to summarize the study population and statistical findings, including:

- Descriptive characteristics of the analytic sample.
- Distribution of school-night sleep duration.
- Prevalence of poor current mental health.
- Weighted prevalence of poor current mental health by sleep duration.
- Unadjusted and adjusted logistic regression results.
- Visualizations of odds ratios and 95% confidence intervals.

## How to Run

1. . Open the R Markdown analysis file in RStudio.
2. Install any required R packages that are not already installed.
3. Download the original 2023 national YRBS dataset from this repository or the CDC website.
4. Ensure the dataset is saved in the appropriate project folder and that the file path in the R code matches its location.
5. Run the R Markdown code chunks sequentially, beginning with package loading and data import.
6. Knit the R Markdown file to generate the complete analysis report, including statistical results and figures.

## Reproducibility

All data cleaning, variable recoding, descriptive statistics, statistical tests, regression models, and visualizations are conducted using RStudio.

The original dataset remains unchanged. All modifications to the data are performed through documented R code. GitHub is used for version control, documentation to share.

The original dataset and analysis code are included to allow others to reproduce the findings.

## Limitations

The cross-sectional study design does not establish causality or the temporal relationship between school-night sleep duration and poor current mental health. Additionally, sleep duration and mental health are self-reported and may be subject to recall or reporting bias.

Complete case analysis may introduce selection bias if participants with missing responses differ systematically from those included in the analysis. Confounding may also be present due to factors not included in the regression models.

# Citations

Centers for Disease Control and Prevention. (2024). 2023 Youth Risk Behavior Survey data [Data set]. U.S. Department of Health and Human Services. https://www.cdc.gov/yrbs/data/index.html

## Author

Jessie Hillman   
Advanced Data Analysis (ADA) Final Project  
Fall 2026
