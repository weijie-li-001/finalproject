# finalproject

**BST260 Final Project · Fall 2026 · Weijie Li**

[Project
proposal](https://weijie-li-001.github.io/finalproject/articles/proposal.html)
· [GitHub repository](https://github.com/weijie-li-001/finalproject)

## BMI and systolic blood pressure

I analyzed 6919 records from 4424 adults aged 20 or older in the
2009–2012 NHANES teaching dataset. After adjusting for age and sex, I
estimated that mean systolic blood pressure was 1.37 mmHg higher at a
BMI of 30 than at 25 kg/m^2 (95% bootstrap CI, 0.95 to 1.80 mm Hg).

The teaching dataset did not record blood pressure medication use, so I
examined how the estimate changed under different assumptions about
medication use.

![Scatterplot of systolic blood pressure against BMI in adults aged 20
or
older.](https://weijie-li-001.github.io/finalproject/articles/analysis1_files/figure-html/fig-bmi-sbp-1.png)

Scatterplot of systolic blood pressure against BMI in adults aged 20 or
older.

*Before adjustment for age and sex, the blue line shows the linear fit
and the dashed orange curve shows the LOESS fit.*

[Read the NHANES
analysis](https://weijie-li-001.github.io/finalproject/articles/analysis1.html)
· Related study by [Tanamas et
al. (2017)](https://doi.org/10.1016/j.jdiacomp.2016.12.013)

## Foodborne outbreak size by setting

I analyzed 22728 foodborne outbreaks reported to the CDC from 1998 to
2023. Reports with a single restaurant label accounted for 60.7% of the
outbreaks and 39.7% of the reported illnesses in this sample.

For reports with one setting label, I grouped all settings except
restaurants and private residences together. After adjusting for year,
season and geographic region, I estimated that outbreaks in this group
involved 2.78 times as many illnesses on average as restaurant outbreaks
(95% CI, 2.62 to 2.95).

![Boxplots of the number of illnesses per foodborne outbreak across four
settings.](https://weijie-li-001.github.io/finalproject/articles/analysis2_files/figure-html/fig-outbreak-size-1.png)

Boxplots of the number of illnesses per foodborne outbreak across four
settings.

*The line inside each box marks the median number of illnesses per
outbreak. The horizontal axis uses a log scale.*

[Read the foodborne outbreak
analysis](https://weijie-li-001.github.io/finalproject/articles/analysis2.html)
· Related study by [Dewey-Mattia et
al. (2018)](https://doi.org/10.15585/mmwr.ss6710a1)

## Reproducing the analyses

The source files are in `vignettes/`. To rebuild the website locally,
use R 4.5.0 or later and the Quarto CLI.

1.  Clone the repository and open `finalproject.Rproj` in RStudio.
2.  Install the R packages listed under `Suggests` in `DESCRIPTION`.
3.  Run
    [`pkgdown::build_site()`](https://rdrr.io/pkg/pkgdown/man/build_site.html)
    from the project root to generate the website in `docs/`.
