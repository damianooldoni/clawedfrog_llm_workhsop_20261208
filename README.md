# Clawed frog data analysis

Open `clawedfrog_llm_workhsop_20261208.Rproj` in RStudio to work from the
project directory.

Open `analysis.qmd` in RStudio and render it, or run `quarto render analysis.qmd`
from the project directory. Install [Quarto](https://quarto.org/docs/get-started/)
and the required R packages once with:

```r
install.packages(c("knitr", "rmarkdown", "ggplot2", "lme4", "emmeans", "survival"))
```

The report explains the methods, findings, diagnostics, and unverified study
assumptions. In particular, confirm event coding, censoring, time units, and the
control event before interpreting the results as predation.

Files added to `data/` are not ignored by Git. Check whether your data can be
shared before committing it.
