# finalproject

### Zile Wang

#### Harvard T.H. Chan School of Public Health - BST 260

### Project Overview

Welcome to the final project for BST 260.

Here it explores 2 public health topics using 2 seperate real-world dataset from NHANES and the CDC. The first analysis investigates the associations between metabolic indicators, lifestyle factors and prevalence of diabetes among U.S. adults, while the second explores how homicide mortality rates vary across U.S. states and over years. Through data exploration, statistical modeling, and data visualization in R, this project aims to narrow down into the data, gain meaningful insights from the analysis, and better understand these public health issues.

Audiences are encouraged to explore the two analyses below for detailed methods, results, and interactive visualizations.

### Analysis 1: NHANES data

### Association between Diabetes and Metabolic and Lifestyle Factors

Diabetes is a common chronic health condition associated with various biological, physiological, and socioeconomic factors. This analysis aims to investigate the associations of BMI, systolic blood pressure, and physical activity with diabetes using NHANES data. Descriptive analysis and logistic regression models were used to explore and examine the associations while adjusting for demographic and socioeconomic characteristics. Among the three primary exposures, BMI showed the clearest positive association with diabetes after adjustment. Systolic blood pressure and physical activity showed positive and negative estimated associations, respectively, but neither was statistically significant conditioned on the picked covariate values.

<p align="center">

<img src="man/figures/nhanes.png" width="75%"/> <img src="man/figures/nhanes_roc.png" width="67%"/>

</p>

#### [Please click here to read more about the NHANES analysis!](https://AuronaW.github.io/finalproject/articles/vignette1NHANES.html)

### Analysis 2: CDCmurd data

### Spatiotemporal Patterns of Homicide Mortality Rate in U.S.

This study explores the spatial and temporal patterns of homicide mortality rates across U.S. states using CDC mortality data, from year of 2005 and 2014–2024. Descriptive statistics and multiple data visualizations were applied to 584 state-year observations after dropping missing values. Mortality rates increased noticeably around 2020–2021, followed by a general decline toward 2024. South region consistently showed higher mortality rates than other regions, while Northeast generally had the lowest. These geographic differences were relatively persistent over time. However, temporal patterns varied across individual states. An interactive proportional circle map was also developed to integrate these findings and allow audiences to further explore.

<p align="center">

<img src="man/figures/cdc_ranking.png" width="48%"/> <img src="man/figures/cdc_heatmap.png" width="49%"/>

</p>

#### [Please click here to read more about the CDC Homicide Mortality analysis!](https://AuronaW.github.io/finalproject/articles/vignette2CDCmurd.html)

### Learn More...

[Project Proposal](articles/proposal.html)

### Raw Data Sources:

- [National Health and Nutrition Examination Survey (NHANES)](https://www.cdc.gov/nchs/nhanes/)
- [CDC Mortality Data](https://www.cdc.gov/nchs/state-stats/deaths/homicide.html)

## 

## 
