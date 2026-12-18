# How have homicide mortality rates and their spatiotemporal patterns varied across U.S. states over time?

## Abstract

This study explores the spatial and temporal patterns of homicide
mortality rates across U.S. states using CDC mortality data, from year
of 2005 and 2014–2024. Descriptive statistics and multiple data
visualizations were applied to 584 state-year observations after
dropping missing values. Mortality rates increased noticeably around
2020–2021, followed by a general decline toward 2024. South region
consistently showed higher mortality rates than other regions, while
Northeast generally had the lowest. These geographic differences were
relatively persistent over time. However, temporal patterns varied
across individual states. An interactive proportional circle map was
also developed to integrate these findings and allow audiences to
further explore.

## Introduction

Homicide mortality is an important topic in society, as well as a
serious public health concern in the United States. Previous studies
have documented a recent rise in homicide mortality, particularly around
2020–2021, and that southern part of U.S. tend to have mortality
concerns persistantly. Mortality rates may vary considerably across
states and over time, and examining overall mortality rates alone could
hide important geographic differences and temporal patterns. This study
uses the CDC homicide mortality dataset to explore how homicide
mortality rates vary across U.S. states and geographic regions over
time. Descriptive statistics and various data visualizations are mainly
used to explore temporal, spatial, and combined spatiotemporal patterns.

## Data & Pre-processing

Code

``` r

library(dplyr)
library(tidyr)
library(ggplot2)
library(plotly)
library(leaflet)
```

Code

``` r

data(cdcmurd, package="finalproject")
dim(cdcmurd)
```

    [1] 612   5

Code

``` r

# head(cdcmurd)
```

This study uses the CDC homicide mortality dataset, ‘cdcmurd’, from the
R package provided in ‘finalproject’, which contains state level
homicide mortality data discussed in lectures and problem set 3. The
dataset contains a total of 612 observations and 5 variables, including
year, state, monicide mortality rate, death count and a URL (not
needed).

#### Data Structure Exploration

Code

``` r

# Number of distinct years and locations
n_distinct(cdcmurd$YEAR)
```

    [1] 12

Code

``` r

n_distinct(cdcmurd$Location)
```

    [1] 51

Code

``` r

# Number of observations per year
table(cdcmurd$YEAR)
```

    2005 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 2024
      51   51   51   51   51   51   51   51   51   51   51   51 

The unit of analysis will be a state-year observation, and the primary
outcome of interest is in murder rates per 100000 population (in order
to account for the difference in population base). The study population
will cover the 50 U.S. states plus District of Columbia (a total of 51
locations) across 12 diffferent years available (2005, 2014 to 2024).

#### Checking Missingness & Data Cleaning

Code

``` r

dat <- cdcmurd |>
  select(YEAR, Location, Death.Rate, Deaths) |>
  mutate(
    Death.Rate = as.numeric(as.character(Death.Rate))
  )
colSums(is.na(dat))
```

          YEAR   Location Death.Rate     Deaths
             0          0         28          0 

Code

``` r

# Missing observations by year-location pattern 
dat |>  filter(is.na(Death.Rate)) |> 
  group_by(YEAR, Location) |> summarise(Death=Deaths)
```

    # A tibble: 28 × 3
    # Groups:   YEAR [11]
        YEAR Location Death
       <int> <chr>    <int>
     1  2005 ND          11
     2  2005 VT          12
     3  2005 WY          16
     4  2014 ND          15
     5  2014 NH          17
     6  2014 VT          16
     7  2015 NH          18
     8  2015 VT          16
     9  2016 ME          19
    10  2016 ND          17
    # ℹ 18 more rows

Code

``` r

median(cdcmurd$Deaths)
```

    [1] 250

Code

``` r

# Drop missing data
dat <- dat |> drop_na()
dim(dat)
```

    [1] 584   4

Among the 612 original observations, 28 (4.58%) had missing death rates,
while no missing values identified in year, location, or death count. By
looking deeper into the missing observations, they all have a very low
death count (no more than 20, ranging from 10-19) while the overall
median death counts from this dataset is 250. Thus, the missingness is
probably due to the tiny counts. Since the outcome of interest of this
study is death rate, and the proportion of missingness was relatively
small, they were dropped. The dataset is left with 584 observations and
4 variables (Year, Location, Death rate, Death counts).

#### Finalized Dataset

Code

``` r

# Geographic region data
state_lookup <- data.frame(
  Location = state.abb,
  state = state.name,
  Region = as.character(state.region),
  lon = state.center$x,
  lat = state.center$y
)

# Include District of Columbia
state_lookup <- bind_rows(
  state_lookup,
  data.frame(
    Location = "District of Columbia",
    state = "District of Columbia",
    Region = "South",
    lon = -77.0163,
    lat = 38.9047
  )
)

state_lookup <- state_lookup |>
  mutate(
    Region = ifelse(
      Region == "North Central",
      "Midwest",
      Region
    ),
    Region = factor(Region)
  )
```

– Combine geographic data to murder data

Code

``` r

datFull <- dat |>
  left_join(state_lookup, by = "Location")
head(datFull)
```

      YEAR Location Death.Rate Deaths      state Region       lon     lat
    1 2024       AL       13.3    645    Alabama  South  -86.7509 32.5901
    2 2024       AK        7.7     56     Alaska   West -127.2500 49.2500
    3 2024       AZ        6.4    467    Arizona   West -111.6250 34.2192
    4 2024       AR        8.5    247   Arkansas  South  -92.2992 34.7336
    5 2024       CA        4.5   1768 California   West -119.7730 36.5341
    6 2024       CO        5.1    305   Colorado   West -105.5130 38.6777

Code

``` r

dim(datFull)
```

    [1] 584   8

Code

``` r

# colSums(is.na(datFull))   # missingness checked
```

To further explore spatiotemporal trend, additional geographic
information was left-joined to the previously cleaned data, including
full state names for ‘location’, longitude and latitude for later
ploting, and their geographic region categories (Northeast, Midwest,
South, and West), which were all obtained from the built-in R dateset.
(Note that District of Columbia is manually added and classified into
South region.)

The finalized dataset has 584 observations and the 8 variables.

## EDA

#### Overall Death Rate

Code

``` r

datFull |>
  summarize(
    n = n(),
    mean = mean(Death.Rate),
    sd = sd(Death.Rate),
    min = min(Death.Rate),
    Q1 = quantile(Death.Rate, 0.25),
    median = median(Death.Rate),
    Q3 = quantile(Death.Rate, 0.75),
    IQR = IQR(Death.Rate),
    max = max(Death.Rate)
  )
```

        n     mean       sd min  Q1 median  Q3 IQR  max
    1 584 6.720034 4.319757   0 3.6    6.1 8.5 4.9 33.1

Code

``` r

# histogram
ggplot(datFull, aes(x = Death.Rate)) +
  geom_histogram(fill = "pink", color = "black") +
  geom_vline(
    aes(xintercept = mean(Death.Rate), color = "Mean")) +
  geom_vline(
    aes(xintercept = median(Death.Rate), color = "Median")) +
  scale_color_manual(
    values = c("Mean" = "red", "Median" = "blue")
  ) + 
  labs(
    title = "Distribution of Mortality Rates",
    x = "Mortality Rate (per 100,000 Population)",
    y = "Frequency"
  ) +
  theme_minimal()
```

![](vignette2CDCmurd_files/figure-html/unnamed-chunk-7-1.png)

Code

``` r

# boxplot
ggplot(datFull, aes(x = Death.Rate)) +
  geom_boxplot() +
  labs(x = "Mortality Rate (per 100,000 Population)") +
  theme_minimal()
```

![](vignette2CDCmurd_files/figure-html/unnamed-chunk-7-2.png)

The overall mean mortality rate is 6.72 per 100000 population, and
median of 6.1. As shown in histogram, the red vertical line represents
mean and blue for median. We can also observe that the overall
distribution is right-skewed with a heavy right tail.

There is significant variation across all mortality rate data, the
overall range is 33.1 (0, 33.1) with IQR = 4.9 and standard deviation =
4.32, again indicating extreme values on right tail. This is visualized
as in the boxplot.

#### Extreme Observations

Code

``` r

# 10 highest mortality rates
datFull |>
  select(YEAR, state, Region, Death.Rate) |>
  arrange(desc(Death.Rate)) |>
  head(10)
```

       YEAR                state Region Death.Rate
    1  2023 District of Columbia  South       33.1
    2  2021 District of Columbia  South       30.0
    3  2005 District of Columbia  South       28.3
    4  2020 District of Columbia  South       24.4
    5  2022 District of Columbia  South       23.7
    6  2021          Mississippi  South       23.7
    7  2024 District of Columbia  South       23.3
    8  2021            Louisiana  South       21.3
    9  2019 District of Columbia  South       21.3
    10 2022          Mississippi  South       20.7

Code

``` r

# 10 lowest mortality rates
datFull |>
  select(YEAR, state, Region, Death.Rate) |>
  arrange(Death.Rate) |>
  head(10)
```

       YEAR         state    Region Death.Rate
    1  2021 New Hampshire Northeast        0.0
    2  2020 New Hampshire Northeast        0.0
    3  2018  Rhode Island Northeast        0.0
    4  2015       Wyoming      West        0.0
    5  2005 New Hampshire Northeast        0.0
    6  2024 New Hampshire Northeast        1.4
    7  2020         Maine Northeast        1.6
    8  2005          Iowa   Midwest        1.6
    9  2021         Maine Northeast        1.7
    10 2019         Idaho      West        1.7

The study further listed out the 10 highest and 10 lowest mortality
rates and their corresponding year-state-region information. It is
noticable that all 10 highest mortality rate records are from the South
region, 7 out of them are from District of Columbia. 8 out of 10
happened in the years of 2020-2024.

Also, 7 out of 10 lowest mortality rate records are from the Northeast
region. None of these happened in the years of 2022-2024.

#### Outliers Detection

Code

``` r

q1 = quantile(datFull$Death.Rate, 0.25)
q3 = quantile(datFull$Death.Rate, 0.75)
iqr = IQR(datFull$Death.Rate)
lb <- q1-1.5*iqr
ub <- q3+1.5*iqr
# lb
# ub
outliers <- datFull |>
  filter(Death.Rate < lb | Death.Rate > ub) |>
  select(YEAR, state, Region, Death.Rate)
# outliers by year
outliers |>
  count(YEAR, sort = TRUE)
```

       YEAR n
    1  2021 4
    2  2020 3
    3  2022 3
    4  2023 3
    5  2024 2
    6  2005 1
    7  2015 1
    8  2016 1
    9  2018 1
    10 2019 1

Code

``` r

# outliers by state
outliers |>
  count(state, sort = TRUE)
```

                     state  n
    1 District of Columbia 10
    2          Mississippi  5
    3            Louisiana  4
    4              Alabama  1

Code

``` r

# outliers by region
outliers |>
  count(Region, sort = TRUE)
```

      Region  n
    1  South 20

A total of 20 outliers were detected by filtering all the observations
that is outside of the interval-bound \[ Q1-1.5\*IQR , Q3+1.5\*IQR \],
which is \[-3.75, 15.85\]. Among them, all 20 outliers are from the
South region, including 10 from District of Columbia, 5 from
Mississippi, 4 from Louisiana, and 1 from Alabama. If counted by year,
75% outliers are from years 2020-2024.

These outliers were kept in dataset since they might reflect temporal or
spatial trend information, not only data errors.

## Temporal Analysis of Mortality Rate

#### Annually-grouped Data:

Code

``` r

annualdat <- datFull |>
  group_by(YEAR) |>
  summarize(
    n = n(),
    mean = mean(Death.Rate),
    sd = sd(Death.Rate),
    IQR = IQR(Death.Rate),
    min = min(Death.Rate),
    Q1 = quantile(Death.Rate, 0.25),
    median = median(Death.Rate),
    Q3 = quantile(Death.Rate, 0.75),
    max = max(Death.Rate),
    IQR = IQR(Death.Rate),
    .groups = "drop"
  ) |>
  arrange(YEAR)
head(annualdat)
```

    # A tibble: 6 × 10
       YEAR     n  mean    sd   IQR   min    Q1 median    Q3   max
      <int> <int> <dbl> <dbl> <dbl> <dbl> <dbl>  <dbl> <dbl> <dbl>
    1  2005    48  5.97  4.21  4.18   0    3.2    5.7   7.38  28.3
    2  2014    48  5.12  2.60  3.45   1.9  3.08   4.85  6.52  13.7
    3  2015    49  5.72  3.21  3.9    0    3.4    5.5   7.3   17.5
    4  2016    46  6.45  3.31  4.65   1.9  3.78   6.3   8.42  16.8
    5  2017    45  6.69  3.36  4.8    2.2  3.7    6.5   8.5   15.6
    6  2018    49  6.12  3.71  4.5    0    3.2    5.9   7.7   19.4

A annually-grouped summary dataset was prepared for exploring temporal
trend in mortality rates. The first 6 rows are shown above (a total of
12 rows, each row represents one year).

#### Annual Central Tendency by Line Plot

Code

``` r

ggplot(annualdat, aes(x = as.factor(YEAR))) + 
  geom_ribbon(
    aes(ymin = mean - sd, ymax = mean + sd, group = 1),
    fill = "yellow", alpha = 0.15) +
  geom_line(
    aes(y = mean, color = "Mean", group = 1)) +
  geom_line(
    aes(y = median, color = "Median", group = 1)) +
  geom_point(aes(y = mean, color = "Mean")) +
  geom_point(aes(y = median, color = "Median")) +
  scale_color_manual(values = c("Mean" = "red", "Median" = "blue")) +
  labs(
    title = "Annual Central Tendency of Mortality Rates",
    x = "Year",
    y = "Mortality Rate (per 100,000 Population)"
  ) +
  theme_minimal() +
  theme(
    axis.text.x = element_text(angle = 45, hjust = 1)
  )
```

![](vignette2CDCmurd_files/figure-html/unnamed-chunk-11-1.png)

Mean and median mortality rates follow a similar tempotal pattern:
decreased from 2005 to 2014 (a “jump”, no year data in between), then an
increased trend between 2014 and 2017, then dropped sligthly between
2017 and 2019, followed by a substantial increasing trend from 2019 to
2021, and lastly a continuous decreasing trend up to 2024.

Mean (the red line) is consistently higher than median (the blue line),
supports the right-skewness observed in EDA.

The yellow shaded area represents the range: Mean $`\pm`$ 1 \*
Standandard Deviation, becomes noticeably wider between 2019 and 2023,
indicating a greater variability in mortality rates data during this
period.

#### Temporal Changes in Distribution and Variability by Boxplots

Code

``` r

ggplot(datFull, aes(x = factor(YEAR), y = Death.Rate)) +
  geom_boxplot(
    fill = "pink",
    alpha = 0.7
  ) +
  stat_summary(
    fun = mean,
    geom = "point",
    color = "red",
    size = 2
  ) +
  labs(
    title = "Distribution of Mortality Rates by Year",
    x = "Year",
    y = "Mortality Rate (per 100,000 Population)",
    caption = "Red points represent annual mean mortality rates."
  ) +
  theme_minimal() +
  theme(
    axis.text.x = element_text(angle = 45, hjust = 1)
  )
```

![](vignette2CDCmurd_files/figure-html/unnamed-chunk-12-1.png)

The above boxplot provide additional insights in distribution and
variability changes over years. Between 2020 and 2022, both the lower
and upper quartiles shifted upward compared to previous years, meaning
the increase in mortality rates was a trend, not only driven by a few
extreme observations.

The IQR also became noticeably wider in 2021, indicating greater
variability across states in that year. Since 2022, the distribution
gradually shrank, shifted downward, and became less dispersed. However,
several extremely high mortality rates remained, with the highest
observed mortality rate in 2023.

## Spatial Analysis

#### Regionally-grouped Data

Code

``` r

regiondat <- datFull |>
  group_by(Region) |>
  summarize(
    n = n(),
    n_states = n_distinct(state),
    mean = mean(Death.Rate),
    sd = sd(Death.Rate),
    min = min(Death.Rate),
    Q1 = quantile(Death.Rate, 0.25),
    median = median(Death.Rate),
    Q3 = quantile(Death.Rate, 0.75),
    max = max(Death.Rate),
    IQR = IQR(Death.Rate),
    .groups = "drop"
  ) |>
  arrange(desc(mean))
head(regiondat)
```

    # A tibble: 4 × 11
      Region        n n_states  mean    sd   min    Q1 median    Q3   max   IQR
      <fct>     <int>    <int> <dbl> <dbl> <dbl> <dbl>  <dbl> <dbl> <dbl> <dbl>
    1 South       204       17  9.96  4.88   4.1   6.7   8.5  11.4   33.1  4.73
    2 Midwest     140       12  5.77  2.71   1.6   3.4   5.65  7.3   14    3.9
    3 West        150       13  5.16  2.78   0     3     4.5   6.68  15.3  3.68
    4 Northeast    90        9  3.44  1.78   0     2.3   3.15  4.47   9.2  2.17

A regionally-grouped summary dataset was prepared for exploring
geographical trend, particularly regional, in mortality rates. A total
of 4 rows are shown above, each represents one region.

#### Regional Central Tendency by Barplot

Code

``` r

ggplot(regiondat, aes(x = reorder(Region, mean), y = mean)) +
  geom_col(
    aes(fill = Region),
    width = 0.6,
    alpha = 0.7
  ) +
  geom_errorbar(
    aes(ymin = mean - sd, ymax = mean + sd),
    width = 0.15
  ) +
  geom_point(
    aes(y = median),
    color = "blue",
    size = 3
  ) +
  labs(
    title = "Central Tendency of Mortality Rates by Region",
    x = "Geographic Regions",
    y = "Mortality Rate (per 100,000 Population)"
  ) +
  theme_minimal()
```

![](vignette2CDCmurd_files/figure-html/unnamed-chunk-14-1.png)

The height of each bar represents the mean homicide mortality rate of
all state-year observations within each region. The blue points
represent regional medians, while the error bars represent mean $`\pm`$
1\* standard deviation, representing within-region variability.

South has the highest mean and median mortality rates (9.96 and 8.50 per
100,000 population, respectively), followed by the Midwest, West, and
Northeast. The mean mortality rate in the South is roughly three times
that in the Northeast (3.44). South also has the largest within-region
variability, SD of 4.88, while Northeast has the smallest SD of 1.78.

#### Regional Difference in Distribution and Variability by Boxplots

Code

``` r

ggplot(datFull, aes(x = Region, y = Death.Rate, fill = Region)) +
  geom_boxplot() +
  stat_summary(
    fun = mean,
    geom = "point",
    color = "red",
    size = 2
  ) +
  labs(
    title = "Distribution of Mortality Rates by Region",
    x = "Geographic Regions",
    y = "Mortality Rate (per 100,000 Population)",
    caption = "Red points represent regional mean mortality rates."
  ) +
  theme_minimal()
```

![](vignette2CDCmurd_files/figure-html/unnamed-chunk-15-1.png)

The boxplots agreed with the observations on distrubutions above.
Additionally, both tth the lower and upper quartiles are clearly higher
in South than in other three regions, meaning that it had has an overall
higher mortality rate, which is not only driven by the extreme
observations although with the longest upper tail. Midwest and West have
relatively similar distributions, with overlap between their IQRs.
Northeast has the narrowest IQR and generally lower mortality rates.

#### State-level-grouped Data

Code

``` r

statedat <- datFull |>
  group_by(Location, state, Region, lon, lat) |>
  summarize(
    n_years = n_distinct(YEAR),
    mean = mean(Death.Rate),
    sd = sd(Death.Rate),
    min = min(Death.Rate),
    Q1 = quantile(Death.Rate, 0.25),
    median = median(Death.Rate),
    Q3 = quantile(Death.Rate, 0.75),
    max = max(Death.Rate),
    IQR = IQR(Death.Rate),
    .groups = "drop"
  ) |>
  arrange(desc(mean))
head(statedat)
```

    # A tibble: 6 × 14
      Location      state Region    lon   lat n_years  mean    sd   min    Q1 median
      <chr>         <chr> <fct>   <dbl> <dbl>   <int> <dbl> <dbl> <dbl> <dbl>  <dbl>
    1 District of … Dist… South   -77.0  38.9      12  22.3  6.04  13.7 17.3    22.3
    2 MS            Miss… South   -89.8  32.7      12  15.8  4.78   9   11.9    14.4
    3 LA            Loui… South   -92.3  30.6      12  15.8  3.37  11.7 13.2    14.6
    4 AL            Alab… South   -86.8  32.6      12  12.6  2.34   8.1 11.4    12.8
    5 NM            New … West   -106.   34.5      12  11.0  2.94   6.8  8.38   10.8
    6 MO            Miss… Midwe…  -92.5  38.3      12  10.6  2.01   7.3  9.55   10.6
    # ℹ 3 more variables: Q3 <dbl>, max <dbl>, IQR <dbl>

A state-level-grouped summary dataset was prepared for exploring
geographical trend, particularly state level, in mortality rates. The
first 6 rows are shown above (a total of 51 rows, each row represents
one specific state).

#### State-level Average Mortality Rates Comparison

Code

``` r

ggplot(statedat,
       aes(x = reorder(state, mean), y = mean, fill = Region)) +
  geom_col(alpha = 0.8) +
  geom_hline(
    yintercept = mean(datFull$Death.Rate),
    color = "red",
    linetype = "dashed"
  ) +
  coord_flip() +
  scale_fill_manual(
    values = c(
      "Midwest" = "pink",
      "Northeast" = "mediumpurple",
      "South" = "orange",
      "West" = "lightgreen"
    )
  ) +
  labs(
    title = "Average Homicide Mortality Rates by State",
    x = "States",
    y = "Average Mortality Rate (per 100,000 Population)"
  ) +
  theme_minimal() +
  theme(
    legend.position = "bottom",
    panel.grid.major.y = element_blank()
  )
```

![](vignette2CDCmurd_files/figure-html/unnamed-chunk-17-1.png)

Each bar represents the average mortality rate for each state across all
years, with colors indicating geographic regions, where the bars are
sorted descendingly. The red dashed line represents the overall mean
mortality rate of 6.72 per 100,000 population.

Significant differences in mean mortality rates are observed across
states. The District of Columbia has the highest average mortality rate,
followed by Mississippi, Louisiana, and Alabama, which are all from
South, thus we could conclude that the higher regional mortality rate
observed previously is a true trend rather than driven by only the
District of Columbia. In contrast, most states in the Northeast have
average mortality rates below the overall mean, with New Hampshire
having the lowest.

However, differences also exist among states within the same region,
like in the South, Midwest, and West, where some exceed the overall mean
and some remain low. Therefore, regional averages alone may have hidden
geographic variability information.

## Spatiotemporal Analysis

#### State-Year Mortality Rate Heatmap

Code

``` r

heatmapdat <- datFull |>
  select(YEAR, state, Region, Death.Rate) |>
  complete(
    nesting(state, Region),
    YEAR = sort(unique(datFull$YEAR))
  ) 
heatmapdat <- heatmapdat |>
  mutate(
    Region = factor( Region, levels = c("South", "Midwest", "West", "Northeast"))
  )

ggplot(heatmapdat,
       aes(x = factor(YEAR), y = state, fill = Death.Rate)) +
  geom_tile(color = "white", linewidth = 0.3) +
  facet_grid(
    Region ~ .,
    scales = "free_y",
    space = "free_y"
  ) +
  scale_fill_gradient(low = "lightyellow", high = "darkred", na.value = "grey80") +
  labs(
    title = "State-Year Mortality Rate Heatmap",
    x = "Year", fill = "Mortality Rate",
    caption = "Grey cells represent missing observations."
  ) +
  theme_minimal() +
  theme(
    panel.grid = element_blank(),
    panel.spacing = unit(0.5, "lines"),
    strip.text.y = element_text(face = "bold", size = 11),
    axis.text.y = element_text(size = 9),
    axis.text.x = element_text(angle = 45, hjust = 1),
    legend.position = "right"
  )
```

![](vignette2CDCmurd_files/figure-html/unnamed-chunk-18-1.png)

In the heatmap above, x-axis is years, the temporal trend, while y-axis
is state, the spatial trend (where states are partially orderly by
region as labeled in the y-axis on right-side). Each cell represents the
mortality rate of a specific state in a given year.

Consistent with all previous temporal spatial analysis, South generally
shows higher mortality rates across the observed years, particularly in
the District of Columbia, Mississippi, Louisiana, and Alabama, while
most states in the Northeast maintain relatively low mortality rates
over time, and Northeast contains most missing values. These patterns
indicates that geographical disparities in homicide mortality rates are
relatively general, that is, such patterns are not limited to specific
years.

In terms of temporal patterns, many states across different regions
started an increase in mortality rates around 2020 or 2021, followed by
a decline in the following years. However, the magnitude and duration of
these changes vary across states. For example, Mississippi and New
Mexico both experienced a noticeable increase in mortality rates in
2021. However, Mississippi started dropping right after, while New
Mexico maintained relatively elevated mortality rates in recent years.

This heatmap can also show within-region variability. For example,
Pennsylvania seems to have relatively high mortality rates compared to
other states in the Northeast, particularly during 2020–2023. It’s
comparable to, and even exceeds, those of some states in the Midwest and
West, indicating that states within the same region could have various
patterns.

#### Interactive Spatiotemporal Plot

Data Preparation

Code

``` r

all_centers <- datFull |>
  select(Location, state, Region, lon, lat) |>
  distinct()
rates <- datFull |>
  select(Location, YEAR, Death.Rate) |>
  complete(
    Location,
    YEAR = sort(unique(datFull$YEAR))
  ) |>
  group_by(Location) |>
  arrange(YEAR, .by_group = TRUE) |>
  mutate(
    change = ifelse(
      YEAR - lag(YEAR) == 1,
      Death.Rate - lag(Death.Rate),
      NA_real_
    )
  ) |>
  ungroup()
historical <- datFull |>
  group_by(Location) |>
  summarize(
    mean = mean(Death.Rate),
    sd = sd(Death.Rate),
    median = median(Death.Rate),
    IQR = IQR(Death.Rate),
    min = min(Death.Rate),
    max = max(Death.Rate),
    n_years = n(),
    .groups = "drop"
  )
mapdat <- all_centers |>
  left_join(rates, by = "Location") |>
  left_join(historical, by = "Location")
```

Create Color Palette

Code

``` r

pal <- colorNumeric(
  palette = "YlOrRd",
  domain = mapdat$Death.Rate,
  na.color = "grey80"
)
```

Render the Proportional Circle Map

Code

``` r

m <- leaflet(width = "100%", height = 750) %>%
  addProviderTiles(providers$Esri.WorldTopoMap) %>%
  setView(lng = -98.5795, lat = 39.8283, zoom = 4)

years <- sort(unique(mapdat$YEAR), decreasing = TRUE)

for (yr in years) {
  
  yeardat <- mapdat |>
    filter(YEAR == yr)
  
  m <- m %>%
    addCircleMarkers(
      data = yeardat,
      lng = ~lon,
      lat = ~lat,
      radius = ~ifelse(is.na(Death.Rate), 3,
                       pmax(3, Death.Rate)),
      color = ~pal(Death.Rate),
      fillColor = ~pal(Death.Rate),
      fillOpacity = 0.7,
      stroke = TRUE,
      weight = 1,
      group = as.character(yr),
      popup = ~paste0(
        "<strong>", state, "</strong>",
        "<br>Region: ", Region,
        "<br>Year: ", YEAR,
        "<br>Mortality Rate: ", round(Death.Rate, 2),
        "<br>Change from Previous Year: ", round(change, 2),
        "<hr>",
        "<strong>Historical Statistics</strong>",
        "<br>Mean: ", round(mean, 2),
        "<br>SD: ", round(sd, 2),
        "<br>Median: ", round(median, 2),
        "<br>IQR: ", round(IQR, 2),
        "<br>Min: ", round(min, 2),
        "<br>Max: ", round(max, 2)
      )
    )
}

m <- m %>%
  addLegend(
    pal = pal,
    values = mapdat$Death.Rate,
    opacity = 0.7,
    title = "Mortality Rate<br>(per 100,000 population)",
    position = "bottomleft"
  ) %>%
  addLayersControl(
    baseGroups = as.character(years),
    options = layersControlOptions(collapsed = FALSE)
  ) %>%
  hideGroup(as.character(years[-1]))

m
```

This interactive proportional circle map allows audiences to further
explore the spatial and temporal patterns of homicide mortality rates.
Users can select a specific year using the year selection panel in the
upper-right corner. Both larger circles and darker colors indicate
higher mortality rates.

By clicking on a circle, users can access more detailed information
about the selected state, including its geographic region, year
selected, annual mortality rate, change from the previous year (if
available), and historical summary statistics (mean, SD, median, IQR,
min, and max) across available years. Users can also zoom in and out or
move around the map to explore specific geographic areas.

## Limitations

#### Independence of Observations

Observations in this dataset are not independent, as the summary table
shows, this dataset is constructed from 12 years of records of 51 states
repeated. While this is less of a concern for descriptive statistics and
data visualizations, statistical testing and CI estimation would need to
carefully deal with such dependence. This is also the reason mean
$`\pm`$ SD was used to describe variability.

#### Missingness

Although only 4.58% of the observations had missing values in
Death.Rate, missingness was concentrated in certain states and was
probably due to low death counts. Excluding these observations could
introduce bias and affect comparisons across states. Also, there’s a gap
between 2005 and 2014 (2006–2013 data missing). The connected lines in
the temporal visualization should not represent the actual mortality
trends during this period.

#### Outliers Detection from Boxplot

Since none of the mortality rates are negative, and the calculated lower
bound of the IQR-based outlier detection formula is negative, no
lower-tail outliers were identified in this analysis. However, several
observations had mortality rates of zero, which may still be outliers
intuitively.

#### Limited Covariates，Lack of Confounders

The dataset contains limited information beyond mortality rates, death
counts, years, and geographic locations. Potential confounding factors,
such as demographic and socioeconomic characteristics, were not adjusted
for.

## Conclusion

Overall, the U.S. homicide mortality rates across all observed records
showed a right-skewed distribution with substantial variability and a
mean of 6.72 per 100,000 population.

From temporal patterns, both mortality rates and their variability
across states increased noticeably around 2020–2021, lasted about 2
years, and were then followed by a general decreasing trend toward 2024.
From spatial patterns, South had the highest mortality rates and
variability, while Northeast had the lowest. However, noticeable
differences also existed among states within the same region.

The spatiotemporal analysis further showed that these geographic
disparities were relatively persistent across the observed years. While
many states experienced similar temporal trends, the magnitude and
duration of these changes varied across states.

In conclusion, these findings highlight the importance of considering
both spatial and temporal dimensions when exploring homicide mortality
patterns. The final interactive map integrates information from the
previous analyses into a single direct visualization.

## References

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

## AI Clarification

AI model, ChatGPT -instant, was mainly used to assist with the following
three aspects of this analysis:

1.  Interactive visualization: Based on the bonus question from BST 260
    Problem Set 3, AI helped me extend the interactive proportional
    circle map by adding a year-selection panel, adjusting circle sizes,
    and displaying more detailed state-specific information. I also
    learned how to use lag() to calculate changes in mortality rates
    from the previous year while accounting for gaps between years.
2.  Visualization improvement: AI helped me optimized several
    visualizations, including adding mean and median reference lines to
    histograms, organizing heatmap panels by geographic region in a
    specified order by manually setting “levels” to regions, and
    adjusting legends and fill colors. I also learned how to use
    geom_ribbon() to visualize variability using mean ± SD in the
    temporal analysis.
3.  Data preparation for spatiotemporal analysis: AI taught me how to
    complete() should be used to restore missing state-year combinations
    as NA values, allowing missing observations to be explicitly
    displayed in the heatmap.
