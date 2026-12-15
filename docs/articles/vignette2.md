# Changes in Homicide Mortality Rates Across U.S. States

## Abstract

Homicide remains an important public health concern in the United
States. National homicide mortality rates increased around 2020–2021 and
later declined. However, national trends may not reflect changes within
individual states. Examining state-level changes may help identify
geographic differences in homicide mortality.

**Research question:** How did average annual age-adjusted homicide
mortality rates across U.S. states and the District of Columbia change
from 2017–2019 to 2022–2024?

**Methods:** I use homicide mortality data from the CDC National Center
for Health Statistics (NCHS) to compare age-adjusted homicide mortality
rates between two periods: 2017–2019 and 2022–2024. I restrict the
primary analysis to states with available mortality rates in all six
years, resulting in 270 state-year records across 44 states and the
District of Columbia. I use descriptive statistics and interactive
visualizations to examine geographic and temporal patterns. I conduct a
paired t-test to estimate the mean within-state change in mortality
rates and a Wilcoxon signed-rank test as a supplementary analysis.
Sensitivity analyses are conducted to evaluate the influence of states
with unusually large increases.

**Results:** The mean age-adjusted homicide mortality rate across the 45
included states increased from 6.62 to 7.81 deaths per 100,000
population, with 38 (84.44%) experiencing an increase. The paired t-test
estimated a mean within-state increase of 1.18 deaths per 100,000
population (95% CI: 0.70–1.67; $`p = 1.23 \times 10^{-5}`$). The mean
annual mortality rate peaked in 2021 and subsequently declined but
remained above pre-pandemic levels in 2024. Sensitivity analyses
excluding states with the largest increases continued to show positive
mean changes.

**Conclusion:** Average annual age-adjusted homicide mortality rates
increased across most included states between 2017–2019 and 2022–2024,
although the magnitude of these changes varied considerably. These
findings highlight the importance of examining state-level mortality
patterns rather than relying solely on national trends.

## 1. Data Provenance

### 1.1 Data Source

The data used in this analysis come from the Centers for Disease Control
and Prevention (CDC) National Center for Health Statistics (NCHS). The
NCHS publishes state-level mortality statistics through its Stats of the
States website, including the number of deaths and age-adjusted
mortality rates for different causes of death.

For this analysis, I focus on homicide mortality. The mortality rates
are expressed as deaths per 100,000 population, and are age-adjusted to
account for differences in age distribution across populations. This
allows for more meaningful comparisons across states and years.

The original data and supporting information are publicly available
through the [CDC Homicide Mortality
website](https://www.cdc.gov/nchs/state-stats/deaths/homicide.html).

### 1.2 Data Access and Initial Exploration

The dataset used in this analysis, `cdcmurd`, was previously introduced
in [BST 260 Problem Set
3](https://vjcitn.github.io/2026vjc/psets2026/pset-03-various.html) and
is available through the `finalproject` R package.

Code

``` r

library(dplyr)
library(ggplot2)
library(ggiraph)

data("cdcmurd", package = "finalproject")
```

I first examine the structure and dimensions of the original dataset.

Code

``` r

class(cdcmurd)
```

    [1] "data.frame"

Code

``` r

glimpse(cdcmurd)
```

    Rows: 612
    Columns: 5
    $ YEAR       <int> 2024, 2024, 2024, 2024, 2024, 2024, 2024, 2024, 2024, 2024,…
    $ Location   <chr> "AL", "AK", "AZ", "AR", "CA", "CO", "CT", "DE", "District o…
    $ Death.Rate <dbl> 13.3, 7.7, 6.4, 8.5, 4.5, 5.1, 3.0, 6.9, 23.3, 5.5, 9.2, 2.…
    $ Deaths     <int> 645, 56, 467, 247, 1768, 305, 104, 67, 172, 1183, 1001, 39,…
    $ URL        <chr> "/nchs/state-stats/states/al.html", "/nchs/state-stats/stat…

The original dataset is stored as a data frame containing **612 records
and 5 variables**. Each record contains homicide mortality information
for a reported geographic location and year.

### 1.3 Variables of Interest

I examine the five available variables in the original dataset.

| Variable | Description | Role in Analysis |
|----|----|----|
| `YEAR` | Calendar year | Study period and temporal analysis |
| `Location` | State abbreviation or state name | Geographic identifier |
| `Death.Rate` | Age-adjusted homicide mortality rate per 100,000 population | Primary outcome |
| `Deaths` | Number of deaths due to homicide | Descriptive statistics |
| `URL` | Relative link to the CDC state statistics page | Source information |

Based on the research question, I retain `YEAR`, `Location`,
`Death.Rate`, and `Deaths` for the analysis. The `URL` variable provides
source information, but is not needed for the statistical analysis.

The year and death count are stored as integers, the mortality rate is
stored as a numerical variable, and the location is stored as a
character string. Therefore, no type conversion is necessary at this
stage.

## 2. Data Preparation

### 2.1 Duplicate Checks

Each record in the dataset is expected to represent homicide mortality
information for one state in one year. I first check for identical
records and then examine whether any state has more than one record in
the same year.

Code

``` r

cdcmurd %>%
  summarize(
    total_records = n(),
    duplicate_rows = sum(duplicated(cdcmurd)),
    unique_state_year = n_distinct(Location, YEAR)
  ) %>%
  knitr::kable(
    caption = "Summary of duplicate checks in the original dataset",
    col.names = c(
      "Total records",
      "Duplicate records",
      "Unique state-year combinations"
    )
  )
```

| Total records | Duplicate records | Unique state-year combinations |
|--------------:|------------------:|-------------------------------:|
|           612 |                 0 |                            612 |

Summary of duplicate checks in the original dataset {.table
.caption-top}

All 612 records have unique state-year combinations, with no identical
or repeated records. Therefore, **no records are excluded during
duplicate checks**.

### 2.2 Variable Selection

I create a separate dataset containing the four variables identified in
Section 1.3, while preserving the original dataset. I rename the
selected variables to make them easier to work with throughout the
analysis.

Code

``` r

homicide_clean <- cdcmurd %>%
  select(YEAR, Location, Death.Rate, Deaths) %>%
  rename(
    year = YEAR,
    state = Location,
    death_rate = Death.Rate,
    deaths = Deaths
  )

glimpse(homicide_clean)
```

    Rows: 612
    Columns: 4
    $ year       <int> 2024, 2024, 2024, 2024, 2024, 2024, 2024, 2024, 2024, 2024,…
    $ state      <chr> "AL", "AK", "AZ", "AR", "CA", "CO", "CT", "DE", "District o…
    $ death_rate <dbl> 13.3, 7.7, 6.4, 8.5, 4.5, 5.1, 3.0, 6.9, 23.3, 5.5, 9.2, 2.…
    $ deaths     <int> 645, 56, 467, 247, 1768, 305, 104, 67, 172, 1183, 1001, 39,…

The cleaned dataset contains **612 records and 4 variables**. Since the
selected variables are already stored in appropriate data types, no type
conversion is necessary.

### 2.3 Missingness and Data Quality

I first examine the number and percentage of missing values across the
four selected variables.

Code

``` r

homicide_clean %>%
  summarize(across(everything(),
                   ~ sum(is.na(.) | trimws(.) == ""))) %>%
  tidyr::pivot_longer(
    everything(),
    names_to = "Variable",
    values_to = "Missing"
  ) %>%
  mutate(
    Percentage = round(Missing / nrow(homicide_clean) * 100, 2)
  ) %>%
  knitr::kable(
    caption = "Missingness of selected variables",
    col.names = c(
      "Variable",
      "Missing records (n)",
      "Missing records (%)"
    ),
    digits = 2
  )
```

| Variable   | Missing records (n) | Missing records (%) |
|:-----------|--------------------:|--------------------:|
| year       |                   0 |                0.00 |
| state      |                   0 |                0.00 |
| death_rate |                  28 |                4.58 |
| deaths     |                   0 |                0.00 |

Missingness of selected variables {.table .caption-top}

I also examine the range of available years and check whether mortality
rates and death counts contain negative or zero values.

Code

``` r

range(homicide_clean$year, na.rm = TRUE)
```

    [1] 2005 2024

Code

``` r

summary(homicide_clean$death_rate)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's
       0.00    3.60    6.10    6.72    8.50   33.10      28 

Code

``` r

summary(homicide_clean$deaths)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
       10.0    71.5   250.0   403.7   596.0  2540.0 

Code

``` r

homicide_clean %>%
  summarize(
    negative_rate = sum(death_rate < 0, na.rm = TRUE),
    zero_rate = sum(death_rate == 0, na.rm = TRUE),
    negative_deaths = sum(deaths < 0, na.rm = TRUE),
    zero_deaths = sum(deaths == 0, na.rm = TRUE)
  ) %>%
  knitr::kable(
    caption = "Data quality checks for mortality rates and death counts",
    col.names = c(
      "Negative rates",
      "Zero rates",
      "Negative death counts",
      "Zero death counts"
    )
  )
```

| Negative rates | Zero rates | Negative death counts | Zero death counts |
|---------------:|-----------:|----------------------:|------------------:|
|              0 |          5 |                     0 |                 0 |

Data quality checks for mortality rates and death counts {.table
.caption-top}

The original dataset contains records for **12 selected years between
2005 and 2024**. The median age-adjusted homicide mortality rate is
**6.10 deaths per 100,000 population**, and the median number of deaths
per state-year is **250**.

Among the 612 records, **28 (4.58%)** have missing mortality rates,
while all other selected variables have complete information. No
negative mortality rates or negative death counts are identified.

However, five records have zero mortality rates despite having positive
death counts. To better understand these unexpected values, I examine
the corresponding years, states, and reported death counts.

Code

``` r

homicide_clean %>%
  filter(death_rate == 0) %>%
  arrange(state, year) %>%
  knitr::kable(
    caption = "Records with zero homicide mortality rates",
    col.names = c("Year", "State", "Mortality rate", "Deaths")
  )
```

| Year | State | Mortality rate | Deaths |
|-----:|:------|---------------:|-------:|
| 2005 | NH    |              0 |     19 |
| 2020 | NH    |              0 |     14 |
| 2021 | NH    |              0 |     15 |
| 2018 | RI    |              0 |     16 |
| 2015 | WY    |              0 |     17 |

Records with zero homicide mortality rates {.table .caption-top}

All five records with zero mortality rates have positive death counts
ranging from 14 to 19. According to [CDC
documentation](https://wonder.cdc.gov/wonder/help/mcd.html), mortality
rates based on fewer than 20 deaths are considered unreliable under its
1999–2020 reporting guidelines. These zero values likely represent
**unavailable or unreliable mortality rates** rather than true zero
mortality rates.

I therefore recode zero mortality rates as missing values while
retaining the reported death counts.

Code

``` r

homicide_clean <- homicide_clean %>%
  mutate(death_rate = na_if(death_rate, 0))

homicide_clean %>%
  summarize(
    total_records = n(),
    missing_rate = sum(is.na(death_rate)),
    pct_missing = round(mean(is.na(death_rate)) * 100, 2)
  ) %>%
  knitr::kable(
    caption = "Missing mortality rates after recoding zero values",
    col.names = c(
      "Total records",
      "Missing rates (n)",
      "Missing rates (%)"
    )
  )
```

| Total records | Missing rates (n) | Missing rates (%) |
|--------------:|------------------:|------------------:|
|           612 |                33 |              5.39 |

Missing mortality rates after recoding zero values {.table .caption-top}

After recoding the five zero mortality rates, **33 records (5.39%)**
have missing mortality rates. All original records are retained at this
stage. Missing mortality rates will be considered when determining
eligibility for the primary analysis.

### 2.4 Study Population

Based on the research question, I restrict the analysis to two
three-year periods: **2017–2019 (pre-pandemic)** and **2022–2024
(recent)**. I exclude 2020 and 2021 to focus on changes between the
pre-pandemic and more recent periods rather than changes during the
initial years of the COVID-19 pandemic.

Code

``` r

study_years <- c(2017:2019, 2022:2024)

homicide_subset <- homicide_clean %>%
  filter(year %in% study_years)

homicide_subset %>%
  group_by(year) %>%
  summarize(
    total_states = n_distinct(state),
    missing_rates = sum(is.na(death_rate)),
    available_rates = sum(!is.na(death_rate))
  ) %>%
  knitr::kable(
    caption = "Availability of homicide mortality rates by study year",
    col.names = c(
      "Year",
      "States",
      "Missing rates",
      "Available rates"
    )
  )
```

| Year | States | Missing rates | Available rates |
|-----:|-------:|--------------:|----------------:|
| 2017 |     51 |             6 |              45 |
| 2018 |     51 |             3 |              48 |
| 2019 |     51 |             1 |              50 |
| 2022 |     51 |             2 |              49 |
| 2023 |     51 |             1 |              50 |
| 2024 |     51 |             0 |              51 |

Availability of homicide mortality rates by study year {.table
.caption-top}

All 50 states and the District of Columbia are represented in each of
the six selected years, resulting in 306 state-year records. Among these
records, **13 (4.25%) have missing mortality rates**. Missingness is
most common in 2017, while complete mortality data are available for all
states in 2024.

To ensure a consistent comparison between the two periods, I identify
states with available mortality rates in all six selected years.

Code

``` r

state_eligibility <- homicide_subset %>%
  group_by(state) %>%
  summarize(
    total_years = n_distinct(year),
    available_years = sum(!is.na(death_rate)),
    eligible = total_years == 6 & available_years == 6
  )

state_eligibility %>%
  filter(!eligible) %>%
  select(-eligible) %>%
  knitr::kable(
    caption = "States with incomplete mortality data",
    col.names = c(
      "State",
      "Total years",
      "Years with available rates"
    )
  )
```

| State | Total years | Years with available rates |
|:------|------------:|---------------------------:|
| ME    |           6 |                          4 |
| ND    |           6 |                          5 |
| NH    |           6 |                          5 |
| RI    |           6 |                          4 |
| VT    |           6 |                          2 |
| WY    |           6 |                          3 |

States with incomplete mortality data {.table .caption-top}

Six states have incomplete mortality data: Maine, North Dakota, New
Hampshire, Rhode Island, Vermont, and Wyoming. Among these states,
Vermont has the least complete data, with mortality rates available for
only two of the six selected years.

I exclude these six states and retain only states with complete
mortality data across both study periods.

Code

``` r

eligible_states <- state_eligibility %>%
  filter(eligible) %>%
  pull(state)

homicide_analysis <- homicide_subset %>%
  filter(state %in% eligible_states)

homicide_analysis %>%
  summarize(
    states = n_distinct(state),
    records = n(),
    missing_rates = sum(is.na(death_rate))
  ) %>%
  knitr::kable(
    caption = "Summary of the eligible study population",
    col.names = c(
      "States",
      "Records",
      "Missing rates"
    )
  )
```

| States | Records | Missing rates |
|-------:|--------:|--------------:|
|     45 |     270 |             0 |

Summary of the eligible study population {.table .caption-top}

The final study population consists of **44 states and the District of
Columbia (DC)**, representing 88.24% of the original study population of
50 states and DC. For simplicity, I refer to the 44 states and DC
collectively as the 45 states throughout the subsequent analyses.

Restricting the analysis to states with complete mortality data allows
for direct within-state comparisons between the two periods. However,
the exclusion of six relatively small states may limit the
generalizability of the findings to the entire United States.

### 2.5 Variable Construction

To facilitate comparisons between the two study periods, I create a
categorical variable indicating whether each record belongs to the
pre-pandemic or recent period.

Code

``` r

homicide_analysis <- homicide_analysis %>%
  mutate(
    period = factor(
      ifelse(year <= 2019, "2017-2019", "2022-2024"),
      levels = c("2017-2019", "2022-2024")
    )
  )

homicide_analysis %>%
  count(period) %>%
  knitr::kable(
    caption = "Distribution of records by study period",
    col.names = c("Period", "Records")
  )
```

| Period    | Records |
|:----------|--------:|
| 2017-2019 |     135 |
| 2022-2024 |     135 |

Distribution of records by study period {.table .caption-top}

Both study periods contain **135 state-year records**, with the same 45
states represented in each of the three years. This balanced structure
allows for direct comparisons between the two periods.

Next, I calculate the average annual age-adjusted homicide mortality
rate for each state within each study period. Averaging across three
years helps reduce the influence of year-to-year fluctuations. These
averages represent the means of three annual age-adjusted mortality
rates rather than pooled three-year mortality rates.

Code

``` r

homicide_paired <- homicide_analysis %>%
  group_by(state, period) %>%
  summarize(
    mean_rate = mean(death_rate),
    .groups = "drop"
  ) %>%
  tidyr::pivot_wider(
    names_from = period,
    values_from = mean_rate
  ) %>%
  rename(
    pre_rate = `2017-2019`,
    recent_rate = `2022-2024`
  ) %>%
  mutate(
    rate_change = recent_rate - pre_rate
  )

head(homicide_paired) %>%
  knitr::kable(
    caption = "Examples of state-level mortality rate changes",
    col.names = c(
      "State",
      "Pre-pandemic rate",
      "Recent rate",
      "Rate change"
    ),
    digits = 2
  )
```

| State | Pre-pandemic rate | Recent rate | Rate change |
|:------|------------------:|------------:|------------:|
| AK    |              9.63 |        8.80 |       -0.83 |
| AL    |             12.63 |       14.33 |        1.70 |
| AR    |              9.43 |       10.53 |        1.10 |
| AZ    |              6.20 |        7.63 |        1.43 |
| CA    |              4.80 |        5.17 |        0.37 |
| CO    |              4.53 |        6.17 |        1.63 |

Examples of state-level mortality rate changes {.table .caption-top}

The primary variable of interest, `rate_change`, is defined as:

``` math
\Delta_i = \bar{R}_{i,2022-2024} - \bar{R}_{i,2017-2019}
```

where $`\bar{R}_{i,2022-2024}`$ and $`\bar{R}_{i,2017-2019}`$ represent
the average annual age-adjusted homicide mortality rates for state $`i`$
in the recent and pre-pandemic periods, respectively.

A positive value indicates an increase in homicide mortality, while a
negative value indicates a decrease. The change is expressed in deaths
per 100,000 population.

For example, between the two study periods, the average annual
age-adjusted homicide mortality rate decreased by **0.83 deaths per
100,000 population in Alaska** and **increased by 1.70 deaths per
100,000 population in Alabama**.

### 2.6 Final Analytical Sample

Following data preparation, I construct two analytical datasets:

- `homicide_analysis`: a state-year-level dataset used to examine
  temporal patterns and geographic differences in homicide mortality.
- `homicide_paired`: a state-level dataset used to compare average
  annual homicide mortality rates between the two study periods.

Code

``` r

data.frame(
  Dataset = c("homicide_analysis", "homicide_paired"),
  Records = c(nrow(homicide_analysis), nrow(homicide_paired)),
  Variables = c(ncol(homicide_analysis), ncol(homicide_paired)),
  Missing = c(
    sum(is.na(homicide_analysis)),
    sum(is.na(homicide_paired))
  )
) %>%
  knitr::kable(
    caption = "Summary of the final analytical datasets",
    col.names = c(
      "Dataset",
      "Records",
      "Variables",
      "Missing values"
    )
  )
```

| Dataset           | Records | Variables | Missing values |
|:------------------|--------:|----------:|---------------:|
| homicide_analysis |     270 |         5 |              0 |
| homicide_paired   |      45 |         4 |              0 |

Summary of the final analytical datasets {.table .caption-top}

The state-year-level dataset contains **270 records and 5 variables**,
while the state-level dataset contains **45 records and 4 variables**.
Both datasets represent the same 44 states and the District of Columbia,
with no missing values. These datasets are used for the subsequent
descriptive and statistical analyses, respectively.

## 3. Descriptive Analysis

### 3.1 Summary of Mortality Rates

I first examine the distribution of average annual age-adjusted homicide
mortality rates across the 45 eligible states in each study period. I
calculate descriptive statistics to compare the mean, standard
deviation, and range of mortality rates between the two periods.

Code

``` r

homicide_long <- homicide_paired %>%
  tidyr::pivot_longer(
    cols = c(pre_rate, recent_rate),
    names_to = "period",
    values_to = "mean_rate"
  ) %>%
  mutate(
    period = factor(
      period,
      levels = c("pre_rate", "recent_rate"),
      labels = c("2017-2019", "2022-2024")
    )
  )

homicide_long %>%
  group_by(period) %>%
  summarize(
    n = n(),
    mean = mean(mean_rate),
    sd = sd(mean_rate),
    median = median(mean_rate),
    q1 = quantile(mean_rate, 0.25),
    q3 = quantile(mean_rate, 0.75),
    min = min(mean_rate),
    max = max(mean_rate)
  ) %>%
  knitr::kable(
    caption = "Distribution of average annual homicide mortality rates by study period",
    col.names = c(
      "Period", "N", "Mean", "SD",
      "Median", "Q1", "Q3", "Min", "Max"
    ),
    digits = 2
  )
```

| Period    |   N | Mean |   SD | Median |   Q1 |   Q3 |  Min |   Max |
|:----------|----:|-----:|-----:|-------:|-----:|-----:|-----:|------:|
| 2017-2019 |  45 | 6.62 | 3.65 |   6.37 | 3.73 | 8.37 | 2.33 | 18.77 |
| 2022-2024 |  45 | 7.81 | 4.83 |   6.87 | 4.80 | 9.80 | 2.23 | 26.70 |

Distribution of average annual homicide mortality rates by study period
{.table .caption-top}

Across the 45 states, the mean mortality rate increased from **6.62 to
7.81 deaths per 100,000 population**, while the median increased from
**6.37 to 6.87**. The standard deviation also increased from 3.65 to
4.83, indicating greater variation in homicide mortality rates across
states during the recent period.

These summary statistics give equal weight to each state, regardless of
population size, and therefore should not be interpreted as national
homicide mortality rates.

To complement the summary statistics, I use interactive boxplots to
visualize the distribution of state-level mortality rates in each study
period. I identify outliers separately within each period using the 1.5
× IQR rule and highlight them in red.

Code

``` r

homicide_long <- homicide_long %>%
  group_by(period) %>%
  mutate(
    outlier = mean_rate %in% boxplot.stats(mean_rate)$out,
    tooltip = paste0(
      "State: ", state,
      "\nPeriod: ", period,
      "\nMortality rate: ", round(mean_rate, 2)
    )
  ) %>%
  ungroup()

p <- ggplot(homicide_long, aes(x = period, y = mean_rate, fill = period)) +
  stat_boxplot(geom = "errorbar", width = 0.2) +
  geom_boxplot(alpha = 0.7, outlier.shape = NA) +
  geom_point_interactive(
    aes(color = outlier, tooltip = tooltip),
    position = position_jitter(width = 0.12, height = 0, seed = 260),
    alpha = 0.8,
    size = 2
  ) +
  scale_fill_manual(values = c("#4C78A8", "#E07B54")) +
  scale_color_manual(
    values = c("FALSE" = "gray30", "TRUE" = "#B22222"),
    labels = c("Other states", "Outliers")
  ) +
  labs(
    x = "Study period",
    y = "Homicide deaths per 100,000 population",
    color = NULL,
    title = "Distribution of average annual homicide mortality rates by study period"
    ) +
  guides(fill = "none") +
  theme_minimal() +
  theme(legend.position = "bottom")

girafe(ggobj = p, width_svg = 7.5, height_svg = 5)
```

Each point represents one state’s average annual mortality rate within a
study period. Hovering over each point displays the corresponding state,
study period, and mortality rate.

The boxplots show an upward shift in the distribution of homicide
mortality rates during 2022–2024 compared with 2017–2019. The recent
period also exhibits a wider distribution, suggesting greater geographic
variation in homicide mortality.

These outliers represent states with unusually high mortality rates and
are retained in the subsequent analyses. Although the boxplots suggest
an overall increase in mortality rates, they do not directly capture
changes within individual states.

### 3.2 Temporal Patterns

To better understand how homicide mortality rates changed over time, I
examine annual mortality rates from 2017 to 2024. Although 2020 and 2021
are excluded from the primary statistical analysis, I include these
years in the descriptive analysis to provide context for the observed
changes.

I focus on the same states included in the primary analysis to maintain
consistency across analyses.

Code

``` r

homicide_temporal <- homicide_clean %>%
  filter(
    state %in% eligible_states,
    year %in% 2017:2024
  )

annual_summary <- homicide_temporal %>%
  group_by(year) %>%
  summarize(
    n = sum(!is.na(death_rate)),
    mean_rate = mean(death_rate, na.rm = TRUE),
    median_rate = median(death_rate, na.rm = TRUE),
    sd = sd(death_rate, na.rm = TRUE)
  )

annual_summary %>%
  knitr::kable(
    caption = "Annual summary of state-level homicide mortality rates",
    col.names = c("Year", "States", "Mean", "Median", "SD"),
    digits = 2
  )
```

| Year | States | Mean | Median |   SD |
|-----:|-------:|-----:|-------:|-----:|
| 2017 |     45 | 6.69 |    6.5 | 3.36 |
| 2018 |     45 | 6.48 |    6.1 | 3.64 |
| 2019 |     45 | 6.70 |    5.9 | 4.08 |
| 2020 |     45 | 8.45 |    7.5 | 4.74 |
| 2021 |     45 | 8.91 |    8.1 | 5.65 |
| 2022 |     45 | 8.42 |    7.8 | 4.75 |
| 2023 |     45 | 7.99 |    6.8 | 5.52 |
| 2024 |     45 | 7.01 |    5.9 | 4.36 |

Annual summary of state-level homicide mortality rates {.table
.caption-top}

Mortality rates are available for all 45 states in each year from 2017
to 2024. Before the pandemic, the mean annual homicide mortality rate
remained relatively stable, ranging from 6.48 to 6.70 deaths per 100,000
population.

The mean mortality rate increased substantially in 2020 and reached its
highest level in **2021 (8.91 deaths per 100,000 population)**. It
subsequently declined to **7.01 in 2024**, although it remained above
the pre-pandemic levels. The standard deviations also tend to be higher
from 2020 onward, indicating greater variation in mortality rates across
states.

To visualize these temporal patterns, I plot annual homicide mortality
rates for individual states alongside the overall mean across all 45
states. I shade 2020 and 2021 to distinguish the two years excluded from
the primary statistical analysis.

Code

``` r

p_temporal <- ggplot() +
  annotate(
    "rect",
    xmin = 2019.5, xmax = 2021.5,
    ymin = -Inf, ymax = Inf,
    fill = "#E07B54", alpha = 0.12
  ) +
  geom_line_interactive(
    data = homicide_temporal,
    aes(
      x = year,
      y = death_rate,
      group = state,
      tooltip = state,
      data_id = state
    ),
    color = "gray65",
    alpha = 0.6
  ) +
  geom_line(
    data = annual_summary,
    aes(x = year, y = mean_rate),
    color = "#4C78A8",
    linewidth = 1.3
  ) +
  geom_point_interactive(
    data = annual_summary,
    aes(
      x = year,
      y = mean_rate,
      tooltip = paste0(
        "Year: ", year,
        "\nMean rate: ", round(mean_rate, 2)
      )
    ),
    color = "#4C78A8",
    size = 2.5
  ) +
  scale_x_continuous(breaks = 2017:2024) +
  labs(
    x = "Year",
    y = "Homicide deaths per 100,000 population",
    subtitle = "Gray: individual states; Blue: overall mean",
    title = "Annual trends in state-level homicide mortality rates, 2017–2024"
  ) +
  theme_minimal()

girafe(ggobj = p_temporal, width_svg = 7.5, height_svg = 5)
```

The figure illustrates **a clear increase in the overall mean homicide
mortality rate during 2020–2021, followed by a gradual decline from 2022
to 2024**. Although many states follow this general pattern, the
magnitude and timing of changes vary considerably across states.

Several states with higher baseline mortality rates exhibit large
absolute fluctuations over time, while many states with lower mortality
rates remain relatively stable. These differences highlight the
importance of examining state-specific changes rather than relying
solely on overall averages.

### 3.3 Geographic Differences

To examine geographic differences in homicide mortality, I compare the
average annual age-adjusted mortality rates between the two study
periods for each state. I first summarize the number and percentage of
states that experienced an increase, decrease, or no change in mortality
rates.

Code

``` r

homicide_paired <- homicide_paired %>%
  mutate(
    direction = case_when(
      near(rate_change, 0) ~ "No change",
      rate_change > 0 ~ "Increase",
      rate_change < 0 ~ "Decrease"
    )
  )

homicide_paired %>%
  count(direction) %>%
  mutate(percentage = n / sum(n) * 100) %>%
  knitr::kable(
    caption = "Direction of homicide mortality rate changes across states",
    col.names = c("Direction", "States (n)", "Percentage (%)"),
    digits = 2
  )
```

| Direction | States (n) | Percentage (%) |
|:----------|-----------:|---------------:|
| Decrease  |          7 |          15.56 |
| Increase  |         38 |          84.44 |

Direction of homicide mortality rate changes across states {.table
.caption-top}

Among the 45 states (including DC), **38 (84.44%) experienced an
increase in homicide mortality rates**, while **7 (15.56%) experienced a
decrease**. No states had unchanged mortality rates. This suggests that
the overall increase observed in Section 3.1 reflects a widespread
increase across states rather than changes limited to a few states.

To further examine the magnitude of these changes, I use an interactive
horizontal bar plot to visualize the difference in average annual
mortality rates for each state. States are ordered by their mortality
rate changes, with red indicating an increase and blue indicating a
decrease.

Code

``` r

p_geo <- homicide_paired %>%
  mutate(state_label = ifelse(state == "District of Columbia", "DC", state)) %>%
  ggplot(
    aes(
      x = reorder(state_label, rate_change),
      y = rate_change,
      fill = direction
    )
  ) +
  geom_col_interactive(
    aes(
      tooltip = paste0(
        "State: ", state_label,
        "\nPre-pandemic rate: ", round(pre_rate, 2),
        "\nRecent rate: ", round(recent_rate, 2),
        "\nRate change: ", round(rate_change, 2)
      )
    ),
    width = 0.75
  ) +
  geom_hline(yintercept = 0, color = "gray30") +
  coord_flip() +
  scale_fill_manual(
    values = c(
      "Increase" = "#B22222",
      "Decrease" = "#4C78A8",
      "No change" = "gray60"
    )
  ) +
  labs(
    x = "State",
    y = "Change in deaths per 100,000 population",
    fill = NULL,
    title = "State-level changes in homicide mortality rates between study periods"
  ) +
  theme_minimal() +
  theme(
    legend.position = "bottom",
    panel.grid.major.y = element_blank(),
    axis.text.y = element_text(size = 8)
    )

girafe(ggobj = p_geo, width_svg = 7.5, height_svg = 9)
```

The figure shows considerable variation in the magnitude of mortality
rate changes across states. The largest increase occurred in the
**District of Columbia (+7.93 deaths per 100,000 population)**, followed
by Mississippi (+6.10), Louisiana (+3.97), and New Mexico (+3.77).

While most states experienced increases, the magnitude of these
increases varied substantially. Several states experienced only small
increases, while others experienced decreases. Hovering over each bar
provides the corresponding state, mortality rates in both study periods,
and the difference between them.

These findings demonstrate substantial geographic variation in homicide
mortality changes. In the following section, I formally evaluate the
overall within-state change in mortality rates using paired statistical
analysis.

## 4. Statistical Analysis

### 4.1 Distribution of Rate Changes

To evaluate the overall within-state change in homicide mortality rates
between the two study periods, I first examine the distribution of
`rate_change` constructed in Section 2.5. Each observation represents
the difference in average annual age-adjusted homicide mortality rates
for one state.

Code

``` r

homicide_paired %>%
  summarize(
    n = n(),
    mean = mean(rate_change),
    sd = sd(rate_change),
    median = median(rate_change),
    q1 = quantile(rate_change, 0.25),
    q3 = quantile(rate_change, 0.75),
    min = min(rate_change),
    max = max(rate_change)
  ) %>%
  knitr::kable(
    caption = "Summary of within-state homicide mortality rate changes",
    col.names = c("N", "Mean", "SD", "Median", "Q1", "Q3", "Min", "Max"),
    digits = 2
  )
```

|   N | Mean |   SD | Median |   Q1 |   Q3 |   Min |  Max |
|----:|-----:|-----:|-------:|-----:|-----:|------:|-----:|
|  45 | 1.18 | 1.61 |   0.83 | 0.23 | 1.57 | -0.83 | 7.93 |

Summary of within-state homicide mortality rate changes {.table
.caption-top}

Across the 45 states, the average within-state change in homicide
mortality rates was **1.18 deaths per 100,000 population (SD = 1.61)**,
with a median change of 0.83. The changes ranged from -0.83 to 7.93
deaths per 100,000 population. The mean being higher than the median
suggests that several states with particularly large increases may
influence the overall mean.

I use a histogram to examine the distribution of mortality rate changes
and a normal Q-Q plot to assess whether the distribution approximately
follows a normal distribution.

Code

``` r

ggplot(homicide_paired, aes(x = rate_change)) +
  geom_histogram(
    bins = 15,
    fill = "#4C78A8",
    color = "white"
  ) +
  geom_vline(
    xintercept = 0,
    linetype = "dashed"
  ) +
  labs(
    title = "Distribution of within-state mortality rate changes",
    x = "Change in deaths per 100,000 population",
    y = "Number of states"
  ) +
  theme_minimal()
```

![](vignette2_files/figure-html/unnamed-chunk-22-1.png)

Code

``` r

ggplot(homicide_paired, aes(sample = rate_change)) +
  stat_qq(color = "#4C78A8", size = 2) +
  stat_qq_line(color = "#B22222", linetype = "dashed") +
  labs(
    title = "Normal Q-Q plot of mortality rate changes",
    x = "Theoretical quantiles",
    y = "Observed quantiles"
  ) +
  theme_minimal()
```

![](vignette2_files/figure-html/unnamed-chunk-23-1.png)

The histogram shows a **right-skewed** distribution of mortality rate
changes. Most states experienced relatively small to moderate increases,
while a few states experienced substantially larger increases.

The normal Q-Q plot further demonstrates **departures from normality**,
particularly in the upper tail. Although most observations in the
central portion of the distribution follow the reference line closely,
several observations in the upper tail deviate substantially from the
line.

Given the moderate sample size (n = 45), I proceed with the **paired
t-test** to estimate the mean within-state change in mortality rates,
but interpret the results with caution given the skewness of the
distribution. I also conduct a sensitivity analysis to evaluate the
influence of states with unusually large increases.

### 4.2 Paired Statistical Analysis

To evaluate whether homicide mortality rates changed between the two
study periods, I conduct a paired t-test comparing the average annual
age-adjusted mortality rates for the same 45 states. The paired t-test
accounts for the fact that mortality rates from the two study periods
are measured in the same states.

The hypotheses are:

- $`H_0: \mu_{\Delta} = 0`$: The mean within-state change in homicide
  mortality rates is zero.
- $`H_A: \mu_{\Delta} \neq 0`$: The mean within-state change in homicide
  mortality rates is not zero.

Here, $`\mu_{\Delta}`$ represents the underlying mean difference in
mortality rates between the recent and pre-pandemic periods.

I define a reusable function to conduct the paired t-test consistently
across the primary and sensitivity analyses.

Code

``` r

run_paired_test <- function(data) {
  t.test(
    data$recent_rate,
    data$pre_rate,
    paired = TRUE,
    conf.level = 0.95
  )
}

paired_test <- run_paired_test(homicide_paired)
paired_test
```


        Paired t-test

    data:  data$recent_rate and data$pre_rate
    t = 4.9262, df = 44, p-value = 1.23e-05
    alternative hypothesis: true mean difference is not equal to 0
    95 percent confidence interval:
     0.6994314 1.6679760
    sample estimates:
    mean difference
           1.183704 

The paired t-test estimates a mean within-state increase of **1.18
deaths per 100,000 population (95% CI: 0.70–1.67)** between 2017–2019
and 2022–2024. The result is statistically significant ($`t = 4.93`$,
$`df = 44`$, $`p = 1.23 \times 10^{-5}`$).

Since the 95% confidence interval does not include zero, I **reject the
null hypothesis** and conclude that there is statistical evidence of an
increase in average annual age-adjusted homicide mortality rates between
the two study periods across the included states.

Each state contributes equally to the estimated mean change, regardless
of its population size. Therefore, this estimate represents the average
within-state change rather than the change in the national homicide
mortality rate.

Given the right-skewed distribution of mortality rate changes observed
in Section 4.1, I also conduct a Wilcoxon signed-rank test as a
supplementary nonparametric analysis.

Code

``` r

wilcox.test(
  homicide_paired$recent_rate,
  homicide_paired$pre_rate,
  paired = TRUE,
  exact = FALSE
)
```


        Wilcoxon signed rank test with continuity correction

    data:  homicide_paired$recent_rate and homicide_paired$pre_rate
    V = 961, p-value = 5.717e-07
    alternative hypothesis: true location shift is not equal to 0

Unlike the paired t-test, the Wilcoxon signed-rank test uses the ranks
of the absolute within-state differences and their corresponding signs,
making it less sensitive to extreme values.

The Wilcoxon signed-rank test also produces a statistically significant
result ($`V = 961`$, $`p = 5.72 \times 10^{-7}`$). This is consistent
with the paired t-test result and suggests that the observed increase is
not solely driven by the magnitude of a few unusually large increases.

However, the Wilcoxon signed-rank test assumes symmetry of the paired
differences when interpreted as a test of location shift. Given the
observed right-skewness, I interpret this result with caution.

**Overall, both tests support an increase in homicide mortality rates
across the included states between the two study periods.** These
results are also consistent with the descriptive findings in Section
3.3, where 84.44% of states experienced an increase.

## 5. Sensitivity Analysis

The distribution of within-state mortality rate changes in Section 4.1
suggests that several states experienced unusually large increases. To
evaluate the influence of these observations on the primary findings, I
conduct two sensitivity analyses:

- Exclude the District of Columbia, which experienced the largest
  increase and differs from other states in its geographic and
  demographic characteristics.
- Exclude the four states with the largest increases in homicide
  mortality rates.

These exclusions are performed only for sensitivity analyses, as there
is no evidence that these observations represent data errors.

Code

``` r

# Exclude DC
sensitivity_dc <- homicide_paired %>%
  filter(state != "District of Columbia")

# Exclude the four largest increases
sensitivity_top4 <- homicide_paired %>%
  arrange(desc(rate_change)) %>%
  slice(-(1:4))

# Paired t-tests
test_dc <- run_paired_test(sensitivity_dc)

test_top4 <- run_paired_test(sensitivity_top4)
```

I compare the estimated mean changes, 95% confidence intervals, and
p-values from the sensitivity analyses with those from the primary
analysis.

Code

``` r

data.frame(
  Analysis = c(
    "Primary analysis",
    "Excluding DC",
    "Excluding four largest increases"
  ),
  N = c(
    nrow(homicide_paired),
    nrow(sensitivity_dc),
    nrow(sensitivity_top4)
  ),
  Mean = c(
    paired_test$estimate,
    test_dc$estimate,
    test_top4$estimate
  ),
  Lower = c(
    paired_test$conf.int[1],
    test_dc$conf.int[1],
    test_top4$conf.int[1]
  ),
  Upper = c(
    paired_test$conf.int[2],
    test_dc$conf.int[2],
    test_top4$conf.int[2]
  ),
  P = c(
    paired_test$p.value,
    test_dc$p.value,
    test_top4$p.value
  )
) %>%
  mutate(P = format.pval(P, digits = 3)) %>%
  knitr::kable(
    caption = "Comparison of primary and sensitivity analyses",
    col.names = c(
      "Analysis", "N", "Mean change",
      "95% CI lower", "95% CI upper", "P-value"
    ),
    digits = 2
  )
```

| Analysis | N | Mean change | 95% CI lower | 95% CI upper | P-value |
|:---|---:|---:|---:|---:|:---|
| Primary analysis | 45 | 1.18 | 0.70 | 1.67 | 1.23e-05 |
| Excluding DC | 44 | 1.03 | 0.65 | 1.41 | 2.33e-06 |
| Excluding four largest increases | 41 | 0.77 | 0.53 | 1.01 | 1.02e-07 |

Comparison of primary and sensitivity analyses {.table .caption-top}

After excluding DC, the estimated mean within-state increase decreased
from 1.18 to **1.03 deaths per 100,000 population (95% CI: 0.65–1.41)**.
After excluding the four states with the largest increases, the
estimated mean change further decreased to **0.77 deaths per 100,000
population (95% CI: 0.53–1.01)**.

Although the magnitude of the estimated increase became smaller, both
sensitivity analyses continued to show statistically significant
increases in homicide mortality rates between the two study periods. The
confidence intervals also became narrower despite the reduction in
sample size, reflecting reduced variability in mortality rate changes
after excluding extreme observations.

These findings suggest that states with unusually large increases
contributed to the magnitude of the overall increase but were not solely
responsible for it.

## 6. Findings and Limitations

### 6.1 Key Findings

This analysis examines changes in average annual age-adjusted homicide
mortality rates between 2017–2019 and 2022–2024 across 44 U.S. states
and the District of Columbia.

The main findings are summarized below:

- **Overall increase in homicide mortality:** The mean mortality rate
  across the included states increased from 6.62 to 7.81 deaths per
  100,000 population. The paired t-test estimated a mean within-state
  increase of 1.18 deaths per 100,000 population (95% CI: 0.70–1.67).

- **Temporal patterns:** The mean annual homicide mortality rate
  increased substantially in 2020, peaked in 2021, and gradually
  declined through 2024. However, the mean rate in 2024 remained above
  pre-pandemic levels.

- **Geographic differences:** Among the 45 included states, 38 (84.44%)
  experienced an increase in homicide mortality rates, while seven
  (15.56%) experienced a decrease. The magnitude of these changes varied
  considerably across states, with the largest increases observed in DC,
  Mississippi, Louisiana, and New Mexico.

- **Robustness of findings:** The Wilcoxon signed-rank test produced
  results consistent with the paired t-test. Sensitivity analyses
  excluding DC and the four states with the largest increases also
  showed positive mean changes, although the estimated magnitude
  decreased.

Overall, these findings suggest that the increase in homicide mortality
was widespread across the included states rather than limited to a few
states with unusually large increases. The substantial geographic
variation also highlights the importance of examining state-level
patterns alongside national trends when developing public health
strategies for violence prevention.

### 6.2 Limitations

Several limitations should be considered when interpreting these
findings.

- **Missing data and generalizability:** Six states were excluded due to
  incomplete mortality data. Because these states have relatively small
  populations, their exclusion may introduce selection bias and limit
  the generalizability of the findings to all U.S. states.

- **Equal weighting of states:** Each state contributes equally to the
  analysis, regardless of its population size. Therefore, the estimated
  mean change represents the average within-state change rather than a
  population-weighted change or a change in the national homicide
  mortality rate.

- **Statistical assumptions:** The distribution of within-state
  mortality rate changes is right-skewed, which may affect the validity
  of the paired t-test and the location-shift interpretation of the
  Wilcoxon signed-rank test. Also, both tests assume independence
  between states, which may not fully hold because neighboring states
  may share geographic, social, and economic characteristics. The
  reported confidence intervals and p-values should therefore be
  interpreted with caution.

- **Aggregation of mortality data:** The analysis relies on state-level
  mortality rates and cannot capture differences within states or across
  demographic groups. Averaging mortality rates over three years may
  also obscure year-to-year fluctuations.

- **Lack of adjustment for other factors:** Although the mortality rates
  are age-adjusted, the analysis does not account for other factors that
  may influence homicide mortality, such as socioeconomic conditions,
  unemployment, firearm-related policies, and changes in access to
  social services.

- **Limited causal interpretation:** This analysis compares mortality
  rates between two selected periods but does not establish a causal
  relationship between the COVID-19 pandemic and changes in homicide
  mortality.

### 6.3 Future Directions

Future analyses could incorporate state population estimates to examine
whether population weighting affects the overall findings. Alternative
approaches to handling missing mortality data could also help assess the
robustness of the findings to the exclusion of states with incomplete
information.

In addition, incorporating state-level socioeconomic, demographic, and
policy-related variables may help explain the observed geographic
differences. Longitudinal regression models and spatial statistical
methods could provide a more detailed understanding of temporal trends
while accounting for repeated measurements and potential dependence
between states.

Finally, examining homicide mortality patterns at the county level or
across demographic groups may help identify populations
disproportionately affected by the observed changes and inform more
targeted violence prevention efforts.
