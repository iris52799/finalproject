# Seasonal Patterns of Foodborne and Waterborne Outbreaks in the United States

## Abstract

Foodborne and waterborne disease outbreaks remain important public
health concerns in the United States. Understanding their seasonal and
geographic patterns may help guide the timing of disease surveillance
and prevention efforts.

**Research question:** Among outbreaks with onset between 2009 and 2019
reported to the CDC in a single U.S. state or the District of Columbia,
were waterborne outbreaks more likely than foodborne outbreaks to start
during the summer months (June–August)?

**Methods:** I use data from the CDC National Outbreak Reporting System
(NORS) to examine seasonal patterns of foodborne and waterborne
outbreaks. I fit logistic regression models to estimate the association
between transmission mode and summer onset, adjusting for Census region
and onset year. Mixed-effects logistic regression and state-clustered
robust standard errors are used to account for potential within-state
correlation. I examine effect modification by Census region and onset
year, calculate standardized probabilities, and conduct a sensitivity
analysis excluding potentially duplicated records.

**Results:** Of the 10,018 outbreaks included in the analysis, 8,933
were foodborne and 1,085 were waterborne. Nearly half (49.49%) of
waterborne outbreaks began during summer, compared with 25.64% of
foodborne outbreaks. After adjusting for Census region and onset year
and accounting for within-state correlation using clustered robust
standard errors, the odds of summer onset were 2.90 times as high among
waterborne outbreaks (95% CI: 2.23–3.79). There was evidence of effect
modification by Census region ($`p = 0.00116`$), but not by onset year
($`p = 0.15984`$). After accounting for regional effect modification,
the overall standardized probabilities of summer onset were 50.63% for
waterborne outbreaks and 25.61% for foodborne outbreaks, a difference of
25.03 percentage points. This difference ranged from 13.01 percentage
points in the Northeast to 31.66 percentage points in the Midwest. The
findings remained consistent after excluding potentially duplicated
records.

**Conclusion:** Waterborne outbreaks were more likely to begin during
summer than foodborne outbreaks across all Census regions and onset
years, although the magnitude of the association varied geographically.
Public health agencies could prioritize waterborne outbreak prevention
before and during summer, particularly in the Midwest and West, while
maintaining year-round foodborne outbreak prevention efforts.

## 1. Data Provenance

### 1.1 Data Source

The data used in this analysis come from the National Outbreak Reporting
System (NORS), maintained by the Centers for Disease Control and
Prevention (CDC). NORS is a national surveillance system launched in
2009 through which local, state, and territorial health departments
report disease outbreaks in the United States. The system collects
information on outbreak onset, geographic location, primary mode of
transmission, etiologic agents, exposure settings, and associated
illnesses, hospitalizations, and deaths.

The dataset includes outbreaks associated with multiple modes of
transmission, including foodborne, waterborne, person-to-person, animal
contact, and environmental transmission. For this analysis, I focus
specifically on foodborne and waterborne outbreaks.

The original data and supporting documentation are publicly available
through the [CDC NORS data
portal](https://data.cdc.gov/Foodborne-Waterborne-and-Related-Diseases/NORS/5xkq-dg7x/about_data).
It was last updated on December 20, 2024, according to the CDC data
portal.

Because NORS is a surveillance system, the data represent outbreaks that
have been identified, investigated, and reported to public health
authorities, rather than all outbreaks occurring in the United States.

### 1.2 Data Access and Initial Exploration

The dataset used in this analysis, `waterborne`, is available through
the `finalproject` R package. The original data are stored as a list of
lists, with each element representing an outbreak record.

Code

``` r

library(dplyr)
library(ggplot2)
library(tidyr)
library(knitr)
library(broom)
library(lme4)
library(sandwich)
library(lmtest)
library(emmeans)

data("waterborne", package = "finalproject")
```

Since the number of fields varies across records, I combine them into a
single data frame using
[`bind_rows()`](https://dplyr.tidyverse.org/reference/bind_rows.html),
with missing fields filled with `NA`.

Code

``` r

class(waterborne)
```

    [1] "list"

Code

``` r

outbreaks <- bind_rows(waterborne)
dim(outbreaks)
```

    [1] 66713    23

The resulting dataset contains **66,713 outbreak records and 23
variables**. All original records are retained during the conversion.

### 1.3 Variables of Interest

I first examine the 23 available variables in the original outbreak
dataset.

Code

``` r

names(outbreaks)
```

     [1] ":id"                          ":version"
     [3] ":created_at"                  ":updated_at"
     [5] "year"                         "month"
     [7] "state"                        "primary_mode"
     [9] "etiology"                     "etiology_status"
    [11] "setting"                      "illnesses"
    [13] "deaths"                       "water_exposure"
    [15] "water_type"                   "serotype_or_genotype"
    [17] "hospitalizations"             "info_on_hospitalizations"
    [19] "info_on_deaths"               "food_vehicle"
    [21] "ifsac_category"               "food_contaminated_ingredient"
    [23] "animal_type"                 

The original dataset contains 19 outbreak-related variables and four
system-generated metadata variables (`:id`, `:version`, `:created_at`,
and `:updated_at`). These metadata variables describe database records
rather than outbreak characteristics and are used only for data quality
assessment.

Based on the research question, I select five variables for the
descriptive and statistical analyses.

| Variable | Description | Role in Analysis |
|----|----|----|
| `year` | Outbreak onset year | Study period and covariate |
| `month` | Outbreak onset month | Definition of summer onset |
| `state` | Reported outbreak location | Geographic restriction and Census region |
| `primary_mode` | Primary mode of transmission | Exposure |
| `illnesses` | Number of reported illnesses per outbreak | Descriptive statistics |

Code

``` r

outbreaks %>%
  select(year, month, state, primary_mode, illnesses) %>%
  glimpse()
```

    Rows: 66,713
    Columns: 5
    $ year         <chr> "1971", "1971", "1971", "1971", "1971", "1971", "1971", "…
    $ month        <chr> "2", "6", "6", "6", "6", "6", "7", "7", "7", "7", "8", "8…
    $ state        <chr> "California", "Alabama", "Arkansas", "Missouri", "Oregon"…
    $ primary_mode <chr> "Water", "Water", "Water", "Water", "Water", "Water", "Wa…
    $ illnesses    <chr> "2", "3", "98", "2", "200", "3", "3500", "68", "187", "22…

All selected variables are originally stored as character strings. I
convert `year`, `month`, and `illnesses` to numerical variables during
data preparation.

## 2. Data Preparation

### 2.1 Duplicate Checks

Before selecting variables for analysis, I check for missing and
duplicate row identifiers in the original dataset.

Code

``` r

outbreaks %>%
  summarize(
    total_records = n(),
    missing_id = sum(is.na(`:id`) | trimws(`:id`) == ""),
    unique_id = n_distinct(`:id`, na.rm = TRUE),
    duplicate_id = sum(duplicated(`:id`) & !is.na(`:id`))
  ) %>%
  kable(
    caption = "Summary of row identifiers in the original outbreak dataset",
    col.names = c(
      "Total records",
      "Missing IDs",
      "Unique IDs",
      "Duplicate IDs"
    ),
    format.args = list(big.mark = ",")
  )
```

| Total records | Missing IDs | Unique IDs | Duplicate IDs |
|--------------:|------------:|-----------:|--------------:|
|        66,713 |           0 |     66,713 |             0 |

Summary of row identifiers in the original outbreak dataset {.table
.caption-top}

All records have unique row identifiers, with no missing or repeated
IDs.

I then check for identical records across all 19 outbreak-related
variables, excluding the four system-generated metadata variables.

Code

``` r

outbreak_vars <- names(outbreaks)[!startsWith(names(outbreaks), ":")]

duplicate_records <- outbreaks %>%
  select(all_of(outbreak_vars)) %>%
  duplicated()

sum(duplicate_records)
```

    [1] 1428

Among the 66,713 records, 1,428 (2.14%) have identical values to an
earlier record across all 19 outbreak-related variables.

To further investigate these potential duplicates, I group records with
identical outbreak characteristics and compare their metadata.

Code

``` r

dup_summary <- outbreaks %>%
  group_by(across(all_of(outbreak_vars))) %>%
  filter(n() > 1) %>%
  summarize(
    n_records = n(),
    n_id = n_distinct(`:id`),
    n_version = n_distinct(`:version`),
    n_created = n_distinct(`:created_at`),
    n_updated = n_distinct(`:updated_at`),
    .groups = "drop"
  )

dup_summary %>%
  summarize(
    total_groups = n(),
    all_unique_id = sum(n_id == n_records),
    all_unique_version = sum(n_version == n_records),
    same_created = sum(n_created == 1),
    same_updated = sum(n_updated == 1)
  ) %>%
  kable(
    caption = "Comparison of metadata within groups of records with identical outbreak characteristics",
    col.names = c(
      "Total groups",
      "Groups with distinct IDs",
      "Groups with distinct versions",
      "Same creation time",
      "Same update time"
    ),
    format.args = list(big.mark = ",")
  )
```

| Total groups | Groups with distinct IDs | Groups with distinct versions | Same creation time | Same update time |
|---:|---:|---:|---:|---:|
| 1,223 | 1,223 | 1,223 | 1,223 | 1,223 |

Comparison of metadata within groups of records with identical outbreak
characteristics {.table .caption-top}

There are 1,223 groups of records with identical outbreak
characteristics. Within each group, every record has a unique row
identifier and version identifier, while the creation and update
timestamps are identical.

The publicly available NORS dataset contains only a subset of the
information collected during outbreak investigations. Distinct outbreaks
may therefore share identical recorded characteristics. For example, two
foodborne outbreaks may occur in the same state and month and have the
same reported cause, setting, and number of illnesses.

Since the available information is insufficient to confirm whether these
records represent duplicate outbreaks, I **retain all records** in the
primary analysis. A sensitivity analysis will be conducted by retaining
only one record for each unique combination of the 19 outbreak-related
variables to assess whether this decision affects the findings.

### 2.2 Variable Selection and Type Conversion

I create a separate dataset containing the five variables identified in
Section 1.3, while preserving the original dataset. I also convert
`year`, `month`, and `illnesses` to numerical variables.

Code

``` r

outbreaks_clean <- outbreaks %>%
  select(year, month, state, primary_mode, illnesses) %>%
  mutate(
    year = as.integer(year),
    month = as.integer(month),
    illnesses = as.numeric(illnesses)
  )

dim(outbreaks_clean)
```

    [1] 66713     5

The cleaned dataset contains **66,713 records and 5 variables** before
applying the study eligibility criteria.

### 2.3 Missingness Assessment

I examine the number and percentage of missing values across all
selected variables, treating both `NA` values and empty strings as
missing.

Code

``` r

outbreaks_clean %>%
  summarize(across(everything(), ~ sum(is.na(.) | trimws(.) == ""))) %>%
  pivot_longer(
    everything(),
    names_to = "Variable",
    values_to = "Missing"
  ) %>%
  mutate(
    Percentage = round(Missing / nrow(outbreaks_clean) * 100, 2)
  ) %>%
  kable(
    caption = "Missingness of selected variables before applying study eligibility criteria",
    col.names = c(
      "Variable",
      "Missing records (n)",
      "Missing records (%)"
    ),
    format.args = list(big.mark = ","),
    digits = 2
  )
```

| Variable     | Missing records (n) | Missing records (%) |
|:-------------|--------------------:|--------------------:|
| year         |                   0 |                   0 |
| month        |                   0 |                   0 |
| state        |                   0 |                   0 |
| primary_mode |                   0 |                   0 |
| illnesses    |                   0 |                   0 |

Missingness of selected variables before applying study eligibility
criteria {.table .caption-top}

All five selected variables have no missing values. Therefore, no
records are excluded due to missingness.

### 2.4 Study Population

Based on the research question, I restrict the analysis to outbreaks
that meet the following eligibility criteria:

- Outbreak onset between 2009 and 2019 (inclusive).
- Primary mode of transmission recorded as foodborne or waterborne.
- Outbreak location within a single U.S. state or DC.
- Valid outbreak onset month (1–12).

I first examine the available onset years, months, transmission modes,
and geographic locations.

Code

``` r

range(outbreaks_clean$year)
```

    [1] 1971 2023

Code

``` r

sort(unique(outbreaks_clean$month))
```

     [1]  1  2  3  4  5  6  7  8  9 10 11 12

Code

``` r

table(outbreaks_clean$primary_mode)
```


                                       Animal contact
                                                  655
    Environmental contamination other than food/water
                                                  132
                                                 Food
                                                24729
                                Indeterminate/unknown
                                                 5677
                                     Person-to-person
                                                32414
                                                Water
                                                 3106 

Code

``` r

sort(unique(outbreaks_clean$state))
```

     [1] "Alabama"                          "Alaska"
     [3] "Arizona"                          "Arkansas"
     [5] "California"                       "Colorado"
     [7] "Connecticut"                      "Delaware"
     [9] "District of Columbia"             "Florida"
    [11] "Georgia"                          "Guam"
    [13] "Hawaii"                           "Idaho"
    [15] "Illinois"                         "Indiana"
    [17] "Iowa"                             "Kansas"
    [19] "Kentucky"                         "Louisiana"
    [21] "Maine"                            "Maryland"
    [23] "Massachusetts"                    "Michigan"
    [25] "Minnesota"                        "Mississippi"
    [27] "Missouri"                         "Montana"
    [29] "Multistate"                       "Nebraska"
    [31] "Nevada"                           "New Hampshire"
    [33] "New Jersey"                       "New Mexico"
    [35] "New York"                         "North Carolina"
    [37] "North Dakota"                     "Northern Mariana Islands"
    [39] "Ohio"                             "Oklahoma"
    [41] "Oregon"                           "Pennsylvania"
    [43] "Puerto Rico"                      "Republic of Palau"
    [45] "Republic of the Marshall Islands" "Rhode Island"
    [47] "South Carolina"                   "South Dakota"
    [49] "Tennessee"                        "Texas"
    [51] "Utah"                             "Vermont"
    [53] "Virgin Islands"                   "Virginia"
    [55] "Washington"                       "West Virginia"
    [57] "Wisconsin"                        "Wyoming"                         

The original dataset covers 1971–2023 and contains six categories of
primary transmission mode. All recorded onset months are valid.
Geographic locations include the 50 U.S. states, DC, multistate
outbreaks, and other jurisdictions.

I apply the eligibility criteria sequentially and record the number of
outbreaks retained at each step.

Code

``` r

eligible_states <- c(state.name, "District of Columbia")

# Restrict onset year
step1 <- outbreaks_clean %>%
  filter(year >= 2009, year <= 2019)

# Restrict transmission mode
step2 <- step1 %>%
  filter(primary_mode %in% c("Food", "Water"))

# Restrict geographic location
step3 <- step2 %>%
  filter(state %in% eligible_states)

# Restrict to valid onset months
outbreaks_study <- step3 %>%
  filter(month %in% 1:12)
```

Code

``` r

tibble(
  Criterion = c(
    "Original dataset",
    "Onset between 2009 and 2019",
    "Foodborne or waterborne transmission",
    "Single U.S. state or District of Columbia",
    "Valid onset month"
  ),
  Retained = c(
    nrow(outbreaks_clean),
    nrow(step1),
    nrow(step2),
    nrow(step3),
    nrow(outbreaks_study)
  )
) %>%
  mutate(
    Excluded = lag(Retained) - Retained,
    Percentage = round(Retained / nrow(outbreaks_clean) * 100, 2)
  ) %>%
  mutate(Excluded = ifelse(is.na(Excluded), "-", 
                         format(Excluded, big.mark = ","))) %>%
  kable(
    caption = "Selection of the study population",
    col.names = c(
    "Eligibility criterion",
    "Retained (n)",
    "Excluded (n)",
    "Retained (%)"
  ),
  align = c("l", "r", "r", "r"),
  format.args = list(big.mark = ","),
  digits = 2
)
```

| Eligibility criterion | Retained (n) | Excluded (n) | Retained (%) |
|:---|---:|---:|---:|
| Original dataset | 66,713 | \- | 100.00 |
| Onset between 2009 and 2019 | 41,247 | 25,466 | 61.83 |
| Foodborne or waterborne transmission | 10,523 | 30,724 | 15.77 |
| Single U.S. state or District of Columbia | 10,018 | 505 | 15.02 |
| Valid onset month | 10,018 | 0 | 15.02 |

Selection of the study population {.table .caption-top}

After applying the eligibility criteria, **10,018** outbreak records
(15.02% of the original dataset) remain. Most exclusions are due to the
restriction on onset year and transmission mode. An additional 505
records are excluded based on geographic location. No records are
excluded due to invalid onset months.

### 2.5 Variable Construction

I construct the outcome, exposure, and covariates based on the research
question.

| Variable       | Role in Analysis | Definition                          |
|----------------|------------------|-------------------------------------|
| `summer`       | Outcome          | 1 = June–August; 0 = September–May  |
| `transmission` | Exposure         | Foodborne (reference) or waterborne |
| `region`       | Covariate        | Northeast, Midwest, South, or West  |
| `year`         | Covariate        | Outbreak onset year (2009–2019)     |

I define summer onset based on the recorded outbreak onset month and
recode the primary mode of transmission into two categories.

Code

``` r

outbreaks_study <- outbreaks_study %>%
  mutate(
    summer = ifelse(month %in% 6:8, 1, 0),
    transmission = factor(
      primary_mode,
      levels = c("Food", "Water"),
      labels = c("Foodborne", "Waterborne")
    )
  )
```

To account for geographic differences in seasonal patterns, I classify
each outbreak into one of the four U.S. Census regions using the
reported state. DC is classified as part of the South region.

Code

``` r

region_lookup <- tibble(
  state = c(state.name, "District of Columbia"),
  region = c(as.character(state.region), "South")
) %>%
  mutate(
    region = ifelse(region == "North Central", "Midwest", region)
  )

outbreaks_study <- outbreaks_study %>%
  left_join(region_lookup, by = "state") %>%
  mutate(
    region = factor(
      region,
      levels = c("Northeast", "Midwest", "South", "West")
    )
  )
```

I check the newly constructed variables to confirm that all eligible
records are successfully classified.

Code

``` r

outbreaks_study %>%
  select(summer, transmission, region, year) %>%
  summarize(across(everything(), ~ sum(is.na(.)))) %>%
  kable(
    caption = "Missing values in the analytical variables after variable construction",
    col.names = c(
      "Summer onset",
      "Transmission mode",
      "Census region",
      "Onset year"
    )
  )
```

| Summer onset | Transmission mode | Census region | Onset year |
|-------------:|------------------:|--------------:|-----------:|
|            0 |                 0 |             0 |          0 |

Missing values in the analytical variables after variable construction
{.table .caption-top}

All 10,018 eligible outbreak records have complete information on summer
onset, transmission mode, Census region, and onset year. No additional
records are excluded during variable construction.

### 2.6 Final Analytical Sample

I verify the dimensions of the final analytical dataset and confirm that
all primary analytical variables contain valid values.

Code

``` r

dim(outbreaks_study)
```

    [1] 10018     8

Code

``` r

stopifnot(
  nrow(outbreaks_study) == 10018,
  all(outbreaks_study$year %in% 2009:2019),
  all(outbreaks_study$month %in% 1:12),
  all(outbreaks_study$summer %in% c(0, 1)),
  all(outbreaks_study$transmission %in% c("Foodborne", "Waterborne")),
  all(outbreaks_study$region %in% c("Northeast", "Midwest", "South", "West"))
)
```

The final analytical dataset contains **10,018 outbreak records and 8
variables**. All validation checks pass.

For the sensitivity analysis described in Section 2.1, I create a
separate dataset excluding potential duplicate records. I apply the same
eligibility criteria and variable definitions as in the primary
analysis.

Code

``` r

outbreaks_sensitivity <- outbreaks_clean[!duplicate_records, ] %>%
  filter(
    year %in% 2009:2019,
    primary_mode %in% c("Food", "Water"),
    state %in% eligible_states,
    month %in% 1:12
  ) %>%
  mutate(
    summer = ifelse(month %in% 6:8, 1, 0),
    transmission = factor(
      primary_mode,
      levels = c("Food", "Water"),
      labels = c("Foodborne", "Waterborne")
    )
  ) %>%
  left_join(region_lookup, by = "state") %>%
  mutate(
    region = factor(
      region,
      levels = c("Northeast", "Midwest", "South", "West")
    )
  )

dim(outbreaks_sensitivity)
```

    [1] 9948    8

Code

``` r

nrow(outbreaks_study) - nrow(outbreaks_sensitivity)
```

    [1] 70

The sensitivity analysis dataset contains **9,948 outbreak records and 8
variables**, with 70 potentially duplicated records (0.70%) excluded
from the primary analytical dataset.

To understand why the proportion of potential duplicates is lower in the
study population than in the original dataset (2.14%), I examine their
distribution by transmission mode before and after applying the
eligibility criteria.

Code

``` r

# Potential duplicates in the original population
outbreaks_clean %>%
  mutate(potential_duplicate = duplicate_records) %>%
  group_by(primary_mode) %>%
  summarize(
    total = n(),
    duplicates = sum(potential_duplicate),
    pct_duplicates = round(duplicates / total * 100, 2),
    pct_of_all_duplicates = round(
      duplicates / sum(duplicate_records) * 100, 2
    )
  )
```

    # A tibble: 6 × 5
      primary_mode             total duplicates pct_duplicates pct_of_all_duplicates
      <chr>                    <int>      <int>          <dbl>                 <dbl>
    1 Animal contact             655          0           0                     0
    2 Environmental contamina…   132          0           0                     0
    3 Food                     24729        263           1.06                 18.4
    4 Indeterminate/unknown     5677         90           1.59                  6.3
    5 Person-to-person         32414       1072           3.31                 75.1
    6 Water                     3106          3           0.1                   0.21

Code

``` r

# Potential duplicates in the study population
outbreaks_clean %>%
  mutate(potential_duplicate = duplicate_records) %>%
  filter(
    year %in% 2009:2019,
    primary_mode %in% c("Food", "Water"),
    state %in% eligible_states,
    month %in% 1:12
  ) %>%
  group_by(primary_mode) %>%
  summarize(
    total = n(),
    duplicates = sum(potential_duplicate),
    pct_duplicates = round(duplicates / total * 100, 2)
  )
```

    # A tibble: 2 × 4
      primary_mode total duplicates pct_duplicates
      <chr>        <int>      <int>          <dbl>
    1 Food          8933         70           0.78
    2 Water         1085          0           0   

The lower proportion of potential duplicates in the study population is
partly explained by the exclusion of person-to-person outbreaks, which
account for 75.07% of all potential duplicates in the original dataset.

All 70 potentially duplicated records in the study population are
foodborne outbreaks, accounting for 0.78% of eligible foodborne
outbreaks. No potential duplicates are identified among eligible
waterborne outbreaks. Since duplicate removal affects only one
transmission group, I use the sensitivity analysis to assess whether
their inclusion affects the estimated association between transmission
mode and summer onset.

## 3. Descriptive Analysis

I explore the characteristics and seasonal patterns of foodborne and
waterborne outbreaks before conducting regression analyses.

### 3.1 Study Population Characteristics

I summarize the number of outbreaks, number of reported illnesses per
outbreak, and proportion of outbreaks with summer onset by transmission
mode.

Code

``` r

outbreaks_study %>%
  group_by(transmission) %>%
  summarize(
    outbreaks = n(),
    pct_outbreaks = round(n() / nrow(outbreaks_study) * 100, 2),
    median_illnesses = median(illnesses),
    q1 = quantile(illnesses, 0.25),
    q3 = quantile(illnesses, 0.75),
    summer_n = sum(summer),
    summer_pct = round(mean(summer) * 100, 2)
  ) %>%
  mutate(
    illnesses_iqr = paste0(median_illnesses, " (", q1, "–", q3, ")")
  ) %>%
  select(
    transmission, outbreaks, pct_outbreaks,
    illnesses_iqr, summer_n, summer_pct
  ) %>%
  kable(
    caption = "Characteristics of outbreaks by transmission mode",
    col.names = c(
      "Transmission",
      "Outbreaks (n)",
      "Outbreaks (%)",
      "Illnesses, median (IQR)",
      "Summer onset (n)",
      "Summer onset (%)"
    ),
    format.args = list(big.mark = ","),
    digits = 2
  )
```

| Transmission | Outbreaks (n) | Outbreaks (%) | Illnesses, median (IQR) | Summer onset (n) | Summer onset (%) |
|:---|---:|---:|:---|---:|---:|
| Foodborne | 8,933 | 89.17 | 7 (3–17) | 2,290 | 25.64 |
| Waterborne | 1,085 | 10.83 | 4 (2–11) | 537 | 49.49 |

Characteristics of outbreaks by transmission mode {.table .caption-top}

Among the 10,018 eligible outbreaks, 89.17% are foodborne and 10.83% are
waterborne. Foodborne outbreaks have a higher median number of reported
illnesses per outbreak than waterborne outbreaks.

**49.49%** of waterborne outbreaks begin during the summer months,
compared with **25.64%** of foodborne outbreaks. The proportion of
summer onset is nearly twice as high among waterborne outbreaks, with an
absolute difference of 23.85 percentage points. This preliminary finding
suggests an association between transmission mode and summer onset,
before accounting for geographic and temporal differences.

### 3.2 Monthly Distribution

I examine the monthly distribution of outbreaks by transmission mode. To
account for the different numbers of foodborne and waterborne outbreaks,
I calculate the percentage of outbreaks occurring in each month within
each transmission group.

Code

``` r

outbreaks_study %>%
  count(transmission, month) %>%
  group_by(transmission) %>%
  mutate(percentage = n / sum(n) * 100) %>%
  ggplot(aes(x = month, y = percentage, color = transmission)) +
  annotate(
    "rect",
    xmin = 5.5, xmax = 8.5,
    ymin = -Inf, ymax = Inf,
    fill = "grey80", alpha = 0.3
  ) +
  geom_line(linewidth = 1) +
  geom_point(size = 2) +
  scale_x_continuous(
    breaks = 1:12,
    labels = month.abb
  ) +
  labs(
    title = "Monthly distribution of outbreaks by transmission mode",
    x = "Onset month",
    y = "Percentage of outbreaks (%)",
    color = "Transmission",
    caption = "Shaded area indicates summer months (June–August)."
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](vignette1_files/figure-html/unnamed-chunk-20-1.png)

Waterborne outbreaks exhibit a notable seasonal pattern, with the
proportion increasing sharply from May to July, peaking in July, and
declining after August. In contrast, foodborne outbreaks are more evenly
distributed throughout the year, with relatively modest monthly
fluctuations.

These patterns suggest that waterborne outbreaks exhibit stronger summer
seasonality than foodborne outbreaks, consistent with the descriptive
statistics in Section 3.1.

### 3.3 Geographic and Temporal Patterns

I examine the proportion of outbreaks with summer onset across Census
regions and onset years to explore whether the observed seasonal
patterns vary geographically or over time.

To perform consistent calculations across geographic and temporal
groups, I define a reusable function that calculates the percentage of
outbreaks with summer onset by transmission mode and a specified
grouping variable.

Code

``` r

summarize_summer <- function(data, group) {
  data %>%
    group_by({{ group }}, transmission) %>%
    summarize(
      summer_pct = mean(summer) * 100,
      .groups = "drop"
    )
}
```

#### 3.3.1 Geographic Patterns

Code

``` r

summarize_summer(outbreaks_study, region) %>%
  ggplot(aes(x = region, y = summer_pct, fill = transmission)) +
  geom_col(position = "dodge", width = 0.7) +
  labs(
    title = "Summer Onset by Census Region",
    x = "Census region",
    y = "Summer onset (%)",
    fill = "Transmission"
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](vignette1_files/figure-html/unnamed-chunk-22-1.png)

Across all four Census regions, waterborne outbreaks have a higher
proportion of summer onset than foodborne outbreaks. The difference is
most pronounced in the Midwest and West and least pronounced in the
Northeast.

While the proportion of summer onset among foodborne outbreaks remains
relatively consistent across regions, waterborne outbreaks exhibit
greater geographic variation. These findings suggest that the observed
association between transmission mode and summer onset is not limited to
a particular geographic region.

#### 3.3.2 Temporal Patterns

I examine the proportion of outbreaks with summer onset by year to
assess whether the seasonal difference between foodborne and waterborne
outbreaks persists throughout the study period.

Code

``` r

summarize_summer(outbreaks_study, year) %>%
  ggplot(aes(x = year, y = summer_pct, color = transmission)) +
  geom_line(linewidth = 1) +
  geom_point(size = 2) +
  scale_x_continuous(breaks = 2009:2019) +
  labs(
    title = "Summer Onset by Year",
    x = "Onset year",
    y = "Summer onset (%)",
    color = "Transmission"
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](vignette1_files/figure-html/unnamed-chunk-23-1.png)

Throughout the study period (2009–2019), waterborne outbreaks
consistently have a higher proportion of summer onset than foodborne
outbreaks.

Waterborne outbreaks exhibit greater year-to-year variation, with the
highest proportion of summer onset in 2010 and the lowest in 2017. In
contrast, the proportion of summer onset among foodborne outbreaks
remains relatively stable over time.

These findings suggest that the observed seasonal difference between the
two transmission groups is persistent over the study period rather than
driven by a particular year.

## 4. Statistical Analysis

To address the research question, I first use logistic regression to
estimate the unadjusted and adjusted associations between transmission
mode and summer onset. I then examine potential within-state correlation
and investigate whether the association varies across Census regions and
onset years. Finally, I calculate standardized probabilities to
facilitate interpretation of the adjusted results.

### 4.1 Unadjusted Logistic Regression

Since summer onset is a binary outcome, I fit a logistic regression
model with transmission mode as the only predictor:

``` math
\log\left(\frac{p_i}{1-p_i}\right)
= \beta_0 + \beta_1 \text{Waterborne}_i
```

where $`p_i`$ is the probability that outbreak $`i`$ begins during the
summer months. Foodborne outbreaks are the reference group, and
$`\exp(\beta_1)`$ represents the unadjusted odds ratio comparing
waterborne with foodborne outbreaks.

Code

``` r

model_unadjusted <- glm(
  summer ~ transmission,
  data = outbreaks_study,
  family = binomial
)

summary(model_unadjusted)
```


    Call:
    glm(formula = summer ~ transmission, family = binomial, data = outbreaks_study)

    Coefficients:
                           Estimate Std. Error z value Pr(>|z|)
    (Intercept)            -1.06501    0.02423  -43.95   <2e-16 ***
    transmissionWaterborne  1.04473    0.06538   15.98   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 11922  on 10017  degrees of freedom
    Residual deviance: 11673  on 10016  degrees of freedom
    AIC: 11677

    Number of Fisher Scoring iterations: 4

I exponentiate the regression coefficient and its 95% confidence
interval to obtain the odds ratio and corresponding confidence interval.

Code

``` r

tidy(
  model_unadjusted,
  conf.int = TRUE,
  exponentiate = TRUE
) %>%
  filter(term == "transmissionWaterborne") %>%
  mutate(
    term = "Waterborne vs. Foodborne",
    CI = sprintf("%.3f–%.3f", conf.low, conf.high)
  ) %>%
  select(term, estimate, CI) %>%
  kable(
    caption = "Unadjusted association between transmission mode and summer onset",
    col.names = c("Comparison", "OR", "95% CI"),
    digits = 3
  )
```

| Comparison               |    OR | 95% CI      |
|:-------------------------|------:|:------------|
| Waterborne vs. Foodborne | 2.843 | 2.501–3.231 |

Unadjusted association between transmission mode and summer onset
{.table .caption-top}

The odds of summer onset are **2.84** times as high among waterborne
outbreaks as among foodborne outbreaks (**95% CI: 2.50–3.23**). The
confidence interval excludes 1, indicating a statistically significant
association between transmission mode and summer onset.

### 4.2 Adjusted Logistic Regression

To account for geographic and temporal differences, I extend the
logistic regression model to include Census region and outbreak onset
year as covariates. Both covariates are treated as categorical variables
to allow for differences across regions and years without assuming a
linear temporal trend.

Code

``` r

model_adjusted <- glm(
  summer ~ transmission + region + factor(year),
  data = outbreaks_study,
  family = binomial
)

summary(model_adjusted)
```


    Call:
    glm(formula = summer ~ transmission + region + factor(year),
        family = binomial, data = outbreaks_study)

    Coefficients:
                           Estimate Std. Error z value Pr(>|z|)
    (Intercept)            -0.97975    0.10090  -9.710  < 2e-16 ***
    transmissionWaterborne  1.06625    0.06621  16.105  < 2e-16 ***
    regionMidwest          -0.06131    0.07224  -0.849  0.39604
    regionSouth            -0.01038    0.07507  -0.138  0.89002
    regionWest              0.08492    0.07379   1.151  0.24978
    factor(year)2010       -0.05551    0.11267  -0.493  0.62223
    factor(year)2011       -0.05841    0.11460  -0.510  0.61029
    factor(year)2012       -0.34770    0.11754  -2.958  0.00309 **
    factor(year)2013       -0.02929    0.11366  -0.258  0.79666
    factor(year)2014        0.01808    0.11084   0.163  0.87042
    factor(year)2015       -0.12001    0.11159  -1.075  0.28216
    factor(year)2016       -0.20697    0.11277  -1.835  0.06646 .
    factor(year)2017       -0.12470    0.11205  -1.113  0.26576
    factor(year)2018       -0.08308    0.10759  -0.772  0.44000
    factor(year)2019        0.01663    0.11174   0.149  0.88172
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 11922  on 10017  degrees of freedom
    Residual deviance: 11647  on 10003  degrees of freedom
    AIC: 11677

    Number of Fisher Scoring iterations: 4

I then compare the unadjusted and adjusted odds ratios to examine
whether accounting for geographic and temporal differences changes the
estimated association between transmission mode and summer onset.

Code

``` r

bind_rows(
  tidy(
    model_unadjusted,
    conf.int = TRUE,
    exponentiate = TRUE
  ) %>%
    mutate(model = "Unadjusted"),

  tidy(
    model_adjusted,
    conf.int = TRUE,
    exponentiate = TRUE
  ) %>%
    mutate(model = "Adjusted")
) %>%
  filter(term == "transmissionWaterborne") %>%
  mutate(
    CI = sprintf("%.3f–%.3f", conf.low, conf.high)
  ) %>%
  select(model, estimate, CI) %>%
  kable(
    caption = "Comparison of unadjusted and adjusted odds ratios for summer onset",
    col.names = c("Model", "OR", "95% CI"),
    digits = 3
  )
```

| Model      |    OR | 95% CI      |
|:-----------|------:|:------------|
| Unadjusted | 2.843 | 2.501–3.231 |
| Adjusted   | 2.904 | 2.551–3.307 |

Comparison of unadjusted and adjusted odds ratios for summer onset
{.table .caption-top}

After adjusting for Census region and outbreak onset year, the odds of
summer onset are **2.90** times as high among waterborne outbreaks as
among foodborne outbreaks (**95% CI: 2.55–3.31**).

The adjusted odds ratio is similar to the unadjusted odds ratio (2.84),
suggesting that accounting for geographic and temporal differences does
not substantially change the estimated association between transmission
mode and summer onset.

### 4.3 Accounting for Within-State Correlation

The previous logistic regression models assume that individual outbreaks
are independent after accounting for Census region and onset year.
However, outbreaks occurring within the same state may share
environmental conditions, population characteristics, and surveillance
and reporting practices.

To investigate whether potential within-state correlation affects the
estimated association between transmission mode and summer onset, I use
two approaches:

- Mixed-effects logistic regression with a state-specific random
  intercept.
- Logistic regression with state-clustered robust standard errors.

#### 4.3.1 Mixed-Effects Logistic Regression

I first fit a mixed-effects logistic regression model with a
state-specific random intercept, while retaining Census region and onset
year as fixed effects. This allows the baseline odds of summer onset to
vary across states.

Code

``` r

model_mixed <- glmer(
  summer ~ transmission + region + factor(year) + (1 | state),
  data = outbreaks_study,
  family = binomial
)

summary(model_mixed)
```

    Generalized linear mixed model fit by maximum likelihood (Laplace
      Approximation) [glmerMod]
     Family: binomial  ( logit )
    Formula: summer ~ transmission + region + factor(year) + (1 | state)
       Data: outbreaks_study

          AIC       BIC    logLik -2*log(L)  df.resid
      11661.3   11776.7   -5814.7   11629.3     10002

    Scaled residuals:
        Min      1Q  Median      3Q     Max
    -1.2940 -0.6094 -0.5648  1.0267  2.2628

    Random effects:
     Groups Name        Variance Std.Dev.
     state  (Intercept) 0.03739  0.1934
    Number of obs: 10018, groups:  state, 51

    Fixed effects:
                            Estimate Std. Error z value Pr(>|z|)
    (Intercept)            -0.922754   0.127279  -7.250 4.17e-13 ***
    transmissionWaterborne  1.079116   0.067039  16.097  < 2e-16 ***
    regionMidwest          -0.034931   0.124621  -0.280  0.77925
    regionSouth            -0.007455   0.123050  -0.061  0.95169
    regionWest              0.071889   0.125145   0.574  0.56567
    factor(year)2010       -0.065367   0.113090  -0.578  0.56326
    factor(year)2011       -0.061258   0.114973  -0.533  0.59417
    factor(year)2012       -0.347326   0.117962  -2.944  0.00324 **
    factor(year)2013       -0.037422   0.114142  -0.328  0.74302
    factor(year)2014        0.009031   0.111230   0.081  0.93529
    factor(year)2015       -0.126343   0.111959  -1.128  0.25912
    factor(year)2016       -0.213976   0.113183  -1.891  0.05869 .
    factor(year)2017       -0.136597   0.112523  -1.214  0.22477
    factor(year)2018       -0.099711   0.108268  -0.921  0.35707
    factor(year)2019        0.011987   0.112273   0.107  0.91497
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1


    Correlation matrix not shown by default, as p = 15 > 12.
    Use print(x, correlation=TRUE)  or
        vcov(x)        if you need it

I examine the estimated between-state variation and check whether the
model has a singular fit.

Code

``` r

VarCorr(model_mixed)
```

     Groups Name        Std.Dev.
     state  (Intercept) 0.19336 

Code

``` r

isSingular(model_mixed)
```

    [1] FALSE

The model includes 10,018 outbreaks across 50 U.S. states and the
District of Columbia. The estimated between-state variance is 0.0374,
with a standard deviation of 0.1934. The model does not have a singular
fit.

To quantify the degree of within-state correlation, I calculate the
intraclass correlation coefficient (ICC) using the latent variable
approach for multilevel logistic regression described by [Austin and
Merlo (2017)](https://doi.org/10.1002/sim.7336):

``` math
ICC = \frac{\sigma^2_{\text{state}}}
{\sigma^2_{\text{state}} + \pi^2/3}
```

where $`\sigma^2_{\text{state}}`$ represents the variance of the
state-specific random intercepts, and $`\pi^2/3`$ represents the
residual variance on the latent logistic scale.

Code

``` r

state_variance <- as.numeric(VarCorr(model_mixed)$state)
icc <- state_variance / (state_variance + pi^2 / 3)
round(icc * 100, 2)
```

    [1] 1.12

The estimated ICC is **1.12%**, indicating that after accounting for
transmission mode, Census region, and onset year, only 1.12% of the
remaining variation in the underlying likelihood of summer onset is
explained by differences between states. This suggests **relatively weak
correlation among outbreaks within the same state**.

#### 4.3.2 Logistic Regression with Clustered Robust Standard Errors

As an alternative approach, I calculate state-clustered robust standard
errors for the original adjusted logistic regression model.

Unlike mixed-effects logistic regression, this approach does not
introduce state-specific random intercepts or change the estimated
regression coefficients. Instead, it adjusts the covariance matrix of
the estimated coefficients to account for potential correlation among
outbreaks within the same state, without specifying a particular
correlation structure within states.

Code

``` r

vcov_clustered <- vcovCL(
  model_adjusted,
  cluster = ~ state,
  type = "HC1"
)

coeftest(
  model_adjusted,
  vcov. = vcov_clustered
)
```


    z test of coefficients:

                            Estimate Std. Error z value  Pr(>|z|)
    (Intercept)            -0.979753   0.104903 -9.3396 < 2.2e-16 ***
    transmissionWaterborne  1.066248   0.135682  7.8584 3.889e-15 ***
    regionMidwest          -0.061313   0.080236 -0.7642  0.444773
    regionSouth            -0.010381   0.095406 -0.1088  0.913356
    regionWest              0.084921   0.102532  0.8282  0.407534
    factor(year)2010       -0.055512   0.137462 -0.4038  0.686336
    factor(year)2011       -0.058406   0.110258 -0.5297  0.596303
    factor(year)2012       -0.347701   0.125704 -2.7660  0.005674 **
    factor(year)2013       -0.029287   0.146098 -0.2005  0.841120
    factor(year)2014        0.018080   0.143871  0.1257  0.899994
    factor(year)2015       -0.120010   0.107731 -1.1140  0.265288
    factor(year)2016       -0.206972   0.115311 -1.7949  0.072670 .
    factor(year)2017       -0.124701   0.106183 -1.1744  0.240236
    factor(year)2018       -0.083079   0.113833 -0.7298  0.465494
    factor(year)2019        0.016626   0.104133  0.1597  0.873146
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

The regression coefficients remain unchanged from the original adjusted
logistic regression model. However, the standard error for transmission
mode increases to **0.136** after accounting for within-state
correlation, indicating greater uncertainty in the estimated
association.

#### 4.3.3 Comparison of Results

I compare the adjusted odds ratios, standard errors, and 95% Wald
confidence intervals across the three approaches to examine how
accounting for within-state correlation affects both the estimated
association and its precision.

Code

``` r

term <- "transmissionWaterborne"

# Regression coefficients
beta_adjusted <- coef(model_adjusted)[term]
beta_mixed <- fixef(model_mixed)[term]

# Standard errors
se_adjusted <- sqrt(vcov(model_adjusted)[term, term])
se_mixed <- sqrt(vcov(model_mixed)[term, term])
se_clustered <- sqrt(vcov_clustered[term, term])

# Compare estimates across the three approaches
model_comparison <- tibble(
  Model = c(
    "Adjusted logistic regression",
    "Mixed-effects logistic regression",
    "Logistic regression with clustered robust SEs"
  ),
  Beta = c(
    beta_adjusted,
    beta_mixed,
    beta_adjusted
  ),
  SE = c(
    se_adjusted,
    se_mixed,
    se_clustered
  )
) %>%
  mutate(
    OR = exp(Beta),
    Lower = exp(Beta - qnorm(0.975) * SE),
    Upper = exp(Beta + qnorm(0.975) * SE),
    CI = sprintf("%.2f–%.2f", Lower, Upper)
  )

model_comparison %>%
  select(Model, SE, OR, CI) %>%
  kable(
    caption = "Comparison of adjusted associations across three modeling approaches",
    col.names = c("Model", "SE (log OR)", "OR", "95% CI"),
    digits = 3
  )
```

| Model                                         | SE (log OR) |    OR | 95% CI    |
|:----------------------------------------------|------------:|------:|:----------|
| Adjusted logistic regression                  |       0.066 | 2.904 | 2.55–3.31 |
| Mixed-effects logistic regression             |       0.067 | 2.942 | 2.58–3.36 |
| Logistic regression with clustered robust SEs |       0.136 | 2.904 | 2.23–3.79 |

Comparison of adjusted associations across three modeling approaches
{.table .caption-top}

After accounting for within-state correlation using the **mixed-effects
model**, the odds of summer onset are **2.94 times as high** among
waterborne outbreaks as among foodborne outbreaks within the same state
and onset year (95% CI: 2.58–3.36). Both the estimated odds ratio and
confidence interval are similar to those from the original adjusted
logistic regression model.

In contrast, logistic regression **with state-clustered robust standard
errors** produces the same adjusted odds ratio (**OR = 2.90**), but the
standard error is approximately twice as large, resulting in a wider 95%
confidence interval (2.23–3.79). This suggests that the original
logistic regression model may underestimate the uncertainty of the
estimated association.

Overall, accounting for potential within-state correlation has little
impact on the estimated odds ratio but may affect its precision. All
three approaches show a statistically significant positive association
between waterborne transmission and summer onset, suggesting that the
main finding is robust to different approaches for accounting for
within-state correlation.

### 4.4 Exploring Effect Modification

The previous regression models assume that the association between
transmission mode and summer onset is the same across all Census regions
and onset years. However, the descriptive analysis suggests that the
magnitude of this association may vary geographically and over time.

To investigate this possibility, I fit two separate logistic regression
models that include interaction terms between:

- Transmission mode and Census region.
- Transmission mode and onset year.

Both models retain the other covariate for adjustment. Based on the
findings in Section 4.3, I use state-clustered robust standard errors to
account for potential correlation among outbreaks within the same state.

#### 4.4.1 Interaction Models

I define a reusable function to fit the interaction models, conduct a
joint Wald test of the interaction terms, and estimate stratum-specific
odds ratios and their corresponding 95% confidence intervals.

I first create a separate dataset in which onset year is explicitly
treated as a categorical variable.

Code

``` r

outbreaks_interaction <- outbreaks_study %>%
  mutate(year = factor(year))
```

Code

``` r

fit_interaction <- function(data, modifier) {

  # Construct the model formula
  model_formula <- as.formula(
    paste(
      "summer ~ transmission + region + year + transmission:",
      modifier
    )
  )

  # Fit logistic regression
  model <- glm(
    model_formula,
    data = data,
    family = binomial
  )

  # Calculate state-clustered covariance matrix
  clustered_vcov <- vcovCL(
    model,
    cluster = ~ state,
    type = "HC1"
  )

  # Joint Wald test of interaction terms
  interaction_test <- joint_tests(
    model,
    vcov. = clustered_vcov
  ) %>%
    as.data.frame() %>%
    filter(grepl(":", `model term`))

  # Estimate transmission-specific log odds within each stratum
  emm <- emmeans(
    model,
    specs = as.formula(
      paste("~ transmission |", modifier)
    ),
    vcov. = clustered_vcov
  )

  # Compare waterborne with foodborne outbreaks
  stratum_or <- contrast(
    emm,
    method = "revpairwise",
    adjust = "none"
  ) %>%
    summary(
      infer = c(TRUE, TRUE),
      type = "response"
    ) %>%
    as.data.frame() %>%
    transmute(
      Level = as.character(.data[[modifier]]),
      OR = odds.ratio,
      Lower = asymp.LCL,
      Upper = asymp.UCL
    )

  list(
    model = model,
    test = interaction_test,
    results = stratum_or
  )
}
```

I apply the function separately to Census region and onset year.

Code

``` r

interaction_region <- fit_interaction(
  outbreaks_interaction,
  modifier = "region"
)

interaction_year <- fit_interaction(
  outbreaks_interaction,
  modifier = "year"
)
```

The first model allows the association between transmission mode and
summer onset to vary across Census regions, while the second allows the
association to vary across onset years.

#### 4.4.2 Testing for Effect Modification

I use joint Wald tests to evaluate whether the association between
transmission mode and summer onset varies across Census regions or onset
years.

For each interaction model, the hypotheses are:

- $`H_0`$: The odds ratio comparing waterborne with foodborne outbreaks
  is the same across all levels of the effect modifier.
- $`H_A`$: The odds ratio differs across at least two levels of the
  effect modifier.

Code

``` r

bind_rows(
  interaction_region$test %>%
    mutate(Modifier = "Census region"),

  interaction_year$test %>%
    mutate(Modifier = "Onset year")
) %>%
  select(Modifier, df1, F.ratio, p.value) %>%
  mutate(
    p.value = format.pval(p.value, digits = 3)
  ) %>%
  kable(
    caption = "Joint Wald tests for effect modification",
    col.names = c(
      "Effect modifier",
      "Degrees of freedom",
      "Wald F statistic",
      "P-value"
    ),
    digits = 3
  )
```

| Effect modifier | Degrees of freedom | Wald F statistic | P-value |
|:----------------|-------------------:|-----------------:|:--------|
| Census region   |                  3 |            5.316 | 0.00116 |
| Onset year      |                 10 |            1.430 | 0.15984 |

Joint Wald tests for effect modification {.table .caption-top}

The joint Wald test identifies a statistically significant interaction
between transmission mode and **Census region** ($`p = 0.00116`$),
indicating that the magnitude of the association between transmission
mode and summer onset varies across regions.

In contrast, the interaction between transmission mode and onset year is
not statistically significant ($`p = 0.15984`$), suggesting insufficient
evidence that the association varies across years.

These findings suggest that the common odds ratio assumption may not be
appropriate across Census regions.

#### 4.4.3 Region-Specific and Year-Specific Odds Ratios

To better understand the geographic and temporal patterns in the
association, I examine the adjusted odds ratios comparing waterborne
with foodborne outbreaks within each Census region and onset year.

Code

``` r

interaction_results <- bind_rows(
  interaction_region$results %>%
    mutate(Modifier = "Census region"),

  interaction_year$results %>%
    mutate(Modifier = "Onset year")
)

interaction_results %>%
  mutate(
    CI = sprintf("%.2f–%.2f", Lower, Upper)
  ) %>%
  select(Modifier, Level, OR, CI) %>%
  kable(
    caption = "Adjusted odds ratios for summer onset by Census region and onset year",
    col.names = c(
      "Effect modifier",
      "Stratum",
      "OR",
      "95% CI"
    ),
    digits = 2
  )
```

| Effect modifier | Stratum   |   OR | 95% CI    |
|:----------------|:----------|-----:|:----------|
| Census region   | Northeast | 1.81 | 1.42–2.30 |
| Census region   | Midwest   | 4.02 | 2.77–5.82 |
| Census region   | South     | 2.32 | 1.61–3.35 |
| Census region   | West      | 3.43 | 2.31–5.10 |
| Onset year      | 2009      | 2.52 | 1.15–5.49 |
| Onset year      | 2010      | 4.39 | 2.74–7.01 |
| Onset year      | 2011      | 3.92 | 2.33–6.58 |
| Onset year      | 2012      | 4.96 | 2.74–8.96 |
| Onset year      | 2013      | 3.33 | 2.08–5.34 |
| Onset year      | 2014      | 3.17 | 2.17–4.63 |
| Onset year      | 2015      | 2.97 | 1.68–5.27 |
| Onset year      | 2016      | 3.72 | 2.15–6.43 |
| Onset year      | 2017      | 1.81 | 1.21–2.69 |
| Onset year      | 2018      | 2.02 | 1.18–3.45 |
| Onset year      | 2019      | 2.17 | 1.22–3.86 |

Adjusted odds ratios for summer onset by Census region and onset year
{.table .caption-top}

I visualize the stratum-specific odds ratios and their 95% confidence
intervals using forest plots. The gray dashed line represents an odds
ratio of 1, indicating no association, while the red dotted line
represents the common adjusted odds ratio of 2.90 from the original
adjusted logistic regression model.

Code

``` r

interaction_results %>%
  mutate(
    Level = factor(
      Level,
      levels = rev(unique(Level))
    )
  ) %>%
  ggplot(aes(x = OR, y = Level)) +
  geom_vline(
    xintercept = 1,
    linetype = "dashed",
    color = "gray50"
  ) +
  geom_vline(
    xintercept = exp(
      coef(model_adjusted)["transmissionWaterborne"]
    ),
    linetype = "dotted",
    color = "#B22222"
  ) +
  geom_errorbar(
    aes(xmin = Lower, xmax = Upper),
    orientation = "y",
    width = 0.15,
    color = "#4C78A8"
  ) +
  geom_point(
    color = "#4C78A8",
    size = 2.5
  ) +
  facet_wrap(
    ~ Modifier,
    scales = "free_y",
    ncol = 1
  ) +
  scale_x_log10() +
  labs(
    title = "Association between transmission mode and summer onset",
    subtitle = "Blue: stratum-specific estimates; Red: common adjusted odds ratio",
    x = "Adjusted odds ratio (log scale)",
    y = NULL
  ) +
  theme_minimal()
```

![](vignette1_files/figure-html/unnamed-chunk-38-1.png)

As shown in the forest plots, **all region-specific and year-specific
odds ratios are above 1, with their corresponding 95% confidence
intervals excluding 1**. This indicates a consistently positive
association between waterborne transmission and summer onset across
regions and years.

However, the magnitude of the association varies geographically. The
largest estimated odds ratio is observed in the **Midwest (OR = 4.02,
95% CI: 2.77–5.82)**, followed by the West (OR = 3.43), South (OR =
2.32), and Northeast (OR = 1.81). Compared with the common adjusted odds
ratio of 2.90, the estimated associations are stronger in the Midwest
and West, and weaker in the Northeast and South. These findings are
consistent with the statistically significant interaction between
transmission mode and Census region.

The year-specific odds ratios also show some variation, ranging from
1.81 in 2017 to 4.96 in 2012. Although the estimated odds ratios appear
to be lower in more recent years, the year-specific estimates generally
have wider and overlapping confidence intervals. The joint Wald test
does not provide sufficient evidence that the association varies across
onset years.

Overall, **the direction of the association is consistent across all
regions and years, but its magnitude differs geographically**. A single
common odds ratio may therefore mask important regional differences in
seasonal patterns.

Based on these findings, I retain the interaction between transmission
mode and Census region, while continuing to adjust for onset year, when
calculating standardized probabilities in the following section.

### 4.5 Standardized Probabilities

Although odds ratios quantify the strength of the association between
transmission mode and summer onset, they are not always easy to
interpret in terms of absolute differences in probability.

To facilitate interpretation, I calculate standardized probabilities of
summer onset for foodborne and waterborne outbreaks. Based on the
findings in Section 4.4, I use the **logistic regression model that
includes an interaction between transmission mode and Census region,
while adjusting for onset year**.

I calculate both overall and region-specific standardized probabilities
to examine the magnitude of the association on the probability scale.

#### 4.5.1 Overall Standardized Probabilities

I define a reusable function to calculate standardized probabilities of
summer onset for both transmission groups, and their absolute difference
by averaging predicted probabilities over the same distribution of
covariates.

Code

``` r

standardize_probabilities <- function(model, data) {

  # Predicted probabilities for foodborne outbreaks
  prob_food <- predict(
    model,
    newdata = data %>%
      mutate(transmission = "Foodborne"),
    type = "response"
  )

  # Predicted probabilities for waterborne outbreaks
  prob_water <- predict(
    model,
    newdata = data %>%
      mutate(transmission = "Waterborne"),
    type = "response"
  )

  # Calculate standardized probabilities and absolute difference
  tibble(
    Foodborne = mean(prob_food) * 100,
    Waterborne = mean(prob_water) * 100,
    Difference = (mean(prob_water) - mean(prob_food)) * 100
  )
}
```

I first calculate the overall standardized probabilities using the
distribution of Census region and onset year in the entire study
population.

Code

``` r

overall_probs <- standardize_probabilities(
  model = interaction_region$model,
  data = outbreaks_interaction
)

overall_probs %>%
  kable(
    caption = "Overall standardized probabilities of summer onset",
    col.names = c(
      "Foodborne (%)",
      "Waterborne (%)",
      "Difference (percentage points)"
    ),
    digits = 2
  )
```

| Foodborne (%) | Waterborne (%) | Difference (percentage points) |
|--------------:|---------------:|-------------------------------:|
|         25.61 |          50.63 |                          25.03 |

Overall standardized probabilities of summer onset {.table .caption-top}

After standardizing to the same distribution of Census region and onset
year, the estimated probability of summer onset is **25.61% for
foodborne outbreaks** and **50.63% for waterborne outbreaks**,
corresponding to an absolute difference of **25.03 percentage points**.

These estimates are similar to the observed proportions (25.64% and
49.49%, respectively), suggesting that the overall seasonal difference
between the two transmission groups remains consistent after accounting
for geographic and temporal differences and regional effect
modification.

#### 4.5.2 Region-Specific Standardized Probabilities

Given the statistically significant interaction between transmission
mode and Census region, I also calculate standardized probabilities
separately for each region.

To make the regional estimates more comparable, I standardize all four
Census regions to the same distribution of onset years in the entire
study population.

Code

``` r

region_levels <- levels(outbreaks_interaction$region)

regional_probs <- lapply(region_levels, function(r) {

  # Set Census region while retaining the distribution of onset years
  region_data <- outbreaks_interaction %>%
    mutate(
      region = factor(r, levels = region_levels)
    )

  # Calculate standardized probabilities within the region
  standardize_probabilities(
    model = interaction_region$model,
    data = region_data
  ) %>%
    mutate(Region = r)

}) %>%
  bind_rows() %>%
  select(Region, Foodborne, Waterborne, Difference)

regional_probs %>%
  kable(
    caption = "Region-specific standardized probabilities of summer onset",
    col.names = c(
      "Census region",
      "Foodborne (%)",
      "Waterborne (%)",
      "Difference (percentage points)"
    ),
    digits = 2
  )
```

| Census region | Foodborne (%) | Waterborne (%) | Difference (percentage points) |
|:--------------|--------------:|---------------:|-------------------------------:|
| Northeast     |         26.97 |          39.98 |                          13.01 |
| Midwest       |         23.50 |          55.16 |                          31.66 |
| South         |         26.10 |          45.03 |                          18.93 |
| West          |         26.95 |          55.79 |                          28.84 |

Region-specific standardized probabilities of summer onset {.table
.caption-top}

To visualize the regional differences, I compare the standardized
probabilities of summer onset between foodborne and waterborne outbreaks
across the four Census regions.

Code

``` r

regional_probs %>%
  select(Region, Foodborne, Waterborne) %>%
  tidyr::pivot_longer(
    cols = c(Foodborne, Waterborne),
    names_to = "Transmission",
    values_to = "Probability"
  ) %>%
  mutate(
    Region = factor(Region, levels = region_levels)
  ) %>%
  ggplot(
    aes(
      x = Region,
      y = Probability,
      fill = Transmission
    )
  ) +
  geom_col(
    position = position_dodge(width = 0.8),
    width = 0.7
  ) +
  geom_text(
    aes(label = sprintf("%.1f%%", Probability)),
    position = position_dodge(width = 0.8),
    vjust = -0.4,
    size = 3.5
  ) +
  scale_fill_manual(
    values = c(
      "Foodborne" = "#4C78A8",
      "Waterborne" = "#E07B54"
    )
  ) +
  scale_y_continuous(
    labels = function(x) paste0(x, "%"),
    expand = expansion(mult = c(0, 0.12))
  ) +
  labs(
    title = "Standardized probabilities of summer onset by Census region",
    x = "Census region",
    y = "Standardized probability of summer onset",
    fill = "Transmission mode"
  ) +
  theme_minimal() +
  theme(
    legend.position = "bottom"
  )
```

![](vignette1_files/figure-html/unnamed-chunk-42-1.png)

The standardized probabilities of summer onset for foodborne outbreaks
are relatively consistent across Census regions, ranging from 23.50% to
26.97%. In contrast, the probabilities for waterborne outbreaks vary
more substantially, ranging from 39.98% in the Northeast to 55.79% in
the West.

The absolute difference between the two transmission groups is largest
in the Midwest (31.66 percentage points), followed by the West (28.84),
South (18.93), and Northeast (13.01). These findings suggest that **the
geographic variation in the association is largely driven by differences
in the seasonal patterns of waterborne outbreaks**.

This pattern further supports the presence of regional effect
modification identified in Section 4.4.

## 5. Sensitivity Analysis

As described in Sections 2.1 and 2.6, I retain all eligible records in
the primary analysis because identical recorded characteristics do not
necessarily indicate duplicate outbreaks.

To assess the robustness of the findings, I repeat the analysis after
excluding 70 potentially duplicated foodborne outbreak records,
resulting in a sensitivity analysis dataset of 9,948 outbreaks.

I examine whether excluding these records affects the evidence of
regional effect modification, the region-specific odds ratios, and the
standardized probabilities of summer onset.

### 5.1 Regional Effect Modification

I apply the same regional interaction model and state-clustered robust
standard errors used in Section 4.4 to the sensitivity analysis dataset.

Code

``` r

outbreaks_sensitivity_interaction <- outbreaks_sensitivity %>%
  mutate(year = factor(year))

sensitivity_region <- fit_interaction(
  outbreaks_sensitivity_interaction,
  modifier = "region"
)
```

I first compare the joint Wald tests for the interaction between
transmission mode and Census region.

Code

``` r

bind_rows(
  interaction_region$test %>%
    mutate(Analysis = "Primary analysis"),

  sensitivity_region$test %>%
    mutate(Analysis = "Sensitivity analysis")
) %>%
  select(Analysis, df1, F.ratio, p.value) %>%
  mutate(
    p.value = format.pval(p.value, digits = 3)
  ) %>%
  kable(
    caption = "Comparison of joint Wald tests for regional effect modification",
    col.names = c(
      "Analysis",
      "Degrees of freedom",
      "Wald F statistic",
      "P-value"
    ),
    digits = 3
  )
```

| Analysis             | Degrees of freedom | Wald F statistic | P-value |
|:---------------------|-------------------:|-----------------:|:--------|
| Primary analysis     |                  3 |            5.316 | 0.00116 |
| Sensitivity analysis |                  3 |            5.272 | 0.00124 |

Comparison of joint Wald tests for regional effect modification {.table
.caption-top}

After excluding 70 potentially duplicated records, the interaction
between transmission mode and Census region remains statistically
significant ($`p = 0.00124`$), with a result very similar to that of the
primary analysis ($`p = 0.00116`$). This suggests that the evidence of
regional effect modification is robust to the handling of potential
duplicate records.

I then compare the region-specific odds ratios and their corresponding
95% confidence intervals between the primary and sensitivity analyses.

Code

``` r

interaction_region$results %>%
  transmute(
    Region = Level,
    Primary_OR = OR,
    Primary_CI = sprintf("%.2f–%.2f", Lower, Upper)
  ) %>%
  left_join(
    sensitivity_region$results %>%
      transmute(
        Region = Level,
        Sensitivity_OR = OR,
        Sensitivity_CI = sprintf("%.2f–%.2f", Lower, Upper)
      ),
    by = "Region"
  ) %>%
  kable(
    caption = "Comparison of region-specific odds ratios between primary and sensitivity analyses",
    col.names = c(
      "Census region",
      "Primary OR",
      "95% CI",
      "Sensitivity OR",
      "95% CI"
    ),
    digits = 2
  )
```

| Census region | Primary OR | 95% CI    | Sensitivity OR | 95% CI    |
|:--------------|-----------:|:----------|---------------:|:----------|
| Northeast     |       1.81 | 1.42–2.30 |           1.80 | 1.42–2.30 |
| Midwest       |       4.02 | 2.77–5.82 |           4.00 | 2.76–5.77 |
| South         |       2.32 | 1.61–3.35 |           2.32 | 1.61–3.35 |
| West          |       3.43 | 2.31–5.10 |           3.41 | 2.30–5.06 |

Comparison of region-specific odds ratios between primary and
sensitivity analyses {.table .caption-top}

The region-specific odds ratios and their 95% confidence intervals
remain nearly identical after excluding potential duplicate records. The
estimated association remains strongest in the Midwest and weakest in
the Northeast, with all four confidence intervals excluding 1. These
findings suggest that the observed geographic differences are not driven
by the inclusion of potentially duplicated records.

### 5.2 Standardized Probabilities

I repeat the standardized probability analysis using the regional
interaction model fitted to the sensitivity analysis dataset.

To ensure comparability, I use the same distributions of Census region
and onset year for standardization as in the primary analysis.

Code

``` r

overall_probs_sensitivity <- standardize_probabilities(
  model = sensitivity_region$model,
  data = outbreaks_interaction
)
```

Code

``` r

bind_rows(
  overall_probs %>%
    mutate(Analysis = "Primary analysis"),

  overall_probs_sensitivity %>%
    mutate(Analysis = "Sensitivity analysis")
) %>%
  select(Analysis, Foodborne, Waterborne, Difference) %>%
  kable(
    caption = "Comparison of overall standardized probabilities",
    col.names = c(
      "Analysis",
      "Foodborne (%)",
      "Waterborne (%)",
      "Difference (percentage points)"
    ),
    digits = 2
  )
```

| Analysis | Foodborne (%) | Waterborne (%) | Difference (percentage points) |
|:---|---:|---:|---:|
| Primary analysis | 25.61 | 50.63 | 25.03 |
| Sensitivity analysis | 25.67 | 50.63 | 24.95 |

Comparison of overall standardized probabilities {.table .caption-top}

After excluding potential duplicate records, the overall standardized
probabilities remain nearly unchanged. The absolute difference between
waterborne and foodborne outbreaks **decreases slightly from 25.03 to
24.95 percentage points**, indicating that the handling of potential
duplicates has minimal impact on the overall estimated difference in
summer onset probability.

I further examine whether excluding potential duplicate records affects
the region-specific differences in standardized probabilities.

Code

``` r

regional_probs_sensitivity <- lapply(region_levels, function(r) {

  region_data <- outbreaks_interaction %>%
    mutate(
      region = factor(r, levels = region_levels)
    )

  standardize_probabilities(
    model = sensitivity_region$model,
    data = region_data
  ) %>%
    mutate(Region = r)

}) %>%
  bind_rows() %>%
  select(Region, Foodborne, Waterborne, Difference)
```

Code

``` r

regional_probs %>%
  select(
    Region,
    Primary = Difference
  ) %>%
  left_join(
    regional_probs_sensitivity %>%
      select(
        Region,
        Sensitivity = Difference
      ),
    by = "Region"
  ) %>%
  mutate(
    Change = Sensitivity - Primary
  ) %>%
  kable(
    caption = "Comparison of region-specific standardized probability differences",
    col.names = c(
      "Census region",
      "Primary difference (pp)",
      "Sensitivity difference (pp)",
      "Change (pp)"
    ),
    digits = 2
  )
```

| Census region | Primary difference (pp) | Sensitivity difference (pp) | Change (pp) |
|:---|---:|---:|---:|
| Northeast | 13.01 | 12.99 | -0.02 |
| Midwest | 31.66 | 31.56 | -0.10 |
| South | 18.93 | 18.91 | -0.02 |
| West | 28.84 | 28.72 | -0.12 |

Comparison of region-specific standardized probability differences
{.table .caption-top}

The region-specific standardized probability differences also remain
consistent after excluding duplicates, with absolute changes of no more
than 0.12 percentage points. The Midwest continues to have the largest
difference between transmission groups, while the Northeast has the
smallest.

Overall, the sensitivity analysis produces results nearly identical to
those of the primary analysis across all examined measures. This
suggests that **both the overall association between transmission mode
and summer onset and the observed regional differences are robust to the
handling of potential duplicate records**.

## 6. Findings and Limitations

### 6.1 Key Findings

Based on the analysis of 10,018 foodborne and waterborne outbreak
records with onset between 2009 and 2019, I find that **waterborne
outbreaks are more likely to begin during the summer months than
foodborne outbreaks**.

The main findings are summarized below:

- **Overall seasonal patterns:** Approximately 49.49% of waterborne
  outbreaks begin during summer, compared with 25.64% of foodborne
  outbreaks. Waterborne outbreaks exhibit a distinct seasonal peak in
  July, while foodborne outbreaks are more evenly distributed throughout
  the year.

- **Association after accounting for within-state correlation:** After
  adjusting for Census region and onset year, the odds of summer onset
  are 2.90 times as high among waterborne outbreaks as among foodborne
  outbreaks. The mixed-effects model suggests relatively weak
  within-state correlation (ICC = 1.12%), while the use of
  state-clustered robust standard errors produces a wider confidence
  interval (95% CI: 2.23–3.79). Overall, the association remains
  statistically significant across all modeling approaches.

- **Geographic and temporal differences:** There is statistically
  significant evidence of effect modification by Census region
  ($`p = 0.00116`$), with region-specific odds ratios ranging from 1.81
  in the Northeast to 4.02 in the Midwest. In contrast, there is
  insufficient evidence of effect modification by onset year
  ($`p = 0.15984`$).

- **Standardized probabilities:** After accounting for regional effect
  modification and onset year, the overall standardized probability of
  summer onset is 50.63% for waterborne outbreaks and 25.61% for
  foodborne outbreaks, corresponding to an absolute difference of 25.03
  percentage points. This difference varies geographically, ranging from
  13.01 percentage points in the Northeast to 31.66 percentage points in
  the Midwest.

- **Robustness of findings:** Excluding 70 potentially duplicated
  foodborne outbreak records has minimal impact on the evidence of
  regional effect modification, region-specific odds ratios, or
  standardized probabilities.

Public health agencies could prioritize waterborne outbreak surveillance
and prevention before and during the summer months, particularly in the
Midwest and West, where waterborne outbreaks show stronger summer
seasonality. In contrast, foodborne outbreaks are more evenly
distributed throughout the year, highlighting the importance of
year-round food safety surveillance and prevention.

### 6.2 Limitations

Several limitations should be considered when interpreting these
findings.

**Reporting bias:** NORS captures reported outbreaks rather than all
outbreaks occurring in the United States. Differences in outbreak
detection, investigation, and reporting across transmission modes,
geographic locations, and seasons may influence the observed seasonal
patterns.

**Generalizability:** The analysis is restricted to outbreaks reported
within a single U.S. state or the District of Columbia with onset
between 2009 and 2019. The findings may not generalize to multistate
outbreaks, other locations, unreported outbreaks, or more recent years.

**Potential correlation among outbreaks:** Although I account for
within-state correlation using mixed-effects logistic regression and
state-clustered robust standard errors, these approaches do not
necessarily capture all sources of dependence. Outbreaks in different
states may share environmental conditions, contamination sources, or
other characteristics. Such correlation across states remains
unaccounted for.

**Limited covariate adjustment:** Although I account for Census region
and outbreak onset year, the analysis does not consider other factors
that may influence seasonal patterns, such as temperature,
precipitation, etiologic agents, exposure settings, and human behavior.
These factors may also help explain the observed geographic differences.

**Effect modification:** Although the analysis identifies evidence of
geographic effect modification, Census regions are broad geographic
categories that may conceal differences between individual states or
local areas. In addition, insufficient evidence of effect modification
by onset year does not establish that the association is constant over
time. The interaction analyses are exploratory and should be interpreted
accordingly.

**Interpretation of the outcome:** This analysis examines the
probability of summer onset among reported outbreaks rather than
population-level disease incidence. Each outbreak is treated as one
observation regardless of the number of associated illnesses. Therefore,
the findings describe differences in the timing of reported outbreaks
rather than differences in individual disease risk and should not be
interpreted as causal effects.

### 6.3 Future Directions

Future analyses could investigate whether seasonal patterns differ by
etiologic agent, exposure setting, or type of water exposure.
Incorporating environmental information, such as temperature and
precipitation, may help explain why waterborne outbreaks exhibit
stronger summer seasonality in some regions than others.

More detailed geographic information could also support state-level or
spatial analyses to examine local variation and account for potential
dependence between neighboring states.

Finally, extending the study period to include more recent years could
provide further insight into whether transmission-specific seasonal
patterns and geographic differences have changed over time.
