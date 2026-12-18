# BST 260 Project Proposal

## Vignette 1: NHANES

``` r

library(NHANES)
data("NHANES", package = "NHANES")
dim(NHANES)
# str(NHANES)
head(NHANES)
```

### Research Question:

Which **metabolic** (like BMI and blood pressure)and **lifestyle**
factors (like Physical activity) are associated with **diabetes**
prevalence among U.S. adults aged 19 years and older, after adjusting
for demographic and socioeconomic characteristics?

### Data Source and Study Population:

This analysis will use the NHANES dataset from the NHANES R package,
which contains data from the National Health and Nutrition Examination
Survey. A total of 10000 observations and 77 variables.

The unit of analysis is an individual (self-reported) survey
participant. The study population will be restricted to adults aged 19
years and older in U.S..

### Outcome Variable:

Primary outcome variable: ‘Diabetes’. This is a binary categorical
variable with values “yes - individual reported having diabetes” or
“no - individual reported not having diabetes”.

**Logistic regression** will be applied here.

Only 1% data are missing in this outcome variable, will be excluded.

### Exposure Variables:

**BMI** - Body mass index, continuous variable ranging from 12.9 to
81.3, with only 4% data missing (NA will be excluded).

**PhysActive** - Physical activitiy, binary categorical variable with
values “yes” or “no”.

**BPSysAve** - Average systolic blood pressure, continuous variable
ranging from 76 to 226, with 14% missing data (will be further explored
if excluding these might lead to missing data problem).

### Potential Confounders:

**Age** - continuous variable in years.

**Gender** - binary categorical variables, “male” or “female”.

**Race3** - categorical variable.

**Poverty** - continuous variable, indicating socioeconomic status of
individuals.

- These variables are selected before modeling because demographic and
  socioeconomic characteristics may be related to both metabolic and
  lifestyle factors and diabetes prevalence, thus being “accounted for”
  in the model.

### References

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

## Vignette 2: CDC Homicide Mortality Data

``` r

data(cdcmurd, package="finalproject")
dim(cdcmurd)
# str(cdcmurd)
head(cdcmurd)
```

### Research Question:

How have homicide **mortality rates** and their **spatiotemporal
patterns** varied across U.S. states over time?

### Data Source and Study Population:

This analysis will use the CDC homicide mortality dataset, ‘cdcmurd’,
from the R package provided in ‘finalproject’, which contains state
level homicide mortality data discussed in lectures and pset3. A total
of 612 observations and 5 variables.

The unit of analysis will be a state-year observation, in murder rates
(in order to account for the difference in population base). The study
population will cover all U.S. states and years available.

### Outcome Variable:

Primary outcome variable: **mortality rate**, continuous variable
representing homicide deaths relative to the population of a state.

This analysis will focus on **descriptive statistics and spatiotemporal
visualization** (interactive plot).

Missing data will be excluded before analyzing.

### Exposure Variables:

**State** - categorical variable identifying the U.S. state where
homicide mortality was recorded.

**Year** - continuous calendar year, used to examine temporal trends and
changes in mortality rates.

**Geographic Region** - states in U.S., categorical variables, used to
compare regional differences in mortality rates.

### Potential Confounders:

None in this analysis problem.

### References

\[1\] Dollar, Nathan T et al. “The persistent southern disadvantage in
US early life mortality, 1965-2014.” *Demographic research* vol. 42
(2020): 343-382. doi:10.4054/demres.2020.42.11

\[2\] Degli Esposti, Michelle et al. “The Recent Rise in Homicide: An
Analysis of Weekly Mortality Data, United States, 2018-2022.”
*Epidemiology (Cambridge, Mass.)* vol. 36,2 (2025): 174-182.
doi:10.1097/EDE.0000000000001815

\[3\] Rees CA, Monuteaux MC, Steidley I, et al. Trends and Disparities
in Firearm Fatalities in the United States, 1990-2021. JAMA Netw Open.
2022;5(11):e2244221. doi:10.1001/jamanetworkopen.2022.44221
