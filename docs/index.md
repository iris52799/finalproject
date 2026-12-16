# finalproject

**BST 260: Intro to Data Science \| Fall 2026**

**Author: Iris Chen**

This project examines two public health questions using datasets from
the Centers for Disease Control and Prevention (CDC). The first analysis
investigates seasonal patterns in foodborne and waterborne disease
outbreaks, while the second examines changes in homicide mortality rates
across U.S. states.

The project is developed as an R package, with analyses documented in
Quarto vignettes and published through a pkgdown website.

## Project Objectives

### 1. Seasonal Patterns in Foodborne and Waterborne Outbreaks

**Research question:** Among outbreaks with onset between 2009 and 2019
reported to the CDC in a single U.S. state or the District of Columbia,
were waterborne outbreaks more likely than foodborne outbreaks to begin
during the summer months (June–August)?

Using data from the CDC National Outbreak Reporting System (NORS), this
analysis aims to:

- Compare monthly outbreak distributions between foodborne and
  waterborne transmission.
- Estimate differences in the probability of summer onset, adjusting for
  Census region and onset year.
- Explore seasonal patterns while considering limitations in outbreak
  reporting and data completeness.

### 2. Changes in Homicide Mortality Across U.S. States

**Research question:** How did average annual age-adjusted homicide
mortality rates across the 50 U.S. states and Washington, D.C., change
from 2017–2019 to 2022–2024?

Using CDC/NCHS mortality data, this analysis aims to:

- Compare average annual homicide mortality rates between the two
  periods within each state.
- Summarize the distribution of changes across states.
- Visualize annual mortality trends and identify geographic variation.
- Discuss limitations associated with missing data and factors that may
  influence mortality trends.

## Results and Outcomes

Both analyses have been completed. The main findings are summarized
below.

### 1. Seasonal Patterns in Foodborne and Waterborne Outbreaks

Among 10,018 reported outbreaks between 2009 and 2019, 49.49% of
waterborne outbreaks began during summer (June–August), compared with
25.64% of foodborne outbreaks.

After adjusting for Census region and outbreak onset year, waterborne
outbreaks had approximately 2.90 times the odds of beginning during
summer compared with foodborne outbreaks (95% CI: 2.23–3.79, using
state-clustered robust standard errors). The findings were consistent
with those from a mixed-effects logistic regression model accounting for
within-state correlation.

There was evidence of effect modification by Census region (p =
0.00116), but insufficient evidence of effect modification by onset year
(p = 0.15984).

After accounting for regional effect modification, the overall
standardized probability of summer onset was 50.63% for waterborne
outbreaks and 25.61% for foodborne outbreaks, corresponding to an
absolute difference of 25.03 percentage points. This difference ranged
from 13.01 percentage points in the Northeast to 31.66 percentage points
in the Midwest.

The findings remained consistent after excluding potentially duplicated
records.

### 2. Changes in Homicide Mortality Across U.S. States

Across 44 states and the District of Columbia, the average annual
age-adjusted homicide mortality rate increased from 6.62 to 7.81 deaths
per 100,000 population between 2017–2019 and 2022–2024.

The estimated mean within-state increase was 1.18 deaths per 100,000
population (95% CI: 0.70–1.67), with 84.44% of the included states
experiencing an increase. Although mortality rates declined after
peaking in 2021, the mean rate across the included states remained above
pre-pandemic levels in 2024.

Sensitivity analyses excluding states with unusually large increases
continued to show positive mean changes. After weighting states by their
average population across the six study years, the estimated increase
was 0.95 deaths per 100,000 population, supporting the overall finding
of increased homicide mortality.

Both analyses demonstrate the value of examining temporal and geographic
patterns in public health data. Detailed statistical results,
visualizations, sensitivity analyses, interpretations, and limitations
are presented in the accompanying vignettes.

## Project Materials

- [Final Project
  Proposal](https://iris52799.github.io/finalproject/articles/proposal.html)
- [Vignette 1: Seasonal Patterns of Foodborne and Waterborne
  Outbreaks](https://iris52799.github.io/finalproject/articles/vignette1.html)
- [Vignette 2: Changes in Homicide Mortality Rates Across U.S.
  States](https://iris52799.github.io/finalproject/articles/vignette2.html)
- [Published Project Website](https://iris52799.github.io/finalproject/)
- [GitHub Repository](https://github.com/iris52799/finalproject)

Both completed analytical vignettes are also available under the
**Articles** section of the project website.
