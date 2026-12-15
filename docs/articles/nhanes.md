# Association Between BMI and Systolic Blood Pressure

## Abstract

We used NHANES data to examine how BMI relates to systolic blood
pressure. A 5-unit higher BMI was associated with 1.62 mmHg higher
systolic blood pressure before adjustment and 1.37 mmHg higher systolic
blood pressure after adjusting for age and sex.

## 1. Introduction

Body mass index (BMI) is a commonly used measure of body weight relative
to height. Previous research has examined the relationship between
obesity and hypertension ([Ostchega et al. 2012](#ref-Ostchega2012)).

This analysis investigates the association between BMI and systolic
blood pressure among adults aged 20 years and older and examines whether
this association changes after adjusting for age and sex.

## 2. Data Source

The NHANES dataset is obtained from the NHANES R package, which provides
an educational adaptation of the 2009–2010 and 2011–2012 National Health
and Nutrition Examination Survey cycles.

The primary variables are BMI, average systolic blood pressure
(BPSysAve), age, and sex.

Code

``` r

library(NHANES)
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

data("NHANES", package = "NHANES")
packageVersion("NHANES")
```

    [1] '2.1.4'

## 3. Data Preparation

The analysis is restricted to adults aged 20 years and older.
Observations with missing values in the selected variables are excluded.

Code

``` r

adults <- NHANES |>
  filter(Age >= 20) |>
  select(ID, Age, Sex, BMI, BPSysAve)

colSums(is.na(adults))
```

          ID      Age      Sex      BMI BPSysAve
           0        0        0       63      264 

Code

``` r

analysis_data <- adults |>
  filter(complete.cases(Age, Sex, BMI, BPSysAve))

data.frame(
  Stage = c("Original dataset",
            "Adults aged 20 and older",
            "Complete cases"),
  Observations = c(nrow(NHANES),
                   nrow(adults),
                   nrow(analysis_data))
)
```

                         Stage Observations
    1         Original dataset        10000
    2 Adults aged 20 and older         7235
    3           Complete cases         6919

## 4. Descriptive Statistics

Code

``` r

analysis_data |>
  summarise(
    n = n(),
    mean_age = mean(Age),
    sd_age = sd(Age),
    median_age = median(Age),
    iqr_age = IQR(Age),
    mean_BMI = mean(BMI),
    sd_BMI = sd(BMI),
    median_BMI = median(BMI),
    iqr_BMI = IQR(BMI),
    mean_SBP = mean(BPSysAve),
    sd_SBP = sd(BPSysAve),
    median_SBP = median(BPSysAve),
    iqr_SBP = IQR(BPSysAve)
  )
```

         n mean_age   sd_age median_age iqr_age mean_BMI sd_BMI median_BMI iqr_BMI
    1 6919 47.15653 16.89993         46      27 28.78302 6.6713      27.79    8.11
      mean_SBP   sd_SBP median_SBP iqr_SBP
    1 120.9773 17.10299        119      21

Code

``` r

analysis_data |>
  count(Sex) |>
  mutate(percentage = 100 * n / sum(n))
```

         Sex    n percentage
    1 female 3499   50.57089
    2   male 3420   49.42911

## 5. Exploratory Data Analysis

### Distribution of BMI

Code

``` r

ggplot(analysis_data, aes(x = BMI)) +
  geom_histogram(binwidth = 2,
                 fill = "steelblue",
                 color = "white") +
  labs(title = "Distribution of BMI",
       x = "BMI (kg/m²)",
       y = "Count") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-5-1.png)

### Distribution of Systolic Blood Pressure

Code

``` r

ggplot(analysis_data, aes(x = BPSysAve)) +
  geom_histogram(binwidth = 5,
                 fill = "steelblue",
                 color = "white") +
  labs(title = "Distribution of Systolic Blood Pressure",
       x = "Systolic blood pressure (mmHg)",
       y = "Count") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-6-1.png)

### Blood Pressure by Sex

Code

``` r

ggplot(analysis_data, aes(x = Sex, y = BPSysAve)) +
  geom_boxplot(fill = "lightblue") +
  labs(title = "Systolic Blood Pressure by Sex",
       x = "Sex",
       y = "Systolic blood pressure (mmHg)") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-7-1.png)

### Relationship Between BMI and Blood Pressure

Code

``` r

ggplot(analysis_data, aes(x = BMI, y = BPSysAve)) +
  geom_point(alpha = 0.15) +
  geom_smooth(method = "loess",
              formula = y ~ x,
              color = "steelblue") +
  labs(title = "BMI and Systolic Blood Pressure",
       x = "BMI (kg/m²)",
       y = "Systolic blood pressure (mmHg)") +
  theme_minimal()
```

![](nhanes_files/figure-html/unnamed-chunk-8-1.png)

## 6. Regression Analysis

Two linear regression models are fitted. BMI is divided by five so that
the coefficient represents the estimated difference in systolic blood
pressure associated with a five-unit increase in BMI.

### Unadjusted Model

Code

``` r

analysis_data <- analysis_data |>
  mutate(BMI5 = BMI / 5)

model1 <- lm(BPSysAve ~ BMI5,
             data = analysis_data)

summary(model1)
```


    Call:
    lm(formula = BPSysAve ~ BMI5, data = analysis_data)

    Residuals:
        Min      1Q  Median      3Q     Max
    -44.766 -11.567  -2.263   8.272 103.985

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)
    (Intercept) 111.6376     0.9034  123.57   <2e-16 ***
    BMI5          1.6224     0.1529   10.61   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 16.97 on 6917 degrees of freedom
    Multiple R-squared:  0.01602,   Adjusted R-squared:  0.01588
    F-statistic: 112.6 on 1 and 6917 DF,  p-value: < 2.2e-16

### Adjusted Model

Code

``` r

model2 <- lm(BPSysAve ~ BMI5 + Age + Sex,
             data = analysis_data)

summary(model2)
```


    Call:
    lm(formula = BPSysAve ~ BMI5 + Age + Sex, data = analysis_data)

    Residuals:
        Min      1Q  Median      3Q     Max
    -56.211  -9.394  -1.070   7.966 103.053

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)
    (Intercept) 91.14986    0.96617  94.341   <2e-16 ***
    BMI5         1.37342    0.13814   9.942   <2e-16 ***
    Age          0.41842    0.01092  38.326   <2e-16 ***
    Sexmale      4.43039    0.36865  12.018   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 15.31 on 6915 degrees of freedom
    Multiple R-squared:  0.1985,    Adjusted R-squared:  0.1982
    F-statistic: 570.9 on 3 and 6915 DF,  p-value: < 2.2e-16

### Comparison of Models

Code

``` r

ci1 <- confint(model1)["BMI5", ]
ci2 <- confint(model2)["BMI5", ]

results <- data.frame(
  Model = c("Unadjusted", "Adjusted"),
  Estimate = c(coef(model1)["BMI5"],
               coef(model2)["BMI5"]),
  Lower_CI = c(ci1[1], ci2[1]),
  Upper_CI = c(ci1[2], ci2[2])
)

knitr::kable(results, digits = 3)
```

| Model      | Estimate | Lower_CI | Upper_CI |
|:-----------|---------:|---------:|---------:|
| Unadjusted |    1.622 |    1.323 |    1.922 |
| Adjusted   |    1.373 |    1.103 |    1.644 |

The unadjusted model estimates a difference of 1.62 mmHg in systolic
blood pressure per five-unit increase in BMI.

After adjusting for age and sex, the estimated difference is 1.37 mmHg.

Comparing these estimates helps assess how adjustment for demographic
characteristics changes the observed association.

## 7. Model Diagnostics

Code

``` r

par(mfrow = c(2, 2))
plot(model2)
```

![](nhanes_files/figure-html/unnamed-chunk-12-1.png)

Code

``` r

par(mfrow = c(1, 1))
```

Residual plots are used to assess linearity, constant variance, residual
normality, and potentially influential observations.

## 8. Limitations

This analysis uses cross-sectional data and cannot establish a causal
relationship between BMI and blood pressure. Other factors, including
medication use, diet, and physical activity, may influence the observed
association.

The educational NHANES dataset contains resampled observations,
including repeated participant IDs. Consequently, conventional
regression confidence intervals should be interpreted cautiously because
observations may not be independent.

Complete-case analysis may also introduce selection bias. Survey weights
and the original complex sampling design are not incorporated, so the
results should not be interpreted as nationally representative
estimates.

## 9. Conclusion

This analysis compares the relationship between BMI and systolic blood
pressure before and after adjustment for age and sex. The findings
illustrate how regression models can be used to investigate associations
in public health data while accounting for potential confounding.

## References

Ostchega, Yechiam, Jeffery P. Hughes, Ana Terry, Tala H. I. Fakhouri,
and Ivey Miller. 2012. “Abdominal Obesity, Body Mass Index, and
Hypertension in US Adults: NHANES 2007–2010.” *American Journal of
Hypertension* 25 (12): 1271–78. <https://doi.org/10.1038/ajh.2012.120>.
