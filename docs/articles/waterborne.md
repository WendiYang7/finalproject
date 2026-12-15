# Patterns in Reported Waterborne Disease Outbreaks

## Abstract

Waterborne disease outbreaks remain an important public health concern,
and understanding their historical patterns can inform surveillance and
prevention efforts. This study examines CDC outbreak surveillance data
to characterize temporal, geographic, and exposure-related patterns in
reported waterborne disease outbreaks. The analysis identifies 3,106
distinct waterborne records between 1971 and 2023, representing 654,593
documented illnesses. The median reported outbreak size is nine
illnesses, while drinking water and treated recreational water together
account for approximately 75.4% of reported records as individual
exposure categories. The highest annual outbreak count occurs in 2018,
with 163 reported outbreaks. These findings highlight the importance of
considering both outbreak frequency and illness burden when interpreting
surveillance data.

## 1. Introduction

Waterborne diseases contribute to illness, hospitalization, and
healthcare costs in the United States ([Collier et al.
2021](#ref-Collier2021)).

This analysis investigates temporal patterns in reported waterborne
disease outbreaks and compares outbreak frequency and illness burden
across geographic locations and water exposure categories.

## 2. Data Source

The data are obtained from the CDC outbreak surveillance dataset
distributed as `waterborne` in the finalproject R package.

The original data source is available through the [CDC data
portal](https://data.cdc.gov/api/v3/views/5xkq-dg7x/query.json).

The dataset includes multiple transmission modes, including foodborne
and waterborne transmission. This analysis focuses exclusively on
records classified as waterborne outbreaks.

Code

``` r

library(dplyr)
```


    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

Code

``` r

library(ggplot2)

data("waterborne", package = "finalproject")

raw_data <- bind_rows(waterborne)

dim(raw_data)
```

    [1] 66713    23

Code

``` r

table(raw_data$primary_mode, useNA = "ifany")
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

## 3. Data Preparation

The original dataset is stored as a list of records. These records are
combined into a data frame for analysis.

Records are restricted to waterborne transmission, duplicate records are
removed, and relevant numerical variables are converted to numeric
formats.

Code

``` r

water <- raw_data |>
  filter(primary_mode == "Water") |>
  distinct() |>
  mutate(
    year = as.integer(year),
    illnesses = as.numeric(illnesses),
    deaths = as.numeric(deaths),
    water_exposure = ifelse(
      is.na(water_exposure) | water_exposure == "",
      "Unknown", water_exposure
    )
  )

data.frame(
  Stage = c("Original records", "Waterborne records"),
  Records = c(nrow(raw_data), nrow(water))
)
```

                   Stage Records
    1   Original records   66713
    2 Waterborne records    3106

### Duplicate Records and Missing Values

Code

``` r

sum(duplicated(water[[":id"]]))
```

    [1] 0

Code

``` r

colSums(is.na(water[, c(
  "year", "illnesses", "deaths", "etiology"
)]))
```

         year illnesses    deaths  etiology
            0         0       303        76 

No duplicated record IDs remain after cleaning. Missing illness counts
are retained as missing values rather than interpreted as zero.

Exposure categories containing multiple exposure types are retained as
separate combined categories.

## 4. Descriptive Statistics

Code

``` r

descriptive <- water |>
  summarise(
    outbreaks = n(),
    first_year = min(year, na.rm = TRUE),
    last_year = max(year, na.rm = TRUE),
    reported_illnesses = sum(illnesses, na.rm = TRUE),
    missing_illness_counts = sum(is.na(illnesses)),
    median_outbreak_size = median(illnesses, na.rm = TRUE),
    iqr_outbreak_size = IQR(illnesses, na.rm = TRUE),
    largest_outbreak = max(illnesses, na.rm = TRUE)
  )

knitr::kable(descriptive)
```

| outbreaks | first_year | last_year | reported_illnesses | missing_illness_counts | median_outbreak_size | iqr_outbreak_size | largest_outbreak |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 3106 | 1971 | 2023 | 654593 | 0 | 9 | 28 | 403000 |

The cleaned dataset contains 3,106 waterborne records spanning 1971 to
2023, with a total of 654,593 documented illnesses. The median outbreak
size is nine illnesses among records with available illness counts.

## 5. Annual Outbreak Trends

Code

``` r

annual <- water |>
  filter(!is.na(year)) |>
  group_by(year) |>
  summarise(
    outbreaks = n(),
    illnesses = if (all(is.na(illnesses))) {
      NA_real_
    } else {
      sum(illnesses, na.rm = TRUE)
    },
    missing_counts = sum(is.na(illnesses)),
    .groups = "drop"
  )

ggplot(annual, aes(x = year, y = outbreaks)) +
  geom_line(color = "steelblue") +
  geom_point(size = 1) +
  labs(
    title = "Reported Waterborne Outbreaks by Year",
    x = "Year",
    y = "Number of reported outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-5-1.png)

Code

``` r

ggplot(annual, aes(x = year, y = illnesses)) +
  geom_line(color = "darkorange") +
  geom_point(size = 1) +
  labs(
    title = "Reported Waterborne Illnesses by Year",
    x = "Year",
    y = "Reported illnesses"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-6-1.png)

### Years with the Most Reported Outbreaks

Code

``` r

annual |>
  arrange(desc(outbreaks)) |>
  head(5) |>
  knitr::kable()
```

| year | outbreaks | illnesses | missing_counts |
|-----:|----------:|----------:|---------------:|
| 2018 |       163 |      2221 |              0 |
| 2016 |       147 |      3243 |              0 |
| 2023 |       130 |       863 |              0 |
| 2017 |       125 |       901 |              0 |
| 2007 |       114 |     13577 |              0 |

### Years with the Highest Illness Burden

Code

``` r

annual |>
  arrange(desc(illnesses)) |>
  head(5) |>
  knitr::kable()
```

| year | outbreaks | illnesses | missing_counts |
|-----:|----------:|----------:|---------------:|
| 1993 |        32 |    404844 |              0 |
| 1987 |        32 |     22904 |              0 |
| 1983 |        69 |     22028 |              0 |
| 1980 |        68 |     20722 |              0 |
| 1991 |        44 |     14184 |              0 |

The highest annual number of reported outbreaks occurs in 2018, with 163
records, followed by 2016 with 147 records.

Outbreak frequency and illness burden measure different aspects of
reported disease activity. A year with fewer outbreaks may still have
many illnesses if individual outbreaks are particularly large.

Differences across years may also reflect changes in surveillance and
reporting practices.

## 6. Water Exposure Categories

Code

``` r

exposure <- water |>
  group_by(water_exposure) |>
  summarise(
    outbreaks = n(),
    illnesses = if (all(is.na(illnesses))) {
      NA_real_
    } else {
      sum(illnesses, na.rm = TRUE)
    },
    missing_counts = sum(is.na(illnesses)),
    .groups = "drop"
  ) |>
  arrange(desc(outbreaks))

knitr::kable(exposure)
```

| water_exposure | outbreaks | illnesses | missing_counts |
|:---|---:|---:|---:|
| Drinking water | 1256 | 586820 | 0 |
| Recreational water – treated | 1085 | 48286 | 0 |
| Recreational water – untreated | 361 | 14768 | 0 |
| Undetermined water | 192 | 1531 | 0 |
| Other/Environmental water | 180 | 3064 | 0 |
| Drinking water;Recreational water – treated | 14 | 33 | 0 |
| Drinking water;Other/Environmental water | 11 | 27 | 0 |
| Drinking water;Undetermined water | 5 | 30 | 0 |
| Other/Environmental water;Recreational water – treated | 1 | 15 | 0 |
| Recreational water – treated;Recreational water – untreated | 1 | 19 | 0 |

### Outbreak Frequency by Exposure

Code

``` r

ggplot(exposure,
       aes(x = reorder(water_exposure, outbreaks),
           y = outbreaks)) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  labs(
    title = "Outbreak Frequency by Water Exposure",
    x = "Water exposure",
    y = "Reported outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-10-1.png)

### Illness Burden by Exposure

Code

``` r

ggplot(exposure,
       aes(x = reorder(water_exposure, illnesses),
           y = illnesses)) +
  geom_col(fill = "darkorange") +
  coord_flip() +
  labs(
    title = "Illness Burden by Water Exposure",
    x = "Water exposure",
    y = "Reported illnesses"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-11-1.png)

Drinking water is the most frequent individual exposure category,
accounting for 1,256 records, or approximately 40.4% of all waterborne
records.

Treated recreational water is the second most frequent category,
accounting for 1,085 records, or approximately 34.9%.

These two individual exposure categories together account for
approximately 75.4% of reported waterborne records. However, these
proportions do not measure the relative risk associated with different
water exposures because exposure denominators are unavailable.

## 7. Geographic Distribution

Code

``` r

state_summary <- water |>
  filter(!is.na(state), state != "") |>
  count(state, sort = TRUE) |>
  slice_head(n = 10)

knitr::kable(state_summary)
```

| state        |   n |
|:-------------|----:|
| Florida      | 287 |
| New York     | 216 |
| Pennsylvania | 216 |
| Minnesota    | 204 |
| Ohio         | 192 |
| Wisconsin    | 145 |
| Illinois     | 136 |
| Colorado     | 124 |
| California   |  88 |
| Michigan     |  88 |

Code

``` r

ggplot(state_summary,
       aes(x = reorder(state, n), y = n)) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  labs(
    title = "Ten Locations with the Most Reported Outbreaks",
    x = "Reporting location",
    y = "Reported outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-13-1.png)

Geographic differences may reflect population size, environmental
conditions, water infrastructure, and surveillance practices.

These counts describe reported outbreaks rather than population-adjusted
incidence rates.

## 8. Distribution of Outbreak Size

Code

``` r

water |>
  filter(!is.na(illnesses), illnesses > 0) |>
  ggplot(aes(x = illnesses)) +
  geom_histogram(
    bins = 30,
    fill = "steelblue",
    color = "white"
  ) +
  scale_x_log10() +
  labs(
    title = "Distribution of Outbreak Size",
    x = "Reported illnesses (log scale)",
    y = "Number of outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_files/figure-html/unnamed-chunk-14-1.png)

A logarithmic scale is used to display differences in outbreak size
across a wide range of positive illness counts.

Although the median outbreak size is nine illnesses, the total
documented illness burden exceeds 650,000 cases. This suggests that
particularly large outbreaks contribute substantially to the overall
illness burden.

## 9. Key Findings

Code

``` r

key_findings <- data.frame(
  Measure = c(
    "Total waterborne records",
    "First reporting year",
    "Last reporting year",
    "Total documented illnesses",
    "Median outbreak size",
    "Year with most reported outbreaks",
    "Highest annual outbreak count"
  ),
  Result = c(
    nrow(water),
    min(water$year, na.rm = TRUE),
    max(water$year, na.rm = TRUE),
    sum(water$illnesses, na.rm = TRUE),
    median(water$illnesses, na.rm = TRUE),
    annual$year[which.max(annual$outbreaks)],
    max(annual$outbreaks)
  )
)

knitr::kable(key_findings)
```

| Measure                           | Result |
|:----------------------------------|-------:|
| Total waterborne records          |   3106 |
| First reporting year              |   1971 |
| Last reporting year               |   2023 |
| Total documented illnesses        | 654593 |
| Median outbreak size              |      9 |
| Year with most reported outbreaks |   2018 |
| Highest annual outbreak count     |    163 |

The primary findings are:

- The dataset contains 3,106 distinct waterborne records from 1971 to
  2023.
- A total of 654,593 illnesses are documented.
- The median reported outbreak size is nine illnesses.
- Drinking water and treated recreational water are the two most
  frequently reported individual exposure categories.
- The highest annual outbreak count occurs in 2018, with 163 reported
  outbreaks.

## 10. Limitations

Surveillance data capture reported outbreaks and may underestimate the
true disease burden because not all outbreaks are detected or reported.

Changes in reporting practices, surveillance coverage, and diagnostic
methods may influence observed temporal patterns. The completeness of
the final reporting year has not been independently verified.

Missing illness counts may lead to underestimation of the total illness
burden. Large outbreaks may also disproportionately influence annual and
category-specific illness totals.

Geographic comparisons are based on reported counts rather than
population-adjusted rates. Exposure-specific denominators are also
unavailable.

Therefore, these results cannot establish differences in individual risk
across geographic locations or water exposure categories.

## 11. Conclusion

This analysis describes temporal, geographic, and exposure-related
patterns in reported waterborne disease outbreaks between 1971 and 2023.

Drinking water and treated recreational water account for the majority
of reported records as individual exposure categories.

The difference between the median outbreak size and total illness burden
highlights the importance of considering both outbreak frequency and
outbreak magnitude when evaluating surveillance data.

Future analyses could incorporate population and exposure denominators,
investigate changes in reporting completeness, and examine differences
in illness burden across specific etiologies.

## AI Assistance

OpenAI ChatGPT was used to assist with developing R code,
troubleshooting, structuring the analysis, and drafting interpretations.
Numerical results were obtained by executing the analysis code on the
original dataset distributed through the course package.

## References

Collier, Sarah A., Li Deng, Elizabeth A. Adam, et al. 2021. “Estimate of
Burden and Direct Healthcare Cost of Infectious Waterborne Disease in
the United States.” *Emerging Infectious Diseases* 27 (1): 140–49.
<https://doi.org/10.3201/eid2701.190676>.
