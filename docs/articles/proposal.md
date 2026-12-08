# BST260 Final Project Proposal

To: BST260 Teaching Team, Fall 2026

I will write two vignettes addressing analysis tasks, using the NHANES
and the CDC waterborne dataset.

## Analysis 1

### Research question

I want to examine the association between BMI and systolic blood
pressure among adults by using the NHANES dataset.

### Motivation

Previous research using NHANES and another population dataset showed
that estimates of the obesity–systolic blood pressure association
depended on how antihypertensive treatment was handled ([Tanamas et al.
2017](#ref-Tanamas2017)). This motivates examining the BMI–blood
pressure association while considering the limitations of unavailable
treatment information.

### Unit of analysis and population

The unit of analysis is individual. The study population is adult
age\>=20 in the NHANES dataset.

### Exposure variable(s)

The exposure here is BMI in kg/m^2, a continuous numeric variable. I
will exclude the missing value from my analysis.

### Outcome variable

The outcome is average systolic blood pressure in mm hg, also a
continous variable. In NHANES, it marked as BPSysAve.

### Confounders

I will adjust for age and sex, but these variables may not account for
all important differences between participants. Antihypertensive
treatment is also important because it affects measured blood pressure.

Previous research showed that the way treatment is handled can change
the estimated association between obesity and systolic blood pressure
([Tanamas et al. 2017](#ref-Tanamas2017)). But treatment information is
not listed in the NHANES teaching dataset.

I will conduct a sensitivity analysis to assess how unmeasured factors
may affect the estimated BMI–blood pressure association. I will also
explore the rbounds package suggested. Based on the preliminary
analysis, I will choose a sensitivity method suitable for my regression
model with continuous BMI. This analysis will assess the robustness of
the findings, but it will not eliminate bias or establish causality.

## Analysis 2

### Research question

I want to examine the association between outbreak setting and the
number of illnesses per outbreak by using the CDC waterborne dataset.

### Motivation

CDC surveillance data showed differences in the average number of
illnesses per outbreak across food preparation settings ([Dewey-Mattia
et al. 2018](#ref-Dewey-Mattia2018)). This motivates comparing outbreak
size across settings among the foodborne outbreak records in my dataset.

### Unit of analysis and population

Unit of analysis is one reported outbreak Population is reported
foodborne outbreaks in the CDC waterborne dataset.

### Exposure variable(s)

Eposure variable is outbreak setting. I will code it as a categorical
variable with four levels: restaurant, private residence, other setting
and multiple settings. I will exclude the missing value.

### Outcome variable

The outcome will be the reported number of illnesses per outbreak, as a
quantitative count outcome.

### Confounders

Potential confounders i will include are year, season, and geographic
region based on my subject-matter reasoning.

## AI disclosure

I used ChatGPT 6.2 sol to help refine the research questions, review the
wording of this proposal, and provide guidance on reference conversion
and citation formatting.

Prompts used:

- Help me refine my research questions for the NHANES and foodborne
  outbreak analyses.
- Guide me through converting downloaded NBIB references to BibTeX and
  citing them in Quarto.
- Review the revised proposal for clarity.

## References

Dewey-Mattia, Daniel, Karunya Manikonda, Aron J. Hall, Matthew E. Wise,
and Samuel J. Crowe. 2018. “Surveillance for Foodborne Disease
Outbreaks - United States, 2009-2015.” *Morbidity and Mortality Weekly
Report. Surveillance Summaries (Washington, D.C. : 2002)* (United
States) 67 (10): 1–11. <https://doi.org/10.15585/mmwr.ss6710a1>.

Tanamas, Stephanie K., Robert L. Hanson, Robert G. Nelson, and William
C. Knowler. 2017. “Effect of Different Methods of Accounting for
Antihypertensive Treatment When Assessing the Relationship Between
Diabetes or Obesity and Systolic Blood Pressure.” *Journal of Diabetes
and Its Complications* (United States) 31 (4): 693–99.
<https://doi.org/10.1016/j.jdiacomp.2016.12.013>.
