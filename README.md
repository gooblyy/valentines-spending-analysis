# Valentine's Day Spending in the US (2010–2022)

How do age, gender and economic conditions shape what Americans buy for Valentine's Day, and how much they spend?

An exploratory data visualisation project in R, using National Retail Federation survey data published through [TidyTuesday](https://github.com/rfordatascience/tidytuesday/blob/master/data/2024/2024-02-13/readme.md).

**[View the full interactive report →](https://gooblyy.github.io/valentines-spending-analysis/)**


---

## Key findings

**Jewelry and evenings out dominate spending.** Across 2010–2022, people spent an average of $32.55 on Jewelry and $27.47 on Evenings Out, roughly double the next category (Clothing, $14.94).

![Average spending by gift type](plot_1_animated.gif)

**The pandemic reshaped spending, but 2020 was not a pandemic year.** Spending hit a record in February 2020, before US lockdowns began. In 2021, Jewelry fell by $10.94 and Evenings Out by $9.39, while Gift Cards were the only category to grow.

![Average spending on gift types over time](plot3_temp.gif)

**Gift buying declines with age, except for greeting cards.** The share of people who spend money celebrating falls from 51% of 18–24 year olds to 13% of those aged 65+. Greeting Cards are the only gift type that becomes *more* popular with age, overtaking Candy as the most common gift among those aged 65+.

**Gender differences come down to flowers and jewelry.** Men are far more likely to buy Flowers (56% vs 19%) and Jewelry (30% vs 14%). Women are more likely to buy every other gift type except Evenings Out.

## Approach

- Reshaped three wide survey tables into tidy format (`pivot_longer`), keeping them separate because they describe different survey breakdowns (year, age group, gender)
- Summary statistics by gift type, age group and gender
- Static, interactive (`plotly`) and animated (`gganimate`) visualisations
- Interpreted the trends and drew implications for retailers

## Limitations

- Dollar figures are nominal and not adjusted for inflation, so part of the 2010–2022 growth reflects rising prices.
- Age and gender data are single-snapshot percentages of respondents buying each gift, not spending amounts, and cannot be broken down by year.
- The data is aggregated survey results, so it supports descriptive comparisons, not individual-level or causal analysis.

## Dependencies

Open `index.Rmd` in RStudio and knit it. The data (three small CSVs from TidyTuesday) is included in `data/`.

Required packages:

```r
install.packages(c("tidyverse", "lubridate", "readxl", "knitr", "plotly", "ggrepel",
                   "ggtext", "kableExtra", "gganimate", "ggridges", "DT", "gifski"))
```

**Tools:** R, tidyverse, ggplot2, plotly, gganimate, R Markdown
