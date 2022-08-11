The hub website is a [rmarkdown website](https://bookdown.org/yihui/rmarkdown/rmarkdown-site.html) hosted at <https://www.github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe-website>.

In rmarkdown websites, each page is a Rmarkdown (`.Rmd`) document and the website navigation bar and global parameters are specified in `_site.yml`.

Once you commit and push a change in a `.Rmd` document or `_site.yml`, the changes will be automatically deployed after a couple of minutes.

The forecast hub framework has an additional unusual complication: reports are generated from `.Rmd` location in the current GitHub repository, within the [`code/reports/` folder](https://github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe/tree/main/code/reports).
Reports are automatically rendered:
- [At 16:00 UTC on Sunday for country reports](https://github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe/blob/main/.github/workflows/reports-country.yml#L4-L5)
- [At 11:45 on Tuesday and Wednesday for model reports](https://github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe/blob/main/.github/workflows/reports-country.yml#L4-L5)
