# Lecture 10 — The Bootstrap and Permutation Tests

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20
>
> Computational and Inferential Thinking: The Foundations of Data Science, Adhikari, DeNero, and Wagner, Ch 12, 13; Probability for Computer Scientists, Piech, Part 4

> **Learning Objectives:**
> 1. Explain the idea of the bootstrap through the empirical distribution and the plug-in principle, and create bootstrap samples in R
> 2. Find the standard error and percentile confidence interval of a statistic by the bootstrap, and compare them with values from formulas
> 3. Explain the cases where the bootstrap works poorly, such as small samples and extreme statistics like the maximum, and why
> 4. Explain the null hypothesis and procedure of a permutation test, and find an exact p-value for small data by listing every possible permutation
> 5. Apply permutation tests to a comparison of two proportions (an A/B test) and to paired data, and compare the results with the chi-squared test and the t-test
> 6. Explain how the bootstrap and permutation tests differ in the question they answer and in how they resample

---

## Table of Contents

- [1. The Idea of Resampling](#1-the-idea-of-resampling)
  - [1.1 When the Sampling Distribution Is Unknown](#11-when-the-sampling-distribution-is-unknown)
  - [1.2 The Empirical Distribution and the Plug-In Principle](#12-the-empirical-distribution-and-the-plug-in-principle)
- [2. The Bootstrap](#2-the-bootstrap)
  - [2.1 Bootstrap Samples](#21-bootstrap-samples)
  - [2.2 Estimating a Standard Error](#22-estimating-a-standard-error)
  - [2.3 Percentile Confidence Intervals](#23-percentile-confidence-intervals)
  - [2.4 Bootstrapping the Median](#24-bootstrapping-the-median)
  - [2.5 A Difference in Two Group Means](#25-a-difference-in-two-group-means)
  - [2.6 The boot Package](#26-the-boot-package)
  - [2.7 When the Bootstrap Fails](#27-when-the-bootstrap-fails)
- [3. Permutation Tests](#3-permutation-tests)
  - [3.1 The Null Hypothesis and Shuffling Labels](#31-the-null-hypothesis-and-shuffling-labels)
  - [3.2 The Exact Permutation Distribution](#32-the-exact-permutation-distribution)
  - [3.3 Monte Carlo Permutation Tests and Their Error](#33-monte-carlo-permutation-tests-and-their-error)
  - [3.4 A/B Tests: Comparing Two Proportions](#34-ab-tests-comparing-two-proportions)
  - [3.5 Paired Data: The Sign-Flip Test](#35-paired-data-the-sign-flip-test)
- [4. Comparing the Bootstrap and Permutation Tests](#4-comparing-the-bootstrap-and-permutation-tests)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. The Idea of Resampling

### 1.1 When the Sampling Distribution Is Unknown

Section 2 of Lecture 6 found the sampling distribution of the sample mean $\bar{X}$. If the population is normal, $\bar{X} \sim N(\mu, \sigma^2/n)$, and even otherwise, for large $n$ the central limit theorem of Lecture 5, Section 8 gives an approximation. The standard error $\sigma/\sqrt{n}$ and the confidence interval both came from this sampling distribution.

For a slightly more complex statistic, however, such as the sample median, a trimmed mean, or a ratio of two medians, the sampling distribution has no formula, or has one only under strong assumptions. To see a sampling distribution directly, one would draw many fresh samples of size $n$ from the population and watch how the statistic varies, but all one actually has is a single sample.

**Resampling** refers to methods that solve this problem by drawing again from the sample in hand by computer. This unit covers two of them: the **bootstrap**, which measures the uncertainty of an estimate, and the **permutation test**, which finds the p-value of a hypothesis test. The permutation test first appeared in Section 3.4 of Lecture 7.

### 1.2 The Empirical Distribution and the Plug-In Principle

> **Definition:** The **empirical distribution** is the discrete distribution that gives probability $1/n$ to each of the observations $x_1, \ldots, x_n$. If a value is observed several times, its probability is its count times $1/n$.

When the population distribution $F$ is unknown, the empirical distribution $\hat{F}_n$ built from the sample serves as an estimate of $F$ [1]. By the law of large numbers in Section 2.2 of Lecture 2, for large $n$ the probability of an interval under the empirical distribution (the proportion of observations in it) approaches the probability in the population. Estimating a quantity of $F$ by the same quantity of $\hat{F}_n$ is called the **plug-in principle**. For example, the plug-in estimate of the population mean is the mean of the empirical distribution, the sample mean.

The bootstrap applies this principle all the way to the sampling distribution. Replacing the process "draw a sample of size $n$ from the population and compute the statistic" by "draw a sample of size $n$ from the empirical distribution and compute the statistic," and repeating it many times by computer, yields a distribution that imitates the statistic's sampling distribution. Efron proposed this method in 1979 [2].

---

<br>

## 2. The Bootstrap

### 2.1 Bootstrap Samples

Drawing a sample of size $n$ from the empirical distribution is the same as drawing $n$ values **with replacement** from the original sample. Each draw picks one of the $n$ observations with equal probability and puts it back.

> **Definition:** A **bootstrap sample** is a sample $`x_1^*, \ldots, x_n^*`$ of the same size $n$ drawn with replacement from the original sample $x_1, \ldots, x_n$ [1], [3].

In R, `sample(x, replace = TRUE)` makes one bootstrap sample.

```r
x <- c(3, 5, 6, 7, 9)
set.seed(2)
sample(x, replace = TRUE)               # one bootstrap sample
```

```text
[1] 9 3 9 3 7
```

The values 9 and 3 were drawn twice each, and 5 and 6 were not drawn. The probability that a given original observation is never drawn into a bootstrap sample is $(1 - 1/n)^n$. For $n = 5$ it is $0.8^5 = 0.328$, and for large $n$ it approaches $e^{-1} \approx 0.368$. So a bootstrap sample contains only about 63% of the original observations, with duplicates filling the remaining places. These duplicates make the statistic vary from one bootstrap sample to the next.

The procedure for measuring the uncertainty of a statistic $\hat{\theta}$ by the bootstrap is as follows [1], [3].

1. Draw a bootstrap sample of size $n$ from the original sample.
2. Compute the same statistic $`\hat{\theta}^*`$ from the bootstrap sample.
3. Repeat steps 1 and 2 $B$ times (usually thousands to tens of thousands) to get $`\hat{\theta}^*_1, \ldots, \hat{\theta}^*_B`$. Their distribution is called the **bootstrap distribution**.
4. Use the standard deviation of the bootstrap distribution as the standard error of $\hat{\theta}$, and its 2.5% and 97.5% quantiles as the ends of a 95% confidence interval.

### 2.2 Estimating a Standard Error

The fuel economy (`mpg`) of the 13 manual-transmission cars in the `mtcars` data of Lecture 7, Section 3.2 serves as the example. The standard error of the sample mean also has the formula $s/\sqrt{n}$, so the bootstrap result can be compared with it.

```r
manual <- mtcars$mpg[mtcars$am == 1]   # 13 manual cars
set.seed(1)
boot_mean <- replicate(10000,          # B = 10,000 resamples
  mean(sample(manual, replace = TRUE)))
mean(manual)                           # estimate from the sample
sd(manual) / sqrt(length(manual))      # formula SE, s / sqrt(n)
sd(boot_mean)                          # bootstrap SE
quantile(boot_mean, c(0.025, 0.975))   # percentile interval
```

```text
[1] 24.39231
[1] 1.71028
[1] 1.639469
    2.5%    97.5% 
21.32308 27.65385 
```

- `replicate(10000, ...)` evaluates the expression in parentheses 10,000 times and returns the results as a vector. The expression includes a random draw, so each evaluation gives the mean of a different bootstrap sample.
- The standard error from the formula is 1.710, and the bootstrap standard error is 1.639.

The two values differ slightly because of the variance of the empirical distribution. The variance of the empirical distribution divides the sum of squared deviations by $n$, $`\hat{\sigma}^2 = \frac{1}{n}\sum (x_i - \bar{x})^2`$ (the same as the maximum likelihood estimate in Section 3.3 of Lecture 9), so the bootstrap standard error with $B$ made infinitely large is $\hat{\sigma}/\sqrt{n} = s\sqrt{(n-1)/n}/\sqrt{n} = 1.710 \times \sqrt{12/13} = 1.643$. The 1.639 above is this value plus the random error of $B = 10{,}000$ draws. The smaller the sample, the larger the difference due to $\sqrt{(n-1)/n}$.

### 2.3 Percentile Confidence Intervals

> **Definition:** A **percentile interval** is a confidence interval whose ends are the $\alpha/2$ and $1 - \alpha/2$ quantiles of the bootstrap distribution. A 95% interval uses the 2.5% and 97.5% quantiles [3].

The last line of the code above computes this interval, $(21.32, 27.65)$. The 95% confidence interval based on the t distribution in Lecture 6, Section 3.2, $`\bar{x} \pm t_{0.025,\,12}\,s/\sqrt{n}`$, is $(20.67, 28.12)$ when computed with `t.test(manual)`. The bootstrap interval is slightly narrower, because of the $\sqrt{(n-1)/n}$ difference of Section 2.2 and because the bootstrap distribution does not reflect the heavy tails of the t distribution with 12 degrees of freedom.

![Figure 1. Bootstrap distributions from the fuel economy of 13 manual cars, (a) 10,000 means (the black line is the sample mean and the red dashed lines are the ends of the 95% percentile interval), (b) 10,000 medians (the black line is the sample median)](../../images/Lec10_Bootstrap-Distributions.png)

*Figure 1. Bootstrap distributions from the fuel economy of 13 manual cars, (a) 10,000 means (the black line is the sample mean and the red dashed lines are the ends of the 95% percentile interval), (b) 10,000 medians (the black line is the sample median)*

Panel (a) of Figure 1 is a histogram of the 10,000 bootstrap means. It is a nearly symmetric bell shape centered at the sample mean 24.39, with 95% of the values between the red dashed lines. The bootstrap reproduced, without any formula, the shape the central limit theorem predicts.

> **Caution:** The bootstrap does not create new data. The bootstrap distribution is centered at the sample mean $\bar{x}$, not at the parameter $\mu$, so using the average of the bootstrap means as the estimate does not improve it. What the bootstrap reveals is not the estimate itself but how much the estimate varies from sample to sample.

### 2.4 Bootstrapping the Median

The standard error of the sample median has no simple formula. With the bootstrap, it suffices to change `mean` to `median` in the code of Section 2.2.

```r
manual <- mtcars$mpg[mtcars$am == 1]
set.seed(1)
boot_med <- replicate(10000,
  median(sample(manual, replace = TRUE)))
median(manual)
sd(boot_med)
quantile(boot_med, c(0.025, 0.975))
table(boot_med)                        # only a few distinct values
```

```text
[1] 22.8
[1] 2.952512
 2.5% 97.5% 
 21.0  30.4 
boot_med
15.8 19.7   21 21.4 22.8   26 27.3 30.4 32.4 
  18  132 1755 1954 2221 1944 1251  714   11 
```

The bootstrap standard error of the sample median 22.8 is 2.95, larger than the 1.64 of the mean. As the output of `table()` and panel (b) of Figure 1 show, however, the bootstrap medians take only 9 values. Since $n = 13$ is odd, the median of a bootstrap sample is always one of the original observations. When the bootstrap distribution is piled on a few values like this, its quantiles are determined coarsely, and the ends of the interval $(21.0, 30.4)$ are themselves observations. For small samples, a bootstrap interval for the median should be taken as giving only a rough size.

### 2.5 A Difference in Two Group Means

When comparing two groups, resample separately **within** each group. This keeps each group's size and distribution as they are. The following code finds a bootstrap interval for the difference in mean fuel economy between manual and automatic cars.

```r
manual <- mtcars$mpg[mtcars$am == 1]
auto <- mtcars$mpg[mtcars$am == 0]     # 19 automatic cars
set.seed(1)
boot_diff <- replicate(10000,
  mean(sample(manual, replace = TRUE)) -
    mean(sample(auto, replace = TRUE)))
mean(manual) - mean(auto)
sd(boot_diff)
quantile(boot_diff, c(0.025, 0.975))
```

```text
[1] 7.244939
[1] 1.867599
     2.5%     97.5% 
 3.593907 10.999443 
```

| Method | Standard error of the difference | 95% confidence interval |
|:-----|:-----|:-----|
| Welch t-test (Lecture 7, Section 3.2) | 1.923 | $(3.21, 11.28)$ |
| Bootstrap percentile interval | 1.868 | $(3.59, 11.00)$ |

*Table 1. Two confidence intervals for the difference of 7.245 in mean fuel economy between manual and automatic cars*

The standard error of the Welch t-test is the mean difference divided by the $t$ statistic in the output of Lecture 7, Section 3.2, $7.2449/3.7671 = 1.923$. Neither interval contains 0, so both methods reach the same conclusion that manual cars have higher mean fuel economy. The bootstrap interval is slightly narrower for the same reason as in Section 2.3.

### 2.6 The boot Package

The `boot` package, installed with R, computes bootstraps systematically [4]. The `statistic` argument of `boot()` takes a function that receives the data and a vector of positions (indices) of a bootstrap sample and returns the statistic. `boot.ci()` computes several kinds of bootstrap confidence intervals.

```r
library(boot)                           # installed with R
manual <- mtcars$mpg[mtcars$am == 1]
set.seed(1)
b <- boot(manual, statistic = function(x, i) mean(x[i]),
          R = 10000)
b
boot.ci(b, type = c("norm", "perc", "bca"))
```

```text
ORDINARY NONPARAMETRIC BOOTSTRAP


Call:
boot(data = manual, statistic = function(x, i) mean(x[i]), R = 10000)


Bootstrap Statistics :
    original     bias    std. error
t1* 24.39231 0.02420923    1.634013
BOOTSTRAP CONFIDENCE INTERVAL CALCULATIONS
Based on 10000 bootstrap replicates

CALL :
boot.ci(boot.out = b, type = c("norm", "perc", "bca"))

Intervals :
Level      Normal             Percentile            BCa
95%   (21.17, 27.57 )   (21.22, 27.65 )   (21.19, 27.62 )
Calculations and Intervals on Original Scale
```

- The `i` in `function(x, i) mean(x[i])` holds the indices of a bootstrap sample made by `boot()`, so `x[i]` is the bootstrap sample.
- `original` is the statistic of the original sample, `bias` is the bootstrap estimate of bias (the average of the bootstrap means minus the original value), and `std. error` is the bootstrap standard error, 1.634. It differs from the 1.639 of Section 2.2 because, even with the same seed, `boot()` draws its samples differently from `replicate()`, so the random error comes out differently.
- `Normal` is the normal-approximation interval $(\hat{\theta} - \text{bias}) \pm 1.96 \times SE = (24.392 - 0.024) \pm 1.96 \times 1.634$, and `Percentile` is the percentile interval of Section 2.3. `BCa` is an interval that adjusts the ends of the percentile interval (the adjusted bootstrap percentile interval), and its formulas are in Chapter 5 of the book by Davison and Hinkley to which the help page of `boot.ci()` refers [4].

### 2.7 When the Bootstrap Fails

The bootstrap relies on the assumption that the empirical distribution resembles the population well, so it fails where that assumption breaks.

**Maximum and minimum.** The following code builds the bootstrap distribution of the maximum from 50 values drawn from $U(0, 1)$.

```r
set.seed(1)
u <- runif(50)                         # a sample of 50 from U(0, 1)
boot_max <- replicate(10000, max(sample(u, replace = TRUE)))
mean(boot_max == max(u))               # share equal to the sample max
1 - (1 - 1/50)^50                      # the same share in theory
```

```text
[1] 0.6337
[1] 0.6358303
```

63% of the bootstrap maxima equal the original sample maximum exactly. Whenever the sample maximum is drawn at least once into a bootstrap sample, the bootstrap maximum is that value, and this happens with probability $1 - (1 - 1/n)^n \approx 1 - e^{-1}$. The actual distribution of the sample maximum is continuous and can take values above the observed maximum, but the bootstrap distribution cannot exceed the sample maximum and is piled on a single point. Do not use the bootstrap for the minimum, the maximum, or extreme percentiles [3].

**Other cases.**

- **Small samples:** With a small sample, the empirical distribution may not resemble the population. If the original sample has fewer than about 10-15 values, it is better not to rely on the bootstrap [3].
- **When the statistic's distribution is far from bell-shaped:** If the bootstrap distribution piles on a few values or is strongly skewed, as in Section 2.4, the percentile interval is hard to trust [3].
- **Dependent data:** When observations depend on one another, as in a time series, resampling them one at a time destroys that dependence [1].
- **Non-random samples:** The bootstrap measures only sampling variation, on the premise that the sample was drawn at random from the population. It cannot fix the bias of a sample collected in a biased way [3].

---

<br>

## 3. Permutation Tests

### 3.1 The Null Hypothesis and Shuffling Labels

The permutation test of Lecture 7, Section 3.4 built the distribution of the test statistic under the null hypothesis that "the two groups have the same distribution," by keeping the observations as they were and shuffling only the group labels at random. If the null hypothesis is true, which label is attached to which observation is mere chance, so the statistics from shuffled labels follow the same distribution as the observed statistic [3].

> **Definition:** The **permutation distribution** is the distribution of the test statistic values obtained by reattaching the group labels in every possible way. The p-value of a permutation test is the proportion of this distribution at least as extreme as the observed value.

Unlike the bootstrap, which resamples with replacement within each group, a permutation test redistributes the labels **without replacement** over the pooled observations. After shuffling, the collection of observations and the group sizes are therefore unchanged.

### 3.2 The Exact Permutation Distribution

With small data, every possible label assignment can be listed to get the exact permutation distribution. Suppose group A has observations 12, 15, 18 and group B has 20, 22, 25. The test statistic is the difference in means (B − A). There are $\binom{6}{3} = 20$ ways to choose the three of the six values that go into B.

```r
a <- c(12, 15, 18)                     # group A
b <- c(20, 22, 25)                     # group B
pool <- c(a, b)
idx <- combn(6, 3)                     # 20 ways to choose group B
diffs <- apply(idx, 2, function(i) mean(pool[i]) - mean(pool[-i]))
obs <- mean(b) - mean(a)
obs
table(round(diffs, 2))
mean(diffs >= obs)                     # one-sided exact p-value
mean(abs(diffs) >= abs(obs))           # two-sided exact p-value
```

```text
[1] 7.333333

-7.33    -6 -4.67    -4 -2.67    -2 -1.33 -0.67  0.67  1.33     2  2.67     4 
    1     1     1     1     2     1     1     2     2     1     1     2     1 
 4.67     6  7.33 
    1     1     1 
[1] 0.05
[1] 0.1
```

- `combn(6, 3)` is a matrix whose columns are the 20 combinations of 3 numbers chosen from 1 to 6. `apply(idx, 2, ...)` treats, for each column, the values at those positions as B and the rest as A, and computes the difference in means.
- The observed difference $22.33 - 15 = 7.33$ is the largest of the 20. The one-sided p-value is therefore $1/20 = 0.05$, and the two-sided p-value, which also counts $-7.33$, is $2/20 = 0.10$.

For these data, no matter how extreme the observations are, the two-sided p-value cannot fall below $2/20 = 0.10$. The smallest possible p-value of an exact permutation test is (the number of most extreme assignments)/(the total number of assignments), so with small groups it can be impossible from the start to reject at significance level 0.05. Fisher's exact test in Section 6.3 of Lecture 7 also counts every possible case in this way, and its smallest p-value in the tea-tasting experiment was $1/70$.

### 3.3 Monte Carlo Permutation Tests and Their Error

In the `mtcars` example of Lecture 7, Section 3.4, there are $\binom{32}{13} = 347{,}373{,}600$ ways to choose the 13 manual cars among 32. Instead of listing them all, approximating the permutation distribution with $R$ random permutations (for example, 10,000) is called a **Monte Carlo permutation test**. Approximating probabilities by random draws is generally called the **Monte Carlo method**.

A p-value $\hat{p}$ found by Monte Carlo has random error of its own. The $R$ permutations are independent, so the number of extreme cases follows the binomial distribution $B(R, p)$ (Lecture 4, Section 4), and the standard error of $\hat{p}$ is as follows.

```math
SE(\hat{p}) = \sqrt{\frac{p(1-p)}{R}} \approx \sqrt{\frac{\hat{p}(1-\hat{p})}{R}}
```

With $\hat{p} = 0.0003$ and $R = 10{,}000$ from Lecture 7, Section 3.4, $SE \approx \sqrt{0.0003 \times 0.9997/10000} = 0.00017$. The p-value is certainly near 0.0003, but digits beyond the third decimal place cannot be trusted. When the p-value is near the significance level 0.05, make $R$ large enough that the conclusion does not swing with the random error. Computing $(B + 1)/(R + 1)$ as in the Note box of Lecture 7, Section 3.4 also keeps the p-value from being 0.

### 3.4 A/B Tests: Comparing Two Proportions

An **A/B test** is an experiment that shows two versions A and B of a web page or app screen to randomly split users and compares the proportions of an outcome such as a purchase or a sign-up. A permutation test applies directly to data whose outcomes are 0 or 1 [3].

Suppose 4,000 visitors were randomly split into two groups of 2,000, and 200 (10%) signed up with A and 250 (12.5%) with B. Since the groups have equal size, the difference in the number of sign-ups (B − A) can serve as the statistic in place of the difference in sign-up rates. The difference in rates is this value divided by 2,000.

```r
y <- c(rep(1, 200), rep(0, 1800),      # A: 200 of 2,000 converted
       rep(1, 250), rep(0, 1750))      # B: 250 of 2,000 converted
g <- rep(c("A", "B"), each = 2000)     # group labels
obs <- sum(y[g == "B"]) - sum(y[g == "A"])
set.seed(1)
perm <- replicate(10000, {
  s <- sample(g)                       # shuffle the labels
  sum(y[s == "B"]) - sum(y[s == "A"])
})
obs
mean(abs(perm) >= abs(obs))            # two-sided p-value
tab <- matrix(c(200, 1800, 250, 1750), nrow = 2)
chisq.test(tab)$p.value                # chi-squared test, 2 x 2
```

```text
[1] 50
[1] 0.0157
[1] 0.01420977
```

- `y` is a vector with 1 for each visitor who signed up and 0 otherwise, and `g` holds the group labels in the same order. `sample(g)` shuffles the 4,000 labels without replacement.
- The observed difference is 50 people (2.5 percentage points in sign-up rate), and the proportion of the 10,000 shuffles whose difference has absolute value 50 or more is the p-value, 0.0157. By the formula of Section 3.3, its standard error is about 0.0012.
- Analyzing the same data with the chi-squared test of independence in Lecture 7, Section 6.1 gives a p-value of 0.0142. R applies the continuity correction to 2 × 2 tables by default, and both methods reject the null hypothesis that "the two versions have the same sign-up rate" at significance level 0.05.

![Figure 2. Permutation distribution of the difference in sign-up rates (B − A) from 10,000 label shuffles; the dashed lines mark the observed difference ±0.025, and the red bars are the cases more extreme](../../images/Lec10_AB-Permutation.png)

*Figure 2. Permutation distribution of the difference in sign-up rates (B − A) from 10,000 label shuffles; the dashed lines mark the observed difference ±0.025, and the red bars are the cases more extreme*

The permutation distribution in Figure 2 is symmetric about 0, and most of it lies between $-0.02$ and $0.02$. The observed difference 0.025 lies in the right tail, and the red bars in the two tails make up 1.57% of the total. Since the versions were assigned at random, rejecting the null hypothesis supports the conclusion that the difference in sign-up rates is due to version B.

> **Caution:** If users were not assigned at random, for example if visitors in the first week saw A and those in the second week saw B, the two groups differ in visit period as well as in version. A permutation test then only judges whether the difference between the groups is chance, and says nothing about whether the difference is due to the version.

### 3.5 Paired Data: The Sign-Flip Test

The `sleep` data of Lecture 6, Section 9.3 were paired data in which 10 patients took both sleeping drugs. With paired data, labels must not be shuffled between patients; they can only be swapped within a patient. Under the null hypothesis that "the two drugs have the same effect," which of a patient's two measurements belongs to drug 1 and which to drug 2 is chance, so the sign of the difference $d_i$ is equally likely to be $+$ or $-$.

The **sign-flip test** builds the distribution of the statistic by changing the signs of the differences $d_1, \ldots, d_n$ in every possible way ($2^n$ ways). Using the sum of the differences (which orders the same as the mean) as the statistic gives the following.

```r
drug1 <- sleep$extra[sleep$group == 1]
drug2 <- sleep$extra[sleep$group == 2]
d <- drug2 - drug1                     # 10 paired differences
signs <- as.matrix(expand.grid(rep(list(c(-1, 1)), 10)))
flip <- round(signs %*% d, 10)         # sums with flipped signs
obs <- round(sum(d), 10)
nrow(signs)
sum(abs(flip) >= abs(obs))
mean(abs(flip) >= abs(obs))            # two-sided exact p-value
```

```text
[1] 1024
[1] 4
[1] 0.00390625
```

- `expand.grid(rep(list(c(-1, 1)), 10))` makes, as rows, the $2^{10} = 1024$ combinations of choosing $-1$ or $1$ for each of the 10 positions. `signs %*% d` computes, for each row, the sum of the differences times the signs.
- `round(..., 10)` prevents tiny errors from adding decimals from making equal sums compare as unequal.
- The observed sum 15.8 is the case in which every difference counts as nonnegative, the most extreme. One difference is 0, and flipping its sign leaves the sum unchanged, so the cases with absolute value 15.8 or more are the 2 with $+15.8$ and the 2 with $-15.8$, 4 in all. The exact two-sided p-value is $4/1024 = 0.0039$.

> **[Linear Algebra]** The $i$th entry of the product $Ad$ of a matrix $A$ and a vector $d$ is the inner product of the $i$th row of $A$ with $d$, that is, $`\sum_j a_{ij} d_j`$. Each row of `signs` consists of signs $\pm 1$, so each entry of `signs %*% d` is the sum of the differences each multiplied by that row's sign.

The p-value of the paired t-test in Lecture 6, Section 9.3 was 0.0028. Both tests reject the null hypothesis at significance level 0.01. The sign-flip test reaches the same conclusion without assuming that the differences are normally distributed. The Wilcoxon signed-rank test of Lecture 8, Section 4.6 applies the same idea to ranks instead of the values of the differences.

---

<br>

## 4. Comparing the Bootstrap and Permutation Tests

| Aspect | Bootstrap | Permutation test |
|:-----|:-----|:-----|
| Question answered | How much does the estimate vary from sample to sample? | If there were no effect, how often would a result this extreme occur? |
| Result | Standard error, confidence interval | p-value |
| How it resamples | With replacement, at the same size, within each sample (group) | Reassigns labels without replacement over the pooled observations (sign flips for paired data) |
| World it imitates | A world in which the empirical distribution is the population | A world in which the null hypothesis is true, so labels are unrelated to outcomes |
| Points of care | Small samples, extreme statistics like the maximum, dependent data | Whether the design lets labels be exchanged under the null hypothesis (paired data, random assignment) |

*Table 2. Comparison of the bootstrap and permutation tests*

Both methods build a sampling distribution by repeated computation instead of a formula, but they differ in what they redraw and how. Use the bootstrap when a confidence interval is needed, and a permutation test to test whether there is a difference. Either can also serve to check the t-test results of Lectures 6 and 7 when samples are small or distributional assumptions are doubtful.

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| A bootstrap sample is drawn from the original sample without replacement at the same size. | **F.** It is drawn with replacement. Drawing the same size without replacement just reorders the original values, so the statistic does not change. |
| The bootstrap distribution is centered roughly at the statistic of the original sample. | **T.** Bootstrap samples are drawn from the original sample, so the bootstrap distribution gathers near the sample's statistic, not the parameter (the caution in Section 2.3). |
| With a large enough sample, the bootstrap approximates the distribution of the sample maximum well. | **F.** Regardless of sample size, about 63% of bootstrap maxima equal the sample maximum, so they cannot imitate the actual distribution (Section 2.7). |
| A permutation test reassigns labels without replacement over the pooled observations of the two groups. | **T.** So after shuffling, the collection of observations and the group sizes are unchanged (Section 3.1). |
| An exact permutation test on data with 3 values per group can reject in a two-sided test at significance level 0.05. | **F.** There are 20 possible assignments with one most extreme case on each side, so the smallest two-sided p-value is 0.10 (Section 3.2). |
| Increasing the number of repetitions reduces the standard error of a Monte Carlo permutation p-value. | **T.** The standard error is $\sqrt{p(1-p)/R}$, so it shrinks as $R$ grows (Section 3.3). |
| A permutation test for paired data shuffles measurements between patients. | **F.** Only the two measurements within a patient can be swapped, which is the same as flipping the sign of the difference (Section 3.5). |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Resampling | When the sampling distribution has no formula or its assumptions are doubtful, redraw from the sample in hand by computer to imitate the sampling distribution. |
| Empirical distribution and plug-in principle | The empirical distribution gives probability $1/n$ to each observation. Estimate a population quantity by putting the empirical distribution in place of the population distribution. |
| Bootstrap sample | A sample of the same size drawn with replacement from the original sample. It contains only about 63% of the original observations. |
| Bootstrap standard error | The standard deviation of the bootstrap statistics. For the sample mean it approaches $\hat{\sigma}/\sqrt{n}$, which uses the variance divided by $n$, so it is slightly smaller than the formula $s/\sqrt{n}$. |
| Percentile confidence interval | A 95% interval from the 2.5% and 97.5% quantiles of the bootstrap distribution. With small samples it tends to be narrower than an interval based on the t distribution. |
| Bootstrap for two groups | Resample separately within each group. The interval for a difference in means is similar to that of the Welch t-test. |
| Limits of the bootstrap | It does not suit the maximum, the minimum, extreme percentiles, samples smaller than about 10-15, dependent data, or non-random samples. |
| Permutation test | Uses the fact that under the null hypothesis labels are unrelated to outcomes, and finds the p-value from the distribution of statistics after reassigning labels without replacement. |
| Exact permutation distribution | Lists every possible assignment. The smallest p-value is (the number of most extreme assignments)/(the total number of assignments). |
| Monte Carlo permutation test | Approximates with $R$ random permutations. The standard error of the p-value is $\sqrt{\hat{p}(1-\hat{p})/R}$. |
| A/B test | Assigns two versions at random and compares the proportions of an outcome. The permutation test and the chi-squared test give similar results. |
| Sign-flip test | For paired data, builds the permutation distribution by changing the signs of the differences in $2^n$ ways. |

---

<br>

## Self-Check Questions

1. **Bootstrap samples:** From the sample 2, 4, 4, 7, 8, one bootstrap sample was 8, 2, 8, 4, 4. Find the mean and median of this bootstrap sample, and name the original observation that was not drawn. What is the probability that a particular observation is never drawn into a bootstrap sample of size 5?

   <details>
   <summary>Answer</summary>

   The mean is $26/5 = 5.2$; sorted, the values are 2, 4, 4, 8, 8, so the median is 4. The value 7 was not drawn. The probability that a particular observation is missed in all five draws is $(1 - 1/5)^5 = 0.8^5 \approx 0.328$.

   </details>

2. **Theoretical bootstrap standard error:** For the sample mean of the sample 3, 5, 6, 7, 9 ($n = 5$), find the bootstrap standard error with $B$ made infinitely large. Compare it with the formula $s/\sqrt{n}$.

   <details>
   <summary>Answer</summary>

   The sum of squared deviations is 20, so the variance of the empirical distribution is $\hat{\sigma}^2 = 20/5 = 4$ and the bootstrap standard error is $\hat{\sigma}/\sqrt{n} = 2/\sqrt{5} \approx 0.894$. For the formula, $s = \sqrt{20/4} = \sqrt{5}$, so $s/\sqrt{n} = 1$. The ratio of the two values is $\sqrt{(n-1)/n} = \sqrt{0.8} \approx 0.894$, a large difference because the sample is small.

   </details>

3. **Reading a percentile interval:** Of 10,000 bootstrap values of some statistic, 250 were below 4.2 and 250 were above 9.3. Write the 95% percentile interval, and explain whether it may be read as "the parameter lies in this interval with probability 95%."

   <details>
   <summary>Answer</summary>

   It is $(4.2, 9.3)$, which cuts off the lower 2.5% (250 values) and the upper 2.5% (250 values). A bootstrap percentile interval is a frequentist confidence interval, so, as the caution in Lecture 6, Section 3.3 explains, a computed interval cannot be read as containing the parameter with probability 95%. This interval comes from a procedure aimed at a 95% confidence level. The interval that can be read as such a probability is the credible interval of Lecture 9, Section 4.4.

   </details>

4. **Limits of the bootstrap:** To learn the distribution of a server's daily maximum number of concurrent users, someone takes the maximum of 30 days of records and tries to find a confidence interval for that maximum by the bootstrap. Explain the problem with this approach.

   <details>
   <summary>Answer</summary>

   The maximum of a bootstrap sample cannot exceed the maximum of the original 30 values, and it equals that maximum exactly with probability $1 - (29/30)^{30} \approx 0.64$. The bootstrap distribution is piled on one point and cut off from above, so it cannot represent the variation of the actual maximum. Another problem is that daily user counts may form a time series whose values depend on one another.

   </details>

5. **Exact permutation test:** Group A has observations 5, 7 and group B has 9, 10, 12. With the difference in means (B − A) as the statistic, find the number of possible assignments, the observed statistic, and the one-sided exact p-value.

   <details>
   <summary>Answer</summary>

   There are $\binom{5}{2} = 10$ ways to choose the two of five values that go into A. The observed statistic is $31/3 - 6 = 10.33 - 6 = 4.33$. The assignment with A holding the two smallest values 5 and 7 is the only one that makes B's mean largest and A's mean smallest, so the one-sided exact p-value is $1/10 = 0.1$.

   </details>

6. **Monte Carlo error:** A Monte Carlo permutation test with $R = 1{,}000$ repetitions gave a p-value of 0.048. Find the standard error of the p-value, and explain how the conclusion at significance level 0.05 should be reported.

   <details>
   <summary>Answer</summary>

   $SE = \sqrt{0.048 \times 0.952/1000} \approx 0.0068$. Since 0.048 is less than a third of a standard error away from 0.05, another run could give a value above 0.05. It is better to increase $R$, for example to 100,000, which reduces the standard error to about 0.0007, before drawing a conclusion.

   </details>

7. **Sign-flip test:** The differences of 5 pairs of paired data are 2, 3, 1, 4, 5. Find the number of ways to change the signs and the two-sided exact p-value when the sum of the differences is the statistic.

   <details>
   <summary>Answer</summary>

   There are $2^5 = 32$ ways to change the signs. The observed sum 15 is the largest, with every sign $+$, and the only cases with absolute value 15 or more are all $+$ and all $-$, 2 in all. The p-value is $2/32 = 0.0625$, so these data cannot reject in a two-sided test at significance level 0.05.

   </details>

---

<br>

## References

1. C. Piech, "Bootstrapping," in *Probability for Computer Scientists*, Course Reader for Stanford CS109, v0.923, Oct. 2023, accessed Dec. 20, 2026. https://chrispiech.github.io/probabilityForComputerScientists/en/part4/bootstrapping/
2. B. Efron, "Bootstrap methods: Another look at the jackknife," *The Annals of Statistics*, vol. 7, no. 1, pp. 1-26, 1979, doi: 10.1214/aos/1176344552.
3. A. Adhikari, J. DeNero, and D. Wagner, *Computational and Inferential Thinking: The Foundations of Data Science*, 2nd ed., 2022, ch. 12.1, 12.2, 13.2, 13.3, accessed Dec. 20, 2026. https://inferentialthinking.com/
4. A. Canty, B. Ripley, and A. R. Brazzale, "boot: Bootstrap Functions," R package version 1.3-32, 2025, accessed Dec. 20, 2026. https://cran.r-project.org/package=boot
