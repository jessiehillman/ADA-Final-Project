ADA Final Project
================
Jessie Hillman
2026-12-01

- [R Markdown](#r-markdown)
- [Including Plots](#including-plots)

## R Markdown

This is an R Markdown document. Markdown is a simple formatting syntax
for authoring HTML, PDF, and MS Word documents. For more details on
using R Markdown see <http://rmarkdown.rstudio.com>.

When you click the **Knit** button a document will be generated that
includes both content as well as the output of any embedded R code
chunks within the document. You can embed an R code chunk like this:

``` r
summary(cars)
```

    ##      speed           dist       
    ##  Min.   : 4.0   Min.   :  2.00  
    ##  1st Qu.:12.0   1st Qu.: 26.00  
    ##  Median :15.0   Median : 36.00  
    ##  Mean   :15.4   Mean   : 42.98  
    ##  3rd Qu.:19.0   3rd Qu.: 56.00  
    ##  Max.   :25.0   Max.   :120.00

## Including Plots

You can also embed plots, for example:

![](ADA-FInal-Project-README_files/figure-gfm/pressure-1.png)<!-- -->

Note that the `echo = FALSE` parameter was added to the code chunk to
prevent printing of the R code that generated the plot.

``` r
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

``` r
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

``` r
# Here I am importing the 2023 National YRBS dataset and checking the original sample size and variables.

YRBS <- read_sav(
  "/Users/jessiehillman/Downloads/yrbs2023.sav"
)

# I am converting the variable names to lowercase to keep my coding consistent.

names(YRBS) <- tolower(names(YRBS))

dim(YRBS)
```

    ## [1] 20103   278

``` r
names(YRBS)
```

    ##   [1] "q1"                      "q2"                     
    ##   [3] "q3"                      "q4"                     
    ##   [5] "q5"                      "q6"                     
    ##   [7] "q7"                      "q8"                     
    ##   [9] "q9"                      "q10"                    
    ##  [11] "q11"                     "q12"                    
    ##  [13] "q13"                     "q14"                    
    ##  [15] "q15"                     "q16"                    
    ##  [17] "q17"                     "q18"                    
    ##  [19] "q19"                     "q20"                    
    ##  [21] "q21"                     "q22"                    
    ##  [23] "q23"                     "q24"                    
    ##  [25] "q25"                     "q26"                    
    ##  [27] "q27"                     "q28"                    
    ##  [29] "q29"                     "q30"                    
    ##  [31] "q31"                     "q32"                    
    ##  [33] "q33"                     "q34"                    
    ##  [35] "q35"                     "q36"                    
    ##  [37] "q37"                     "q38"                    
    ##  [39] "q39"                     "q40"                    
    ##  [41] "q41"                     "q42"                    
    ##  [43] "q43"                     "q44"                    
    ##  [45] "q45"                     "q46"                    
    ##  [47] "q47"                     "q48"                    
    ##  [49] "q49"                     "q50"                    
    ##  [51] "q51"                     "q52"                    
    ##  [53] "q53"                     "q54"                    
    ##  [55] "q55"                     "q56"                    
    ##  [57] "q57"                     "q58"                    
    ##  [59] "q59"                     "q60"                    
    ##  [61] "q61"                     "q62"                    
    ##  [63] "q63"                     "q64"                    
    ##  [65] "q65"                     "q66"                    
    ##  [67] "q67"                     "q68"                    
    ##  [69] "q69"                     "q70"                    
    ##  [71] "q71"                     "q72"                    
    ##  [73] "q73"                     "q74"                    
    ##  [75] "q75"                     "q76"                    
    ##  [77] "q77"                     "q78"                    
    ##  [79] "q79"                     "q80"                    
    ##  [81] "q81"                     "q82"                    
    ##  [83] "q83"                     "q84"                    
    ##  [85] "q85"                     "q86"                    
    ##  [87] "q87"                     "q88"                    
    ##  [89] "q89"                     "q90"                    
    ##  [91] "q91"                     "q92"                    
    ##  [93] "q93"                     "q94"                    
    ##  [95] "q95"                     "q96"                    
    ##  [97] "q97"                     "q98"                    
    ##  [99] "q99"                     "q100"                   
    ## [101] "q101"                    "q102"                   
    ## [103] "q103"                    "q104"                   
    ## [105] "q105"                    "q106"                   
    ## [107] "q107"                    "qn8"                    
    ## [109] "qn9"                     "qn10"                   
    ## [111] "qn11"                    "qn12"                   
    ## [113] "qn13"                    "qn14"                   
    ## [115] "qn15"                    "qn16"                   
    ## [117] "qn17"                    "qn18"                   
    ## [119] "qn19"                    "qn20"                   
    ## [121] "qn21"                    "qn22"                   
    ## [123] "qn23"                    "qn24"                   
    ## [125] "qn25"                    "qn26"                   
    ## [127] "qn27"                    "qn28"                   
    ## [129] "qn29"                    "qn30"                   
    ## [131] "qn31"                    "qn32"                   
    ## [133] "qn33"                    "qn34"                   
    ## [135] "qn35"                    "qn36"                   
    ## [137] "qn37"                    "qn38"                   
    ## [139] "qn39"                    "qn40"                   
    ## [141] "qn41"                    "qn42"                   
    ## [143] "qn43"                    "qn44"                   
    ## [145] "qn45"                    "qn46"                   
    ## [147] "qn47"                    "qn48"                   
    ## [149] "qn49"                    "qn50"                   
    ## [151] "qn51"                    "qn52"                   
    ## [153] "qn53"                    "qn54"                   
    ## [155] "qn55"                    "qn56"                   
    ## [157] "qn57"                    "qn58"                   
    ## [159] "qn59"                    "qn60"                   
    ## [161] "qn61"                    "qn62"                   
    ## [163] "qn66"                    "qn67"                   
    ## [165] "qn68"                    "qn69"                   
    ## [167] "qn70"                    "qn71"                   
    ## [169] "qn72"                    "qn73"                   
    ## [171] "qn74"                    "qn75"                   
    ## [173] "qn76"                    "qn77"                   
    ## [175] "qn78"                    "qn79"                   
    ## [177] "qn80"                    "qn81"                   
    ## [179] "qn82"                    "qn83"                   
    ## [181] "qn84"                    "qn85"                   
    ## [183] "qn86"                    "qn87"                   
    ## [185] "qn88"                    "qn89"                   
    ## [187] "qn90"                    "qn91"                   
    ## [189] "qn92"                    "qn93"                   
    ## [191] "qn94"                    "qn95"                   
    ## [193] "qn96"                    "qn97"                   
    ## [195] "qn98"                    "qn99"                   
    ## [197] "qn100"                   "qn101"                  
    ## [199] "qn102"                   "qn103"                  
    ## [201] "qn104"                   "qn105"                  
    ## [203] "qn106"                   "qn107"                  
    ## [205] "site"                    "qnfrcig"                
    ## [207] "qndaycig"                "qnfrevp"                
    ## [209] "qndayevp"                "qnfrskl"                
    ## [211] "qndayskl"                "qnfrcgr"                
    ## [213] "qndaycgr"                "qntb2"                  
    ## [215] "qntb3"                   "qntb4"                  
    ## [217] "qntb5"                   "qniudimp"               
    ## [219] "qnothhpl"                "qndualbc"               
    ## [221] "qnbcnone"                "qnfr0"                  
    ## [223] "qnfr1"                   "qnfr2"                  
    ## [225] "qnveg0"                  "qnveg1"                 
    ## [227] "qnveg2"                  "qnveg3"                 
    ## [229] "qnsoda1"                 "qnsoda2"                
    ## [231] "qnbk7day"                "qnpa0day"               
    ## [233] "qnpa7day"                "qndlype"                
    ## [235] "qnnodnt"                 "qnspdrk1"               
    ## [237] "qnspdrk2"                "qnwater1"               
    ## [239] "qnwater2"                "qnwater3"               
    ## [241] "qnillict"                "qnobese"                
    ## [243] "qnowt"                   "weight"                 
    ## [245] "stratum"                 "psu"                    
    ## [247] "bmipct"                  "raceeth"                
    ## [249] "q6orig"                  "q7orig"                 
    ## [251] "sex"                     "phy"                    
    ## [253] "emt"                     "hod"                    
    ## [255] "psv"                     "dsm"                    
    ## [257] "ace_total6"              "risk_earlysex_all"      
    ## [259] "risk_earlysex_sa"        "risk_4plus_all"         
    ## [261] "risk_4plus_sa"           "risk_subs_beforesex_all"
    ## [263] "risk_subs_beforesex_sa"  "risk_no_condom_all"     
    ## [265] "risk_no_condom_sa"       "risk_no_pill_all"       
    ## [267] "risk_no_pill_sa"         "risk_never_hivtest_all" 
    ## [269] "risk_never_stdtest_all"  "risk_no_method_all"     
    ## [271] "risk_no_method_sa"       "oppsex_elig"            
    ## [273] "risk_sum_sa"             "risk_prop_sa"           
    ## [275] "behavioral_sum_sa"       "behavioral_risk_cat"    
    ## [277] "ace_cats"                "race4"

``` r
head(YRBS)
```

    ## # A tibble: 6 × 278
    ##   q1           q2      q3      q4      q5       q6    q7 q8      q9      q10    
    ##   <dbl+lbl>    <dbl+l> <dbl+l> <dbl+l> <chr> <dbl> <dbl> <dbl+l> <dbl+l> <dbl+l>
    ## 1 3 [14 years… 1 [Fem… 1 [9th… NA      "  C"  1.65  81.6 4 [Mos… 4 [4 o… 1 [Did…
    ## 2 4 [15 years… 2 [Mal… 1 [9th…  2 [No] "   … NA     NA   5 [Alw… 1 [0 t… 1 [Did…
    ## 3 5 [16 years… 2 [Mal… 3 [11t…  2 [No] "   …  1.68  74.8 5 [Alw… 3 [2 o… 2 [Did…
    ## 4 6 [17 years… 1 [Fem… 2 [10t…  2 [No] "   … NA     NA   4 [Mos… 1 [0 t… 2 [Did…
    ## 5 3 [14 years… 2 [Mal… 1 [9th…  2 [No] "   …  1.85  56.7 5 [Alw… 1 [0 t… 1 [Did…
    ## 6 5 [16 years… 2 [Mal… 1 [9th…  2 [No] "   …  1.8   72.6 4 [Mos… 1 [0 t… 1 [Did…
    ## # ℹ 268 more variables: q11 <dbl+lbl>, q12 <dbl+lbl>, q13 <dbl+lbl>,
    ## #   q14 <dbl+lbl>, q15 <dbl+lbl>, q16 <dbl+lbl>, q17 <dbl+lbl>, q18 <dbl+lbl>,
    ## #   q19 <dbl+lbl>, q20 <dbl+lbl>, q21 <dbl+lbl>, q22 <dbl+lbl>, q23 <dbl+lbl>,
    ## #   q24 <dbl+lbl>, q25 <dbl+lbl>, q26 <dbl+lbl>, q27 <dbl+lbl>, q28 <dbl+lbl>,
    ## #   q29 <dbl+lbl>, q30 <dbl+lbl>, q31 <dbl+lbl>, q32 <dbl+lbl>, q33 <dbl+lbl>,
    ## #   q34 <dbl+lbl>, q35 <dbl+lbl>, q36 <dbl+lbl>, q37 <dbl+lbl>, q38 <dbl+lbl>,
    ## #   q39 <dbl+lbl>, q40 <dbl+lbl>, q41 <dbl+lbl>, q42 <dbl+lbl>, …

``` r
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
```

    ## # A tibble: 6 × 9
    ##   q1              q2      q3      q84      q85     raceeth  weight stratum   psu
    ##   <dbl+lbl>       <dbl+l> <dbl+l> <dbl+lb> <dbl+l> <dbl+lb>  <dbl>   <dbl> <dbl>
    ## 1 3 [14 years ol… 1 [Fem… 1 [9th…  1 [Nev… 3 [6 h… NA        0.861     103 16294
    ## 2 4 [15 years ol… 2 [Mal… 1 [9th…  3 [Som… 5 [8 h…  5 [Whi…  0.892     103 16294
    ## 3 5 [16 years ol… 2 [Mal… 3 [11t…  2 [Rar… 1 [4 o…  5 [Whi…  0.508     103 16294
    ## 4 6 [17 years ol… 1 [Fem… 2 [10t…  3 [Som… 4 [7 h…  5 [Whi…  1.18      103 16294
    ## 5 3 [14 years ol… 2 [Mal… 1 [9th…  3 [Som… 3 [6 h…  5 [Whi…  0.892     103 16294
    ## 6 5 [16 years ol… 2 [Mal… 1 [9th… NA       2 [5 h…  5 [Whi…  0.892     103 16294

``` r
dim(YRBS)
```

    ## [1] 20103     9

``` r
summary(YRBS)
```

    ##        q1              q2              q3             q84       
    ##  Min.   :1.000   Min.   :1.000   Min.   :1.000   Min.   :1.000  
    ##  1st Qu.:4.000   1st Qu.:1.000   1st Qu.:1.000   1st Qu.:2.000  
    ##  Median :5.000   Median :2.000   Median :2.000   Median :3.000  
    ##  Mean   :4.893   Mean   :1.504   Mean   :2.361   Mean   :2.825  
    ##  3rd Qu.:6.000   3rd Qu.:2.000   3rd Qu.:3.000   3rd Qu.:4.000  
    ##  Max.   :7.000   Max.   :2.000   Max.   :5.000   Max.   :5.000  
    ##  NA's   :98      NA's   :158     NA's   :193     NA's   :4398   
    ##       q85           raceeth          weight           stratum     
    ##  Min.   :1.000   Min.   :1.000   Min.   : 0.0023   Min.   :101.0  
    ##  1st Qu.:3.000   1st Qu.:5.000   1st Qu.: 0.1532   1st Qu.:201.0  
    ##  Median :4.000   Median :5.000   Median : 0.4143   Median :212.0  
    ##  Mean   :3.473   Mean   :5.011   Mean   : 1.0000   Mean   :228.4  
    ##  3rd Qu.:4.000   3rd Qu.:6.000   3rd Qu.: 1.3594   3rd Qu.:300.0  
    ##  Max.   :7.000   Max.   :8.000   Max.   :22.5437   Max.   :300.0  
    ##  NA's   :2662    NA's   :370                                      
    ##       psu        
    ##  Min.   : 16294  
    ##  1st Qu.:214944  
    ##  Median :401089  
    ##  Mean   :414572  
    ##  3rd Qu.:573255  
    ##  Max.   :788430  
    ## 

``` r
# Before recoding my variables, I want to look at how the original responses are coded and determine how much missing data there is for each variable.

# Age

table(as_factor(YRBS$q1), useNA = "always")
```

    ## 
    ## 12 years old or younger            13 years old            14 years old 
    ##                      44                      33                    2569 
    ##            15 years old            16 years old            17 years old 
    ##                    5526                    5208                    4458 
    ##   18 years old or older                    <NA> 
    ##                    2167                      98

``` r
# Sex

table(as_factor(YRBS$q2), useNA = "always")
```

    ## 
    ## Female   Male   <NA> 
    ##   9884  10061    158

``` r
# Grade

table(as_factor(YRBS$q3), useNA = "always")
```

    ## 
    ##               9th grade              10th grade              11th grade 
    ##                    5680                    5410                    4811 
    ##              12th grade Ungraded or other grade                    <NA> 
    ##                    3961                      48                     193

``` r
# Current mental health

table(as_factor(YRBS$q84), useNA = "always")
```

    ## 
    ##            Never           Rarely        Sometimes Most of the time 
    ##             2838             3308             4751             3377 
    ##           Always             <NA> 
    ##             1431             4398

``` r
# Sleep duration

table(as_factor(YRBS$q85), useNA = "always")
```

    ## 
    ##  4 or less hours          5 hours          6 hours          7 hours 
    ##             1666             2562             4342             4865 
    ##          8 hours          9 hours 10 or more hours             <NA> 
    ##             3009              733              264             2662

``` r
# Race and ethnicity

table(as_factor(YRBS$raceeth), useNA = "always")
```

    ## 
    ##   Am Indian/Alaska Native                     Asian Black or African American 
    ##                      1334                       995                      1791 
    ##  Native Hawaiian/Other PI                     White         Hispanic / Latino 
    ##                       105                      9700                      1208 
    ##       Multiple - Hispanic   Multiple - Non-Hispanic                      <NA> 
    ##                      2786                      1814                       370

``` r
# Survey design variables

summary(YRBS$weight)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##  0.0023  0.1532  0.4143  1.0000  1.3594 22.5437

``` r
summary(YRBS$stratum)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##   101.0   201.0   212.0   228.4   300.0   300.0

``` r
summary(YRBS$psu)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##   16294  214944  401089  414572  573255  788430

``` r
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

    ##         Variable Missing_N Missing_Percent
    ## q1            q1        98            0.49
    ## q2            q2       158            0.79
    ## q3            q3       193            0.96
    ## q84          q84      4398           21.88
    ## q85          q85      2662           13.24
    ## raceeth  raceeth       370            1.84
    ## weight    weight         0            0.00
    ## stratum  stratum         0            0.00
    ## psu          psu         0            0.00

``` r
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
```

    ## 
    ## Fewer than 8 hours           8+ hours               <NA> 
    ##              13435               4006               2662

``` r
table(
  YRBS$q85,
  YRBS$adequate_sleep,
  useNA = "always"
)
```

    ##       
    ##        Fewer than 8 hours 8+ hours <NA>
    ##   1                  1666        0    0
    ##   2                  2562        0    0
    ##   3                  4342        0    0
    ##   4                  4865        0    0
    ##   5                     0     3009    0
    ##   6                     0      733    0
    ##   7                     0      264    0
    ##   <NA>                  0        0 2662

``` r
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
```

    ## 
    ##     0     1  <NA> 
    ## 10897  4808  4398

``` r
table(
  YRBS$q84,
  YRBS$poor_mental_health,
  useNA = "always"
)
```

    ##       
    ##           0    1 <NA>
    ##   1    2838    0    0
    ##   2    3308    0    0
    ##   3    4751    0    0
    ##   4       0 3377    0
    ##   5       0 1431    0
    ##   <NA>    0    0 4398

``` r
# Age

# I am restricting my sample to students aged  14 and older.

# Since the YRBS combines students aged 18 and older into one category, I cannot restrict my sample to exactly ages 14 through 18.

YRBS$age <- factor(
  as.numeric(YRBS$q1),
  levels = c(3, 4, 5, 6, 7),
  labels = c("14", "15", "16", "17", "18 or older")
)

table(YRBS$age, useNA = "always")
```

    ## 
    ##          14          15          16          17 18 or older        <NA> 
    ##        2569        5526        5208        4458        2167         175

``` r
# Sex

# Here I am recoding sex into two categories,
# with female as my reference group.

YRBS$sex <- factor(
  as.numeric(YRBS$q2),
  levels = c(1, 2),
  labels = c("Female", "Male")
)

table(YRBS$sex, useNA = "always")
```

    ## 
    ## Female   Male   <NA> 
    ##   9884  10061    158

``` r
# Grade

# I am restricting grade level to students in grades 9 through 12, with 9th grade as my reference group.

YRBS$grade <- factor(
  as.numeric(YRBS$q3),
  levels = c(1, 2, 3, 4),
  labels = c("9th", "10th", "11th", "12th")
)

table(YRBS$grade, useNA = "always")
```

    ## 
    ##  9th 10th 11th 12th <NA> 
    ## 5680 5410 4811 3961  241

``` r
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
```

    ## 
    ##                               White    American Indian or Alaska Native 
    ##                                9700                                1334 
    ##                               Asian           Black or African American 
    ##                                 995                                1791 
    ## Native Hawaiian or Pacific Islander                  Hispanic or Latino 
    ##                                 105                                1208 
    ##                Multiracial Hispanic            Multiracial Non-Hispanic 
    ##                                2786                                1814 
    ##                                <NA> 
    ##                                 370

``` r
table(
  YRBS$raceeth,
  YRBS$race_ethnicity,
  useNA = "always"
)
```

    ##       
    ##        White American Indian or Alaska Native Asian Black or African American
    ##   1        0                             1334     0                         0
    ##   2        0                                0   995                         0
    ##   3        0                                0     0                      1791
    ##   4        0                                0     0                         0
    ##   5     9700                                0     0                         0
    ##   6        0                                0     0                         0
    ##   7        0                                0     0                         0
    ##   8        0                                0     0                         0
    ##   <NA>     0                                0     0                         0
    ##       
    ##        Native Hawaiian or Pacific Islander Hispanic or Latino
    ##   1                                      0                  0
    ##   2                                      0                  0
    ##   3                                      0                  0
    ##   4                                    105                  0
    ##   5                                      0                  0
    ##   6                                      0               1208
    ##   7                                      0                  0
    ##   8                                      0                  0
    ##   <NA>                                   0                  0
    ##       
    ##        Multiracial Hispanic Multiracial Non-Hispanic <NA>
    ##   1                       0                        0    0
    ##   2                       0                        0    0
    ##   3                       0                        0    0
    ##   4                       0                        0    0
    ##   5                       0                        0    0
    ##   6                       0                        0    0
    ##   7                    2786                        0    0
    ##   8                       0                     1814    0
    ##   <NA>                    0                        0  370

``` r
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
```

    ##   Original_Sample Final_Sample Excluded Percent_Retained
    ## 1           20103        14371     5732            71.49

``` r
summary(YRBS_final)
```

    ##        q1              q2              q3             q84       
    ##  Min.   :3.000   Min.   :1.000   Min.   :1.000   Min.   :1.000  
    ##  1st Qu.:4.000   1st Qu.:1.000   1st Qu.:1.000   1st Qu.:2.000  
    ##  Median :5.000   Median :2.000   Median :2.000   Median :3.000  
    ##  Mean   :4.964   Mean   :1.503   Mean   :2.423   Mean   :2.838  
    ##  3rd Qu.:6.000   3rd Qu.:2.000   3rd Qu.:3.000   3rd Qu.:4.000  
    ##  Max.   :7.000   Max.   :2.000   Max.   :4.000   Max.   :5.000  
    ##                                                                 
    ##       q85           raceeth          weight           stratum     
    ##  Min.   :1.000   Min.   :1.000   Min.   : 0.0026   Min.   :101.0  
    ##  1st Qu.:3.000   1st Qu.:5.000   1st Qu.: 0.1833   1st Qu.:113.0  
    ##  Median :4.000   Median :5.000   Median : 0.5599   Median :211.0  
    ##  Mean   :3.451   Mean   :5.014   Mean   : 1.1370   Mean   :217.5  
    ##  3rd Qu.:4.000   3rd Qu.:6.000   3rd Qu.: 1.6352   3rd Qu.:300.0  
    ##  Max.   :7.000   Max.   :8.000   Max.   :22.5437   Max.   :300.0  
    ##                                                                   
    ##       psu                    adequate_sleep  poor_mental_health
    ##  Min.   : 16294   Fewer than 8 hours:11144   Min.   :0.000     
    ##  1st Qu.:272017   8+ hours          : 3227   1st Qu.:0.000     
    ##  Median :344677                              Median :0.000     
    ##  Mean   :385408                              Mean   :0.311     
    ##  3rd Qu.:543117                              3rd Qu.:1.000     
    ##  Max.   :788430                              Max.   :1.000     
    ##                                                                
    ##           age           sex        grade     
    ##  14         :1722   Female:7147   9th :3689  
    ##  15         :3745   Male  :7224   10th:3985  
    ##  16         :3872                 11th:3622  
    ##  17         :3388                 12th:3075  
    ##  18 or older:1644                            
    ##                                              
    ##                                              
    ##                           race_ethnicity included      
    ##  White                           :7054   Mode:logical  
    ##  Multiracial Hispanic            :2146   TRUE:14371    
    ##  Black or African American       :1548                 
    ##  Multiracial Non-Hispanic        :1327                 
    ##  American Indian or Alaska Native: 937                 
    ##  Hispanic or Latino              : 684                 
    ##  (Other)                         : 675

``` r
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

    ##                age                sex              grade     race_ethnicity 
    ##                  0                  0                  0                  0 
    ##     adequate_sleep poor_mental_health 
    ##                  0                  0

``` r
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
```

    ## Stratified 1 - level Cluster Sampling design (with replacement)
    ## With (84) clusters.
    ## subset(YRBS_full_survey, included == TRUE)
    ## Probabilities:
    ##      Min.   1st Qu.    Median      Mean   3rd Qu.      Max. 
    ##   0.04436   0.61155   1.78603  14.32391   5.45554 384.61538 
    ## Stratum Sizes: 
    ##             101 102 103 104 111 112 113  201 202 203 204  211 212 213 214  300
    ## obs        1040 297 359 373 347 707 492 1608 212 190 374 1828 470 285 266 5523
    ## design.PSU    3   3   2   3   2   3   3    9   2   2   2    5   4   2   3   41
    ## actual.PSU    3   3   2   3   2   3   3    9   1   2   2    5   4   2   3   37
    ## Data variables:
    ##  [1] "q1"                 "q2"                 "q3"                
    ##  [4] "q84"                "q85"                "raceeth"           
    ##  [7] "weight"             "stratum"            "psu"               
    ## [10] "adequate_sleep"     "poor_mental_health" "age"               
    ## [13] "sex"                "grade"              "race_ethnicity"    
    ## [16] "included"

``` r
degf(YRBS_survey)
```

    ## [1] 68

``` r
# Next I am looking at the number of participants  in each category of my study variables.

# These are the actual counts from my analytic sample.

table(YRBS_final$age)
```

    ## 
    ##          14          15          16          17 18 or older 
    ##        1722        3745        3872        3388        1644

``` r
table(YRBS_final$sex)
```

    ## 
    ## Female   Male 
    ##   7147   7224

``` r
table(YRBS_final$grade)
```

    ## 
    ##  9th 10th 11th 12th 
    ## 3689 3985 3622 3075

``` r
table(YRBS_final$race_ethnicity)
```

    ## 
    ##                               White    American Indian or Alaska Native 
    ##                                7054                                 937 
    ##                               Asian           Black or African American 
    ##                                 618                                1548 
    ## Native Hawaiian or Pacific Islander                  Hispanic or Latino 
    ##                                  57                                 684 
    ##                Multiracial Hispanic            Multiracial Non-Hispanic 
    ##                                2146                                1327

``` r
table(YRBS_final$adequate_sleep)
```

    ## 
    ## Fewer than 8 hours           8+ hours 
    ##              11144               3227

``` r
table(YRBS_final$poor_mental_health)
```

    ## 
    ##    0    1 
    ## 9902 4469

``` r
# I am calculating weighted percentages for each of my study variables to describe the population represented by the national YRBS.

# Age

prop.table(
  svytable(~age, YRBS_survey)
) * 100
```

    ## age
    ##          14          15          16          17 18 or older 
    ##    12.16356    24.92478    26.13638    24.64895    12.12633

``` r
# Sex

prop.table(
  svytable(~sex, YRBS_survey)
) * 100
```

    ## sex
    ##   Female     Male 
    ## 48.14507 51.85493

``` r
# Grade

prop.table(
  svytable(~grade, YRBS_survey)
) * 100
```

    ## grade
    ##      9th     10th     11th     12th 
    ## 25.64938 26.00481 23.98427 24.36154

``` r
# Race and ethnicity

prop.table(
  svytable(~race_ethnicity, YRBS_survey)
) * 100
```

    ## race_ethnicity
    ##                               White    American Indian or Alaska Native 
    ##                          47.5086810                           0.3511339 
    ##                               Asian           Black or African American 
    ##                           3.9511098                          14.3758119 
    ## Native Hawaiian or Pacific Islander                  Hispanic or Latino 
    ##                           0.2204198                           7.7204950 
    ##                Multiracial Hispanic            Multiracial Non-Hispanic 
    ##                          20.1999193                           5.6724292

``` r
# Sleep duration

prop.table(
  svytable(~adequate_sleep, YRBS_survey)
) * 100
```

    ## adequate_sleep
    ## Fewer than 8 hours           8+ hours 
    ##           77.06181           22.93819

``` r
# Current mental health

prop.table(
  svytable(~poor_mental_health, YRBS_survey)
) * 100
```

    ## poor_mental_health
    ##        0        1 
    ## 71.09149 28.90851

``` r
# I want to examine the distribution of poor current  mental health across my two sleep duration groups.

# I am first examining the unweighted counts.

# Bivariate Analysis
table(
  YRBS_final$adequate_sleep,
  YRBS_final$poor_mental_health
)
```

    ##                     
    ##                         0    1
    ##   Fewer than 8 hours 7325 3819
    ##   8+ hours           2577  650

``` r
# I am calculating unweighted row percentages.

prop.table(
  table(
    YRBS_final$adequate_sleep,
    YRBS_final$poor_mental_health
  ),
  margin = 1
) * 100
```

    ##                     
    ##                             0        1
    ##   Fewer than 8 hours 65.73044 34.26956
    ##   8+ hours           79.85745 20.14255

``` r
# I am now calculating survey-weighted row percentages.

prop.table(
  svytable(
    ~adequate_sleep + poor_mental_health,
    YRBS_survey
  ),
  margin = 1
) * 100
```

    ##                     poor_mental_health
    ## adequate_sleep              0        1
    ##   Fewer than 8 hours 67.91963 32.08037
    ##   8+ hours           81.74750 18.25250

``` r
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
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
sleep_prevalence
```

    ##                        adequate_sleep poor_mental_health      ci_l      ci_u
    ## Fewer than 8 hours Fewer than 8 hours          0.3208037 0.2968420 0.3447654
    ## 8+ hours                     8+ hours          0.1825250 0.1623123 0.2027378

``` r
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
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
pearson_test
```

    ## 
    ##  Pearson's X^2: Rao & Scott adjustment
    ## 
    ## data:  svychisq(~adequate_sleep + poor_mental_health, design = YRBS_survey,     statistic = "Chisq")
    ## X-squared = 236.35, df = 1, p-value < 2.2e-16

``` r
# I am using a significance level of 0.05.

pearson_test$p.value
```

    ##    X-squared 
    ## 3.929364e-20

``` r
# I am using an adjusted Wald test as my primary bivariate test to examine the association between sleep duration and poor current mental health.

## I want to compare these findings with the results from my survey-adjusted Pearson chi-square test.

wald_test <- svychisq(
  ~adequate_sleep + poor_mental_health,
  design = YRBS_survey,
  statistic = "adjWald"
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
wald_test
```

    ## 
    ##  Design-based Wald test of association
    ## 
    ## data:  svychisq(~adequate_sleep + poor_mental_health, design = YRBS_survey,     statistic = "adjWald")
    ## F = 34.939, ndf = 1, ddf = 68, p-value = 1.216e-07

``` r
wald_test$p.value
```

    ##              [,1]
    ## [1,] 1.216076e-07

``` r
## Before running my logistic regression models, I want to check that I have enough observations across the categories of my predictors and outcome. I am particularly interested in whether any of my race and ethnicity categories have small counts.

# Logistic Regression 
table(
  YRBS_final$adequate_sleep,
  YRBS_final$poor_mental_health
)
```

    ##                     
    ##                         0    1
    ##   Fewer than 8 hours 7325 3819
    ##   8+ hours           2577  650

``` r
table(
  YRBS_final$sex,
  YRBS_final$poor_mental_health
)
```

    ##         
    ##             0    1
    ##   Female 4152 2995
    ##   Male   5750 1474

``` r
table(
  YRBS_final$grade,
  YRBS_final$poor_mental_health
)
```

    ##       
    ##           0    1
    ##   9th  2568 1121
    ##   10th 2726 1259
    ##   11th 2466 1156
    ##   12th 2142  933

``` r
table(
  YRBS_final$race_ethnicity,
  YRBS_final$poor_mental_health
)
```

    ##                                      
    ##                                          0    1
    ##   White                               4745 2309
    ##   American Indian or Alaska Native     643  294
    ##   Asian                                474  144
    ##   Black or African American           1154  394
    ##   Native Hawaiian or Pacific Islander   41   16
    ##   Hispanic or Latino                   512  172
    ##   Multiracial Hispanic                1473  673
    ##   Multiracial Non-Hispanic             860  467

``` r
# I am first running an unadjusted logistic regression  to examine the association between adequate sleep and poor current mental health without controlling for demographic characteristics.

# I am using survey-weighted logistic regression to account for the complex survey design.

model1 <- svyglm(
  poor_mental_health ~ adequate_sleep,
  design = YRBS_survey,
  family = quasibinomial()
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
summary(model1)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

    ## 
    ## Call:
    ## svyglm(formula = poor_mental_health ~ adequate_sleep, design = YRBS_survey, 
    ##     family = quasibinomial())
    ## 
    ## Survey design:
    ## subset(YRBS_full_survey, included == TRUE)
    ## 
    ## Coefficients:
    ##                        Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)            -0.75008    0.05611 -13.368  < 2e-16 ***
    ## adequate_sleep8+ hours -0.74925    0.08276  -9.053 3.07e-13 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## (Dispersion parameter for quasibinomial family taken to be 1.00007)
    ## 
    ## Number of Fisher Scoring iterations: 4

``` r
# I am converting my regression coefficients into odds ratios.

exp(coef(model1))
```

    ##            (Intercept) adequate_sleep8+ hours 
    ##              0.4723284              0.4727199

``` r
# I am calculating the 95% confidence intervals.

exp(confint(model1))
```

    ##                            2.5 %    97.5 %
    ## (Intercept)            0.4222847 0.5283026
    ## adequate_sleep8+ hours 0.4007396 0.5576291

``` r
# I am now adding sex, grade, and race and ethnicity to my logistic regression model.

# I want to see whether the association between adequate sleep and poor current mental health is still the same after adjusting for these covariates

model2 <- svyglm(
  poor_mental_health ~ adequate_sleep +
    sex + grade + race_ethnicity,
  design = YRBS_survey,
  family = quasibinomial()
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
summary(model2)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

    ## 
    ## Call:
    ## svyglm(formula = poor_mental_health ~ adequate_sleep + sex + 
    ##     grade + race_ethnicity, design = YRBS_survey, family = quasibinomial())
    ## 
    ## Survey design:
    ## subset(YRBS_full_survey, included == TRUE)
    ## 
    ## Coefficients:
    ##                                                   Estimate Std. Error t value
    ## (Intercept)                                       -0.11818    0.10135  -1.166
    ## adequate_sleep8+ hours                            -0.75940    0.08861  -8.570
    ## sexMale                                           -1.03501    0.06761 -15.308
    ## grade10th                                          0.02955    0.10001   0.295
    ## grade11th                                          0.06702    0.12097   0.554
    ## grade12th                                         -0.09479    0.07290  -1.300
    ## race_ethnicityAmerican Indian or Alaska Native     0.77219    0.60559   1.275
    ## race_ethnicityAsian                               -0.51264    0.18483  -2.774
    ## race_ethnicityBlack or African American           -0.31530    0.11545  -2.731
    ## race_ethnicityNative Hawaiian or Pacific Islander -0.57331    0.64910  -0.883
    ## race_ethnicityHispanic or Latino                  -0.57209    0.13846  -4.132
    ## race_ethnicityMultiracial Hispanic                -0.22170    0.10179  -2.178
    ## race_ethnicityMultiracial Non-Hispanic            -0.06066    0.13015  -0.466
    ##                                                   Pr(>|t|)    
    ## (Intercept)                                       0.248544    
    ## adequate_sleep8+ hours                            8.99e-12 ***
    ## sexMale                                            < 2e-16 ***
    ## grade10th                                         0.768751    
    ## grade11th                                         0.581781    
    ## grade12th                                         0.198820    
    ## race_ethnicityAmerican Indian or Alaska Native    0.207538    
    ## race_ethnicityAsian                               0.007518 ** 
    ## race_ethnicityBlack or African American           0.008428 ** 
    ## race_ethnicityNative Hawaiian or Pacific Islander 0.380882    
    ## race_ethnicityHispanic or Latino                  0.000121 ***
    ## race_ethnicityMultiracial Hispanic                0.033641 *  
    ## race_ethnicityMultiracial Non-Hispanic            0.642938    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## (Dispersion parameter for quasibinomial family taken to be 1.00275)
    ## 
    ## Number of Fisher Scoring iterations: 4

``` r
# I am calculating the adjusted odds ratios.

exp(coef(model2))
```

    ##                                       (Intercept) 
    ##                                         0.8885372 
    ##                            adequate_sleep8+ hours 
    ##                                         0.4679457 
    ##                                           sexMale 
    ##                                         0.3552223 
    ##                                         grade10th 
    ##                                         1.0299880 
    ##                                         grade11th 
    ##                                         1.0693160 
    ##                                         grade12th 
    ##                                         0.9095613 
    ##    race_ethnicityAmerican Indian or Alaska Native 
    ##                                         2.1645051 
    ##                               race_ethnicityAsian 
    ##                                         0.5989118 
    ##           race_ethnicityBlack or African American 
    ##                                         0.7295734 
    ## race_ethnicityNative Hawaiian or Pacific Islander 
    ##                                         0.5636547 
    ##                  race_ethnicityHispanic or Latino 
    ##                                         0.5643458 
    ##                race_ethnicityMultiracial Hispanic 
    ##                                         0.8011573 
    ##            race_ethnicityMultiracial Non-Hispanic 
    ##                                         0.9411393

``` r
# I am calculating the 95% confidence intervals.

exp(confint(model2))
```

    ##                                                       2.5 %    97.5 %
    ## (Intercept)                                       0.7252713 1.0885561
    ## adequate_sleep8+ hours                            0.3918374 0.5588369
    ## sexMale                                           0.3102249 0.4067464
    ## grade10th                                         0.8429910 1.2584656
    ## grade11th                                         0.8391905 1.3625472
    ## grade12th                                         0.7859760 1.0525790
    ## race_ethnicityAmerican Indian or Alaska Native    0.6434210 7.2815199
    ## race_ethnicityAsian                               0.4135802 0.8672934
    ## race_ethnicityBlack or African American           0.5789316 0.9194132
    ## race_ethnicityNative Hawaiian or Pacific Islander 0.1535666 2.0688524
    ## race_ethnicityHispanic or Latino                  0.4276505 0.7447346
    ## race_ethnicityMultiracial Hispanic                0.6533670 0.9823775
    ## race_ethnicityMultiracial Non-Hispanic            0.7251475 1.2214662

``` r
# Here I am organizing the odds ratios, confidence intervals, and p-values from both regression models so that I can compare my results.

# Unadjusted model

unadjusted_results <- data.frame(
  Variable = names(coef(model1)),
  OR = exp(coef(model1)),
  Lower_CI = exp(confint(model1)[, 1]),
  Upper_CI = exp(confint(model1)[, 2]),
  P_Value = summary(model1)$coefficients[, 4]
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
unadjusted_results
```

    ##                                      Variable        OR  Lower_CI  Upper_CI
    ## (Intercept)                       (Intercept) 0.4723284 0.4222847 0.5283026
    ## adequate_sleep8+ hours adequate_sleep8+ hours 0.4727199 0.4007396 0.5576291
    ##                             P_Value
    ## (Intercept)            1.407674e-20
    ## adequate_sleep8+ hours 3.073096e-13

``` r
# Adjusted model

adjusted_results <- data.frame(
  Variable = names(coef(model2)),
  OR = exp(coef(model2)),
  Lower_CI = exp(confint(model2)[, 1]),
  Upper_CI = exp(confint(model2)[, 2]),
  P_Value = summary(model2)$coefficients[, 4]
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
adjusted_results
```

    ##                                                                                            Variable
    ## (Intercept)                                                                             (Intercept)
    ## adequate_sleep8+ hours                                                       adequate_sleep8+ hours
    ## sexMale                                                                                     sexMale
    ## grade10th                                                                                 grade10th
    ## grade11th                                                                                 grade11th
    ## grade12th                                                                                 grade12th
    ## race_ethnicityAmerican Indian or Alaska Native       race_ethnicityAmerican Indian or Alaska Native
    ## race_ethnicityAsian                                                             race_ethnicityAsian
    ## race_ethnicityBlack or African American                     race_ethnicityBlack or African American
    ## race_ethnicityNative Hawaiian or Pacific Islander race_ethnicityNative Hawaiian or Pacific Islander
    ## race_ethnicityHispanic or Latino                                   race_ethnicityHispanic or Latino
    ## race_ethnicityMultiracial Hispanic                               race_ethnicityMultiracial Hispanic
    ## race_ethnicityMultiracial Non-Hispanic                       race_ethnicityMultiracial Non-Hispanic
    ##                                                          OR  Lower_CI  Upper_CI
    ## (Intercept)                                       0.8885372 0.7252713 1.0885561
    ## adequate_sleep8+ hours                            0.4679457 0.3918374 0.5588369
    ## sexMale                                           0.3552223 0.3102249 0.4067464
    ## grade10th                                         1.0299880 0.8429910 1.2584656
    ## grade11th                                         1.0693160 0.8391905 1.3625472
    ## grade12th                                         0.9095613 0.7859760 1.0525790
    ## race_ethnicityAmerican Indian or Alaska Native    2.1645051 0.6434210 7.2815199
    ## race_ethnicityAsian                               0.5989118 0.4135802 0.8672934
    ## race_ethnicityBlack or African American           0.7295734 0.5789316 0.9194132
    ## race_ethnicityNative Hawaiian or Pacific Islander 0.5636547 0.1535666 2.0688524
    ## race_ethnicityHispanic or Latino                  0.5643458 0.4276505 0.7447346
    ## race_ethnicityMultiracial Hispanic                0.8011573 0.6533670 0.9823775
    ## race_ethnicityMultiracial Non-Hispanic            0.9411393 0.7251475 1.2214662
    ##                                                        P_Value
    ## (Intercept)                                       2.485438e-01
    ## adequate_sleep8+ hours                            8.992731e-12
    ## sexMale                                           1.145710e-21
    ## grade10th                                         7.687515e-01
    ## grade11th                                         5.817814e-01
    ## grade12th                                         1.988195e-01
    ## race_ethnicityAmerican Indian or Alaska Native    2.075384e-01
    ## race_ethnicityAsian                               7.518402e-03
    ## race_ethnicityBlack or African American           8.427999e-03
    ## race_ethnicityNative Hawaiian or Pacific Islander 3.808822e-01
    ## race_ethnicityHispanic or Latino                  1.213064e-04
    ## race_ethnicityMultiracial Hispanic                3.364099e-02
    ## race_ethnicityMultiracial Non-Hispanic            6.429380e-01

``` r
# I want to compare the unadjusted and adjusted odds ratios for my exposure variable.

sleep_term <- "adequate_sleep8+ hours"

exp(coef(model1)[sleep_term])
```

    ## adequate_sleep8+ hours 
    ##              0.4727199

``` r
exp(coef(model2)[sleep_term])
```

    ## adequate_sleep8+ hours 
    ##              0.4679457

``` r
# I am using Wald tests to examine the statistical significance of the predictors in my models.

# I also want to examine whether grade and race and ethnicity are significant predictors overall.

# Unadjusted sleep duration

wald_unadjusted <- regTermTest(
  model1,
  ~adequate_sleep,
  method = "Wald"
)

wald_unadjusted
```

    ## Wald test for adequate_sleep
    ##  in svyglm(formula = poor_mental_health ~ adequate_sleep, design = YRBS_survey, 
    ##     family = quasibinomial())
    ## F =  81.96108  on  1  and  67  df: p= 3.0731e-13

``` r
# Adjusted sleep duration

wald_adjusted <- regTermTest(
  model2,
  ~adequate_sleep,
  method = "Wald"
)

wald_adjusted
```

    ## Wald test for adequate_sleep
    ##  in svyglm(formula = poor_mental_health ~ adequate_sleep + sex + 
    ##     grade + race_ethnicity, design = YRBS_survey, family = quasibinomial())
    ## F =  73.44936  on  1  and  56  df: p= 8.9927e-12

``` r
# Sex

wald_sex <- regTermTest(
  model2,
  ~sex,
  method = "Wald"
)

wald_sex
```

    ## Wald test for sex
    ##  in svyglm(formula = poor_mental_health ~ adequate_sleep + sex + 
    ##     grade + race_ethnicity, design = YRBS_survey, family = quasibinomial())
    ## F =  234.3272  on  1  and  56  df: p= < 2.22e-16

``` r
# Grade

wald_grade <- regTermTest(
  model2,
  ~grade,
  method = "Wald"
)

wald_grade
```

    ## Wald test for grade
    ##  in svyglm(formula = poor_mental_health ~ adequate_sleep + sex + 
    ##     grade + race_ethnicity, design = YRBS_survey, family = quasibinomial())
    ## F =  2.126868  on  3  and  56  df: p= 0.10705

``` r
# Race and ethnicity

wald_race <- regTermTest(
  model2,
  ~race_ethnicity,
  method = "Wald"
)

wald_race
```

    ## Wald test for race_ethnicity
    ##  in svyglm(formula = poor_mental_health ~ adequate_sleep + sex + 
    ##     grade + race_ethnicity, design = YRBS_survey, family = quasibinomial())
    ## F =  4.223283  on  7  and  56  df: p= 0.00084117

``` r
# I will keep all my original covariates regardless of their individual statistical significance.
```

``` r
# I need to check whether any of my independent variables are highly related to one another.

# Since my model includes categorical predictors with multiple levels, I am using generalized variance inflation factors (GVIF).

vif_results <- car::vif(model2)

vif_results
```

    ##                     GVIF Df GVIF^(1/(2*Df))
    ## adequate_sleep  1.688997  1        1.299614
    ## sex             1.374899  1        1.172561
    ## grade          10.155819  3        1.471587
    ## race_ethnicity 12.901914  7        1.200418

``` r
# I will examine the adjusted GVIF values to determine whether the model meets the assumption of multicollinearity.
```

``` r
# I need to check that my outcome is binary and that I have enough observations with and without poor current mental health.

table(YRBS_final$poor_mental_health)
```

    ## 
    ##    0    1 
    ## 9902 4469

``` r
nrow(YRBS_final)
```

    ## [1] 14371

``` r
sum(YRBS_final$poor_mental_health == 1)
```

    ## [1] 4469

``` r
sum(YRBS_final$poor_mental_health == 0)
```

    ## [1] 9902

``` r
# I also want to make sure that both of my logistic regression models converged successfully.

model1$converged
```

    ## [1] TRUE

``` r
model2$converged
```

    ## [1] TRUE

``` r
# I am examining the regression coefficients and standard errors for unusually large estimates.

coef(model2)
```

    ##                                       (Intercept) 
    ##                                       -0.11817871 
    ##                            adequate_sleep8+ hours 
    ##                                       -0.75940301 
    ##                                           sexMale 
    ##                                       -1.03501150 
    ##                                         grade10th 
    ##                                        0.02954711 
    ##                                         grade11th 
    ##                                        0.06701921 
    ##                                         grade12th 
    ##                                       -0.09479288 
    ##    race_ethnicityAmerican Indian or Alaska Native 
    ##                                        0.77219176 
    ##                               race_ethnicityAsian 
    ##                                       -0.51264089 
    ##           race_ethnicityBlack or African American 
    ##                                       -0.31529528 
    ## race_ethnicityNative Hawaiian or Pacific Islander 
    ##                                       -0.57331343 
    ##                  race_ethnicityHispanic or Latino 
    ##                                       -0.57208813 
    ##                race_ethnicityMultiracial Hispanic 
    ##                                       -0.22169795 
    ##            race_ethnicityMultiracial Non-Hispanic 
    ##                                       -0.06066413

``` r
summary(model2)$coefficients
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

    ##                                                      Estimate Std. Error
    ## (Intercept)                                       -0.11817871 0.10135119
    ## adequate_sleep8+ hours                            -0.75940301 0.08860910
    ## sexMale                                           -1.03501150 0.06761356
    ## grade10th                                          0.02954711 0.10001097
    ## grade11th                                          0.06701921 0.12097233
    ## grade12th                                         -0.09479288 0.07289997
    ## race_ethnicityAmerican Indian or Alaska Native     0.77219176 0.60559265
    ## race_ethnicityAsian                               -0.51264089 0.18483197
    ## race_ethnicityBlack or African American           -0.31529528 0.11545075
    ## race_ethnicityNative Hawaiian or Pacific Islander -0.57331343 0.64910198
    ## race_ethnicityHispanic or Latino                  -0.57208813 0.13845603
    ## race_ethnicityMultiracial Hispanic                -0.22169795 0.10179421
    ## race_ethnicityMultiracial Non-Hispanic            -0.06066413 0.13014713
    ##                                                       t value     Pr(>|t|)
    ## (Intercept)                                        -1.1660318 2.485438e-01
    ## adequate_sleep8+ hours                             -8.5702603 8.992731e-12
    ## sexMale                                           -15.3077507 1.145710e-21
    ## grade10th                                           0.2954387 7.687515e-01
    ## grade11th                                           0.5540044 5.817814e-01
    ## grade12th                                          -1.3003143 1.988195e-01
    ## race_ethnicityAmerican Indian or Alaska Native      1.2751009 2.075384e-01
    ## race_ethnicityAsian                                -2.7735510 7.518402e-03
    ## race_ethnicityBlack or African American            -2.7309937 8.427999e-03
    ## race_ethnicityNative Hawaiian or Pacific Islander  -0.8832409 3.808822e-01
    ## race_ethnicityHispanic or Latino                   -4.1319120 1.213064e-04
    ## race_ethnicityMultiracial Hispanic                 -2.1779035 3.364099e-02
    ## race_ethnicityMultiracial Non-Hispanic             -0.4661196 6.429380e-01

``` r
# Finally, I am checking the number of PSUs within each sampling stratum before and after restricting my analytic sample.

YRBS_design_data %>%
  group_by(stratum) %>%
  summarise(
    Number_of_PSUs = n_distinct(psu)
  )
```

    ## # A tibble: 16 × 2
    ##    stratum Number_of_PSUs
    ##      <dbl>          <int>
    ##  1     101              3
    ##  2     102              3
    ##  3     103              2
    ##  4     104              3
    ##  5     111              2
    ##  6     112              3
    ##  7     113              3
    ##  8     201              9
    ##  9     202              2
    ## 10     203              2
    ## 11     204              2
    ## 12     211              5
    ## 13     212              4
    ## 14     213              2
    ## 15     214              3
    ## 16     300             41

``` r
YRBS_final %>%
  group_by(stratum) %>%
  summarise(
    Number_of_PSUs = n_distinct(psu)
  )
```

    ## # A tibble: 16 × 2
    ##    stratum Number_of_PSUs
    ##      <dbl>          <int>
    ##  1     101              3
    ##  2     102              3
    ##  3     103              2
    ##  4     104              3
    ##  5     111              2
    ##  6     112              3
    ##  7     113              3
    ##  8     201              9
    ##  9     202              1
    ## 10     203              2
    ## 11     204              2
    ## 12     211              5
    ## 13     212              4
    ## 14     213              2
    ## 15     214              3
    ## 16     300             37

``` r
# All of my predictors are categorical, so I don't need to assess linearity of the logit for continuous predictors.

### I have accounted for clustering through my complex survey design and logistic regression does not require normally distributed predictors or residuals.
```

``` r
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
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
summary(model3)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

    ## 
    ## Call:
    ## svyglm(formula = poor_mental_health ~ adequate_sleep + sex + 
    ##     grade + race_ethnicity, design = YRBS_survey, family = quasibinomial())
    ## 
    ## Survey design:
    ## subset(YRBS_full_survey, included == TRUE)
    ## 
    ## Coefficients:
    ##                                                   Estimate Std. Error t value
    ## (Intercept)                                       -0.11818    0.10409  -1.135
    ## adequate_sleep8+ hours                            -0.75940    0.09149  -8.300
    ## sexMale                                           -1.03501    0.06981 -14.826
    ## grade10th                                          0.02955    0.10088   0.293
    ## grade11th                                          0.06702    0.12098   0.554
    ## grade12th                                         -0.09479    0.07014  -1.351
    ## race_ethnicityAmerican Indian or Alaska Native     0.77219    0.62361   1.238
    ## race_ethnicityAsian                               -0.51264    0.18836  -2.722
    ## race_ethnicityBlack or African American           -0.31530    0.11539  -2.732
    ## race_ethnicityNative Hawaiian or Pacific Islander -0.57331    0.67012  -0.856
    ## race_ethnicityHispanic or Latino                  -0.57209    0.13713  -4.172
    ## race_ethnicityMultiracial Hispanic                -0.22170    0.10272  -2.158
    ## race_ethnicityMultiracial Non-Hispanic            -0.06066    0.12868  -0.471
    ##                                                   Pr(>|t|)    
    ## (Intercept)                                       0.261043    
    ## adequate_sleep8+ hours                            2.48e-11 ***
    ## sexMale                                            < 2e-16 ***
    ## grade10th                                         0.770679    
    ## grade11th                                         0.581792    
    ## grade12th                                         0.181996    
    ## race_ethnicityAmerican Indian or Alaska Native    0.220785    
    ## race_ethnicityAsian                               0.008643 ** 
    ## race_ethnicityBlack or African American           0.008397 ** 
    ## race_ethnicityNative Hawaiian or Pacific Islander 0.395898    
    ## race_ethnicityHispanic or Latino                  0.000106 ***
    ## race_ethnicityMultiracial Hispanic                0.035216 *  
    ## race_ethnicityMultiracial Non-Hispanic            0.639162    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## (Dispersion parameter for quasibinomial family taken to be 1.00275)
    ## 
    ## Number of Fisher Scoring iterations: 4

``` r
exp(coef(model3))
```

    ##                                       (Intercept) 
    ##                                         0.8885372 
    ##                            adequate_sleep8+ hours 
    ##                                         0.4679457 
    ##                                           sexMale 
    ##                                         0.3552223 
    ##                                         grade10th 
    ##                                         1.0299880 
    ##                                         grade11th 
    ##                                         1.0693160 
    ##                                         grade12th 
    ##                                         0.9095613 
    ##    race_ethnicityAmerican Indian or Alaska Native 
    ##                                         2.1645051 
    ##                               race_ethnicityAsian 
    ##                                         0.5989118 
    ##           race_ethnicityBlack or African American 
    ##                                         0.7295734 
    ## race_ethnicityNative Hawaiian or Pacific Islander 
    ##                                         0.5636547 
    ##                  race_ethnicityHispanic or Latino 
    ##                                         0.5643458 
    ##                race_ethnicityMultiracial Hispanic 
    ##                                         0.8011573 
    ##            race_ethnicityMultiracial Non-Hispanic 
    ##                                         0.9411393

``` r
exp(confint(model3))
```

    ##                                                       2.5 %    97.5 %
    ## (Intercept)                                       0.7213099 1.0945344
    ## adequate_sleep8+ hours                            0.3895817 0.5620725
    ## sexMale                                           0.3088626 0.4085404
    ## grade10th                                         0.8415299 1.2606506
    ## grade11th                                         0.8391846 1.3625569
    ## grade12th                                         0.7903285 1.0467822
    ## race_ethnicityAmerican Indian or Alaska Native    0.6206132 7.5491187
    ## race_ethnicityAsian                               0.4106652 0.8734496
    ## race_ethnicityBlack or African American           0.5789994 0.9193055
    ## race_ethnicityNative Hawaiian or Pacific Islander 0.1472354 2.1578147
    ## race_ethnicityHispanic or Latino                  0.4287910 0.7427539
    ## race_ethnicityMultiracial Hispanic                0.6521508 0.9842095
    ## race_ethnicityMultiracial Non-Hispanic            0.7272823 1.2178807

``` r
# I am saving these results before returning to my original survey adjustment.

psu_results <- data.frame(
  OR = exp(coef(model3)[sleep_term]),
  Lower_CI = exp(confint(model3)[sleep_term, 1]),
  Upper_CI = exp(confint(model3)[sleep_term, 2]),
  P_Value = summary(model3)$coefficients[sleep_term, 4]
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
psu_results
```

    ##                               OR  Lower_CI  Upper_CI      P_Value
    ## adequate_sleep8+ hours 0.4679457 0.3895817 0.5620725 2.484306e-11

``` r
# I am returning to my original survey adjustment.

options(survey.lonely.psu = "adjust")

options(survey.adjust.domain.lonely = TRUE)
```

``` r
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
```

    ## race4
    ##                White                Black             Hispanic 
    ##             7763.071             2349.054             4562.285 
    ## Other or Multiracial 
    ##             1665.911

``` r
# I am rerunning my adjusted logistic regression  using the four broader categories.

model4 <- svyglm(
  poor_mental_health ~ adequate_sleep +
    sex + grade + race4,
  design = YRBS_survey,
  family = quasibinomial()
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
summary(model4)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

    ## 
    ## Call:
    ## svyglm(formula = poor_mental_health ~ adequate_sleep + sex + 
    ##     grade + race4, design = YRBS_survey, family = quasibinomial())
    ## 
    ## Survey design:
    ## update(YRBS_survey, race4 = factor(race4, levels = c("White", 
    ##     "Black", "Hispanic", "Other or Multiracial")))
    ## 
    ## Coefficients:
    ##                           Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)               -0.11912    0.09875  -1.206 0.232448    
    ## adequate_sleep8+ hours    -0.75962    0.08951  -8.486 7.29e-12 ***
    ## sexMale                   -1.02899    0.06688 -15.386  < 2e-16 ***
    ## grade10th                  0.02382    0.09934   0.240 0.811352    
    ## grade11th                  0.06253    0.12128   0.516 0.608024    
    ## grade12th                 -0.09077    0.07164  -1.267 0.210055    
    ## race4Black                -0.31485    0.11530  -2.731 0.008286 ** 
    ## race4Hispanic             -0.31303    0.08899  -3.518 0.000837 ***
    ## race4Other or Multiracial -0.20840    0.09408  -2.215 0.030562 *  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## (Dispersion parameter for quasibinomial family taken to be 1.003764)
    ## 
    ## Number of Fisher Scoring iterations: 4

``` r
exp(coef(model4))
```

    ##               (Intercept)    adequate_sleep8+ hours                   sexMale 
    ##                 0.8877001                 0.4678428                 0.3573676 
    ##                 grade10th                 grade11th                 grade12th 
    ##                 1.0241023                 1.0645289                 0.9132309 
    ##                race4Black             race4Hispanic race4Other or Multiracial 
    ##                 0.7298957                 0.7312299                 0.8118814

``` r
exp(confint(model4))
```

    ##                               2.5 %    97.5 %
    ## (Intercept)               0.7285826 1.0815678
    ## adequate_sleep8+ hours    0.3911460 0.5595786
    ## sexMale                   0.3126205 0.4085195
    ## grade10th                 0.8395396 1.2492388
    ## grade11th                 0.8352185 1.3567967
    ## grade12th                 0.7913088 1.0539384
    ## race4Black                0.5795550 0.9192359
    ## race4Hispanic             0.6119931 0.8736981
    ## race4Other or Multiracial 0.6726064 0.9799957

``` r
# I will keep my original eight race and ethnicity categories in my primary analysis.
```

``` r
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
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1
    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
sensitivity_results
```

    ##                            Model        OR  Lower_CI  Upper_CI      P_Value
    ## 1        Original Adjusted Model 0.4679457 0.3918374 0.5588369 8.992731e-12
    ## 2     Alternative PSU Adjustment 0.4679457 0.3895817 0.5620725 2.484306e-11
    ## 3 Four Race/Ethnicity Categories 0.4678428 0.3911460 0.5595786 7.290168e-12

``` r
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
```

    ## inclusionIncluded inclusionExcluded 
    ##          81.28296          18.71704

``` r
# I am comparing the weighted demographic distributions between the two groups.

# Age

age_comparison <- svyby(
  ~age,
  ~inclusion,
  YRBS_full_survey,
  svymean,
  na.rm = TRUE
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
age_comparison
```

    ##          inclusion     age14     age15     age16     age17 age18 or older
    ## Included  Included 0.1216356 0.2492478 0.2613638 0.2464895      0.1212633
    ## Excluded  Excluded 0.1238211 0.2759039 0.2590266 0.2388761      0.1023722
    ##             se.age14    se.age15    se.age16    se.age17 se.age18 or older
    ## Included 0.008662189 0.007261796 0.007053549 0.007691176       0.007474112
    ## Excluded 0.015175090 0.024820236 0.014859095 0.014727734       0.014705287

``` r
# Sex

sex_comparison <- svyby(
  ~sex,
  ~inclusion,
  YRBS_full_survey,
  svymean,
  na.rm = TRUE
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
sex_comparison
```

    ##          inclusion sexFemale   sexMale se.sexFemale se.sexMale
    ## Included  Included 0.4814507 0.5185493   0.01257433 0.01257433
    ## Excluded  Excluded 0.4793889 0.5206111   0.01275013 0.01275013

``` r
# Grade

grade_comparison <- svyby(
  ~grade,
  ~inclusion,
  YRBS_full_survey,
  svymean,
  na.rm = TRUE
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
grade_comparison
```

    ##          inclusion  grade9th grade10th grade11th grade12th se.grade9th
    ## Included  Included 0.2564938 0.2600481 0.2398427 0.2436154 0.008321106
    ## Excluded  Excluded 0.3042507 0.2491895 0.2569944 0.1895654 0.044635104
    ##          se.grade10th se.grade11th se.grade12th
    ## Included  0.009381831  0.008964937   0.01101020
    ## Excluded  0.020028951  0.037357783   0.02854642

``` r
# Race and ethnicity

race_comparison <- svyby(
  ~race_ethnicity,
  ~inclusion,
  YRBS_full_survey,
  svymean,
  na.rm = TRUE
)
```

    ## Warning in onestrat(`attr<-`(x[index, , drop = FALSE], "recentering",
    ## recentering), : Stratum (202) has only one PSU at stage 1

``` r
race_comparison
```

    ##          inclusion race_ethnicityWhite
    ## Included  Included           0.4750868
    ## Excluded  Excluded           0.5114696
    ##          race_ethnicityAmerican Indian or Alaska Native race_ethnicityAsian
    ## Included                                    0.003511339          0.03951110
    ## Excluded                                    0.003149151          0.05948177
    ##          race_ethnicityBlack or African American
    ## Included                              0.14375812
    ## Excluded                              0.08144895
    ##          race_ethnicityNative Hawaiian or Pacific Islander
    ## Included                                       0.002204198
    ## Excluded                                       0.011067140
    ##          race_ethnicityHispanic or Latino race_ethnicityMultiracial Hispanic
    ## Included                       0.07720495                          0.2019992
    ## Excluded                       0.07358715                          0.1765372
    ##          race_ethnicityMultiracial Non-Hispanic se.race_ethnicityWhite
    ## Included                             0.05672429             0.03087316
    ## Excluded                             0.08325908             0.09835928
    ##          se.race_ethnicityAmerican Indian or Alaska Native
    ## Included                                      0.0006549261
    ## Excluded                                      0.0011894169
    ##          se.race_ethnicityAsian se.race_ethnicityBlack or African American
    ## Included            0.007149419                                 0.02684146
    ## Excluded            0.026585010                                 0.02193079
    ##          se.race_ethnicityNative Hawaiian or Pacific Islander
    ## Included                                         0.0005803723
    ## Excluded                                         0.0092558680
    ##          se.race_ethnicityHispanic or Latino
    ## Included                         0.008626677
    ## Excluded                         0.020200782
    ##          se.race_ethnicityMultiracial Hispanic
    ## Included                            0.02131677
    ## Excluded                            0.02547552
    ##          se.race_ethnicityMultiracial Non-Hispanic
    ## Included                               0.005162729
    ## Excluded                               0.043599702

``` r
# I am using adjusted Wald tests to determine whether there are statistically significant demographic differences between included and excluded participants.

# Age

age_test <- svychisq(
  ~age + inclusion,
  YRBS_full_survey,
  statistic = "adjWald"
)

age_test
```

    ## 
    ##  Design-based Wald test of association
    ## 
    ## data:  svychisq(~age + inclusion, YRBS_full_survey, statistic = "adjWald")
    ## F = 0.39355, ndf = 4, ddf = 70, p-value = 0.8126

``` r
# Sex

sex_test <- svychisq(
  ~sex + inclusion,
  YRBS_full_survey,
  statistic = "adjWald"
)

sex_test
```

    ## 
    ##  Design-based Wald test of association
    ## 
    ## data:  svychisq(~sex + inclusion, YRBS_full_survey, statistic = "adjWald")
    ## F = 0.015083, ndf = 1, ddf = 73, p-value = 0.9026

``` r
# Grade

grade_test <- svychisq(
  ~grade + inclusion,
  YRBS_full_survey,
  statistic = "adjWald"
)

grade_test
```

    ## 
    ##  Design-based Wald test of association
    ## 
    ## data:  svychisq(~grade + inclusion, YRBS_full_survey, statistic = "adjWald")
    ## F = 0.9239, ndf = 3, ddf = 71, p-value = 0.4338

``` r
# Race and ethnicity

race_test <- svychisq(
  ~race_ethnicity + inclusion,
  YRBS_full_survey,
  statistic = "adjWald"
)

race_test
```

    ## 
    ##  Design-based Wald test of association
    ## 
    ## data:  svychisq(~race_ethnicity + inclusion, YRBS_full_survey, statistic = "adjWald")
    ## F = 0.64511, ndf = 7, ddf = 67, p-value = 0.717

``` r
# I want to assess whether excluding participants may have introduced selection bias into my analysis.

# These comparisons are based on available demographic  responses and include both missing-data exclusions  and eligibility exclusions.

#### A lack of statistically significant differences does not necessarily mean selection bias is absent.
```

``` r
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

``` r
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
```

    ##                       Variable                            Category     N
    ## 1                          Age                                  14  1722
    ## 2                          Age                                  15  3745
    ## 3                          Age                                  16  3872
    ## 4                          Age                                  17  3388
    ## 5                          Age                         18 or older  1644
    ## 6                          Sex                              Female  7147
    ## 7                          Sex                                Male  7224
    ## 8                        Grade                                 9th  3689
    ## 9                        Grade                                10th  3985
    ## 10                       Grade                                11th  3622
    ## 11                       Grade                                12th  3075
    ## 12              Race/Ethnicity                               White  7054
    ## 13              Race/Ethnicity    American Indian or Alaska Native   937
    ## 14              Race/Ethnicity                               Asian   618
    ## 15              Race/Ethnicity           Black or African American  1548
    ## 16              Race/Ethnicity Native Hawaiian or Pacific Islander    57
    ## 17              Race/Ethnicity                  Hispanic or Latino   684
    ## 18              Race/Ethnicity                Multiracial Hispanic  2146
    ## 19              Race/Ethnicity            Multiracial Non-Hispanic  1327
    ## 20 School-Night Sleep Duration                  Fewer than 8 hours 11144
    ## 21 School-Night Sleep Duration                            8+ hours  3227
    ## 22       Current Mental Health                            Not poor  9902
    ## 23       Current Mental Health                                Poor  4469
    ##       Percent
    ## 1  12.1635609
    ## 2  24.9247808
    ## 3  26.1363783
    ## 4  24.6489509
    ## 5  12.1263291
    ## 6  48.1450743
    ## 7  51.8549257
    ## 8  25.6493756
    ## 9  26.0048111
    ## 10 23.9842724
    ## 11 24.3615410
    ## 12 47.5086810
    ## 13  0.3511339
    ## 14  3.9511098
    ## 15 14.3758119
    ## 16  0.2204198
    ## 17  7.7204950
    ## 18 20.1999193
    ## 19  5.6724292
    ## 20 77.0618057
    ## 21 22.9381943
    ## 22 71.0914931
    ## 23 28.9085069

``` r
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

<div id="eyymdtoutt" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#eyymdtoutt table {
  font-family: 'Times New Roman';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
&#10;#eyymdtoutt thead, #eyymdtoutt tbody, #eyymdtoutt tfoot, #eyymdtoutt tr, #eyymdtoutt td, #eyymdtoutt th {
  border-style: none;
}
&#10;#eyymdtoutt p {
  margin: 0;
  padding: 0;
}
&#10;#eyymdtoutt .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #000000;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}
&#10;#eyymdtoutt .gt_title {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}
&#10;#eyymdtoutt .gt_subtitle {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}
&#10;#eyymdtoutt .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_col_headings {
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_col_heading {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}
&#10;#eyymdtoutt .gt_column_spanner_outer {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}
&#10;#eyymdtoutt .gt_column_spanner_outer:first-child {
  padding-left: 0;
}
&#10;#eyymdtoutt .gt_column_spanner_outer:last-child {
  padding-right: 0;
}
&#10;#eyymdtoutt .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}
&#10;#eyymdtoutt .gt_spanner_row {
  border-bottom-style: hidden;
}
&#10;#eyymdtoutt .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}
&#10;#eyymdtoutt .gt_empty_group_heading {
  padding: 0.5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}
&#10;#eyymdtoutt .gt_from_md > :first-child {
  margin-top: 0;
}
&#10;#eyymdtoutt .gt_from_md > :last-child {
  margin-bottom: 0;
}
&#10;#eyymdtoutt .gt_row {
  padding-top: 5px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: none;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}
&#10;#eyymdtoutt .gt_stub {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#eyymdtoutt .gt_stub_row_group {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}
&#10;#eyymdtoutt .gt_row_group_first td {
  border-top-width: 2px;
}
&#10;#eyymdtoutt .gt_row_group_first th {
  border-top-width: 2px;
}
&#10;#eyymdtoutt .gt_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#eyymdtoutt .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_first_summary_row.thick {
  border-top-width: 2px;
}
&#10;#eyymdtoutt .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_grand_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#eyymdtoutt .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}
&#10;#eyymdtoutt .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
}
&#10;#eyymdtoutt .gt_footnotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#eyymdtoutt .gt_sourcenotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#eyymdtoutt .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#eyymdtoutt .gt_left {
  text-align: left;
}
&#10;#eyymdtoutt .gt_center {
  text-align: center;
}
&#10;#eyymdtoutt .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
&#10;#eyymdtoutt .gt_font_normal {
  font-weight: normal;
}
&#10;#eyymdtoutt .gt_font_bold {
  font-weight: bold;
}
&#10;#eyymdtoutt .gt_font_italic {
  font-style: italic;
}
&#10;#eyymdtoutt .gt_super {
  font-size: 65%;
}
&#10;#eyymdtoutt .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}
&#10;#eyymdtoutt .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}
&#10;#eyymdtoutt .gt_indent_1 {
  text-indent: 5px;
}
&#10;#eyymdtoutt .gt_indent_2 {
  text-indent: 10px;
}
&#10;#eyymdtoutt .gt_indent_3 {
  text-indent: 15px;
}
&#10;#eyymdtoutt .gt_indent_4 {
  text-indent: 20px;
}
&#10;#eyymdtoutt .gt_indent_5 {
  text-indent: 25px;
}
&#10;#eyymdtoutt .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}
&#10;#eyymdtoutt div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="3" class="gt_heading gt_title gt_font_normal" style><span class='gt_from_md'><strong>Table 1</strong></span></td>
    </tr>
    <tr class="gt_heading">
      <td colspan="3" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style><span class='gt_from_md'><em>Demographic and Study Characteristics of the Analytic Sample</em></span></td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="Category">Characteristic</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="N">Unweighted n</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Percent">Weighted %</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr class="gt_group_heading_row">
      <th colspan="3" class="gt_group_heading" scope="colgroup" id="Age">Age</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Age  Category" class="gt_row gt_left">14</td>
<td headers="Age  N" class="gt_row gt_right">1,722</td>
<td headers="Age  Percent" class="gt_row gt_right">12.16</td></tr>
    <tr><td headers="Age  Category" class="gt_row gt_left">15</td>
<td headers="Age  N" class="gt_row gt_right">3,745</td>
<td headers="Age  Percent" class="gt_row gt_right">24.92</td></tr>
    <tr><td headers="Age  Category" class="gt_row gt_left">16</td>
<td headers="Age  N" class="gt_row gt_right">3,872</td>
<td headers="Age  Percent" class="gt_row gt_right">26.14</td></tr>
    <tr><td headers="Age  Category" class="gt_row gt_left">17</td>
<td headers="Age  N" class="gt_row gt_right">3,388</td>
<td headers="Age  Percent" class="gt_row gt_right">24.65</td></tr>
    <tr><td headers="Age  Category" class="gt_row gt_left">18 or older</td>
<td headers="Age  N" class="gt_row gt_right">1,644</td>
<td headers="Age  Percent" class="gt_row gt_right">12.13</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="3" class="gt_group_heading" scope="colgroup" id="Sex">Sex</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Sex  Category" class="gt_row gt_left">Female</td>
<td headers="Sex  N" class="gt_row gt_right">7,147</td>
<td headers="Sex  Percent" class="gt_row gt_right">48.15</td></tr>
    <tr><td headers="Sex  Category" class="gt_row gt_left">Male</td>
<td headers="Sex  N" class="gt_row gt_right">7,224</td>
<td headers="Sex  Percent" class="gt_row gt_right">51.85</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="3" class="gt_group_heading" scope="colgroup" id="Grade">Grade</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Grade  Category" class="gt_row gt_left">9th</td>
<td headers="Grade  N" class="gt_row gt_right">3,689</td>
<td headers="Grade  Percent" class="gt_row gt_right">25.65</td></tr>
    <tr><td headers="Grade  Category" class="gt_row gt_left">10th</td>
<td headers="Grade  N" class="gt_row gt_right">3,985</td>
<td headers="Grade  Percent" class="gt_row gt_right">26.00</td></tr>
    <tr><td headers="Grade  Category" class="gt_row gt_left">11th</td>
<td headers="Grade  N" class="gt_row gt_right">3,622</td>
<td headers="Grade  Percent" class="gt_row gt_right">23.98</td></tr>
    <tr><td headers="Grade  Category" class="gt_row gt_left">12th</td>
<td headers="Grade  N" class="gt_row gt_right">3,075</td>
<td headers="Grade  Percent" class="gt_row gt_right">24.36</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="3" class="gt_group_heading" scope="colgroup" id="Race/Ethnicity">Race/Ethnicity</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Race/Ethnicity  Category" class="gt_row gt_left">White</td>
<td headers="Race/Ethnicity  N" class="gt_row gt_right">7,054</td>
<td headers="Race/Ethnicity  Percent" class="gt_row gt_right">47.51</td></tr>
    <tr><td headers="Race/Ethnicity  Category" class="gt_row gt_left">American Indian or Alaska Native</td>
<td headers="Race/Ethnicity  N" class="gt_row gt_right">937</td>
<td headers="Race/Ethnicity  Percent" class="gt_row gt_right">0.35</td></tr>
    <tr><td headers="Race/Ethnicity  Category" class="gt_row gt_left">Asian</td>
<td headers="Race/Ethnicity  N" class="gt_row gt_right">618</td>
<td headers="Race/Ethnicity  Percent" class="gt_row gt_right">3.95</td></tr>
    <tr><td headers="Race/Ethnicity  Category" class="gt_row gt_left">Black or African American</td>
<td headers="Race/Ethnicity  N" class="gt_row gt_right">1,548</td>
<td headers="Race/Ethnicity  Percent" class="gt_row gt_right">14.38</td></tr>
    <tr><td headers="Race/Ethnicity  Category" class="gt_row gt_left">Native Hawaiian or Pacific Islander</td>
<td headers="Race/Ethnicity  N" class="gt_row gt_right">57</td>
<td headers="Race/Ethnicity  Percent" class="gt_row gt_right">0.22</td></tr>
    <tr><td headers="Race/Ethnicity  Category" class="gt_row gt_left">Hispanic or Latino</td>
<td headers="Race/Ethnicity  N" class="gt_row gt_right">684</td>
<td headers="Race/Ethnicity  Percent" class="gt_row gt_right">7.72</td></tr>
    <tr><td headers="Race/Ethnicity  Category" class="gt_row gt_left">Multiracial Hispanic</td>
<td headers="Race/Ethnicity  N" class="gt_row gt_right">2,146</td>
<td headers="Race/Ethnicity  Percent" class="gt_row gt_right">20.20</td></tr>
    <tr><td headers="Race/Ethnicity  Category" class="gt_row gt_left">Multiracial Non-Hispanic</td>
<td headers="Race/Ethnicity  N" class="gt_row gt_right">1,327</td>
<td headers="Race/Ethnicity  Percent" class="gt_row gt_right">5.67</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="3" class="gt_group_heading" scope="colgroup" id="School-Night Sleep Duration">School-Night Sleep Duration</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="School-Night Sleep Duration  Category" class="gt_row gt_left">Fewer than 8 hours</td>
<td headers="School-Night Sleep Duration  N" class="gt_row gt_right">11,144</td>
<td headers="School-Night Sleep Duration  Percent" class="gt_row gt_right">77.06</td></tr>
    <tr><td headers="School-Night Sleep Duration  Category" class="gt_row gt_left">8+ hours</td>
<td headers="School-Night Sleep Duration  N" class="gt_row gt_right">3,227</td>
<td headers="School-Night Sleep Duration  Percent" class="gt_row gt_right">22.94</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="3" class="gt_group_heading" scope="colgroup" id="Current Mental Health">Current Mental Health</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Current Mental Health  Category" class="gt_row gt_left">Not poor</td>
<td headers="Current Mental Health  N" class="gt_row gt_right">9,902</td>
<td headers="Current Mental Health  Percent" class="gt_row gt_right">71.09</td></tr>
    <tr><td headers="Current Mental Health  Category" class="gt_row gt_left">Poor</td>
<td headers="Current Mental Health  N" class="gt_row gt_right">4,469</td>
<td headers="Current Mental Health  Percent" class="gt_row gt_right">28.91</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="3"><span class='gt_from_md'><em>Note.</em> N = 14,371. Percentages account for the complex survey design.</span></td>
    </tr>
  </tfoot>
</table>
</div>

``` r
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
```

    ##       Sleep_Duration Total_N Poor_Mental_Health_N Weighted_Prevalence Lower_CI
    ## 1 Fewer than 8 hours   11144                 3819            32.08037 29.68420
    ## 2           8+ hours    3227                  650            18.25250 16.23123
    ##   Upper_CI
    ## 1 34.47654
    ## 2 20.27378

``` r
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

<div id="dekudhbjqj" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#dekudhbjqj table {
  font-family: 'Times New Roman';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
&#10;#dekudhbjqj thead, #dekudhbjqj tbody, #dekudhbjqj tfoot, #dekudhbjqj tr, #dekudhbjqj td, #dekudhbjqj th {
  border-style: none;
}
&#10;#dekudhbjqj p {
  margin: 0;
  padding: 0;
}
&#10;#dekudhbjqj .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #000000;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}
&#10;#dekudhbjqj .gt_title {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}
&#10;#dekudhbjqj .gt_subtitle {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}
&#10;#dekudhbjqj .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_col_headings {
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_col_heading {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}
&#10;#dekudhbjqj .gt_column_spanner_outer {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}
&#10;#dekudhbjqj .gt_column_spanner_outer:first-child {
  padding-left: 0;
}
&#10;#dekudhbjqj .gt_column_spanner_outer:last-child {
  padding-right: 0;
}
&#10;#dekudhbjqj .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}
&#10;#dekudhbjqj .gt_spanner_row {
  border-bottom-style: hidden;
}
&#10;#dekudhbjqj .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}
&#10;#dekudhbjqj .gt_empty_group_heading {
  padding: 0.5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}
&#10;#dekudhbjqj .gt_from_md > :first-child {
  margin-top: 0;
}
&#10;#dekudhbjqj .gt_from_md > :last-child {
  margin-bottom: 0;
}
&#10;#dekudhbjqj .gt_row {
  padding-top: 5px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: none;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}
&#10;#dekudhbjqj .gt_stub {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#dekudhbjqj .gt_stub_row_group {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}
&#10;#dekudhbjqj .gt_row_group_first td {
  border-top-width: 2px;
}
&#10;#dekudhbjqj .gt_row_group_first th {
  border-top-width: 2px;
}
&#10;#dekudhbjqj .gt_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#dekudhbjqj .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_first_summary_row.thick {
  border-top-width: 2px;
}
&#10;#dekudhbjqj .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_grand_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#dekudhbjqj .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}
&#10;#dekudhbjqj .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
}
&#10;#dekudhbjqj .gt_footnotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#dekudhbjqj .gt_sourcenotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#dekudhbjqj .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#dekudhbjqj .gt_left {
  text-align: left;
}
&#10;#dekudhbjqj .gt_center {
  text-align: center;
}
&#10;#dekudhbjqj .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
&#10;#dekudhbjqj .gt_font_normal {
  font-weight: normal;
}
&#10;#dekudhbjqj .gt_font_bold {
  font-weight: bold;
}
&#10;#dekudhbjqj .gt_font_italic {
  font-style: italic;
}
&#10;#dekudhbjqj .gt_super {
  font-size: 65%;
}
&#10;#dekudhbjqj .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}
&#10;#dekudhbjqj .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}
&#10;#dekudhbjqj .gt_indent_1 {
  text-indent: 5px;
}
&#10;#dekudhbjqj .gt_indent_2 {
  text-indent: 10px;
}
&#10;#dekudhbjqj .gt_indent_3 {
  text-indent: 15px;
}
&#10;#dekudhbjqj .gt_indent_4 {
  text-indent: 20px;
}
&#10;#dekudhbjqj .gt_indent_5 {
  text-indent: 25px;
}
&#10;#dekudhbjqj .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}
&#10;#dekudhbjqj div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="5" class="gt_heading gt_title gt_font_normal" style><span class='gt_from_md'><strong>Table 2</strong></span></td>
    </tr>
    <tr class="gt_heading">
      <td colspan="5" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style><span class='gt_from_md'><em>Association Between Sleep Duration and Poor Current Mental Health</em></span></td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="Sleep_Duration">Sleep Duration</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Total_N">Total n</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Poor_Mental_Health_N">Poor Mental Health n</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Weighted_Prevalence">Weighted %</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="CI">95% CI</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="Sleep_Duration" class="gt_row gt_left">Fewer than 8 hours</td>
<td headers="Total_N" class="gt_row gt_right">11,144</td>
<td headers="Poor_Mental_Health_N" class="gt_row gt_right">3,819</td>
<td headers="Weighted_Prevalence" class="gt_row gt_right">32.08</td>
<td headers="CI" class="gt_row gt_left">29.68–34.48</td></tr>
    <tr><td headers="Sleep_Duration" class="gt_row gt_left">8+ hours</td>
<td headers="Total_N" class="gt_row gt_right">3,227</td>
<td headers="Poor_Mental_Health_N" class="gt_row gt_right">650</td>
<td headers="Weighted_Prevalence" class="gt_row gt_right">18.25</td>
<td headers="CI" class="gt_row gt_left">16.23–20.27</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="5"><span class='gt_from_md'><em>Note.</em> Adjusted Wald F(1, 68) = 34.94, <em>p</em> &lt; .001. Survey-adjusted Pearson chi-square(1) = 236.35, <em>p</em> &lt; .001.</span></td>
    </tr>
  </tfoot>
</table>
</div>

``` r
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

<div id="unxlozmqui" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#unxlozmqui table {
  font-family: 'Times New Roman';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
&#10;#unxlozmqui thead, #unxlozmqui tbody, #unxlozmqui tfoot, #unxlozmqui tr, #unxlozmqui td, #unxlozmqui th {
  border-style: none;
}
&#10;#unxlozmqui p {
  margin: 0;
  padding: 0;
}
&#10;#unxlozmqui .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #000000;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}
&#10;#unxlozmqui .gt_title {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}
&#10;#unxlozmqui .gt_subtitle {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}
&#10;#unxlozmqui .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_col_headings {
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_col_heading {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}
&#10;#unxlozmqui .gt_column_spanner_outer {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}
&#10;#unxlozmqui .gt_column_spanner_outer:first-child {
  padding-left: 0;
}
&#10;#unxlozmqui .gt_column_spanner_outer:last-child {
  padding-right: 0;
}
&#10;#unxlozmqui .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}
&#10;#unxlozmqui .gt_spanner_row {
  border-bottom-style: hidden;
}
&#10;#unxlozmqui .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}
&#10;#unxlozmqui .gt_empty_group_heading {
  padding: 0.5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}
&#10;#unxlozmqui .gt_from_md > :first-child {
  margin-top: 0;
}
&#10;#unxlozmqui .gt_from_md > :last-child {
  margin-bottom: 0;
}
&#10;#unxlozmqui .gt_row {
  padding-top: 5px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: none;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}
&#10;#unxlozmqui .gt_stub {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#unxlozmqui .gt_stub_row_group {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}
&#10;#unxlozmqui .gt_row_group_first td {
  border-top-width: 2px;
}
&#10;#unxlozmqui .gt_row_group_first th {
  border-top-width: 2px;
}
&#10;#unxlozmqui .gt_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#unxlozmqui .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_first_summary_row.thick {
  border-top-width: 2px;
}
&#10;#unxlozmqui .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_grand_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#unxlozmqui .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}
&#10;#unxlozmqui .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
}
&#10;#unxlozmqui .gt_footnotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#unxlozmqui .gt_sourcenotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#unxlozmqui .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#unxlozmqui .gt_left {
  text-align: left;
}
&#10;#unxlozmqui .gt_center {
  text-align: center;
}
&#10;#unxlozmqui .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
&#10;#unxlozmqui .gt_font_normal {
  font-weight: normal;
}
&#10;#unxlozmqui .gt_font_bold {
  font-weight: bold;
}
&#10;#unxlozmqui .gt_font_italic {
  font-style: italic;
}
&#10;#unxlozmqui .gt_super {
  font-size: 65%;
}
&#10;#unxlozmqui .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}
&#10;#unxlozmqui .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}
&#10;#unxlozmqui .gt_indent_1 {
  text-indent: 5px;
}
&#10;#unxlozmqui .gt_indent_2 {
  text-indent: 10px;
}
&#10;#unxlozmqui .gt_indent_3 {
  text-indent: 15px;
}
&#10;#unxlozmqui .gt_indent_4 {
  text-indent: 20px;
}
&#10;#unxlozmqui .gt_indent_5 {
  text-indent: 25px;
}
&#10;#unxlozmqui .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}
&#10;#unxlozmqui div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="4" class="gt_heading gt_title gt_font_normal" style><span class='gt_from_md'><strong>Table 3</strong></span></td>
    </tr>
    <tr class="gt_heading">
      <td colspan="4" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style><span class='gt_from_md'><em>Survey-Weighted Logistic Regression of Poor Current Mental Health</em></span></td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="Variable">Predictor</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="OR">OR</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="CI">95% CI</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="P_Value"><span class='gt_from_md'><em>p</em></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr class="gt_group_heading_row">
      <th colspan="4" class="gt_group_heading" scope="colgroup" id="Unadjusted Model">Unadjusted Model</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Unadjusted Model  Variable" class="gt_row gt_left">Sleep: 8+ hours</td>
<td headers="Unadjusted Model  OR" class="gt_row gt_right">0.47</td>
<td headers="Unadjusted Model  CI" class="gt_row gt_left">0.40–0.56</td>
<td headers="Unadjusted Model  P_Value" class="gt_row gt_left">&lt; .001</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="4" class="gt_group_heading" scope="colgroup" id="Adjusted Model">Adjusted Model</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Adjusted Model  Variable" class="gt_row gt_left">Sleep: 8+ hours</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.47</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.39–0.56</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">&lt; .001</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Sex: Male</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.36</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.31–0.41</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">&lt; .001</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Grade: 10th</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">1.03</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.84–1.26</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.769</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Grade: 11th</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">1.07</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.84–1.36</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.582</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Grade: 12th</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.91</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.79–1.05</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.199</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Race/Ethnicity: American Indian or Alaska Native</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">2.16</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.64–7.28</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.208</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Race/Ethnicity: Asian</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.60</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.41–0.87</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.008</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Race/Ethnicity: Black or African American</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.73</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.58–0.92</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.008</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Race/Ethnicity: Native Hawaiian or Pacific Islander</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.56</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.15–2.07</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.381</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Race/Ethnicity: Hispanic or Latino</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.56</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.43–0.74</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">&lt; .001</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Race/Ethnicity: Multiracial Hispanic</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.80</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.65–0.98</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.034</td></tr>
    <tr><td headers="Adjusted Model  Variable" class="gt_row gt_left">Race/Ethnicity: Multiracial Non-Hispanic</td>
<td headers="Adjusted Model  OR" class="gt_row gt_right">0.94</td>
<td headers="Adjusted Model  CI" class="gt_row gt_left">0.73–1.22</td>
<td headers="Adjusted Model  P_Value" class="gt_row gt_left">.643</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="4"><span class='gt_from_md'><em>Note.</em> OR = odds ratio; CI = confidence interval. Reference categories: fewer than 8 hours, female, 9th grade, and White.</span></td>
    </tr>
  </tfoot>
</table>
</div>

``` r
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

<div id="agkpkbcxkx" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#agkpkbcxkx table {
  font-family: 'Times New Roman';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
&#10;#agkpkbcxkx thead, #agkpkbcxkx tbody, #agkpkbcxkx tfoot, #agkpkbcxkx tr, #agkpkbcxkx td, #agkpkbcxkx th {
  border-style: none;
}
&#10;#agkpkbcxkx p {
  margin: 0;
  padding: 0;
}
&#10;#agkpkbcxkx .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #000000;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}
&#10;#agkpkbcxkx .gt_title {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}
&#10;#agkpkbcxkx .gt_subtitle {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}
&#10;#agkpkbcxkx .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_col_headings {
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_col_heading {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}
&#10;#agkpkbcxkx .gt_column_spanner_outer {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}
&#10;#agkpkbcxkx .gt_column_spanner_outer:first-child {
  padding-left: 0;
}
&#10;#agkpkbcxkx .gt_column_spanner_outer:last-child {
  padding-right: 0;
}
&#10;#agkpkbcxkx .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}
&#10;#agkpkbcxkx .gt_spanner_row {
  border-bottom-style: hidden;
}
&#10;#agkpkbcxkx .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}
&#10;#agkpkbcxkx .gt_empty_group_heading {
  padding: 0.5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}
&#10;#agkpkbcxkx .gt_from_md > :first-child {
  margin-top: 0;
}
&#10;#agkpkbcxkx .gt_from_md > :last-child {
  margin-bottom: 0;
}
&#10;#agkpkbcxkx .gt_row {
  padding-top: 5px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: none;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}
&#10;#agkpkbcxkx .gt_stub {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#agkpkbcxkx .gt_stub_row_group {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}
&#10;#agkpkbcxkx .gt_row_group_first td {
  border-top-width: 2px;
}
&#10;#agkpkbcxkx .gt_row_group_first th {
  border-top-width: 2px;
}
&#10;#agkpkbcxkx .gt_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#agkpkbcxkx .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_first_summary_row.thick {
  border-top-width: 2px;
}
&#10;#agkpkbcxkx .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_grand_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#agkpkbcxkx .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}
&#10;#agkpkbcxkx .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
}
&#10;#agkpkbcxkx .gt_footnotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#agkpkbcxkx .gt_sourcenotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#agkpkbcxkx .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#agkpkbcxkx .gt_left {
  text-align: left;
}
&#10;#agkpkbcxkx .gt_center {
  text-align: center;
}
&#10;#agkpkbcxkx .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
&#10;#agkpkbcxkx .gt_font_normal {
  font-weight: normal;
}
&#10;#agkpkbcxkx .gt_font_bold {
  font-weight: bold;
}
&#10;#agkpkbcxkx .gt_font_italic {
  font-style: italic;
}
&#10;#agkpkbcxkx .gt_super {
  font-size: 65%;
}
&#10;#agkpkbcxkx .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}
&#10;#agkpkbcxkx .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}
&#10;#agkpkbcxkx .gt_indent_1 {
  text-indent: 5px;
}
&#10;#agkpkbcxkx .gt_indent_2 {
  text-indent: 10px;
}
&#10;#agkpkbcxkx .gt_indent_3 {
  text-indent: 15px;
}
&#10;#agkpkbcxkx .gt_indent_4 {
  text-indent: 20px;
}
&#10;#agkpkbcxkx .gt_indent_5 {
  text-indent: 25px;
}
&#10;#agkpkbcxkx .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}
&#10;#agkpkbcxkx div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="4" class="gt_heading gt_title gt_font_normal" style><span class='gt_from_md'><strong>Table 4</strong></span></td>
    </tr>
    <tr class="gt_heading">
      <td colspan="4" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style><span class='gt_from_md'><em>Sensitivity Analyses for the Association Between Sleep Duration and Poor Mental Health</em></span></td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="Model">Model</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="OR">Adjusted OR</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="CI">95% CI</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="P_Value"><span class='gt_from_md'><em>p</em></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="Model" class="gt_row gt_left">Original Adjusted Model</td>
<td headers="OR" class="gt_row gt_right">0.47</td>
<td headers="CI" class="gt_row gt_left">0.39–0.56</td>
<td headers="P_Value" class="gt_row gt_left">&lt; .001</td></tr>
    <tr><td headers="Model" class="gt_row gt_left">Alternative PSU Adjustment</td>
<td headers="OR" class="gt_row gt_right">0.47</td>
<td headers="CI" class="gt_row gt_left">0.39–0.56</td>
<td headers="P_Value" class="gt_row gt_left">&lt; .001</td></tr>
    <tr><td headers="Model" class="gt_row gt_left">Four Race/Ethnicity Categories</td>
<td headers="OR" class="gt_row gt_right">0.47</td>
<td headers="CI" class="gt_row gt_left">0.39–0.56</td>
<td headers="P_Value" class="gt_row gt_left">&lt; .001</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="4"><span class='gt_from_md'><em>Note.</em> All models adjust for sex, grade, and race/ethnicity. The reference sleep category is fewer than 8 hours.</span></td>
    </tr>
  </tfoot>
</table>
</div>

``` r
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

<div id="mxctdxbzjc" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#mxctdxbzjc table {
  font-family: 'Times New Roman';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
&#10;#mxctdxbzjc thead, #mxctdxbzjc tbody, #mxctdxbzjc tfoot, #mxctdxbzjc tr, #mxctdxbzjc td, #mxctdxbzjc th {
  border-style: none;
}
&#10;#mxctdxbzjc p {
  margin: 0;
  padding: 0;
}
&#10;#mxctdxbzjc .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #000000;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}
&#10;#mxctdxbzjc .gt_title {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}
&#10;#mxctdxbzjc .gt_subtitle {
  color: #000000;
  font-size: 16px;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}
&#10;#mxctdxbzjc .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_col_headings {
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_col_heading {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}
&#10;#mxctdxbzjc .gt_column_spanner_outer {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}
&#10;#mxctdxbzjc .gt_column_spanner_outer:first-child {
  padding-left: 0;
}
&#10;#mxctdxbzjc .gt_column_spanner_outer:last-child {
  padding-right: 0;
}
&#10;#mxctdxbzjc .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}
&#10;#mxctdxbzjc .gt_spanner_row {
  border-bottom-style: hidden;
}
&#10;#mxctdxbzjc .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}
&#10;#mxctdxbzjc .gt_empty_group_heading {
  padding: 0.5px;
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: bold;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}
&#10;#mxctdxbzjc .gt_from_md > :first-child {
  margin-top: 0;
}
&#10;#mxctdxbzjc .gt_from_md > :last-child {
  margin-bottom: 0;
}
&#10;#mxctdxbzjc .gt_row {
  padding-top: 5px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: none;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}
&#10;#mxctdxbzjc .gt_stub {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mxctdxbzjc .gt_stub_row_group {
  color: #000000;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}
&#10;#mxctdxbzjc .gt_row_group_first td {
  border-top-width: 2px;
}
&#10;#mxctdxbzjc .gt_row_group_first th {
  border-top-width: 2px;
}
&#10;#mxctdxbzjc .gt_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mxctdxbzjc .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_first_summary_row.thick {
  border-top-width: 2px;
}
&#10;#mxctdxbzjc .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_grand_summary_row {
  color: #000000;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mxctdxbzjc .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}
&#10;#mxctdxbzjc .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #000000;
}
&#10;#mxctdxbzjc .gt_footnotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mxctdxbzjc .gt_sourcenotes {
  color: #000000;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}
&#10;#mxctdxbzjc .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}
&#10;#mxctdxbzjc .gt_left {
  text-align: left;
}
&#10;#mxctdxbzjc .gt_center {
  text-align: center;
}
&#10;#mxctdxbzjc .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
&#10;#mxctdxbzjc .gt_font_normal {
  font-weight: normal;
}
&#10;#mxctdxbzjc .gt_font_bold {
  font-weight: bold;
}
&#10;#mxctdxbzjc .gt_font_italic {
  font-style: italic;
}
&#10;#mxctdxbzjc .gt_super {
  font-size: 65%;
}
&#10;#mxctdxbzjc .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}
&#10;#mxctdxbzjc .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}
&#10;#mxctdxbzjc .gt_indent_1 {
  text-indent: 5px;
}
&#10;#mxctdxbzjc .gt_indent_2 {
  text-indent: 10px;
}
&#10;#mxctdxbzjc .gt_indent_3 {
  text-indent: 15px;
}
&#10;#mxctdxbzjc .gt_indent_4 {
  text-indent: 20px;
}
&#10;#mxctdxbzjc .gt_indent_5 {
  text-indent: 25px;
}
&#10;#mxctdxbzjc .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}
&#10;#mxctdxbzjc div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="4" class="gt_heading gt_title gt_font_normal" style><span class='gt_from_md'><strong>Table 5</strong></span></td>
    </tr>
    <tr class="gt_heading">
      <td colspan="4" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style><span class='gt_from_md'><em>Multicollinearity Diagnostics for the Adjusted Logistic Regression Model</em></span></td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="Predictor">Predictor</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="GVIF">GVIF</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="DF">df</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Adjusted_GVIF">Adjusted GVIF</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="Predictor" class="gt_row gt_left">Sleep Duration</td>
<td headers="GVIF" class="gt_row gt_right">1.69</td>
<td headers="DF" class="gt_row gt_right">1</td>
<td headers="Adjusted_GVIF" class="gt_row gt_right">1.30</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">Sex</td>
<td headers="GVIF" class="gt_row gt_right">1.37</td>
<td headers="DF" class="gt_row gt_right">1</td>
<td headers="Adjusted_GVIF" class="gt_row gt_right">1.17</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">Grade</td>
<td headers="GVIF" class="gt_row gt_right">10.16</td>
<td headers="DF" class="gt_row gt_right">3</td>
<td headers="Adjusted_GVIF" class="gt_row gt_right">1.47</td></tr>
    <tr><td headers="Predictor" class="gt_row gt_left">Race/Ethnicity</td>
<td headers="GVIF" class="gt_row gt_right">12.90</td>
<td headers="DF" class="gt_row gt_right">7</td>
<td headers="Adjusted_GVIF" class="gt_row gt_right">1.20</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="4"><span class='gt_from_md'><em>Note.</em> GVIF = generalized variance inflation factor. Adjusted GVIF = GVIF raised to 1/(2 × df).</span></td>
    </tr>
  </tfoot>
</table>
</div>

``` r
# Figures

#### I am using Times New Roman and a simple grayscale color scheme to keep my figures consistent.


font_list <- systemfonts::system_fonts()

font_list %>%
  filter(family == "Times New Roman")
```

    ## # A tibble: 4 × 10
    ##   path           index name  family style weight width italic monospace variable
    ##   <chr>          <int> <chr> <chr>  <chr> <ord>  <ord> <lgl>  <lgl>     <lgl>   
    ## 1 /System/Libra…     0 Time… Times… Ital… normal norm… TRUE   FALSE     FALSE   
    ## 2 /System/Libra…     0 Time… Times… Bold  bold   norm… FALSE  FALSE     FALSE   
    ## 3 /System/Libra…     0 Time… Times… Regu… normal norm… FALSE  FALSE     FALSE   
    ## 4 /System/Libra…     0 Time… Times… Bold… bold   norm… TRUE   FALSE     FALSE

``` r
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

``` r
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

![](ADA-FInal-Project-README_files/figure-gfm/unnamed-chunk-35-1.png)<!-- -->

``` r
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

![](ADA-FInal-Project-README_files/figure-gfm/unnamed-chunk-36-1.png)<!-- -->

``` r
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

![](ADA-FInal-Project-README_files/figure-gfm/unnamed-chunk-37-1.png)<!-- -->

``` r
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
```

    ## file:////var/folders/qs/cbhf5wp57yx0_rvkj52wdq900000gn/T//Rtmp0BuUmc/file57f6d1b6f03.html screenshot completed

``` r
gtsave(
  table2_gt,
  filename = "Table 2 - Bivariate Analysis.png",
  path = output_folder,
  zoom = 3
)
```

    ## file:////var/folders/qs/cbhf5wp57yx0_rvkj52wdq900000gn/T//Rtmp0BuUmc/file57f1fed2067.html screenshot completed

``` r
gtsave(
  table3_gt,
  filename = "Table 3 - Logistic Regression.png",
  path = output_folder,
  zoom = 3
)
```

    ## file:////var/folders/qs/cbhf5wp57yx0_rvkj52wdq900000gn/T//Rtmp0BuUmc/file57f8ea5a91.html screenshot completed

``` r
gtsave(
  table4_gt,
  filename = "Table 4 - Sensitivity Analysis.png",
  path = output_folder,
  zoom = 3
)
```

    ## file:////var/folders/qs/cbhf5wp57yx0_rvkj52wdq900000gn/T//Rtmp0BuUmc/file57f51dfea29.html screenshot completed

``` r
gtsave(
  table5_gt,
  filename = "Table 5 - Multicollinearity.png",
  path = output_folder,
  zoom = 3
)
```

    ## file:////var/folders/qs/cbhf5wp57yx0_rvkj52wdq900000gn/T//Rtmp0BuUmc/file57f438653bd.html screenshot completed

``` r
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
