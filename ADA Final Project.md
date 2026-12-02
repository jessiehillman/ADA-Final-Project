---
title: "ADA Final Project"
author: "Jessie Hillman"
date: "2026-12-01"
output:
  github_document:
    toc: true
    html_preview: true
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```

## R Markdown

This is an R Markdown document. Markdown is a simple formatting syntax for authoring HTML, PDF, and MS Word documents. For more details on using R Markdown see <http://rmarkdown.rstudio.com>.

When you click the **Knit** button a document will be generated that includes both content as well as the output of any embedded R code chunks within the document. You can embed an R code chunk like this:

```{r cars}
summary(cars)
```

## Including Plots

You can also embed plots, for example:

```{r pressure, echo=FALSE}
plot(pressure)
```

Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.

```{r}
# 2023 National Youth Risk Behavior Survey
# Association Between School-Night Sleep Duration and Poor Current Mental Health

# Research Question:
### Among U.S. high school students, is obtaining at least 8 hours of sleep on an average school night associated  with poor current mental health?

## Hypothesis:
# I hypothesize that students who obtain at least 8 hours  of sleep will have lower odds of poor current mental health compared to students who obtain fewer than 8 hours.

## Exposure: School-night sleep duration (Q85)
## Outcome: Poor current mental health (Q84)
## Covariates: Sex, grade, and race/ethnicity

### Analysis Type: Descriptive statistics, Survey-adjusted Pearson chi-square and Wald tests, and unadjusted  and an adjusted Logistic Regression.

#### I will also assess my regression assumptions and  conduct sensitivity analyses to see whether my findings remain consistent.
```


```{r}
# Here I am loading the packages that I will need  for data management, statistical analysis, and my visuals (graphs, figures, and tables).

if (!requireNamespace("pacman", quietly = TRUE)) {
  install.packages("pacman")
}

pacman::p_load(
  haven,
  dplyr,
  tidyr,
  survey,
  car,
  ggplot2,
  gt,
  ragg,
  systemfonts
)
```


```{r}
# Here I am importing the 2023 National YRBS dataset and checking the original sample size and variables.

YRBS <- read_sav(
  "/Users/jessiehillman/Downloads/yrbs2023 (4).sav"
)

# I am converting the variable names to lowercase to keep my coding consistent.

names(YRBS) <- tolower(names(YRBS))

dim(YRBS)

names(YRBS)

head(YRBS)


```

```{r}
# I am restricting my dataset to the variables  that are relevant to my research question. I am also keeping the weight, stratum, and PSU  variables to account for the YRBS survey design.

YRBS <- YRBS %>%
  dplyr::select(
    q1,
    q2,
    q3,
    q84,
    q85,
    raceeth,
    weight,
    stratum,
    psu
  )

head(YRBS)

dim(YRBS)

summary(YRBS)
```
```{r}
# Before recoding my variables, I want to look at how the original responses are coded and determine how much missing data there is for each variable.

# Age

table(as_factor(YRBS$q1), useNA = "always")

# Sex

table(as_factor(YRBS$q2), useNA = "always")

# Grade

table(as_factor(YRBS$q3), useNA = "always")

# Current mental health

table(as_factor(YRBS$q84), useNA = "always")

# Sleep duration

table(as_factor(YRBS$q85), useNA = "always")

# Race and ethnicity

table(as_factor(YRBS$raceeth), useNA = "always")

# Survey design variables

summary(YRBS$weight)

summary(YRBS$stratum)

summary(YRBS$psu)

# I am calculating the number and percentage  of missing observations for each variable.

missing_data <- data.frame(
  Variable = names(YRBS),
  Missing_N = colSums(is.na(YRBS)),
  Missing_Percent = round(
    colMeans(is.na(YRBS)) * 100, 2
  )
)

missing_data
```

```{r}

# Here I am recoding my exposure variable into two categories based on school-night sleep duration.

# 0 = Fewer than 8 hours
# 1 = At least 8 hours

YRBS <- YRBS %>%
  mutate(
    adequate_sleep = case_when(
      q85 %in% c(1, 2, 3, 4) ~ 0,
      q85 %in% c(5, 6, 7) ~ 1,
      TRUE ~ NA_real_
    )
  )

# I am using fewer than 8 hours as my reference group.

YRBS$adequate_sleep <- factor(
  YRBS$adequate_sleep,
  levels = c(0, 1),
  labels = c("Fewer than 8 hours", "8+ hours")
)

# I want to check that my exposure variable
# was recoded correctly.

table(YRBS$adequate_sleep, useNA = "always")

table(
  YRBS$q85,
  YRBS$adequate_sleep,
  useNA = "always"
)
```
```{r}
# Here I am recoding my outcome variable into two categories based on students' reported mental health during the past 30 days.

# 0 = Never, rarely, or sometimes not good
# 1 = Most of the time or always not good

YRBS <- YRBS %>%
  mutate(
    poor_mental_health = case_when(
      q84 %in% c(1, 2, 3) ~ 0,
      q84 %in% c(4, 5) ~ 1,
      TRUE ~ NA_real_
    )
  )

# I am checking that my outcome variable was recoded correctly.

table(YRBS$poor_mental_health, useNA = "always")

table(
  YRBS$q84,
  YRBS$poor_mental_health,
  useNA = "always"
)
```
```{r}
# Age

# I am restricting my sample to students aged  14 and older.

# Since the YRBS combines students aged 18 and older into one category, I cannot restrict my sample to exactly ages 14 through 18.

YRBS$age <- factor(
  as.numeric(YRBS$q1),
  levels = c(3, 4, 5, 6, 7),
  labels = c("14", "15", "16", "17", "18 or older")
)

table(YRBS$age, useNA = "always")


# Sex

# Here I am recoding sex into two categories,
# with female as my reference group.

YRBS$sex <- factor(
  as.numeric(YRBS$q2),
  levels = c(1, 2),
  labels = c("Female", "Male")
)

table(YRBS$sex, useNA = "always")


# Grade

# I am restricting grade level to students in grades 9 through 12, with 9th grade as my reference group.

YRBS$grade <- factor(
  as.numeric(YRBS$q3),
  levels = c(1, 2, 3, 4),
  labels = c("9th", "10th", "11th", "12th")
)

table(YRBS$grade, useNA = "always")


# Race and Ethnicity

# I am recoding race and ethnicity using the eight
# categories provided in the YRBS dataset.

# I am keeping White as my reference group.

YRBS$race_ethnicity <- factor(
  as.numeric(YRBS$raceeth),
  levels = c(5, 1, 2, 3, 4, 6, 7, 8),
  labels = c(
    "White",
    "American Indian or Alaska Native",
    "Asian",
    "Black or African American",
    "Native Hawaiian or Pacific Islander",
    "Hispanic or Latino",
    "Multiracial Hispanic",
    "Multiracial Non-Hispanic"
  )
)

table(YRBS$race_ethnicity, useNA = "always")

table(
  YRBS$raceeth,
  YRBS$race_ethnicity,
  useNA = "always"
)
```

```{r}
# Here I am restricting my analytic sample to students who meet my eligibility criteria and have complete information for the variables included in my analysis.

# I want to use the same sample for both my unadjusted  and adjusted regression models.

# I am first checking for valid survey design information.

YRBS$weight <- as.numeric(YRBS$weight)

YRBS$stratum <- as.numeric(YRBS$stratum)

YRBS$psu <- as.numeric(YRBS$psu)

YRBS_design_data <- YRBS %>%
  filter(
    !is.na(weight),
    weight > 0,
    !is.na(stratum),
    !is.na(psu)
  )

# I am identifying participants who meet my eligibility criteria and have complete information.

YRBS_design_data <- YRBS_design_data %>%
  mutate(
    included = complete.cases(
      age,
      sex,
      grade,
      race_ethnicity,
      adequate_sleep,
      poor_mental_health
    )
  )

YRBS_final <- YRBS_design_data %>%
  filter(included == TRUE)

# I want to see how many participants were excluded and how many remain in my final analytic sample.

sample_flow <- data.frame(
  Original_Sample = nrow(YRBS),
  Final_Sample = nrow(YRBS_final),
  Excluded = nrow(YRBS) - nrow(YRBS_final),
  Percent_Retained = round(
    nrow(YRBS_final) / nrow(YRBS) * 100, 2
  )
)

sample_flow

summary(YRBS_final)

# I am checking that there are no missing observations  in the variables included in my final analysis.

colSums(
  is.na(
    YRBS_final[, c(
      "age",
      "sex",
      "grade",
      "race_ethnicity",
      "adequate_sleep",
      "poor_mental_health"
    )]
  )
)
```
```{r}
# Since I am using national YRBS data, I need to account  for the sampling weights, strata, and clustering.

# I am setting an adjustment for strata containing  only one primary sampling unit.

options(survey.lonely.psu = "adjust")

options(survey.adjust.domain.lonely = TRUE)

# I am creating the survey design before restricting it to my final analytic sample to preserve information about the original sampling structure.

YRBS_full_survey <- svydesign(
  ids = ~psu,
  strata = ~stratum,
  weights = ~weight,
  data = YRBS_design_data,
  nest = TRUE
)

# I am now restricting the survey design to participants included in my final analytic sample.

YRBS_survey <- subset(
  YRBS_full_survey,
  included == TRUE
)

summary(YRBS_survey)

degf(YRBS_survey)
```
```{r}
# Next I am looking at the number of participants  in each category of my study variables.

# These are the actual counts from my analytic sample.

table(YRBS_final$age)

table(YRBS_final$sex)

table(YRBS_final$grade)

table(YRBS_final$race_ethnicity)

table(YRBS_final$adequate_sleep)

table(YRBS_final$poor_mental_health)
```
```{r}
# I am calculating weighted percentages for each of my study variables to describe the population represented by the national YRBS.

# Age

prop.table(
  svytable(~age, YRBS_survey)
) * 100

# Sex

prop.table(
  svytable(~sex, YRBS_survey)
) * 100

# Grade

prop.table(
  svytable(~grade, YRBS_survey)
) * 100

# Race and ethnicity

prop.table(
  svytable(~race_ethnicity, YRBS_survey)
) * 100

# Sleep duration

prop.table(
  svytable(~adequate_sleep, YRBS_survey)
) * 100

# Current mental health

prop.table(
  svytable(~poor_mental_health, YRBS_survey)
) * 100
```
```{r}
# I want to examine the distribution of poor current  mental health across my two sleep duration groups.

# I am first examining the unweighted counts.

# Bivariate Analysis
table(
  YRBS_final$adequate_sleep,
  YRBS_final$poor_mental_health
)

# I am calculating unweighted row percentages.

prop.table(
  table(
    YRBS_final$adequate_sleep,
    YRBS_final$poor_mental_health
  ),
  margin = 1
) * 100

# I am now calculating survey-weighted row percentages.

prop.table(
  svytable(
    ~adequate_sleep + poor_mental_health,
    YRBS_survey
  ),
  margin = 1
) * 100

# I want to compare the weighted prevalence of poor
# current mental health and its 95% confidence interval
# across the two sleep duration groups.

sleep_prevalence <- svyby(
  ~poor_mental_health,
  ~adequate_sleep,
  YRBS_survey,
  svymean,
  vartype = "ci"
)

sleep_prevalence
```
```{r}
# I want to determine whether there is a statistically  significant association between sleep duration  and poor current mental health.

# Null Hypothesis:
# There is no association between sleep duration and poor current mental health.

# Alternative Hypothesis:
# There is an association between sleep duration and poor current mental health.

## I am conducting a survey-adjusted Pearson chi-square test as a supplementary bivariate test.

pearson_test <- svychisq(
  ~adequate_sleep + poor_mental_health,
  design = YRBS_survey,
  statistic = "Chisq"
)

pearson_test

# I am using a significance level of 0.05.

pearson_test$p.value
```
```{r}
# I am using an adjusted Wald test as my primary bivariate test to examine the association between sleep duration and poor current mental health.

## I want to compare these findings with the results from my survey-adjusted Pearson chi-square test.

wald_test <- svychisq(
  ~adequate_sleep + poor_mental_health,
  design = YRBS_survey,
  statistic = "adjWald"
)

wald_test

wald_test$p.value
```
```{r}
## Before running my logistic regression models, I want to check that I have enough observations across the categories of my predictors and outcome. I am particularly interested in whether any of my race and ethnicity categories have small counts.

# Logistic Regression 
table(
  YRBS_final$adequate_sleep,
  YRBS_final$poor_mental_health
)

table(
  YRBS_final$sex,
  YRBS_final$poor_mental_health
)

table(
  YRBS_final$grade,
  YRBS_final$poor_mental_health
)

table(
  YRBS_final$race_ethnicity,
  YRBS_final$poor_mental_health
)
```
```{r}
# I am first running an unadjusted logistic regression  to examine the association between adequate sleep and poor current mental health without controlling for demographic characteristics.

# I am using survey-weighted logistic regression to account for the complex survey design.

model1 <- svyglm(
  poor_mental_health ~ adequate_sleep,
  design = YRBS_survey,
  family = quasibinomial()
)

summary(model1)

# I am converting my regression coefficients into odds ratios.

exp(coef(model1))

# I am calculating the 95% confidence intervals.

exp(confint(model1))
```
```{r}
# I am now adding sex, grade, and race and ethnicity to my logistic regression model.

# I want to see whether the association between adequate sleep and poor current mental health is still the same after adjusting for these covariates

model2 <- svyglm(
  poor_mental_health ~ adequate_sleep +
    sex + grade + race_ethnicity,
  design = YRBS_survey,
  family = quasibinomial()
)

summary(model2)

# I am calculating the adjusted odds ratios.

exp(coef(model2))

# I am calculating the 95% confidence intervals.

exp(confint(model2))
```
```{r}
# Here I am organizing the odds ratios, confidence intervals, and p-values from both regression models so that I can compare my results.

# Unadjusted model

unadjusted_results <- data.frame(
  Variable = names(coef(model1)),
  OR = exp(coef(model1)),
  Lower_CI = exp(confint(model1)[, 1]),
  Upper_CI = exp(confint(model1)[, 2]),
  P_Value = summary(model1)$coefficients[, 4]
)

unadjusted_results

# Adjusted model

adjusted_results <- data.frame(
  Variable = names(coef(model2)),
  OR = exp(coef(model2)),
  Lower_CI = exp(confint(model2)[, 1]),
  Upper_CI = exp(confint(model2)[, 2]),
  P_Value = summary(model2)$coefficients[, 4]
)

adjusted_results

# I want to compare the unadjusted and adjusted odds ratios for my exposure variable.

sleep_term <- "adequate_sleep8+ hours"

exp(coef(model1)[sleep_term])

exp(coef(model2)[sleep_term])
```
```{r}
# I am using Wald tests to examine the statistical significance of the predictors in my models.

# I also want to examine whether grade and race and ethnicity are significant predictors overall.

# Unadjusted sleep duration

wald_unadjusted <- regTermTest(
  model1,
  ~adequate_sleep,
  method = "Wald"
)

wald_unadjusted

# Adjusted sleep duration

wald_adjusted <- regTermTest(
  model2,
  ~adequate_sleep,
  method = "Wald"
)

wald_adjusted

# Sex

wald_sex <- regTermTest(
  model2,
  ~sex,
  method = "Wald"
)

wald_sex

# Grade

wald_grade <- regTermTest(
  model2,
  ~grade,
  method = "Wald"
)

wald_grade

# Race and ethnicity

wald_race <- regTermTest(
  model2,
  ~race_ethnicity,
  method = "Wald"
)

wald_race

# I will keep all my original covariates regardless of their individual statistical significance.
```

```{r}
# I need to check whether any of my independent variables are highly related to one another.

# Since my model includes categorical predictors with multiple levels, I am using generalized variance inflation factors (GVIF).

vif_results <- car::vif(model2)

vif_results

# I will examine the adjusted GVIF values to determine whether the model meets the assumption of multicollinearity.
```
```{r}
# I need to check that my outcome is binary and that I have enough observations with and without poor current mental health.

table(YRBS_final$poor_mental_health)

nrow(YRBS_final)

sum(YRBS_final$poor_mental_health == 1)

sum(YRBS_final$poor_mental_health == 0)

# I also want to make sure that both of my logistic regression models converged successfully.

model1$converged

model2$converged

# I am examining the regression coefficients and standard errors for unusually large estimates.

coef(model2)

summary(model2)$coefficients

# Finally, I am checking the number of PSUs within each sampling stratum before and after restricting my analytic sample.

YRBS_design_data %>%
  group_by(stratum) %>%
  summarise(
    Number_of_PSUs = n_distinct(psu)
  )

YRBS_final %>%
  group_by(stratum) %>%
  summarise(
    Number_of_PSUs = n_distinct(psu)
  )

# All of my predictors are categorical, so I don't need to assess linearity of the logit for continuous predictors.

### I have accounted for clustering through my complex survey design and logistic regression does not require normally distributed predictors or residuals.
```
```{r}
# I want to check whether using a different adjustment for strata containing only one PSU changes my  regression results.

# I am rerunning my adjusted model using the average adjustment.

options(survey.lonely.psu = "average")

options(survey.adjust.domain.lonely = TRUE)

model3 <- svyglm(
  poor_mental_health ~ adequate_sleep +
    sex + grade + race_ethnicity,
  design = YRBS_survey,
  family = quasibinomial()
)

summary(model3)

exp(coef(model3))

exp(confint(model3))

# I am saving these results before returning to my original survey adjustment.

psu_results <- data.frame(
  OR = exp(coef(model3)[sleep_term]),
  Lower_CI = exp(confint(model3)[sleep_term, 1]),
  Upper_CI = exp(confint(model3)[sleep_term, 2]),
  P_Value = summary(model3)$coefficients[sleep_term, 4]
)

psu_results

# I am returning to my original survey adjustment.

options(survey.lonely.psu = "adjust")

options(survey.adjust.domain.lonely = TRUE)
```
```{r}
# Some of my race and ethnicity categories have relatively small sample sizes so  I want to check whether combining these categories affects the association between sleep duration and poor current mental health.

# I am creating four broader race and ethnicity categories for this sensitivity analysis.

YRBS_survey <- update(
  YRBS_survey,
  race4 = case_when(
    race_ethnicity == "White" ~ "White",
    race_ethnicity == "Black or African American" ~ "Black",
    race_ethnicity %in% c(
      "Hispanic or Latino",
      "Multiracial Hispanic"
    ) ~ "Hispanic",
    TRUE ~ "Other or Multiracial"
  )
)

YRBS_survey <- update(
  YRBS_survey,
  race4 = factor(
    race4,
    levels = c(
      "White",
      "Black",
      "Hispanic",
      "Other or Multiracial"
    )
  )
)

# I am checking the distribution of my new race and ethnicity variable.

svytable(~race4, YRBS_survey)

# I am rerunning my adjusted logistic regression  using the four broader categories.

model4 <- svyglm(
  poor_mental_health ~ adequate_sleep +
    sex + grade + race4,
  design = YRBS_survey,
  family = quasibinomial()
)

summary(model4)

exp(coef(model4))

exp(confint(model4))

# I will keep my original eight race and ethnicity categories in my primary analysis.
```
```{r}
# Here I am comparing the odds ratios and confidence  intervals from my original adjusted model and both sensitivity analyses.

# I want to see whether my main findings are consistent 

sensitivity_results <- data.frame(
  Model = c(
    "Original Adjusted Model",
    "Alternative PSU Adjustment",
    "Four Race/Ethnicity Categories"
  ),

  OR = c(
    exp(coef(model2)[sleep_term]),
    psu_results$OR,
    exp(coef(model4)[sleep_term])
  ),

  Lower_CI = c(
    exp(confint(model2)[sleep_term, 1]),
    psu_results$Lower_CI,
    exp(confint(model4)[sleep_term, 1])
  ),

  Upper_CI = c(
    exp(confint(model2)[sleep_term, 2]),
    psu_results$Upper_CI,
    exp(confint(model4)[sleep_term, 2])
  ),

  P_Value = c(
    summary(model2)$coefficients[sleep_term, 4],
    psu_results$P_Value,
    summary(model4)$coefficients[sleep_term, 4]
  )
)

sensitivity_results
```

```{r}
# Since I excluded participants with missing information or who did not meet my eligibility criteria, I want to examine whether the included participants differ from those who were excluded.

YRBS_full_survey <- update(
  YRBS_full_survey,
  inclusion = factor(
    included,
    levels = c(TRUE, FALSE),
    labels = c("Included", "Excluded")
  )
)

# I am examining the weighted percentage of included and excluded participants.

svymean(
  ~inclusion,
  YRBS_full_survey
) * 100

# I am comparing the weighted demographic distributions between the two groups.

# Age

age_comparison <- svyby(
  ~age,
  ~inclusion,
  YRBS_full_survey,
  svymean,
  na.rm = TRUE
)

age_comparison

# Sex

sex_comparison <- svyby(
  ~sex,
  ~inclusion,
  YRBS_full_survey,
  svymean,
  na.rm = TRUE
)

sex_comparison

# Grade

grade_comparison <- svyby(
  ~grade,
  ~inclusion,
  YRBS_full_survey,
  svymean,
  na.rm = TRUE
)

grade_comparison

# Race and ethnicity

race_comparison <- svyby(
  ~race_ethnicity,
  ~inclusion,
  YRBS_full_survey,
  svymean,
  na.rm = TRUE
)

race_comparison
```
```{r}
# I am using adjusted Wald tests to determine whether there are statistically significant demographic differences between included and excluded participants.

# Age

age_test <- svychisq(
  ~age + inclusion,
  YRBS_full_survey,
  statistic = "adjWald"
)

age_test

# Sex

sex_test <- svychisq(
  ~sex + inclusion,
  YRBS_full_survey,
  statistic = "adjWald"
)

sex_test

# Grade

grade_test <- svychisq(
  ~grade + inclusion,
  YRBS_full_survey,
  statistic = "adjWald"
)

grade_test

# Race and ethnicity

race_test <- svychisq(
  ~race_ethnicity + inclusion,
  YRBS_full_survey,
  statistic = "adjWald"
)

race_test

# I want to assess whether excluding participants may have introduced selection bias into my analysis.

# These comparisons are based on available demographic  responses and include both missing-data exclusions  and eligibility exclusions.

#### A lack of statistically significant differences does not necessarily mean selection bias is absent.
```
```{r}
# I am setting up a consistent format for my tables  using Times New Roman and apa format (This is using standard formatting necessities  that I researched)

apa_table <- function(x) {

  x %>%
    tab_options(
      table.font.names = "Times New Roman",
      table.font.size = px(16),
      table.background.color = "white",
      table.font.color = "black",
      heading.align = "left",
      heading.title.font.size = px(16),
      heading.subtitle.font.size = px(16),
      column_labels.font.weight = "bold",
      column_labels.background.color = "white",
      column_labels.border.top.color = "black",
      column_labels.border.top.width = px(1),
      column_labels.border.bottom.color = "black",
      column_labels.border.bottom.width = px(1),
      table_body.hlines.style = "none",
      table_body.border.bottom.color = "black",
      table_body.border.bottom.width = px(1),
      table.border.top.style = "none",
      table.border.bottom.style = "none",
      row_group.background.color = "white",
      row_group.font.weight = "bold",
      row_group.border.top.style = "none",
      row_group.border.bottom.style = "none",
      data_row.padding = px(5)
    )
}
```

```{r}
# I am creating a descriptive table that includes  the unweighted counts and weighted percentages for my demographic characteristics and exposure and outcome variables.

# Age

age_table <- data.frame(
  Variable = "Age",
  Category = levels(YRBS_final$age),
  N = as.numeric(table(YRBS_final$age)),
  Percent = as.numeric(
    prop.table(svytable(~age, YRBS_survey)) * 100
  )
)

# Sex

sex_table <- data.frame(
  Variable = "Sex",
  Category = levels(YRBS_final$sex),
  N = as.numeric(table(YRBS_final$sex)),
  Percent = as.numeric(
    prop.table(svytable(~sex, YRBS_survey)) * 100
  )
)

# Grade

grade_table <- data.frame(
  Variable = "Grade",
  Category = levels(YRBS_final$grade),
  N = as.numeric(table(YRBS_final$grade)),
  Percent = as.numeric(
    prop.table(svytable(~grade, YRBS_survey)) * 100
  )
)

# Race and ethnicity

race_table <- data.frame(
  Variable = "Race/Ethnicity",
  Category = levels(YRBS_final$race_ethnicity),
  N = as.numeric(table(YRBS_final$race_ethnicity)),
  Percent = as.numeric(
    prop.table(
      svytable(~race_ethnicity, YRBS_survey)
    ) * 100
  )
)

# Sleep duration

sleep_table <- data.frame(
  Variable = "School-Night Sleep Duration",
  Category = levels(YRBS_final$adequate_sleep),
  N = as.numeric(table(YRBS_final$adequate_sleep)),
  Percent = as.numeric(
    prop.table(svytable(~adequate_sleep, YRBS_survey)) * 100
  )
)

# Current mental health

mental_health_table <- data.frame(
  Variable = "Current Mental Health",
  Category = c("Not poor", "Poor"),
  N = as.numeric(table(YRBS_final$poor_mental_health)),
  Percent = as.numeric(
    prop.table(
      svytable(~poor_mental_health, YRBS_survey)
    ) * 100
  )
)

# I am combining my descriptive results into one table.

table1 <- rbind(
  age_table,
  sex_table,
  grade_table,
  race_table,
  sleep_table,
  mental_health_table
)

table1

# I am formatting my descriptive table.

table1_gt <- table1 %>%
  gt(groupname_col = "Variable") %>%
  tab_header(
    title = md("**Table 1**"),
    subtitle = md(
      "*Demographic and Study Characteristics of the Analytic Sample*"
    )
  ) %>%
  cols_label(
    Category = "Characteristic",
    N = "Unweighted n",
    Percent = "Weighted %"
  ) %>%
  fmt_number(
    columns = N,
    decimals = 0
  ) %>%
  fmt_number(
    columns = Percent,
    decimals = 2
  ) %>%
  tab_source_note(
    source_note = md(
      paste0(
        "*Note.* N = ",
        format(nrow(YRBS_final), big.mark = ","),
        ". Percentages account for the complex survey design."
      )
    )
  ) %>%
  apa_table()

table1_gt
```

```{r}
# I am creating a table to compare the weighted prevalence of poor current mental health between my two sleep duration groups.

table2 <- data.frame(
  Sleep_Duration = as.character(
    sleep_prevalence$adequate_sleep
  ),

  Total_N = as.numeric(
    table(YRBS_final$adequate_sleep)
  ),

  Poor_Mental_Health_N = as.numeric(
    table(
      YRBS_final$adequate_sleep,
      YRBS_final$poor_mental_health
    )[, "1"]
  ),

  Weighted_Prevalence =
    sleep_prevalence$poor_mental_health * 100,

  Lower_CI = sleep_prevalence$ci_l * 100,

  Upper_CI = sleep_prevalence$ci_u * 100
)

table2

# Here I am combining the confidence interval limits into one column for my formatted table.

table2$CI <- paste0(
  sprintf("%.2f", table2$Lower_CI),
  "–",
  sprintf("%.2f", table2$Upper_CI)
)

table2_display <- table2 %>%
  dplyr::select(
    Sleep_Duration,
    Total_N,
    Poor_Mental_Health_N,
    Weighted_Prevalence,
    CI
  )

# I am including the results of my adjusted Wald and survey-adjusted Pearson tests.

table2_gt <- table2_display %>%
  gt() %>%
  tab_header(
    title = md("**Table 2**"),
    subtitle = md(
      "*Association Between Sleep Duration and Poor Current Mental Health*"
    )
  ) %>%
  cols_label(
    Sleep_Duration = "Sleep Duration",
    Total_N = "Total n",
    Poor_Mental_Health_N = "Poor Mental Health n",
    Weighted_Prevalence = "Weighted %",
    CI = "95% CI"
  ) %>%
  fmt_number(
    columns = c(Total_N, Poor_Mental_Health_N),
    decimals = 0
  ) %>%
  fmt_number(
    columns = Weighted_Prevalence,
    decimals = 2
  ) %>%
  tab_source_note(
    source_note = md(
      paste0(
        "*Note.* Adjusted Wald F(",
        paste(round(wald_test$parameter, 2), collapse = ", "),
        ") = ",
        round(wald_test$statistic, 2),
        ", *p* ",
        ifelse(
          wald_test$p.value < 0.001,
          "< .001",
          paste0("= ", round(wald_test$p.value, 3))
        ),
        ". Survey-adjusted Pearson chi-square(",
        round(pearson_test$parameter, 2),
        ") = ",
        round(pearson_test$statistic, 2),
        ", *p* ",
        ifelse(
          pearson_test$p.value < 0.001,
          "< .001",
          paste0("= ", round(pearson_test$p.value, 3))
        ),
        "."
      )
    )
  ) %>%
  apa_table()

table2_gt
```

```{r}
# I am combining the results from my unadjusted and adjusted logistic regression models.

unadjusted_results$Model <- "Unadjusted Model"

adjusted_results$Model <- "Adjusted Model"

table3 <- rbind(
  unadjusted_results,
  adjusted_results
)

# I am removing the intercept because my focus  is on the associations between the predictors and poor current mental health.

table3 <- table3 %>%
  filter(Variable != "(Intercept)")

# I am renaming the predictors so that they are easier to interpret in my final table.

table3$Variable <- gsub(
  "adequate_sleep",
  "Sleep: ",
  table3$Variable,
  fixed = TRUE
)

table3$Variable <- gsub(
  "sex",
  "Sex: ",
  table3$Variable,
  fixed = TRUE
)

table3$Variable <- gsub(
  "grade",
  "Grade: ",
  table3$Variable,
  fixed = TRUE
)

table3$Variable <- gsub(
  "race_ethnicity",
  "Race/Ethnicity: ",
  table3$Variable,
  fixed = TRUE
)

# I am combining the confidence interval limits into one column.

table3$CI <- paste0(
  sprintf("%.2f", table3$Lower_CI),
  "–",
  sprintf("%.2f", table3$Upper_CI)
)

# I am formatting my p-values.

table3$P_Value <- ifelse(
  table3$P_Value < 0.001,
  "< .001",
  sub("^0", "", sprintf("%.3f", table3$P_Value))
)

table3_display <- table3 %>%
  dplyr::select(
    Model,
    Variable,
    OR,
    CI,
    P_Value
  )

table3_gt <- table3_display %>%
  gt(groupname_col = "Model") %>%
  tab_header(
    title = md("**Table 3**"),
    subtitle = md(
      "*Survey-Weighted Logistic Regression of Poor Current Mental Health*"
    )
  ) %>%
  cols_label(
    Variable = "Predictor",
    OR = "OR",
    CI = "95% CI",
    P_Value = md("*p*")
  ) %>%
  fmt_number(
    columns = OR,
    decimals = 2
  ) %>%
  tab_source_note(
    source_note = md(
      paste(
        "*Note.* OR = odds ratio; CI = confidence interval.",
        "Reference categories: fewer than 8 hours,",
        "female, 9th grade, and White."
      )
    )
  ) %>%
  apa_table()

table3_gt
```

```{r}
# I am creating a table to compare the association between adequate sleep and poor current mental health across my primary model and sensitivity analyses.

table4 <- sensitivity_results

table4$CI <- paste0(
  sprintf("%.2f", table4$Lower_CI),
  "–",
  sprintf("%.2f", table4$Upper_CI)
)

table4$P_Value <- ifelse(
  table4$P_Value < 0.001,
  "< .001",
  sub("^0", "", sprintf("%.3f", table4$P_Value))
)

table4_display <- table4 %>%
  dplyr::select(
    Model,
    OR,
    CI,
    P_Value
  )

table4_gt <- table4_display %>%
  gt() %>%
  tab_header(
    title = md("**Table 4**"),
    subtitle = md(
      "*Sensitivity Analyses for the Association Between Sleep Duration and Poor Mental Health*"
    )
  ) %>%
  cols_label(
    Model = "Model",
    OR = "Adjusted OR",
    CI = "95% CI",
    P_Value = md("*p*")
  ) %>%
  fmt_number(
    columns = OR,
    decimals = 2
  ) %>%
  tab_source_note(
    source_note = md(
      paste(
        "*Note.* All models adjust for sex, grade,",
        "and race/ethnicity. The reference sleep",
        "category is fewer than 8 hours."
      )
    )
  ) %>%
  apa_table()

table4_gt
```

```{r}
# I am creating a table of my multicollinearity diagnostic results to assess whether any of my predictors are highly related.

table5 <- data.frame(
  Predictor = rownames(vif_results),
  GVIF = vif_results[, 1],
  DF = vif_results[, 2],
  Adjusted_GVIF = vif_results[, 3]
)

table5$Predictor <- c(
  "Sleep Duration",
  "Sex",
  "Grade",
  "Race/Ethnicity"
)

table5_gt <- table5 %>%
  gt() %>%
  tab_header(
    title = md("**Table 5**"),
    subtitle = md(
      "*Multicollinearity Diagnostics for the Adjusted Logistic Regression Model*"
    )
  ) %>%
  cols_label(
    Predictor = "Predictor",
    GVIF = "GVIF",
    DF = "df",
    Adjusted_GVIF = "Adjusted GVIF"
  ) %>%
  fmt_number(
    columns = c(GVIF, Adjusted_GVIF),
    decimals = 2
  ) %>%
  tab_source_note(
    source_note = md(
      paste(
        "*Note.* GVIF = generalized variance inflation factor.",
        "Adjusted GVIF = GVIF raised to 1/(2 × df)."
      )
    )
  ) %>%
  apa_table()

table5_gt
```

```{r}
# Figures

#### I am using Times New Roman and a simple grayscale color scheme to keep my figures consistent.


font_list <- systemfonts::system_fonts()

font_list %>%
  filter(family == "Times New Roman")

apa_theme <- theme_classic(
  base_size = 12,
  base_family = "Times New Roman"
) +
  theme(
    axis.text = element_text(
      color = "black",
      size = 12
    ),
    axis.title = element_text(
      color = "black",
      size = 12
    ),
    axis.line = element_line(
      color = "black",
      linewidth = 0.5
    ),
    legend.position = "none",
    plot.background = element_rect(
      fill = "white",
      color = NA
    )
  )
```
```{r}
# Here I am creating a bar graph to examine the weighted distribution of school-night sleep duration in students in my analytic sample.

sleep_table$Category <- factor(
  sleep_table$Category,
  levels = c("Fewer than 8 hours", "8+ hours")
)

figure1 <- ggplot(
  sleep_table,
  aes(
    x = Category,
    y = Percent,
    fill = Category
  )
) +
  geom_col(
    width = 0.5,
    color = "black"
  ) +
  geom_text(
    aes(label = paste0(round(Percent, 1), "%")),
    vjust = -0.5,
    family = "Times New Roman",
    size = 4
  ) +
  scale_fill_manual(
    values = c("gray40", "gray80")
  ) +
  scale_y_continuous(
    limits = c(0, 100),
    breaks = seq(0, 100, 20),
    expand = expansion(mult = c(0, 0.05))
  ) +
  labs(
    x = "School-Night Sleep Duration",
    y = "Weighted Percentage (%)"
  ) +
  apa_theme

figure1
```

```{r}
# Here I am creating a bar graph to examine the weighted distribution of current mental health in students in the sample.

mental_health_table$Category <- factor(
  mental_health_table$Category,
  levels = c("Not poor", "Poor")
)

figure2 <- ggplot(
  mental_health_table,
  aes(
    x = Category,
    y = Percent,
    fill = Category
  )
) +
  geom_col(
    width = 0.5,
    color = "black"
  ) +
  geom_text(
    aes(label = paste0(round(Percent, 1), "%")),
    vjust = -0.5,
    family = "Times New Roman",
    size = 4
  ) +
  scale_fill_manual(
    values = c("gray80", "gray40")
  ) +
  scale_y_continuous(
    limits = c(0, 100),
    breaks = seq(0, 100, 20),
    expand = expansion(mult = c(0, 0.05))
  ) +
  labs(
    x = "Current Mental Health Status",
    y = "Weighted Percentage (%)"
  ) +
  apa_theme

figure2
```
```{r}
# I want to compare the prevalence of poor current mental health between students who get fewer than 8 hours of sleep and those who get at least 8 hours.

# I am including 95% confidence intervals to show the precision of my weighted prevalence estimates.

sleep_plot <- data.frame(sleep_prevalence)

sleep_plot$Percent <-
  sleep_plot$poor_mental_health * 100

sleep_plot$Lower <-
  sleep_plot$ci_l * 100

sleep_plot$Upper <-
  sleep_plot$ci_u * 100

figure3 <- ggplot(
  sleep_plot,
  aes(
    x = adequate_sleep,
    y = Percent,
    fill = adequate_sleep
  )
) +
  geom_col(
    width = 0.5,
    color = "black"
  ) +
  geom_errorbar(
    aes(
      ymin = Lower,
      ymax = Upper
    ),
    width = 0.15
  ) +
  geom_text(
    aes(
      label = paste0(round(Percent, 1), "%"),
      y = Upper + 2
    ),
    family = "Times New Roman",
    size = 4
  ) +
  scale_fill_manual(
    values = c("gray40", "gray80")
  ) +
  scale_y_continuous(
    breaks = seq(0, 100, 10),
    expand = expansion(mult = c(0, 0.1))
  ) +
  expand_limits(y = c(0, 50)) +
  labs(
    x = "School-Night Sleep Duration",
    y = "Weighted Prevalence of Poor Mental Health (%)"
  ) +
  apa_theme

figure3
```

```{r}
# Here I am creating a folder to save all of my  tables and figures for my final research report.

output_folder <- file.path(
  path.expand("~/Downloads"),
  "YRBS Final Analysis"
)

dir.create(output_folder, showWarnings = FALSE)

# I am setting up Chrome to export my tables. (I searched this up to learn how to save)

pacman::p_load(webshot2)

Sys.setenv(
  CHROMOTE_CHROME =
    "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
)

options(chromote.timeout = 120)


# Save Tables

gtsave(
  table1_gt,
  filename = "Table 1 - Sample Characteristics.png",
  path = output_folder,
  zoom = 3
)

gtsave(
  table2_gt,
  filename = "Table 2 - Bivariate Analysis.png",
  path = output_folder,
  zoom = 3
)

gtsave(
  table3_gt,
  filename = "Table 3 - Logistic Regression.png",
  path = output_folder,
  zoom = 3
)

gtsave(
  table4_gt,
  filename = "Table 4 - Sensitivity Analysis.png",
  path = output_folder,
  zoom = 3
)

gtsave(
  table5_gt,
  filename = "Table 5 - Multicollinearity.png",
  path = output_folder,
  zoom = 3
)


# Save Figures

# I am saving my figures to my computer

ggsave(
  filename = "Figure 1 - Sleep Duration.png",
  plot = figure1,
  path = output_folder,
  width = 6,
  height = 4,
  dpi = 300,
  bg = "white",
  device = ragg::agg_png
)

ggsave(
  filename = "Figure 2 - Mental Health Status.png",
  plot = figure2,
  path = output_folder,
  width = 6,
  height = 4,
  dpi = 300,
  bg = "white",
  device = ragg::agg_png
)

ggsave(
  filename = "Figure 3 - Mental Health by Sleep Duration.png",
  plot = figure3,
  path = output_folder,
  width = 7,
  height = 4.5,
  dpi = 300,
  bg = "white",
  device = ragg::agg_png
)
```

