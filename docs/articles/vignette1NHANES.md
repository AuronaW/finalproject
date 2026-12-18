# How are metabolic (BMI and blood pressure) and lifestyle factors (Physical activity) are associated with diabetes prevalence among U.S. adults aged 19 years and older, after adjusting for demographic and socioeconomic characteristics (age, gender, race and poverty) ?

## Abstract

Diabetes is a common chronic health condition associated with various
biological, physiological, and socioeconomic factors. This analysis aims
to investigate the associations of BMI, systolic blood pressure, and
physical activity with diabetes using NHANES data. Descriptive analysis
and logistic regression models were used to explore and examine the
associations while adjusting for demographic and socioeconomic
characteristics. Among the three primary exposures, BMI showed the
clearest positive association with diabetes after adjustment. Systolic
blood pressure and physical activity showed positive and negative
estimated associations, respectively, but neither was statistically
significant conditioned on the picked covariate values.

## Introduction

Diabetes is always a major public health concern associated with various
metabolic and lifestyle factors. BMI, blood pressure, and physical
activity are commonly studied in relation to diabetes, but their
associations may be concluded differently depending on demographic and
socioeconomic characteristics. This study uses NHANES data to
investigate the associations of BMI, systolic blood pressure, and
physical activity with diabetes, and to explore how these associations
change after adjusting for age, gender, race, and income-to-poverty
ratio.

## Data & Pre-processing

Code

``` r

library(dplyr)
library(tidyr)
library(ggplot2)
library(broom)
library(patchwork)
library(car)
library(pROC)
library(gtsummary)
```

#### Data Source & Study Population

Code

``` r

library(NHANES)
data("NHANES", package = "NHANES")
dim(NHANES)
```

    [1] 10000    77

Code

``` r

# head(NHANES)
```

This analysis uses the NHANES dataset obtained from the NHANES R
package, which contains data from the National Health and Nutrition
Examination Survey. during the 2009-2010 and 2011-20.12 survey cycles.
The dataset contains a total of 10000 observations and 77 variables,
covering a wide range of demographic, socioeconomic, and health-related
characteristics.

The unit of analysis is an individual (self-reported) survey
participant. This study focuses on adults aged 19 years and older in
U.S..

#### Data Filtering and Variable Selection

Code

``` r

datselect <- NHANES |>
  filter(Age >= 19) |>
  select(
    ID, SurveyYr,
    Diabetes,
    BMI, BPSysAve, PhysActive,
    Age, Gender, Race1, Poverty
  )
dim(datselect)
```

    [1] 7372   10

The original dataset was restricted to adults aged 19 years and older,
and 10 variables relevant to the research question were selected. After
filtering, the dataset contains 7,372 observations, and 10 variables as
listed below:

- Diabetes status (self-reported diagnosis) is the binary outcome of
  interest.

- BMI (body mass index ($`kg/m^2`$)), BPSysAve (average systolic blood
  pressure (mmHg)), and PhysActive (binary physical activity) are
  selected as the primary exposures.

- Age (in years), Gender (sex at birth), Race1 (race/ethnicity), and
  Poverty (the income-to-poverty ratio) are demographic and
  socioeconomic characteristics included as adjustment covariates to
  account for potential confounding.

- Participant ID and SurveyYr (survey year) are retained for
  identification and survey cycle information.

#### Checking Missingness

Code

``` r

missingness <- data.frame(
  Variable = names(datselect),
  Missing = colSums(is.na(datselect)),
  Percentage = round(colMeans(is.na(datselect)) * 100, 2),
  row.names = NULL
)
knitr::kable(missingness,
             col.names = c("Variable", "Missing Count", "Missing (%)"))
```

| Variable   | Missing Count | Missing (%) |
|:-----------|--------------:|------------:|
| ID         |             0 |        0.00 |
| SurveyYr   |             0 |        0.00 |
| Diabetes   |             2 |        0.03 |
| BMI        |            65 |        0.88 |
| BPSysAve   |           272 |        3.69 |
| PhysActive |             0 |        0.00 |
| Age        |             0 |        0.00 |
| Gender     |             0 |        0.00 |
| Race1      |             0 |        0.00 |
| Poverty    |           551 |        7.47 |

Among the 7372 observations, 2 missingness in outcome Diabetes (0.03%),
which did not affect much. And missing values were observed in BMI (65,
0.88%), in BPSysAve (272, 3.69%), and in Poverty (551, 7.74%).

#### Finalized Analytical Dataset

Code

``` r

dat <- datselect |>
  drop_na()
dim(dat)
```

    [1] 6535   10

A complete case analysis was applied in this study. A total of 837
observations (11.35%) were dropped, the finalized dataset has 6535
observations and the 10 selected variables.

## Descriptive Statistics & EDA

#### Outcome Variable: Diabetes

Code

``` r

table(dat$Diabetes)
```

      No  Yes
    5876  659 

Code

``` r

prop.table(table(dat$Diabetes))
```

           No       Yes
    0.8991584 0.1008416 

Among the 6535 observations, 659 (10.08%) are reported having diabetes
and 5876 (89.92%) did not have. According to these sample, the overall
diabetes prevalence is about 10.08%.

#### Summary Table

Code

``` r

table1 <- dat |>
  select(
    Diabetes,
    Age, Gender, Race1, Poverty,
    BMI, BPSysAve, PhysActive
  ) |>
  tbl_summary(
    by = Diabetes,
    statistic = list(
      all_continuous() ~ "{mean} ({sd})",
      all_categorical() ~ "{n} ({p}%)",
      Poverty ~ "{median} ({p25}, {p75})"
    ),
    digits = all_continuous() ~ 2,
    missing = "no",
    label = list(
      Age ~ "Age (years)",
      Gender ~ "Gender",
      Race1 ~ "Race/Ethnicity",
      Poverty ~ "Income-to-poverty ratio",
      BMI ~ "BMI (kg/m²)",
      BPSysAve ~ "Systolic blood pressure (mmHg)",
      PhysActive ~ "Physical activity"
    )
  ) |>
  add_overall() |>
  bold_labels()

table1
```

[TABLE]

The above table summarized the selected metabolic, lifestyle,
demographic and socioeconomic characteristics of the sample data,
stratified by diabetes status. Continuous variables are summarized by
means and standard deviations, except for the income-to-poverty ratio,
which is summarized using the median and IQR due to the significant
skewness of poverty data. Categorical variables are summarized using
frequencies and proportions.

It is observed that the group with diabetes generally have a higher mean
BMI (32.75 vs. 28.31 $`kg/m^2`$), higher mean systolic blood pressure
(128.19 vs. 119.94 mmHg), older mean age (60 vs. 45 years old), and a
lower median income-to-poverty ratio (2.27 vs. 3.03), compared with
those without diabetes. We could depict a general different between the
two outcome groups from the continuous variables.

The proportion of physically active group is considerably lower in the
diabetes group than in the diabetes-free group (37.18% vs. 55.79%). The
composition of gender is similar in both groups. Differences in racial
and ethnic composition are observed between the two groups, particularly
among White and Black categories.

Generally, higher BMI, higher systolic blood pressure, lower physical
activity, older age and lower income-to-poverty ratio are observed in
the diabetes group. These descriptive findings provide an intuitive
sense of potential associations, need to be explored and tested further.

#### Group-specific Prevalence

– for Categorical Covariates: PhysActive, Gender, Race1

Code

``` r

prevalence <- function(data, covariate) {
  data |>
    group_by({{ covariate }}) |>
    summarize(
      n = n(),
      cases = sum(Diabetes == "Yes"),
      prevalence = mean(Diabetes == "Yes"),
      .groups = "drop"
    )
}
prev_table <- bind_rows(
  prevalence(dat, PhysActive) |>
    rename(Group = PhysActive) |>
    mutate(Covariate = "Physical activity"),
  
  prevalence(dat, Gender) |>
    rename(Group = Gender) |>
    mutate(Covariate = "Gender"),
  
  prevalence(dat, Race1) |>
    rename(Group = Race1) |>
    mutate(Covariate = "Race/Ethnicity")
) |>
  select(Covariate, Group, n, cases, prevalence) |>
  mutate(prevalence = round(prevalence * 100, 2))

knitr::kable(prev_table,
             col.names = c("Covariate", "Group", "N",
                           "Diabetes Cases", "Prevalence (%)"))
```

| Covariate         | Group    |    N | Diabetes Cases | Prevalence (%) |
|:------------------|:---------|-----:|---------------:|---------------:|
| Physical activity | No       | 3012 |            414 |          13.75 |
| Physical activity | Yes      | 3523 |            245 |           6.95 |
| Gender            | female   | 3286 |            299 |           9.10 |
| Gender            | male     | 3249 |            360 |          11.08 |
| Race/Ethnicity    | Black    |  704 |            110 |          15.62 |
| Race/Ethnicity    | Hispanic |  365 |             36 |           9.86 |
| Race/Ethnicity    | Mexican  |  521 |             57 |          10.94 |
| Race/Ethnicity    | White    | 4475 |            403 |           9.01 |
| Race/Ethnicity    | Other    |  470 |             53 |          11.28 |

The aboved table summarized the diabetes prevalence in each level of
categorical variables. The prevalence is higher in the physically
inactive group than active ones; slightly higher in males than females;
relatively highest in the Black group compared to all other races.

#### Histograms

Code

``` r

histograms <- function (data, covariate) {
  ggplot(data, aes(x = {{covariate}} )) +
    geom_histogram(fill = "pink",  color = "black") + 
    labs(y = "Frequency") +
    theme_minimal()
}
# BMI
p1 <- histograms(dat, BMI)
# BPSysAve
p2 <- histograms(dat, BPSysAve)
# Age
p3 <- histograms(dat, Age)
# Poverty
p4 <- histograms(dat, Poverty)

(p1 + p2) / (p3 + p4)
```

![](vignette1NHANES_files/figure-html/unnamed-chunk-9-1.png)

From the histograms, both BMI is right-skewed; BPSysAve is approximately
normallt distributed; Age is relatively uniformly distributed across
young and mid-age, with fewer observations among the older group; and a
lot extrete observations are concertrated at age = 40, age = 80 and
Poverty = 5 (the upper limits).

#### Boxplots

Code

``` r

boxplots <- function(data, covariate, ylab) {
  ggplot(data, aes(x = Diabetes, y = {{ covariate }}, fill = Diabetes)) +
    geom_boxplot() +
    labs(x = "Diabetes Status", y = ylab) +
    theme_minimal()
}
# BMI
p5 <- boxplots(dat, BMI, "BMI")
# BPSysAve
p6 <- boxplots(dat, BPSysAve, "BPSysAve")
# Age
p7 <- boxplots(dat, Age, "Age")
# Poverty
p8 <- boxplots(dat, Poverty, "Poverty")

(p5 + p6) / (p7 + p8)
```

![](vignette1NHANES_files/figure-html/unnamed-chunk-10-1.png)

From the boxplots, the patterns agreed with the previous descriptive
statistics.

#### Correlation Matrix

Code

``` r

correlation <- dat |>
  select(BMI, BPSysAve, Age, Poverty) |>
  cor()
round(correlation, 4)
```

                 BMI BPSysAve    Age Poverty
    BMI       1.0000   0.1267 0.0572 -0.0723
    BPSysAve  0.1267   1.0000 0.4128 -0.0288
    Age       0.0572   0.4128 1.0000  0.1461
    Poverty  -0.0723  -0.0288 0.1461  1.0000

The correlation matrix shows overall weak linear correlations between
the four continuous covariates. Only the correlation between age and
average systolic blood pressure is 0.4128, indicating a moderately
positive association. Thus suggesting a possible confounding effect of
age on relationship between Diabetes and BPSysAve.

## Logistic Regression Modeling

The following is a series of logistic regression modeling:
``` math
logit(p_i) = \beta_0 + \beta_1X_{i1} + ... + \beta_pX_{ip} \qquad \text{for  i = 1, ... ,6535}
```

attempting to find the subset of predictors X to best model the
relationship between diabetes status and the exposure covariates.

#### Exposure-Only model

Code

``` r

mod1 <- glm(
  Diabetes ~ BMI + BPSysAve + PhysActive,
  data = dat, family = binomial()
)
summary(mod1)
```

    Call:
    glm(formula = Diabetes ~ BMI + BPSysAve + PhysActive, family = binomial(),
        data = dat)

    Coefficients:
                   Estimate Std. Error z value Pr(>|z|)
    (Intercept)   -6.988209   0.347895 -20.087  < 2e-16 ***
    BMI            0.074231   0.005596  13.266  < 2e-16 ***
    BPSysAve       0.022672   0.002280   9.946  < 2e-16 ***
    PhysActiveYes -0.553633   0.087676  -6.315 2.71e-10 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 4273.0  on 6534  degrees of freedom
    Residual deviance: 3904.5  on 6531  degrees of freedom
    AIC: 3912.5

    Number of Fisher Scoring iterations: 5

``` math
logit(\hat{p}_i) = -6.988209 + 0.074231X_{i1} + 0.022672X_{i2} -0.553633X_{i3}
```

for i=1,…,6535, where $`X_{i1}`$ is the BMI ($`kg/m^2`$), $`X_{i2}`$ is
the BPSysAve (average systolic blood pressure (mmHg)), and $`X_{i3}`$ is
the PhysActive (binary physical activity).

All 3 exposures are statistically significantly assiciated with the
outcome Diabetes:

**BMI** ($`\hat{\beta}_1`$ = 0.074231, p \< 0.001): Each one $`kg/m^2`$
increase in BMI was associated with approximately 7.7% higher odds of
diabetes (OR = $`e^{0.074231}`$ = 1.077), on average, holding all other
covariates constant, according to these sample data.

**BPSysAve** ($`\hat{\beta}_2`$ = 0.022672, p \< 0.001): Each one mmHg
increase in average systolic blood pressure was associated with
approximately 2.3% higher odds of diabetes (OR = $`e^{0.022672}`$ =
1.023), on average, holding all other covariates constant, according to
these sample data.

**PhysActive** ($`\hat{\beta}_3`$ = -0.553633, p \< 0.001): The odds of
diabetes among physically acitive group was about 0.5749 times the odds
of diabetes among physically inacitive group (OR = $`e^{-0.553633}`$ =
0.5749), on average, holding all other covariates constant, according to
these sample data.

These findings are consistent with the patterns observed in the
descriptive analysis and EDA. Next, Age, gender, Race1, and Poverty were
included into the model to explore potential confounding effect.

#### Adjusted-with-Demographic&Socioeconomic model

Code

``` r

mod2 <- glm(
  Diabetes ~ BMI + BPSysAve + PhysActive +
    Age + Gender + Race1 + Poverty,
  data = dat, family = binomial()
)
summary(mod2)
```

    Call:
    glm(formula = Diabetes ~ BMI + BPSysAve + PhysActive + Age +
        Gender + Race1 + Poverty, family = binomial(), data = dat)

    Coefficients:
                   Estimate Std. Error z value Pr(>|z|)
    (Intercept)   -8.238689   0.441480 -18.662  < 2e-16 ***
    BMI            0.095509   0.006397  14.930  < 2e-16 ***
    BPSysAve       0.002422   0.002549   0.950 0.341948
    PhysActiveYes -0.147730   0.095364  -1.549 0.121354
    Age            0.064220   0.003324  19.320  < 2e-16 ***
    Gendermale     0.476783   0.091652   5.202 1.97e-07 ***
    Race1Hispanic -0.245736   0.223889  -1.098 0.272388
    Race1Mexican  -0.016909   0.193936  -0.087 0.930521
    Race1White    -0.699738   0.133433  -5.244 1.57e-07 ***
    Race1Other     0.199655   0.201392   0.991 0.321501
    Poverty       -0.103462   0.029735  -3.479 0.000502 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 4273  on 6534  degrees of freedom
    Residual deviance: 3441  on 6524  degrees of freedom
    AIC: 3463

    Number of Fisher Scoring iterations: 6

After adjustment, the positive association between BMI and diabetes
remained statistically significant and became stronger
($`\hat{\beta}_1`$ = 0.095509, p \< 0.001): Each one $`kg/m^2`$ increase
in BMI was associated with approximately 10.02% higher odds of diabetes
(OR = $`e^{0.095509}`$ = 1.1002), on average, holding all other
covariates constant, according to these sample data. However, BPSysAve
and PhyActive became statistically insignificant.

All coefficients of the four confounders are statistically significantly
different from 0, suggesting that these demographic and socioeconomic
factors may somehow account for the association observed in the
exposure-only model.

#### Quadratic model

Code

``` r

mod3 <- glm(
  Diabetes ~ BMI + I(BMI^2) + BPSysAve + I(BPSysAve^2) + 
    PhysActive + Age + I(Age^2) + Gender + Race1 + Poverty + I(Poverty^2),
  data = dat, family = binomial()
)
summary(mod3)
```

    Call:
    glm(formula = Diabetes ~ BMI + I(BMI^2) + BPSysAve + I(BPSysAve^2) +
        PhysActive + Age + I(Age^2) + Gender + Race1 + Poverty +
        I(Poverty^2), family = binomial(), data = dat)

    Coefficients:
                    Estimate Std. Error z value Pr(>|z|)
    (Intercept)   -1.264e+01  1.556e+00  -8.125 4.46e-16 ***
    BMI            1.192e-01  3.282e-02   3.633  0.00028 ***
    I(BMI^2)      -3.629e-04  4.474e-04  -0.811  0.41728
    BPSysAve      -2.679e-03  2.030e-02  -0.132  0.89502
    I(BPSysAve^2)  2.264e-05  7.421e-05   0.305  0.76024
    PhysActiveYes -1.323e-01  9.545e-02  -1.386  0.16586
    Age            2.349e-01  2.471e-02   9.504  < 2e-16 ***
    I(Age^2)      -1.530e-03  2.145e-04  -7.135 9.66e-13 ***
    Gendermale     4.304e-01  9.188e-02   4.684 2.81e-06 ***
    Race1Hispanic -2.474e-01  2.258e-01  -1.096  0.27314
    Race1Mexican  -1.645e-02  1.975e-01  -0.083  0.93363
    Race1White    -6.504e-01  1.338e-01  -4.859 1.18e-06 ***
    Race1Other     2.390e-01  2.035e-01   1.175  0.24017
    Poverty       -1.527e-01  1.348e-01  -1.133  0.25715
    I(Poverty^2)   8.388e-04  2.276e-02   0.037  0.97061
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 4273  on 6534  degrees of freedom
    Residual deviance: 3379  on 6520  degrees of freedom
    AIC: 3409

    Number of Fisher Scoring iterations: 7

Quadratic terms for all continuous variables are added into the model.

Among the four, only the coefficient for $`Age^2`$ was statistically
significant (p \< 0.001). The positive coefficient for age and the
negative coefficient for $`Age^2`$ indicate that the positive
association between age and diabetes gradually weakened with increasing
age.

In addition, the AIC decreased substantially to 3409, showing an
improvement in model fit, so the $`Age^2`$ term is kept in following
models.

#### Pairwise-Interaction model

Code

``` r

mod4 <- glm(
  Diabetes ~ (
    BMI + BPSysAve + PhysActive + 
      Age + Gender + Race1 + Poverty
  )^2 +  I(Age^2),
  data = dat, family = binomial()
)
# summary(mod4)
```

This model is fitted including all pairwise-interacted terms to explore
potential effect modification among the selected covariates. Only used
as the starting point in the following backward model selection
procedure.

#### Constrained-Backward Selection

– restricted with all exposure and confounders kept in model

Code

``` r

mod_selected <- step(
  mod4,
  scope = list( lower = formula(mod2), upper = formula(mod4)),
  direction = "backward",
  trace = 0
)
summary(mod_selected)
```

    Call:
    glm(formula = Diabetes ~ BMI + BPSysAve + PhysActive + Age +
        Gender + Race1 + Poverty + I(Age^2) + BMI:BPSysAve + BMI:Poverty +
        BPSysAve:Race1 + BPSysAve:Poverty + PhysActive:Race1 + Age:Race1,
        family = binomial(), data = dat)

    Coefficients:
                                  Estimate Std. Error z value Pr(>|z|)
    (Intercept)                 -1.723e+01  1.924e+00  -8.952  < 2e-16 ***
    BMI                          2.290e-01  4.339e-02   5.278 1.31e-07 ***
    BPSysAve                     3.376e-02  1.303e-02   2.592 0.009555 **
    PhysActiveYes                8.365e-02  2.567e-01   0.326 0.744570
    Age                          2.536e-01  2.669e-02   9.499  < 2e-16 ***
    Gendermale                   4.163e-01  9.288e-02   4.482 7.40e-06 ***
    Race1Hispanic                1.830e+00  1.506e+00   1.216 0.224151
    Race1Mexican                -2.783e+00  1.615e+00  -1.723 0.084834 .
    Race1White                   1.728e+00  1.018e+00   1.699 0.089382 .
    Race1Other                   2.478e+00  1.594e+00   1.554 0.120149
    Poverty                     -7.725e-01  2.440e-01  -3.166 0.001545 **
    I(Age^2)                    -1.497e-03  2.215e-04  -6.761 1.37e-11 ***
    BMI:BPSysAve                -1.195e-03  3.291e-04  -3.631 0.000282 ***
    BMI:Poverty                  6.592e-03  3.945e-03   1.671 0.094710 .
    BPSysAve:Race1Hispanic       4.914e-03  1.230e-02   0.399 0.689559
    BPSysAve:Race1Mexican        2.537e-02  1.170e-02   2.169 0.030107 *
    BPSysAve:Race1White         -4.404e-03  7.505e-03  -0.587 0.557370
    BPSysAve:Race1Other         -1.380e-02  1.288e-02  -1.071 0.283969
    BPSysAve:Poverty             3.279e-03  1.589e-03   2.064 0.039005 *
    PhysActiveYes:Race1Hispanic -6.766e-01  4.948e-01  -1.367 0.171515
    PhysActiveYes:Race1Mexican  -7.478e-01  4.592e-01  -1.628 0.103427
    PhysActiveYes:Race1White    -2.839e-01  2.812e-01  -1.010 0.312621
    PhysActiveYes:Race1Other     8.357e-01  4.280e-01   1.952 0.050882 .
    Age:Race1Hispanic           -4.440e-02  1.841e-02  -2.412 0.015874 *
    Age:Race1Mexican            -1.989e-03  1.688e-02  -0.118 0.906178
    Age:Race1White              -2.914e-02  1.118e-02  -2.608 0.009111 **
    Age:Race1Other              -1.760e-02  1.617e-02  -1.088 0.276431
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 4273.0  on 6534  degrees of freedom
    Residual deviance: 3324.6  on 6508  degrees of freedom
    AIC: 3378.6

    Number of Fisher Scoring iterations: 7

The backward selection procedure retained 6 interaction terms:
BMI:BPSysAve, BMI:Poverty, BPSysAve:Race1, BPSysAve:Poverty,
PhysActive:Race1, and Age:Race1.

The resulting model achieved an AIC of 3378.6, indicating improved model
fitting. Moreover, since the p-value for BMI:Poverty term is 0.09471,
for PhysActive:Race1Other is 0.0509, considering model parsimony, they
were removed from the final model.

#### Final-Selected model

Code

``` r

modFinal <- glm(
  Diabetes ~ BMI + BPSysAve + PhysActive +
    Age +  I(Age^2) + Gender + Race1 + Poverty +
    BMI:BPSysAve + BPSysAve:Race1 + BPSysAve:Poverty + Age:Race1, 
  data = dat, family = binomial()
)
summary(modFinal)
```

    Call:
    glm(formula = Diabetes ~ BMI + BPSysAve + PhysActive + Age +
        I(Age^2) + Gender + Race1 + Poverty + BMI:BPSysAve + BPSysAve:Race1 +
        BPSysAve:Poverty + Age:Race1, family = binomial(), data = dat)

    Coefficients:
                             Estimate Std. Error z value Pr(>|z|)
    (Intercept)            -1.750e+01  1.890e+00  -9.256  < 2e-16 ***
    BMI                     2.393e-01  4.237e-02   5.648 1.62e-08 ***
    BPSysAve                3.258e-02  1.309e-02   2.488 0.012842 *
    PhysActiveYes          -1.324e-01  9.611e-02  -1.378 0.168161
    Age                     2.521e-01  2.649e-02   9.517  < 2e-16 ***
    I(Age^2)               -1.488e-03  2.206e-04  -6.747 1.51e-11 ***
    Gendermale              4.271e-01  9.239e-02   4.623 3.78e-06 ***
    Race1Hispanic           1.527e+00  1.488e+00   1.026 0.304772
    Race1Mexican           -2.937e+00  1.605e+00  -1.830 0.067234 .
    Race1White              1.629e+00  1.009e+00   1.615 0.106306
    Race1Other              3.375e+00  1.536e+00   2.198 0.027978 *
    Poverty                -5.649e-01  2.035e-01  -2.776 0.005505 **
    BMI:BPSysAve           -1.142e-03  3.276e-04  -3.487 0.000489 ***
    BPSysAve:Race1Hispanic  4.158e-03  1.223e-02   0.340 0.733913
    BPSysAve:Race1Mexican   2.459e-02  1.172e-02   2.097 0.035983 *
    BPSysAve:Race1White    -4.904e-03  7.507e-03  -0.653 0.513613
    BPSysAve:Race1Other    -1.707e-02  1.278e-02  -1.336 0.181621
    BPSysAve:Poverty        3.284e-03  1.582e-03   2.076 0.037892 *
    Age:Race1Hispanic      -4.105e-02  1.818e-02  -2.258 0.023963 *
    Age:Race1Mexican       -1.467e-03  1.669e-02  -0.088 0.929977
    Age:Race1White         -2.819e-02  1.098e-02  -2.567 0.010249 *
    Age:Race1Other         -1.704e-02  1.627e-02  -1.047 0.295023
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 4273.0  on 6534  degrees of freedom
    Residual deviance: 3341.4  on 6513  degrees of freedom
    AIC: 3385.4

    Number of Fisher Scoring iterations: 7

``` math
\begin{aligned}
\operatorname{logit}(p_i)
&= \beta_0 + \beta_1 BMI_i + \beta_2 BPSysAve_i \\
&\quad + \beta_3 PsyActive_i + \beta_4 Age_i + \beta_5 Age_i^2 \\
&\quad + \beta_6 Gender_i + \boldsymbol{\beta}_7^\top Race_i + \beta_8 Poverty_i \\
&\quad + \beta_9 BMI_i * BPSysAve_i \\
&\quad + \boldsymbol{\beta}_{10}^\top Race_i * BPSysAve_i \\
&\quad + \beta_{11} Poverty_i * BPSysAve_i \\
&\quad + \boldsymbol{\beta}_{12}^\top Race_i * Age_i \\\\
&\quad \text{for i=1,...,6535.}
\end{aligned}
```

Since the final model include interaction terms, conditional estimated
odds ratios and corresponding 95% CIs are presented, calculated by
holding all other covariates constant.

In the following summary table, for BMI, per $`kg/m^2`$ increase
conditioned on blood pressure of 120 mmHg is estimated; for BPSysAve,
per mmHg increase conditioned on BMI=28$`kg/m^2`$, Poverty=3, Race=White
is estimated. (The values conditioned on were picked from the mean or
median.)

Code

``` r

b <- coef(modFinal)
V <- vcov(modFinal)
# Function to calculate adjusted OR and 95% CI
getOR <- function(L) {
  estimate <- sum(L * b)
  se <- sqrt(as.numeric(t(L) %*% V %*% L))
  c(
    OR = exp(estimate),
    Lower95 = exp(estimate - 1.96 * se),
    Upper95 = exp(estimate + 1.96 * se)
  )
}
# BMI: per-unit increase, at BP = 120
L1 <- setNames(rep(0, length(b)), names(b))
L1["BMI"] <- 1
L1["BMI:BPSysAve"] <- 1 * 120
# Systolic BP: per-unit increase
# at BMI = 28, Poverty = 3, Race = White
L2 <- setNames(rep(0, length(b)), names(b))
L2["BPSysAve"] <- 1
L2["BMI:BPSysAve"] <- 1 * 28
L2["BPSysAve:Poverty"] <- 1  * 3
L2["BPSysAve:Race1White"] <- 1 
# Physical activity: Yes vs. No
L3 <- setNames(rep(0, length(b)), names(b))
L3["PhysActiveYes"] <- 1

# Summary table
ORtable <- rbind(
  "BMI" = getOR(L1),
  "Systolic BP" = getOR(L2),
  "Physical Activity" = getOR(L3)
)
knitr::kable(round(ORtable, 3))
```

|                   |    OR | Lower95 | Upper95 |
|:------------------|------:|--------:|--------:|
| BMI               | 1.108 |   1.092 |   1.123 |
| Systolic BP       | 1.006 |   0.999 |   1.012 |
| Physical Activity | 0.876 |   0.726 |   1.058 |

**BMI**: At a systolic blood pressure of 120 mmHg, each 1$`kg/m^2`$
increase in BMI was associated with 10.8% higher odds of diabetes (OR =
1.108, 95% CI: (1.092, 1.123)), on average, holding all other covariates
constant, according to these sample data. This association was
statistically significant since the 95% CI does not include 1.

**BPSysAve**: Among White individuals with a BMI of 28$`kg/m^2`$and an
income-to-poverty ratio of 3, each 1 mmHg increase in average systolic
blood pressure was associated with 0.6% higher odds of diabetes (OR =
1.006, 95% CI: (0.999, 1.012)), on average, holding all other covariates
constant, according to these sample data. However, this association was
not statistically significant since the 95% CI includes 1.

**PhysActive**: Physically active individuals had 12.4% lower estimated
odds of diabetes compared to physically inactive individuals (OR =
0.876, 95% CI: (0.726, 1.058)), on average, holding all other covariates
constant, according to these sample data. However, this association was
not statistically significant since the 95% CI includes 1.

## Model Diagnostic

#### Overall Fit

Code

``` r

modNull <- glm(Diabetes ~ 1, data = dat, family = binomial())

anova(modNull, modFinal, test = "Chisq")
```

    Analysis of Deviance Table

    Model 1: Diabetes ~ 1
    Model 2: Diabetes ~ BMI + BPSysAve + PhysActive + Age + I(Age^2) + Gender +
        Race1 + Poverty + BMI:BPSysAve + BPSysAve:Race1 + BPSysAve:Poverty +
        Age:Race1
      Resid. Df Resid. Dev Df Deviance  Pr(>Chi)
    1      6534     4273.0
    2      6513     3341.4 21    931.5 < 2.2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

A likelihood ratio test was conducted to compare the final model with
the intercept-only model. The residual deviance decreased from 4273.0 to
3341.4, with a 21 degrees of freedom (p \< 0.001). The result suggests
that overall the final model fitted the observed data quite well.

#### Multicollinearity

Code

``` r

vif(mod2)
```

                   GVIF Df GVIF^(1/(2*Df))
    BMI        1.121716  1        1.059111
    BPSysAve   1.142301  1        1.068785
    PhysActive 1.093116  1        1.045522
    Age        1.352556  1        1.162994
    Gender     1.040287  1        1.019945
    Race1      1.225952  4        1.025792
    Poverty    1.152577  1        1.073582

All adjusted GVIF values were close to 1, raised no concerns on
multicollinearity.

#### Influential Observations - Cook’s Distance

Code

``` r

cook <- cooks.distance(modFinal)
plot( cook, type = "h",
  xlab = "Observation Index", ylab = "Cook's Distance", 
  main = "Cook's Distance"
) 
abline(h = 4 / nrow(dat), col = "red", lty = 2)
```

![](vignette1NHANES_files/figure-html/unnamed-chunk-21-1.png)

Cook’s distance was presented to identify potentially influential
observations in the final model. Although some observations exceeded the
reference threshold of 4/n, most values were close to zero. Thus, all
observations were retained in the final analysis.

#### ROC / AUC

Code

``` r

# predicted probability
dat$predProb <- predict(modFinal, type = "response")
# ROC / AUC
rocFinal <- roc(
  response = dat$Diabetes,
  predictor = dat$predProb,
  levels = c("No", "Yes"), direction = "<"
)
plot( rocFinal,
  col = "red",
  lwd = 2, main = "ROC Curve for the Final Model"
)
```

![](vignette1NHANES_files/figure-html/unnamed-chunk-22-1.png)

Code

``` r

auc(rocFinal)
```

    Area under the curve: 0.833

The model achieved an AUC of 0.833, meaning the model has approximately
an 83.3% probability of assigning a higher predicted probability of
diabetes to a randomly selected positive observation than to a randomly
selected negative observation, thus indicating quite good
discrimination.

## Limitations

#### Complete Case Analysis

In this study, missingness was handled through complete case analysis
(they were dropped). Although this simplifies the analytical process,
excluding observations with missing values could introduce selection
bias if the excluded observations differ systematically from those
retained.

#### Independence of Observations

Code

``` r

length(unique(dat$ID))
```

    [1] 4169

Code

``` r

# repeated participant IDs
sum(duplicated(dat$ID))
```

    [1] 2366

Code

``` r

mean(duplicated(dat$ID))
```

    [1] 0.3620505

The dataset contains a total of 6,535 observations but only 4,169 unique
participant IDs, about 36.21% IDs were repeated, meaning some
participants appear multiple times in the survey cycles. Thus, data
collected from the same participant may be correlated, potentially
violating the independence assumption of logistic regression and
affecting the precision of estimates, SE, confidence intervals, and
statistical inference. However, we assumed in this dataset from R
package, independence of observations is valid since the NHANES data are
adjusted with weight.

#### Potential Multicollinearity in Final Model

Multicollinearity (the GVIF table) was assessed for the adjusted
main-effects model (mod2), since inclusion of quadratic and interaction
terms in the final model may introduce additional multicollinearity.
This may affect the precision of individual coefficient estimates.

#### Overestimated Predictive Performance

Since no train/test date splited in this study, the ROC curve and AUC
were obtained using the same dataset used for model fitting and
selection, the optimal result of AUC = 0.833 may not reflect the
validated predictive performance on unseen data. This estimation could
be overestimated, it should be validated on independent data.

## Conclusion

Overall, among the three primary exposures, BMI showed the clearest
positive association with diabetes after adjusting for demographic and
socioeconomic characteristics. Systolic blood pressure and physical
activity showed positive and negative estimated associations,
respectively, but neither was statistically significant under the
specified comparisons. However, these associations were concluded at the
picked covariate values conditioned on, thus lack of generalizability.
The identified interactions also suggest that some associations may vary
across individuals with different characteristics. These findings
provide a better understanding of how factors associated with diabetes
status and prevalence, although causal relationships cannot be inferred.

## References

\[1\] Hayes, Charlotte, and Andrea Kriska. “Role of physical activity in
diabetes management and prevention.” *Journal of the American Dietetic
Association* vol. 108,4 Suppl 1 (2008): S19-23.
doi:10.1016/j.jada.2008.01.016

\[2\] Earl S. Ford, David F. Williamson, Simin Liu, Weight Change and
Diabetes Incidence: Findings from a National Cohort of US Adults,
*American Journal of Epidemiology*, Volume 146, Issue 3, 1 August 1997,
Pages 214–222. doi.org/10.1093/oxfordjournals.aje.a009256

\[3\] Stock, S A K et al. “Diabetes–prevalence and cost of illness in
Germany: a study evaluating data from the statutory health insurance in
Germany.” *Diabetic medicine : a journal of the British Diabetic
Association* vol. 23,3 (2006): 299-305.
doi:10.1111/j.1464-5491.2005.01779.x

## AI Clarification

AI model, ChatGPT -instant, was mainly used to assist with the following
three aspects of this analysis:

1.  Summary tables: AI taught and helped me combine separate descriptive
    statistics tables into more organized and formal summary tables. I
    learned how to present sample characteristics and group-specific
    statistics more efficiently for comparison and presentation, in R
    using the gtsummary package.

2.  Conditional odds ratios and corresponding confidence intervals: I
    was aware that conditional ORs should be reported in this final
    model, AI taught me calculate conditional ORs and corresponding CIs
    and organize those into a nice table. I learned how to account for
    interaction terms using linear combinations of coefficients and the
    variance-covariance matrix, especially in R.

3.  Constrained backward selection: AI taught and helped me implement
    backward model selection while retaining all primary exposures and
    adjustment covariates. I learned how to specify the lower and upper
    model scope in step() to control which terms could be removed during
    model selection.
