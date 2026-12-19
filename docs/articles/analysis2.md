# Outbreak Setting and the Number of Illnesses per Foodborne Outbreak

## Abstract

Does the setting with the most reported foodborne outbreaks also have
the largest outbreaks on average? Among 22728 outbreaks reported to the
CDC from 1998 to 2023, 60.7% have a single restaurant label. These
outbreaks account for 39.7% of reported illnesses. After adjusting for
year, season and geographic region, I estimate that outbreaks in other
single settings, taken together, involve 2.78 times as many illnesses on
average as restaurant outbreaks (95% CI, 2.62 to 2.95).

## Introduction

In a study of foodborne outbreaks in the United States from 2009 to
2015, Dewey-Mattia et al. ([2018](#ref-Dewey-Mattia2018)) found that
multistate outbreaks accounted for 3% of outbreaks and 11% of illnesses.
I want to see whether the share of outbreaks also differs from the share
of illnesses when I group reports by setting.

I compare the mean number of illnesses per outbreak across restaurants,
private residences, other single settings and multiple settings, before
and after adjustment for year, season and geographic region.

## Data and methods

### Data source and study population

I use the course copy of the [CDC outbreak
data](https://data.cdc.gov/api/v3/views/5xkq-dg7x/query.json), saved as
`waterborne.rda` in the `finalproject` R package (version 0.0.3). The
list includes several modes of transmission. I select records with
`primary_mode` equal to `Food` and treat each record as one reported
outbreak. My outcome is the number of illnesses per outbreak
(`illnesses`).

Code

``` r

library(dplyr)
library(ggplot2)
data("waterborne", package = "finalproject")

modes <- sapply(waterborne, function(x) x$primary_mode)
food <- waterborne[modes %in% "Food"]

get_field <- function(key) {
  sapply(food, function(x) {
    value <- x[[key]]
    if (length(value) == 0) return(NA_character_)
    value
  })
}

raw <- data.frame(
  id = get_field(":id"),
  year = as.integer(get_field("year")),
  month = as.integer(get_field("month")),
  state = get_field("state"),
  setting = get_field("setting"),
  illnesses = as.integer(get_field("illnesses"))
)

# Check the record IDs and the variables needed for the analysis.
stopifnot(!anyNA(raw$id), !anyDuplicated(raw$id),
          !anyNA(raw$year), all(raw$month %in% 1:12),
          !anyNA(raw$state), all(raw$illnesses > 0))

n_missing <- sum(is.na(raw$setting))
raw$unknown <- grepl("Unknown", raw$setting, fixed = TRUE)
mixed <- raw$unknown & grepl(";", raw$setting, fixed = TRUE)
```

Of the 66,713 records, 24,729 are foodborne outbreaks. I exclude 1,277
records with no setting and 724 that list `Unknown`. Of these, 42 also
list a known setting.

### Outbreak setting

I count each outbreak once. If the report lists more than one setting
label, I classify it as multiple settings, even when all the labels are
restaurant types. The number of labels does not tell me how many
locations were involved.

For reports with one label, I combine the restaurant types into one
group and the private residence types into another. I group the
remaining labels, including caterers and schools, as other single
settings.

Code

``` r

groups <- c("Restaurant", "Private residence",
            "Other single setting", "Multiple settings")

# Keep reports with both known and unknown labels for a sensitivity analysis.
coded <- raw |>
  filter(!is.na(setting), setting != "Unknown") |>
  mutate(
    group = case_when(
      grepl(";", setting, fixed = TRUE) ~ "Multiple settings",
      startsWith(setting, "Restaurant:") ~ "Restaurant",
      setting == "Private home/residence" |
        startsWith(setting, "Residence - ") ~ "Private residence",
      TRUE ~ "Other single setting"
    ),
    group = factor(group, levels = groups)
  )
```

### Adjustment variables

Both the settings reported and the size of outbreaks may vary by year,
season and region. I treat year as categorical and group months into
four seasons, starting with December through February for winter.

I use `state.region` for the 50 states and assign Washington, DC to the
South. I keep multistate reports in a separate category and group Guam,
Puerto Rico and the Republic of Palau together.

Code

``` r

coded <- coded |>
  mutate(
    season = case_when(
      month %in% c(12, 1, 2) ~ "Winter",
      month %in% 3:5 ~ "Spring",
      month %in% 6:8 ~ "Summer",
      month %in% 9:11 ~ "Fall"
    ),
    region = as.character(state.region[match(state, state.name)]),
    region = case_when(
      state == "District of Columbia" ~ "South",
      state == "Multistate" ~ "Multistate",
      state %in% c("Guam", "Puerto Rico", "Republic of Palau") ~
        "Other jurisdictions",
      TRUE ~ region
    )
  )

dat <- coded |>
  filter(!unknown)

stopifnot(!anyNA(coded))
```

The main analysis includes 22,728 outbreaks from 1998 to 2023.

### Statistical methods

I first fit a Poisson model with a log link and check the dispersion
using Pearson residuals. I use quasi-Poisson regression to allow for
extra variation in the counts. Since I am estimating the mean number of
illnesses per outbreak, I do not use a population offset.

I fit one model with setting alone and then add year, season and
geographic region. I exponentiate the setting coefficients to compare
each group with restaurants.

## Results

### Descriptive statistics

Code

``` r

tab1 <- dat |>
  group_by(group) |>
  summarise(
    n = n(),
    total = sum(illnesses),
    avg = mean(illnesses),
    med = median(illnesses),
    q1 = quantile(illnesses, 0.25),
    q3 = quantile(illnesses, 0.75),
    .groups = "drop"
  )

tab1 |>
  transmute(
    Setting = group,
    Outbreaks = sprintf("%s (%.1f%%)", format(n, big.mark = ",", trim = TRUE),
                         100 * n / sum(n)),
    Illnesses = sprintf("%s (%.1f%%)", format(total, big.mark = ",", trim = TRUE),
                         100 * total / sum(total)),
    Mean = round(avg, 1),
    `Median (Q1–Q3)` = sprintf("%d (%d–%d)", med, q1, q3)
  ) |>
  knitr::kable()
```

| Setting              | Outbreaks      | Illnesses       | Mean | Median (Q1–Q3) |
|:---------------------|:---------------|:----------------|-----:|:---------------|
| Restaurant           | 13,789 (60.7%) | 167,376 (39.7%) | 12.1 | 5 (3–11)       |
| Private residence    | 2,157 (9.5%)   | 27,784 (6.6%)   | 12.9 | 6 (3–14)       |
| Other single setting | 5,018 (22.1%)  | 171,613 (40.7%) | 34.2 | 18 (8–38)      |
| Multiple settings    | 1,764 (7.8%)   | 54,649 (13.0%)  | 31.0 | 16 (8–30)      |

Table 1: Reported outbreaks and illnesses by setting, 1998–2023.
Percentages use column totals. The mean and median are illnesses per
outbreak.

The outbreaks involve 421,422 reported illnesses. Restaurants account
for 13789 outbreaks, more than twice the 5018 in other single settings.
Yet other single settings account for slightly more illnesses (171613
versus 167376).

Code

``` r

ggplot(dat, aes(x = illnesses, y = group)) +
  geom_boxplot(fill = "#C9E4F1", color = "#184661",
               outlier.alpha = 0.18, outlier.size = 0.9, width = 0.55) +
  scale_x_log10(breaks = c(2, 5, 10, 20, 50, 100, 200, 500, 1000, 2000)) +
  scale_y_discrete(limits = rev(groups)) +
  labs(x = "Illnesses per outbreak (log scale)", y = NULL) +
  theme_minimal() +
  theme(panel.grid.minor = element_blank())
```

![](analysis2_files/figure-html/fig-outbreak-size-1.png)

Figure 1: Number of illnesses per outbreak on a logarithmic scale. The
line inside each box marks the median.

The mean exceeds the median in all four groups. For restaurant
outbreaks, the median is 5 illnesses and the mean is 12.1. The median is
18 for other single settings and 16 for multiple settings.

### Differences within other single settings

Code

``` r

other <- dat |>
  filter(group == "Other single setting") |>
  group_by(setting) |>
  summarise(n = n(), avg = mean(illnesses),
            med = median(illnesses), .groups = "drop") |>
  slice_max(n, n = 6, with_ties = FALSE) |>
  mutate(
    label = case_when(
      startsWith(setting, "Banquet") ~ "Banquet facility",
      startsWith(setting, "Grocery") ~ "Grocery store, bakery, deli\nor convenience store",
      startsWith(setting, "School") ~ "School, college or university",
      startsWith(setting, "Correctional") ~ "Correctional or detention facility",
      TRUE ~ setting
    ),
    label = paste0(label, " (n = ", n, ")")
  )

ggplot(other, aes(y = reorder(label, avg))) +
  geom_segment(aes(x = med, xend = avg, yend = reorder(label, avg)),
               color = "grey65") +
  geom_point(aes(x = med, color = "Median", shape = "Median"), size = 3) +
  geom_point(aes(x = avg, color = "Mean", shape = "Mean"), size = 3) +
  geom_text(aes(x = avg, label = sprintf("%.1f", avg)),
            hjust = -0.35, color = "#005987", size = 3.4) +
  scale_x_continuous(expand = expansion(mult = c(0.05, 0.16))) +
  scale_color_manual(values = c(Mean = "#0072B2", Median = "#C44E00")) +
  labs(x = "Illnesses per outbreak", y = NULL, color = NULL, shape = NULL) +
  theme_minimal() +
  theme(legend.position = "top", panel.grid.minor = element_blank())
```

![](analysis2_files/figure-html/fig-other-settings-1.png)

Figure 2: Mean and median outbreak size for the six most frequent labels
in other single settings. The numbers beside the dots are means. Other
is a label in the CDC data.

Other single settings average 34.2 illnesses per outbreak. Caterers are
close to this average (31.2). The means are higher for schools, colleges
and universities (55.2) and for correctional or detention facilities
(96.2).

### Regression and statistical inference

Code

``` r

fit_p <- glm(illnesses ~ group + factor(year) + season + region,
             family = poisson(), data = dat)

dispersion <- sum(residuals(fit_p, type = "pearson")^2) /
  df.residual(fit_p)

fit1 <- glm(illnesses ~ group, family = quasipoisson(), data = dat)

fit_adjusted <- function(d) {
  glm(illnesses ~ group + factor(year) + season + region,
      family = quasipoisson(), data = d)
}

fit2 <- fit_adjusted(dat)

setting_coef <- function(fit) {
  b <- coef(fit)
  b[startsWith(names(b), "group")]
}

ratio_ci <- function(est, se, df) {
  margin <- qt(0.975, df) * se
  sprintf("%.2f to %.2f", exp(est - margin), exp(est + margin))
}

b <- setting_coef(fit2)
se <- summary(fit2)$coefficients[names(b), "Std. Error"]

tab2 <- data.frame(
  Setting = groups[-1],
  Unadjusted = exp(setting_coef(fit1)),
  Adjusted = exp(b),
  CI = ratio_ci(b, se, df.residual(fit2))
)

knitr::kable(tab2, digits = 2, row.names = FALSE,
             col.names = c("Setting", "Unadjusted ratio",
                           "Adjusted ratio", "Adjusted 95% CI"))
```

| Setting              | Unadjusted ratio | Adjusted ratio | Adjusted 95% CI |
|:---------------------|-----------------:|---------------:|:----------------|
| Private residence    |             1.06 |           0.98 | 0.88 to 1.10    |
| Other single setting |             2.82 |           2.78 | 2.62 to 2.95    |
| Multiple settings    |             2.55 |           2.21 | 2.02 to 2.41    |

Table 2: Mean number of illnesses per outbreak relative to restaurants.
Adjusted ratios account for year, season and geographic category.

The Pearson dispersion estimate is 77.3, well above the value of 1
expected under the Poisson model. I use quasi-Poisson standard errors
for the 95% confidence intervals.

After adjustment, the ratio for other single settings changes little,
from 2.82 to 2.78. This estimate applies to the group as a whole. The
ratio for multiple settings decreases from 2.55 to 2.21. For private
residences, the adjusted ratio is close to 1 (0.98, 95% CI, 0.88 to
1.10).

### Sensitivity analysis

I refit the adjusted model after changing one inclusion rule at a time.
First, I include the 42 reports with both known and unknown labels as
multiple settings. In separate analyses, I restrict the sample to the 50
states and DC or exclude outbreaks above the 99th percentile of illness
counts.

Code

``` r

states <- dat |>
  filter(state %in% c(state.name, "District of Columbia"))

cutoff <- quantile(dat$illnesses, 0.99)
large <- dat$illnesses > cutoff
smaller <- dat[!large, ]
large_pct <- 100 * sum(dat$illnesses[large]) / sum(dat$illnesses)

compare_fit <- function(fit) {
  r <- exp(setting_coef(fit))
  data.frame(Outbreaks = nobs(fit), Private = r[[1]],
             Other = r[[2]], Multiple = r[[3]])
}

fit_states <- fit_adjusted(states)
tab3 <- bind_rows(
  "Main analysis" = compare_fit(fit2),
  "Include mixed labels" = compare_fit(fit_adjusted(coded)),
  "50 states and DC" = compare_fit(fit_states),
  "Omit largest 1%" = compare_fit(fit_adjusted(smaller)),
  .id = "Sample"
)

knitr::kable(tab3, digits = 2, row.names = FALSE)
```

| Sample               | Outbreaks | Private | Other | Multiple |
|:---------------------|----------:|--------:|------:|---------:|
| Main analysis        |     22728 |    0.98 |  2.78 |     2.21 |
| Include mixed labels |     22770 |    0.98 |  2.78 |     2.19 |
| 50 states and DC     |     22070 |    0.97 |  2.85 |     2.22 |
| Omit largest 1%      |     22500 |    1.11 |  2.58 |     2.13 |

Table 3: Adjusted mean ratios relative to restaurants under alternative
inclusion rules.

The 228 outbreaks with at least 178 illnesses account for 18.3% of all
reported illnesses in the main analysis. When I exclude them, the ratio
for private residences increases from 0.98 to 1.11. The ratios for other
single settings and multiple settings stay above 2 in all three
analyses.

## Discussion and limitations

Restaurants account for the most reported outbreaks, but outbreaks in
other single settings and multiple settings involve more illnesses on
average. The comparison between private residences and restaurants is
more sensitive to the largest outbreaks.

I do not know how many people ate the food at each event. A large
outbreak could reflect more people sharing a meal, a higher chance of
illness among those exposed, or both. I cannot estimate an individual’s
risk of illness in each setting.

Code

``` r

excluded <- is.na(raw$setting) | raw$unknown
multistate <- raw$state == "Multistate"
missing_pct <- 100 * tapply(excluded, multistate, mean)
```

Before exclusions, 37.1% of multistate reports have a missing or unknown
setting, compared with 7.1% of all other foodborne reports. Excluding
these reports could affect the comparisons. Larger outbreaks may also be
more likely to be detected and reported.

I treat reports as independent and assume a common dispersion parameter.
If reports from the same state are positively correlated, my confidence
intervals may be too narrow. I cannot determine whether the setting
itself caused the differences in outbreak size.

### AI Disclosure

I used OpenAI Codex (GPT-6 Astra) for assistance with some statistical
and coding problems during my analysis.

I had used Poisson regression in Problem Set 6. However, in this
analysis, the Pearson dispersion estimate was 77.3, much higher than 1.
AI suggested using quasi-Poisson regression. I learned how
overdispersion could affect the standard errors and applied this method
to calculate the confidence intervals.

AI also provided R code and helped me explain the results of the
regression and sensitivity analyses. It suggested some Quarto chunk
options to organize the code and control the output.

Finally, I asked AI to review the entire analysis and check the R code.
It pointed out several grammar and spelling mistakes, which I corrected.
It also helped me revise some interpretations that were not precise
enough and improve the consistency of verb tenses. AI also helped me
improve the readability of my R code by making the spacing around
operators, spacing after commas, and indentation more consistent.

## References

Dewey-Mattia, Daniel, Karunya Manikonda, Aron J. Hall, Matthew E. Wise,
and Samuel J. Crowe. 2018. “Surveillance for Foodborne Disease
Outbreaks - United States, 2009-2015.” *Morbidity and Mortality Weekly
Report. Surveillance Summaries (Washington, D.C. : 2002)* (United
States) 67 (10): 1–11. <https://doi.org/10.15585/mmwr.ss6710a1>.
