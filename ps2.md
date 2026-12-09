problem set-2
================
Romero Moura

``` r
knitr::opts_chunk$set(echo = FALSE)
```

    ## Warning: package 'boot' was built under R version 4.3.3

    ## 
    ## Attaching package: 'dplyr'

    ## The following objects are masked from 'package:stats':
    ## 
    ##     filter, lag

    ## The following objects are masked from 'package:base':
    ## 
    ##     intersect, setdiff, setequal, union

    ## Warning: package 'ggplot2' was built under R version 4.3.3

1)  Lets generate the data!

<!-- -->

    ## 
    ## Call:
    ## lm(formula = y ~ x + z, data = dgp)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -3.2047 -0.6397  0.0394  0.6638  2.8702 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  0.99453    0.03103   32.05   <2e-16 ***
    ## x            2.00162    0.03104   64.49   <2e-16 ***
    ## z            2.98561    0.05332   55.99   <2e-16 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.9778 on 997 degrees of freedom
    ## Multiple R-squared:  0.9754, Adjusted R-squared:  0.9754 
    ## F-statistic: 1.98e+04 on 2 and 997 DF,  p-value: < 2.2e-16

    ## Warning: 'xfun::attr()' is deprecated.
    ## Use 'xfun::attr2()' instead.
    ## See help("Deprecated")

    ## Warning: 'xfun::attr()' is deprecated.
    ## Use 'xfun::attr2()' instead.
    ## See help("Deprecated")

|             | Estimate | Std. Error | t value | Pr(\>\|t\|) |
|:------------|---------:|-----------:|--------:|------------:|
| (Intercept) |    0.995 |      0.031 |  32.054 |           0 |
| x           |    2.002 |      0.031 |  64.488 |           0 |
| z           |    2.986 |      0.053 |  55.994 |           0 |

Regression results for the true DGP

1a) Check for CLM adherence by replicating previous steps. As evidenced
by the histogram below, coefficient for X (treatment variable), is
normally distributed around a mean of 2, which I specified as the Beta
when constructing y.
![](ps2_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

1B) Bootstrapped SE = 0.03195352

    ## [1] 0.03195352

1C) After replicating previous steps with a model that omits a
confounder, the sampling distribution of the coefficient is still
normal, but is now biased. This implies that statistical tests that rely
on a coefficient’s sampling distribution being normal can give us normal
looking estimates that are majorly biased or untrue in some way.
![](ps2_files/figure-gfm/unnamed-chunk-5-1.png)<!-- --> 2A) I theorize
that those who adhere to sub-state nationalism, where a particular
regional identity justifies a desire for sovereignty from the central
state, are, ceteris paribus, less likely to trust government
institutions and believe that they will respond to any of their problems
and concerns. This will hold regardless of economic conditions or
government attempts to accommodate the group. I’m investigating this
question using the case of Quebec sovereigntists in Canada. The data is
from the 2025 Canadian Election survey.

I grouped those who believed that Quebec should be separate from Canada
as sovereigntists and those who did not believe that as
non-sovereigntists. I removed those who responded that they did not know
or care, as well as any missing values, since I solely wanted to conduct
a difference-of-means test between these two groups. As a dependent
variable, I used a measure of external efficacy, where respondents were
asked whether any of their actions could result in a favorable change in
government policy. This was on a Likert scale, and any non-response was
removed. I used a t-test because the data comes from a sample of
Canadian citizens, and as a result, I do not know the population
standard error. In addition, I estimated the t-test with a confidence
level of 0.90 because my hypothesis is directional.

Statistically, the results support my hypothesis. As evidenced by the
very small p-value and a confidence interval that does not cross zero,
institutional trust is much lower among those whom I have identified as
Quebec sovereigntists. Substantively, this does support my theory,
although the difference between the two groups is much smaller than I
initially anticipated.

    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  ext_eff by que_sov
    ## t = 6.0172, df = 3533.8, p-value = 9.779e-10
    ## alternative hypothesis: true difference in means between group 0 and group 1 is greater than 0
    ## 90 percent confidence interval:
    ##  0.1390275       Inf
    ## sample estimates:
    ## mean in group 0 mean in group 1 
    ##        2.219903        2.043243

2B) Coefficients from the linear model show that those who identify as
quebec sovereigntists are likely to report lower trust in government
than those who do not believe the Quebec should be a separate country
from Canada. This holds while controlling for potential confounders of
rurality, age, education, and gender. The estimate means that
identifying as a Quebec separatist is associated with decrease a in
trust in government by 0.21351 percentage points. The standard error,
which for our main IV is 0.03610, is the variance of the sample
statistic. This means that we would expect our coefficient to vary by
that many units in other samples. The estimated t-value, which is
-5.914, tells us that our sample estimate is that many units of the
standard deviation below 0. The p-value tells us that the probability
that we would have gotten a result at least this extreme if our null
hypothesis is true would be very low.

    ## 
    ## Call:
    ## lm(formula = ext_eff ~ que_sov + rural + age + education + female, 
    ##     data = can.surv)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -1.4046 -0.9710 -0.1487  0.7530  2.0947 
    ## 
    ## Coefficients:
    ##             Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)  2.51611    0.08904  28.257  < 2e-16 ***
    ## que_sov     -0.21351    0.03610  -5.914 3.74e-09 ***
    ## rural       -0.03117    0.02347  -1.328 0.184288    
    ## age         -0.01771    0.01697  -1.044 0.296801    
    ## education   -0.06266    0.01887  -3.321 0.000907 ***
    ## female      -0.03245    0.03489  -0.930 0.352462    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 0.9302 on 2878 degrees of freedom
    ##   (17296 observations deleted due to missingness)
    ## Multiple R-squared:  0.01659,    Adjusted R-squared:  0.01488 
    ## F-statistic: 9.711 on 5 and 2878 DF,  p-value: 3.272e-09

2C) After conducting the permutation test, the p-value still indicates
that my result is statistically significant. The significance of Quebec
seperatist identity on decreasing trust holds. While the p-value is
still very small, it is bigger than those for my linear model and
difference-in-means test. The latter of these, which does not allow me
to control for any potential confounders, is the smallest p-value.
![](ps2_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->
