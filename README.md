# job-security-mobility-expected-search
Quantitative Political Research: How Socioeconomic Factors, Perceived Job Security, and Perceived Job Mobility Impact Job Satisfaction and Expected Job Search (GSS 2018 &amp; 2022, R)

# How Socioeconomic Factors, Perceived Job Security, and Perceived Job Mobility Impact Job Satisfaction and Expected Job Search

**Author:** Sofia Zenzola  
**Context:** Empirical research paper for *Principles of Quantitative Political Research I* (POLS GU4710, Columbia University, Fall 2026)  
**Data:** General Social Survey (GSS), 2018 & 2022 waves ($N = 2,231$ unweighted complete cases)

## Bottom Line Up Front

Retention forecasts that lean solely on engagement or job satisfaction risk a **retention illusion**: employees can report low expected job search because they feel secure in a layoff or see few comparable outside options, not only because their current role fits them. Across 2,231 employed GSS respondents, perceived job security ($\beta = -0.180$) and perceived job mobility ($\beta = +0.171$) carry standardized effects nearly as large as job satisfaction ($\beta = -0.233$) and significantly improve explanatory power over a satisfaction-plus-controls baseline ($F = 65.74$, $p < 0.001$).

## Repository Contents

* `GU4710 - Principles of Quantitative Political Research 2026 Fall Paper 5_final.pdf` — Final rendered paper, tables, correlation matrix, and path diagram
* `paper5.qmd` — Quarto source containing data recoding, OLS models, Chow tests, and path decomposition code
* `README.md` — Project overview and reproduction notes

## Data & Sample

* **Source:** General Social Survey (`gss_all` via the `gssr` R package), restricted to 2018 and 2022 respondents (5,892 total; 2,231 complete cases after listwise deletion: 929 in 2018 and 1,302 in 2022).
* **Variables (coded so higher values equal more of the construct):**
  * Outcome: Expected job search (`trynewjb_3cat`, 0–2)
  * Attitudes: Job satisfaction (`satjob_3cat`), perceived job security (`joblose_3cat`), perceived job mobility (`jobfind_3cat`)
  * Controls: Survey year (`is_2022`), sex (`female`), race (`is_white`), education (`educ`)

## Key Findings

* **Additive baseline (Model 1, $R^2 = 0.149$):** Satisfaction ($-0.257$, $p < 0.001$) and security ($-0.216$, $p < 0.001$) lower expected search; mobility ($+0.169$, $p < 0.001$) raises it. Race shows a direct gap ($-0.226$, $p < 0.001$), while sex is null ($p = 0.999$).
* **Interactions & Chow tests:** Adding all 21 two-way interactions raises $R^2$ to $0.171$ (Model 2, $F = 2.850$ vs. Model 1). Retaining the 7 significant interactions yields $R^2 = 0.165$ (Model 3, $F = 6.257$ vs. Model 1), and the remaining 14 interactions do not jointly improve fit ($F = 1.144$, $p = 0.313$).
* **Wave stability:** None of the survey-year interactions in Model 2 reach significance at $\alpha = 0.05$, though decomposing Model 1 reveals offsetting indirect labor-market paths for 2022 relative to 2018.
* **Path decomposition:** Security's total association with search ($-0.216$) is partly mediated through satisfaction ($-0.050$), whereas mobility's direct effect ($+0.171$) exceeds its raw correlation ($+0.117$) after accounting for satisfaction and security overlap.

## Reproducing the Analysis

```r
# install.packages("gssr", repos = c("[https://kjhealy.r-universe.dev](https://kjhealy.r-universe.dev)", "[https://cloud.r-project.org](https://cloud.r-project.org)"))
# install.packages(c("tidyverse", "descr", "knitr"))
quarto::quarto_render("<your-source-file>.qmd")
