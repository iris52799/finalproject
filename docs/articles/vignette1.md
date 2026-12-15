# Seasonal Patterns of Foodborne and Waterborne Outbreaks in the United States

## Abstract

Foodborne and waterborne disease outbreaks remain important public
health concerns in the United States. Understanding their seasonal
patterns may help inform disease surveillance and guide the timing of
prevention efforts.

**Research question:** Among outbreaks with onset between 2009 and 2019
reported to the CDC in a single U.S. state or the District of Columbia,
were waterborne outbreaks more likely than foodborne outbreaks to start
during the summer months (June–August)?

**Methods:** I use data from the CDC National Outbreak Reporting System
(NORS) to study seasonal patterns of foodborne and waterborne outbreaks.
I use descriptive statistics and plots to compare when outbreaks begin
throughout the year. I then fit logistic regression models to examine
the association between transmission mode and summer onset, accounting
for Census region and outbreak onset year. I also calculate standardized
probabilities to compare the probability of summer onset between the two
transmission groups.

**Results:** Of the 10,018 outbreaks included in the analysis, 8,933
were foodborne and 1,085 were waterborne. Nearly half (49.49%) of
waterborne outbreaks began during the summer months, compared with
25.64% of foodborne outbreaks. This pattern was observed across all four
Census regions and all 11 years of the study period. After adjusting for
Census region and outbreak onset year, the odds of summer onset were
2.90 times as high among waterborne outbreaks as among foodborne
outbreaks (95% CI: 2.55–3.31). The standardized probability of summer
onset was 49.90% for waterborne outbreaks and 25.60% for foodborne
outbreaks, a difference of 24.30 percentage points. Removing potentially
duplicated records had little impact on the results.

**Conclusion:** Waterborne outbreaks were more likely to begin during
the summer months than foodborne outbreaks, even after accounting for
differences in region and year. These findings may help public health
authorities plan the timing of prevention and surveillance efforts, with
greater attention to waterborne outbreaks before and during the summer
and continued attention to foodborne outbreaks throughout the year.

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
  knitr::kable(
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
  knitr::kable(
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
  tidyr::pivot_longer(
    everything(),
    names_to = "Variable",
    values_to = "Missing"
  ) %>%
  mutate(
    Percentage = round(Missing / nrow(outbreaks_clean) * 100, 2)
  ) %>%
  knitr::kable(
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
- Outbreak location within a single U.S. state or the District of
  Columbia.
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
Geographic locations include the 50 U.S. states, the District of
Columbia, multistate outbreaks, and other jurisdictions.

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
  knitr::kable(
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
reported state. The District of Columbia is classified as part of the
South region.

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
  knitr::kable(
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
  knitr::kable(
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

#### Geographic Patterns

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

#### Temporal Patterns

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

To address the research question, I use logistic regression to estimate
the association between transmission mode and summer onset. I first
estimate the unadjusted association and then account for geographic and
temporal differences. I also calculate standardized probabilities to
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

broom::tidy(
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
  knitr::kable(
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
  broom::tidy(
    model_unadjusted,
    conf.int = TRUE,
    exponentiate = TRUE
  ) %>%
    mutate(model = "Unadjusted"),

  broom::tidy(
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
  knitr::kable(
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

### 4.3 Standardized Probabilities

To facilitate interpretation of the adjusted association, I calculate
standardized probabilities of summer onset for foodborne and waterborne
outbreaks using the adjusted logistic regression model. Both
transmission groups are standardized to the same distribution of Census
region and outbreak onset year in the study population.

Code

``` r

prob_food <- predict(
  model_adjusted,
  newdata = outbreaks_study %>%
    mutate(transmission = "Foodborne"),
  type = "response"
)

prob_water <- predict(
  model_adjusted,
  newdata = outbreaks_study %>%
    mutate(transmission = "Waterborne"),
  type = "response"
)

tibble(
  Transmission = c("Foodborne", "Waterborne"),
  Observed = c(
    mean(outbreaks_study$summer[
      outbreaks_study$transmission == "Foodborne"
    ]),
    mean(outbreaks_study$summer[
      outbreaks_study$transmission == "Waterborne"
    ])
  ) * 100,
  Standardized = c(
    mean(prob_food),
    mean(prob_water)
  ) * 100
) %>%
  knitr::kable(
    caption = "Observed and standardized probabilities of summer onset",
    col.names = c(
      "Transmission",
      "Observed (%)",
      "Standardized (%)"
    ),
    digits = 2
  )
```

| Transmission | Observed (%) | Standardized (%) |
|:-------------|-------------:|-----------------:|
| Foodborne    |        25.64 |             25.6 |
| Waterborne   |        49.49 |             49.9 |

Observed and standardized probabilities of summer onset {.table
.caption-top}

Code

``` r

prob_diff <- (mean(prob_water) - mean(prob_food)) * 100

round(prob_diff, 2)
```

    [1] 24.3

After standardizing to the same distribution of Census region and
outbreak onset year, the estimated probability of summer onset is
**49.90%** for waterborne outbreaks and **25.60%** for foodborne
outbreaks, corresponding to an absolute difference of **24.30**
percentage points.

The standardized probabilities are similar to the observed
probabilities, suggesting that accounting for geographic and temporal
differences does not substantially change the observed seasonal
difference between the two transmission groups.

## 5. Sensitivity Analysis

As described in Sections 2.1 and 2.6, I retain all eligible records in
the primary analysis because identical recorded characteristics do not
necessarily indicate duplicate outbreaks.

To assess the robustness of the primary findings, I repeat the adjusted
logistic regression using the sensitivity analysis dataset, which
excludes 70 potentially duplicated records.

Code

``` r

model_sensitivity <- glm(
  summer ~ transmission + region + factor(year),
  data = outbreaks_sensitivity,
  family = binomial
)

bind_rows(
  broom::tidy(
    model_adjusted,
    conf.int = TRUE,
    exponentiate = TRUE
  ) %>%
    mutate(Analysis = "Primary analysis"),

  broom::tidy(
    model_sensitivity,
    conf.int = TRUE,
    exponentiate = TRUE
  ) %>%
    mutate(Analysis = "Sensitivity analysis")
) %>%
  filter(term == "transmissionWaterborne") %>%
  mutate(
    N = c(nrow(outbreaks_study), nrow(outbreaks_sensitivity)),
    CI = sprintf("%.3f–%.3f", conf.low, conf.high)
  ) %>%
  select(Analysis, N, estimate, CI) %>%
  knitr::kable(
    caption = "Comparison of primary and sensitivity analyses",
    col.names = c("Analysis", "Outbreaks (n)", "OR", "95% CI"),
    format.args = list(big.mark = ","),
    digits = 3
  )
```

| Analysis             | Outbreaks (n) |    OR | 95% CI      |
|:---------------------|--------------:|------:|:------------|
| Primary analysis     |        10,018 | 2.904 | 2.551–3.307 |
| Sensitivity analysis |         9,948 | 2.894 | 2.542–3.295 |

Comparison of primary and sensitivity analyses {.table .caption-top}

After excluding 70 potentially duplicated records, the adjusted odds
ratio **decreases slightly from 2.904 to 2.894**, with nearly identical
95% confidence intervals. This suggests that the inclusion of potential
duplicate records has minimal impact on the estimated association
between transmission mode and summer onset. The primary findings are
therefore robust to the handling of potential duplicates.

## 6. Findings and Limitations

### 6.1 Key Findings

Based on the analysis of 10,018 foodborne and waterborne outbreak
records with onset between 2009 and 2019, I find that **waterborne
outbreaks are more likely than foodborne outbreaks to begin during the
summer months**.

Waterborne outbreaks exhibit a distinct seasonal pattern, with a peak in
July, while foodborne outbreaks are more evenly distributed throughout
the year. Although the magnitude of the seasonal difference varies
geographically and over time, **a higher proportion of summer onset
among waterborne outbreaks is consistently observed across all four
Census regions and all 11 years of the study period**.

After adjusting for Census region and outbreak onset year, the odds of
summer onset are approximately **2.9 times** as high among waterborne
outbreaks as among foodborne outbreaks (**95% CI: 2.55–3.31**). The
standardized probabilities further demonstrate a substantial difference
of **24.3 percentage points** between the two transmission groups. The
sensitivity analysis also shows that the handling of potential
duplicates has minimal impact on the estimated association.

From a public health perspective, these findings suggest that outbreak
surveillance and prevention efforts may benefit from considering
transmission-specific seasonal patterns. In particular, greater
attention to waterborne outbreak prevention before and during the summer
months may be warranted, while foodborne outbreak prevention remains
important throughout the year.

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
outbreaks, other jurisdictions, or more recent years.

**Limited covariate adjustment:** Although I account for Census region
and outbreak onset year, the analysis does not consider other factors
that may help explain seasonal patterns, such as weather conditions,
etiologic agents, exposure settings, and human behavior. Additionally,
the adjusted logistic regression model assumes a common odds ratio
across regions and years, despite the geographic and temporal variation
observed in the descriptive analysis.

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
precipitation, may also help explain the stronger summer seasonality
observed among waterborne outbreaks. Extending the study period could
provide further insight into whether these seasonal patterns have
changed in more recent years.
