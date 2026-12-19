# BMI and Systolic Blood Pressure in NHANES

## Abstract

I examine how body mass index (BMI) is associated with measured systolic
blood pressure (SBP) and how differences in blood pressure medication
use may affect this association. I use 6919 records from 4424 adults
aged 20 or older in the 2009–2012 NHANES teaching dataset. After
adjusting for age and sex, I estimate that mean SBP is 1.37 mmHg higher
at a BMI of 30 than at 25 kg/m^2 (95% bootstrap CI, 0.95 to 1.80). This
difference is small and sensitive to assumptions about medication use.

## Introduction

If two adults have the same measured SBP but only one takes blood
pressure medication, their blood pressures without treatment could
differ. Tanamas et al. ([2017](#ref-Tanamas2017)) found that the
estimated association between obesity and SBP depended on how they
accounted for treatment, especially when medication use differed between
groups.

I want to know how much mean SBP differs per 1 kg/m^2 higher BMI among
adults of the same age and sex. Since the teaching dataset does not
record medication use, I also examine how this missing information could
affect my estimate.

## Data and methods

### Data source

I use the `NHANES` dataset from the [NHANES R
package](https://CRAN.R-project.org/package=NHANES) (version 2.1.4). The
National Center for Health Statistics collected the data in the
2009–2010 and 2011–2012 cycles of the National Health and Nutrition
Examination Survey.

The package authors resampled records from `NHANESraw` to reduce the
effects of oversampling certain groups. I check how often each
participant ID appears.

Code

``` r

library(dplyr)
library(ggplot2)
data("NHANES", package = "NHANES")

packageVersion("NHANES")
table(NHANES$SurveyYr)
nr <- table(NHANES$ID)
length(nr)
table(nr)
```

Each cycle contributes 5000 records. The 10000 records represent 6779
participants. Repeated IDs come from resampling, so they do not
represent additional visits.

### Study population and variables

I include adults aged 20 or older. I use BMI (`BMI`, kg/m^2) as the
exposure and average systolic blood pressure (`BPSysAve`, mmHg) as the
outcome. I treat both as continuous variables. NHANES recorded age as 80
for participants aged 80 or older.

Code

``` r

nh_adult <- NHANES |>
  select(ID, SurveyYr, Age, Sex, BMI, BPSysAve) |>
  filter(Age >= 20)

nrow(nh_adult)
colSums(is.na(nh_adult))
table(is.na(nh_adult$BMI), is.na(nh_adult$BPSysAve))

nh_clean <- nh_adult |>
  filter(!is.na(BMI), !is.na(BPSysAve))

nrow(nh_clean)
length(unique(nh_clean$ID))
```

Of the 7235 adult records, 63 are missing BMI and 264 are missing SBP.
Since 11 are missing both, I exclude 316 records. Age and sex are
complete. This leaves 6919 records from 4424 adults.

Code

``` r

op <- par(mfrow = c(1, 2))
boxplot(nh_clean$BMI, ylab = "BMI (kg/m^2)")
boxplot(nh_clean$BPSysAve, ylab = "SBP (mmHg)")
par(op)
```

![](analysis1_files/figure-html/fig-boxplots-1.png)

Figure 1: Distributions of BMI and SBP among adults with both
measurements.

Both boxplots show several high values. I keep these records because I
have no evidence of recording errors.

### Statistical methods

I compare a straight line with a LOESS curve to see how mean SBP varies
with BMI. I first fit a linear model with BMI alone. I then add age and
sex because both may be related to BMI and SBP. I check the residuals of
the second model.

I keep all 6919 records in both models, so adults who appear more often
contribute more to the estimates. To account for repeated IDs, I use a
cluster bootstrap. I treat distinct IDs as independent. In each of 2000
samples, I draw 4424 IDs with replacement and keep all records for each
ID every time I draw it.

## Results

### Descriptive statistics

Code

``` r

x <- nh_clean |> select(Age, BMI, BPSysAve)

tab1 <- data.frame(
  Variable = c("Age (years)", "BMI (kg/m^2)", "SBP (mmHg)"),
  Mean = sapply(x, mean),
  SD = sapply(x, sd),
  Q1 = sapply(x, quantile, probs = 0.25),
  Median = sapply(x, median),
  Q3 = sapply(x, quantile, probs = 0.75)
)

sex_n <- table(nh_clean$Sex)
sex_pct <- round(100 * prop.table(sex_n), 1)

knitr::kable(tab1, digits = 1, row.names = FALSE)
```

| Variable     |  Mean |   SD |    Q1 | Median |    Q3 |
|:-------------|------:|-----:|------:|-------:|------:|
| Age (years)  |  47.2 | 16.9 |  33.0 |   46.0 |  60.0 |
| BMI (kg/m^2) |  28.8 |  6.7 |  24.1 |   27.8 |  32.2 |
| SBP (mmHg)   | 121.0 | 17.1 | 109.0 |  119.0 | 130.0 |

Table 1: Age, BMI and SBP across the 6919 complete records.

Female participants account for 50.6% of the records and male
participants for 49.4%. The median age is 46 years and the median BMI is
27.8 kg/m^2. Mean SBP is 121.0 mmHg (SD = 17.1).

### Association between BMI and systolic blood pressure

Code

``` r

ggplot(nh_clean, aes(x = BMI, y = BPSysAve)) +
  geom_point(alpha = 0.1, size = 1) +
  geom_smooth(method = "lm", formula = y ~ x,
              se = FALSE, color = "#0072B2") +
  geom_smooth(method = "loess", formula = y ~ x,
              se = FALSE, color = "#D55E00", linetype = "dashed") +
  labs(x = "BMI (kg/m^2)", y = "Systolic blood pressure (mmHg)") +
  theme_minimal()
```

![](analysis1_files/figure-html/fig-bmi-sbp-1.png)

Figure 2: BMI and SBP before adjustment. The solid blue line shows the
linear fit and the dashed orange curve shows the LOESS fit.

The LOESS curve rises between BMI values of 20 and 30 kg/m^2 and
flattens above 30. SBP varies widely even among adults with similar BMI.
Only 54 records have a BMI above 50 kg/m^2, so the shape of the curve in
that range is less certain.

### Linear regression analysis

Code

``` r

fit1 <- lm(BPSysAve ~ BMI, data = nh_clean)
fit2 <- lm(BPSysAve ~ BMI + Age + Sex, data = nh_clean)

s1 <- summary(fit1)
s2 <- summary(fit2)

tab2 <- data.frame(
  Model = c("BMI only", "BMI, age and sex"),
  BMI = c(coef(fit1)[["BMI"]], coef(fit2)[["BMI"]]),
  R2 = c(s1$r.squared, s2$r.squared),
  RSE = c(s1$sigma, s2$sigma)
)

knitr::kable(tab2, row.names = FALSE, digits = c(0, 3, 4, 2),
             col.names = c("Model", "BMI slope (mmHg per kg/m^2)",
                           "R²", "Residual SD (mmHg)"))
```

| Model            | BMI slope (mmHg per kg/m^2) |     R² | Residual SD (mmHg) |
|:-----------------|----------------------------:|-------:|-------------------:|
| BMI only         |                       0.324 | 0.0160 |              16.97 |
| BMI, age and sex |                       0.275 | 0.1985 |              15.31 |

Table 2: Comparison of the two linear models for SBP.

After I add age and sex, the BMI coefficient decreases from 0.324 to
0.275 mmHg per kg/m^2. For adults of the same recorded age and sex, the
estimated mean SBP is 1.37 mmHg higher at a BMI of 30 than at 25 kg/m^2.

The percentage of variation in SBP explained by the model increases from
1.6% to 19.9%. The residual standard deviation decreases from 16.97 to
15.31 mmHg.

### Regression diagnostics

Code

``` r

op <- par(mfrow = c(1, 3), mar = c(4, 4, 2, 1))
plot(fit2, which = 1:3, pch = ".", id.n = 0, sub.caption = "")
par(op)
```

![](analysis1_files/figure-html/fig-diagnostics-1.png)

Figure 3: Residual plots for the model adjusted for age and sex.

The residuals show no clear curvature, but their spread increases with
fitted SBP. The upward trend in the Scale-Location plot also suggests
unequal variance. In the Q-Q plot, the largest standardized residuals
are well above the reference line.

### Statistical inference

I refit both models in each bootstrap sample and use the 2.5th and
97.5th percentiles of the BMI coefficients to form 95% confidence
intervals.

Code

``` r

rows_by_id <- split(seq_len(nrow(nh_clean)), nh_clean$ID)
n_id <- length(rows_by_id)

boot_once <- function() {
  ids <- sample.int(n_id, n_id, replace = TRUE)
  rows <- unlist(rows_by_id[ids], use.names = FALSE)
  d <- nh_clean[rows, ]

  m1 <- lm(BPSysAve ~ BMI, data = d)
  m2 <- lm(BPSysAve ~ BMI + Age + Sex, data = d)
  c(coef(m1)[["BMI"]], coef(m2)[["BMI"]])
}

set.seed(260)
boot_bmi <- replicate(2000, boot_once())
ci <- apply(boot_bmi, 1, quantile, probs = c(0.025, 0.975))

tab3 <- data.frame(
  Model = tab2$Model,
  Estimate = tab2$BMI,
  SE = c(s1$coefficients["BMI", 2], s2$coefficients["BMI", 2]),
  BootSE = apply(boot_bmi, 1, sd),
  CI = sprintf("%.3f to %.3f", ci[1, ], ci[2, ])
)

knitr::kable(tab3, digits = 3, row.names = FALSE,
             col.names = c("Model", "Estimate", "Model-based SE",
                           "Bootstrap SE", "95% bootstrap CI"))
```

| Model            | Estimate | Model-based SE | Bootstrap SE | 95% bootstrap CI |
|:-----------------|---------:|---------------:|-------------:|:-----------------|
| BMI only         |    0.324 |          0.031 |        0.045 | 0.238 to 0.414   |
| BMI, age and sex |    0.275 |          0.028 |        0.043 | 0.190 to 0.360   |

Table 3: BMI coefficients and standard errors in mmHg per kg/m^2.

Both bootstrap standard errors are larger than those from
[`lm()`](https://rdrr.io/r/stats/lm.html). For the adjusted BMI
coefficient, the bootstrap SE is 0.043 compared with 0.028 from
[`lm()`](https://rdrr.io/r/stats/lm.html). The 95% bootstrap CI is 0.190
to 0.360 mmHg per kg/m^2.

### Sensitivity analysis

I examine how adding medication use to the model might change the
estimated SBP difference between BMI 30 and 25 kg/m^2. I vary two
hypothetical quantities.

- **Use difference** is the difference in medication use at BMI 30
  versus 25, in percentage points (pp), from a hypothetical linear model
  adjusted for age and sex.
- **SBP gap** is mean measured SBP among users minus that among nonusers
  at the same BMI, age and sex. I assume this gap is constant.

I multiply the use difference as a proportion by the SBP gap and
subtract the product from the estimate and both confidence limits,
holding the assumptions fixed.

Code

``` r

diff5 <- 5 * coef(fit2)[["BMI"]]
ci5 <- 5 * ci[, 2]

use_pp <- c(0, 5, 10, 15, 10)
sbp_gap <- c(0, 10, 10, 10, -10)
shift <- (use_pp / 100) * sbp_gap

tab4 <- data.frame(
  use_pp, sbp_gap,
  difference = diff5 - shift,
  interval = sprintf("%.2f to %.2f", ci5[1] - shift, ci5[2] - shift)
)

knitr::kable(tab4, digits = c(0, 0, 2, 2), row.names = FALSE,
             col.names = c("Use difference (pp)", "SBP gap (mmHg)",
                           "Difference (mmHg)", "Conditional 95% CI"))
```

| Use difference (pp) | SBP gap (mmHg) | Difference (mmHg) | Conditional 95% CI |
|--------------------:|---------------:|------------------:|:-------------------|
|                   0 |              0 |              1.37 | 0.95 to 1.80       |
|                   5 |             10 |              0.87 | 0.45 to 1.30       |
|                  10 |             10 |              0.37 | -0.05 to 0.80      |
|                  15 |             10 |             -0.13 | -0.55 to 0.30      |
|                  10 |            -10 |              2.37 | 1.95 to 2.80       |

Table 4: Estimated mean SBP difference at BMI 30 versus 25 kg/m^2 under
hypothetical medication scenarios.

If medication use were 10 percentage points higher at BMI 30 and the SBP
gap were +10 mmHg, the estimate would fall from 1.37 to 0.37 mmHg
(conditional 95% CI, −0.05 to 0.80). The interval would include zero.
With the same gap, a use difference of about 13.7 percentage points
would bring the point estimate to zero.

## Discussion and limitations

Higher BMI is associated with higher mean SBP after adjustment for age
and sex. The estimated difference of 1.37 mmHg is small compared with
the residual standard deviation of 15.31 mmHg. Adults with similar BMI,
age and sex still differ considerably in SBP.

When I hold the difference in use at 10 percentage points and reverse
the SBP gap from +10 to −10 mmHg, the estimate rises from 0.37 to 2.37
mmHg ([Table 4](#tbl-treatment-sensitivity)). People taking medication
may have had higher SBP before treatment. The gap between users and
nonusers therefore cannot tell us how much medication lowered SBP. I
cannot tell which scenario is more plausible from these data.

The unadjusted LOESS curve flattens at higher BMI values, so a single
slope may miss differences across the BMI range. Excluding incomplete
records could also bias the estimate if the association differed in
those records.

The bootstrap accounts for repeated IDs but does not reproduce the
original NHANES survey design. I limit my conclusions to this teaching
sample. This cross-sectional comparison cannot tell us how an
individual’s SBP would change if their BMI changed.

### AI Disclosure

I used OpenAI Codex (GPT-6 Astra) when I encountered some problems
during my analysis.

When I checked the participant IDs, I found that 6919 records came from
only 4424 participants. AI suggested using a cluster bootstrap and
provided R code for its implementation. I learned how to resample
participant IDs while keeping records from the same participant
together.

Following the professor’s comment on my proposal, I also asked AI how to
assess unmeasured confounding when medication information was
unavailable. AI helped me implement the sensitivity analysis and
interpret the results under different assumptions.

AI suggested adding Quarto chunk options such as `#| label:`,
`#| message: false` and `#| results: hide`.

Finally, I asked AI to review the entire analysis and check the R code.
It pointed out several grammar and spelling mistakes, which I corrected.
It also helped me revise some interpretations that were not precise
enough and improve the consistency of verb tenses. AI also helped me
improve the readability of my R code by making the spacing around
operators, spacing after commas, and indentation more consistent.

## References

Tanamas, Stephanie K., Robert L. Hanson, Robert G. Nelson, and William
C. Knowler. 2017. “Effect of Different Methods of Accounting for
Antihypertensive Treatment When Assessing the Relationship Between
Diabetes or Obesity and Systolic Blood Pressure.” *Journal of Diabetes
and Its Complications* (United States) 31 (4): 693–99.
<https://doi.org/10.1016/j.jdiacomp.2016.12.013>.
