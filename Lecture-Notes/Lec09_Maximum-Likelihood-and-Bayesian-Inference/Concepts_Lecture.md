# Lecture 9 — Maximum Likelihood Estimation and Bayesian Inference

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20
>
> Probability for Computer Scientists, Piech, Part 4, 5

> **Learning Objectives:**
> 1. Define the likelihood function and the log-likelihood, and compute the likelihood of each parameter value for given data
> 2. Derive the maximum likelihood estimators of the Bernoulli, Poisson, and normal distributions by differentiation, and find them numerically with R's `optimize()` and `optim()`
> 3. Explain the invariance and asymptotic normality of maximum likelihood estimators, and compute approximate standard errors and confidence intervals
> 4. Write the relation among the prior, the likelihood, and the posterior, and find a posterior through the conjugacy of the beta and binomial distributions
> 5. Compute the posterior mean, the MAP estimate, and a credible interval, and explain how its interpretation differs from that of a confidence interval
> 6. Explain why minimizing the negative log-likelihood is the same as minimizing cross-entropy or squared error

---

## Table of Contents

- [1. Two Views of Estimation](#1-two-views-of-estimation)
- [2. Likelihood](#2-likelihood)
  - [2.1 The Likelihood Function](#21-the-likelihood-function)
  - [2.2 The Log-Likelihood](#22-the-log-likelihood)
- [3. Maximum Likelihood Estimation](#3-maximum-likelihood-estimation)
  - [3.1 The Bernoulli and Binomial Distributions](#31-the-bernoulli-and-binomial-distributions)
  - [3.2 The Poisson Distribution](#32-the-poisson-distribution)
  - [3.3 The Normal Distribution](#33-the-normal-distribution)
  - [3.4 Estimates Found by Numerical Optimization](#34-estimates-found-by-numerical-optimization)
  - [3.5 Properties of Maximum Likelihood Estimators](#35-properties-of-maximum-likelihood-estimators)
  - [3.6 Negative Log-Likelihood and Loss Functions](#36-negative-log-likelihood-and-loss-functions)
- [4. Bayesian Inference](#4-bayesian-inference)
  - [4.1 Prior and Posterior Distributions](#41-prior-and-posterior-distributions)
  - [4.2 Updating a Discrete Prior](#42-updating-a-discrete-prior)
  - [4.3 The Beta Distribution and Conjugate Priors](#43-the-beta-distribution-and-conjugate-priors)
  - [4.4 Summarizing the Posterior](#44-summarizing-the-posterior)
  - [4.5 The Posterior as Data Accumulate](#45-the-posterior-as-data-accumulate)
  - [4.6 Posterior Predictive Probability and Laplace Smoothing](#46-posterior-predictive-probability-and-laplace-smoothing)
  - [4.7 Bayesian Inference for a Normal Mean](#47-bayesian-inference-for-a-normal-mean)
- [5. Comparing the Two Views](#5-comparing-the-two-views)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Two Views of Estimation

Point estimation in Section 3.1 of Lecture 6 estimated the population mean by the sample mean and the population variance by the sample variance. Both estimators have the good property of unbiasedness (Lecture 6, Section 1.2), but a suitable estimator had to be thought up separately for each parameter. This unit covers two general principles of estimation that apply to any distribution model.

- **Maximum likelihood estimation:** Treats the parameter $\theta$ as a fixed unknown constant and picks as the estimate the $\theta$ that makes the observed data most probable. This is the **frequentist** view, the same as that of the confidence intervals in Lecture 6.
- **Bayesian inference:** Expresses the uncertainty about the parameter $\theta$ as a probability distribution and, after seeing the data, revises that distribution with Bayes' theorem from Section 7.2 of Lecture 2.

The example used throughout this unit is the following. A coin whose probability of heads $p$ is unknown was tossed 10 times, giving heads (H) and tails (T) in the order H, T, H, H, H, T, H, H, T, H, so heads came up 7 times. The following sections estimate $p$ from these data under the two views in turn.

---

<br>

## 2. Likelihood

### 2.1 The Likelihood Function

A probability mass function or density $f(x; \theta)$ is a function of $x$ with the parameter $\theta$ held fixed. Holding the data $x_1, \ldots, x_n$ fixed instead and viewing it as a function of $\theta$ gives the likelihood function.

> **Definition:** Given observations $x_1, \ldots, x_n$ of a sample whose members are independent and follow the same distribution $f(x; \theta)$, the **likelihood function** is the joint probability of the observations (the joint density for continuous data) viewed as a function of the parameter $\theta$, $`L(\theta) = \prod_{i=1}^{n} f(x_i; \theta)`$ [1].

It can be written as a product because the observations are independent (Lecture 2, Section 5). In the coin example, the result $x_i$ of one toss is a Bernoulli random variable (Lecture 4, Section 3) that is 1 for heads and 0 for tails, with $f(x; p) = p^{x}(1-p)^{1-x}$. Multiplying the ten results gives a factor $p$ from each of the 7 heads and $1-p$ from each of the 3 tails, so the likelihood function is as follows.

```math
L(p) = p^{7}(1-p)^{3}, \qquad 0 \le p \le 1
```

The likelihood at four candidate values of $p$ is computed as follows.

```r
p <- c(0.3, 0.5, 0.7, 0.9)
lik <- p^7 * (1 - p)^3                  # likelihood of 7 H, 3 T
signif(lik, 4)
dbinom(7, size = 10, prob = p)          # count only: 120 times lik
```

```text
[1] 7.501e-05 9.766e-04 2.224e-03 4.783e-04
[1] 0.009001692 0.117187500 0.266827932 0.057395628
```

- Among the four candidates, $p = 0.7$ has the largest likelihood. A coin with $p = 0.7$ explains these data $(7/3)^4 \approx 29.6$ times better than a coin with $p = 0.3$.
- If only the number of heads, 7, is recorded and not the order, the data follow the binomial distribution $B(10, p)$ (Lecture 4, Section 4), and the likelihood is $\binom{10}{7} = 120$ times larger, as the values of `dbinom()` show. A constant factor that does not depend on $p$ does not change which $p$ has the larger likelihood.

![Figure 1. The likelihood function (left) and the log-likelihood (right) from 7 heads and 3 tails; both curves are largest at p = 0.7](../../images/Lec09_Bernoulli-Likelihood.png)

*Figure 1. The likelihood function (left) and the log-likelihood (right) from 7 heads and 3 tails; both curves are largest at p = 0.7*

The left panel of Figure 1 plots $L(p)$ over $0 \le p \le 1$. The curve is highest at $p = 0.7$ and falls to 0 as $p$ approaches 0 or 1. Since both heads and tails appeared, a coin with $p = 0$ or $p = 1$ cannot produce these data.

> **Caution:** The likelihood function is not a probability distribution over $p$. Integrating the $L(p)$ of Figure 1 from 0 to 1 gives not 1 but $B(8, 4) = 1/1320 \approx 0.00076$ ($B$ is the beta function of Lecture 5, Section 2). The likelihood is used to compare values of $\theta$ with the data held fixed, and it does not mean the probability that $\theta$ takes some value. Assigning probabilities to $\theta$ requires the prior distribution of Section 4.

### 2.2 The Log-Likelihood

> **Definition:** The **log-likelihood** is the natural logarithm of the likelihood function, $`\ell(\theta) = \log L(\theta) = \sum_{i=1}^{n} \log f(x_i; \theta)`$.

Because the logarithm is an increasing function, the $\theta$ that maximizes $L(\theta)$ is the same as the $\theta$ that maximizes $\ell(\theta)$ [1]. The log-likelihood is still preferred, for two reasons.

1. **Products become sums.** Differentiating a product takes the product rule many times, while a sum is differentiated term by term.
2. **Numerical computation is stable.** Multiplying many numbers smaller than 1 produces a number below the range a computer can represent, which becomes 0. This is called **underflow**.

The following code shows the second reason with 1,000 values drawn from the standard normal distribution.

```r
set.seed(1)
x <- rnorm(1000)                        # 1,000 draws from N(0, 1)
prod(dnorm(x))                          # likelihood underflows to 0
sum(dnorm(x, log = TRUE))               # log-likelihood
```

```text
[1] 0
[1] -1453.996
```

The true likelihood is $e^{-1453.996} \approx 3.4 \times 10^{-632}$. The double-precision numbers R uses cannot properly represent positive numbers below about $2.2 \times 10^{-308}$ (`.Machine$double.xmin`), so the product becomes 0, while the log-likelihood is computed without trouble. R's density and probability functions return logarithms directly when given the argument `log = TRUE`.

The log-likelihood of the coin example is $\ell(p) = 7\log p + 3\log(1-p)$. As the right panel of Figure 1 shows, $\ell(p)$ is also largest at $p = 0.7$ (maximum $-6.109$), and since it is concave it has a single peak.

---

<br>

## 3. Maximum Likelihood Estimation

> **Definition:** The **maximum likelihood estimator (MLE)** is the parameter value that makes the likelihood function largest, $`\hat{\theta} = \arg\max_{\theta} L(\theta) = \arg\max_{\theta} \ell(\theta)`$ [1].

A maximum likelihood estimate is usually found in the following order.

1. Write the log-likelihood $\ell(\theta)$.
2. Differentiate $\ell(\theta)$ with respect to $\theta$, set the result to zero, and solve the equation $\ell'(\theta) = 0$.
3. Check that $\ell''(\theta) < 0$ at the solution, and compare with the values at the ends of the parameter range to make sure none is larger.

> **[Calculus]** If a differentiable function attains its maximum at an interior point of an interval, its derivative is 0 there. If the second derivative is negative at a point where the derivative is 0, that point is a local maximum. The maximum occurs at a local maximum or at an endpoint of the interval, so the two are compared. With two or more parameters, the system of equations obtained by setting every partial derivative to 0 is solved.

### 3.1 The Bernoulli and Binomial Distributions

If $x_1, \ldots, x_n$ are observations of a Bernoulli distribution $B(1, p)$ with success probability $p$ and the number of successes is $y = \sum x_i$, the log-likelihood is as follows.

```math
\ell(p) = \sum_{i=1}^{n} \left\{ x_i \log p + (1 - x_i)\log(1-p) \right\} = y \log p + (n - y)\log(1-p)
```

Differentiating with respect to $p$ and setting the result to zero gives the following.

```math
\ell'(p) = \frac{y}{p} - \frac{n-y}{1-p} = 0 \quad\Longrightarrow\quad y(1-p) = (n-y)p \quad\Longrightarrow\quad \hat{p} = \frac{y}{n}
```

Since $\ell''(p) = -y/p^2 - (n-y)/(1-p)^2 < 0$, this point is the maximum. The maximum likelihood estimate is the proportion of successes, that is, the sample mean $\bar{x}$ [1]. In the coin example $\hat{p} = 7/10 = 0.7$, the peak in Figure 1. The likelihood of the binomial distribution $B(n, p)$, which records only the number of successes, differs only by the constant $\binom{n}{y}$, so the estimate is the same.

> **Caution:** If no heads appear in 10 tosses ($y = 0$), then $\ell'(p) = -n/(1-p) < 0$, so $\ell(p)$ is largest at the end of the range $p = 0$ and $\hat{p} = 0$. This amounts to estimating that "this coin never lands heads," which is too strong a conclusion from a small sample. Laplace smoothing in Section 4.6 eases this problem with a prior distribution.

### 3.2 The Poisson Distribution

The number of calls to a help desk was counted for each of 8 hours, giving 3, 5, 2, 4, 6, 3, 4, and 5 calls. If the number of calls per hour follows the Poisson distribution $Poi(\lambda)$ (Lecture 4, Section 6), then $f(x; \lambda) = e^{-\lambda}\lambda^{x}/x!$, and the log-likelihood is as follows.

```math
\ell(\lambda) = \sum_{i=1}^{n} \left( -\lambda + x_i \log\lambda - \log x_i! \right) = -n\lambda + \left(\sum_{i=1}^{n} x_i\right)\log\lambda - \sum_{i=1}^{n}\log x_i!
```

The last term does not depend on $\lambda$, so it vanishes on differentiation.

```math
\ell'(\lambda) = -n + \frac{1}{\lambda}\sum_{i=1}^{n} x_i = 0 \quad\Longrightarrow\quad \hat{\lambda} = \frac{1}{n}\sum_{i=1}^{n} x_i = \bar{x}
```

Since $`\ell''(\lambda) = -\sum x_i/\lambda^2 < 0`$, this is the maximum. The call data sum to 32, so $\hat{\lambda} = 32/8 = 4$ calls. Because the mean of the Poisson distribution is $\lambda$ (Lecture 4, Section 6.2), estimating it by the sample mean is a natural result.

### 3.3 The Normal Distribution

If $x_1, \ldots, x_n$ are observations of $N(\mu, \sigma^2)$, there are two parameters, $\mu$ and $\sigma^2$. The log-likelihood is as follows.

```math
\ell(\mu, \sigma^2) = -\frac{n}{2}\log(2\pi\sigma^2) - \frac{1}{2\sigma^2}\sum_{i=1}^{n} (x_i - \mu)^2
```

The partial derivatives with respect to each parameter are set to zero.

```math
\frac{\partial \ell}{\partial \mu} = \frac{1}{\sigma^2}\sum_{i=1}^{n} (x_i - \mu) = 0, \qquad \frac{\partial \ell}{\partial \sigma^2} = -\frac{n}{2\sigma^2} + \frac{1}{2\sigma^4}\sum_{i=1}^{n} (x_i - \mu)^2 = 0
```

The first equation gives $\hat{\mu} = \bar{x}$ regardless of $\sigma^2$. Substituting it into the second gives the following [1].

```math
\hat{\mu} = \bar{x}, \qquad \hat{\sigma}^2 = \frac{1}{n}\sum_{i=1}^{n} (x_i - \bar{x})^2
```

The maximum likelihood estimator of the variance divides the sum of squared deviations by $n$, not by $n-1$. For example, if the data are 3, 5, 6, 7, 9, then $\bar{x} = 6$ and the sum of squared deviations is $9 + 1 + 0 + 1 + 9 = 20$, so $\hat{\sigma}^2 = 20/5 = 4$, while the sample variance of Lecture 6, Section 1.4 is $s^2 = 20/4 = 5$.

> **Key Point:** Since $\hat{\sigma}^2 = \frac{n-1}{n} S^2$ and $E(S^2) = \sigma^2$ (Lecture 6, Section 1.4), $E(\hat{\sigma}^2) = \frac{n-1}{n}\sigma^2 < \sigma^2$. A maximum likelihood estimator need not be unbiased. As $n$ grows, however, $(n-1)/n \to 1$, so the bias disappears.

### 3.4 Estimates Found by Numerical Optimization

Many models have an equation $\ell'(\theta) = 0$ that cannot be solved in closed form. The maximum of $\ell(\theta)$ is then found by computer. R's optimization functions are built to find minima, so they minimize the **negative log-likelihood** $-\ell(\theta)$. With one parameter, `optimize()` finds the minimum over a given interval; with several, `optim()` starts from initial values and finds the minimum.

The method is first checked on the Poisson example of Section 3.2, whose answer is known.

```r
calls <- c(3, 5, 2, 4, 6, 3, 4, 5)      # calls in 8 hours
nll <- function(lam) -sum(dpois(calls, lam, log = TRUE))
optimize(nll, interval = c(0.1, 20))    # minimize -loglik
mean(calls)                             # closed-form MLE
```

```text
$minimum
[1] 3.999999

$objective
[1] 14.42559

[1] 4
```

- `nll` is a function that takes $\lambda$ and returns the negative log-likelihood. `dpois(calls, lam, log = TRUE)` computes $\log f(x_i; \lambda)$ for each observation, and `sum()` adds them.
- `$minimum` is the minimizer 3.999999, equal within numerical error to the closed-form $\hat{\lambda} = 4$. `$objective` is the negative log-likelihood there, 14.42559.

As an example that cannot be solved in closed form, suppose the data follow the t distribution with 1 degree of freedom shifted by a location parameter $\theta$. Among the t distributions of Lecture 5, Section 7.3, the one with 1 degree of freedom has very heavy tails, so extreme values are common; it is also called the **Cauchy distribution**. Its density is $f(x; \theta) = 1/[\pi\lbrace 1 + (x - \theta)^2 \rbrace]$, and $\ell'(\theta) = 0$ becomes a high-degree equation in $\theta$ that cannot be solved in closed form. In the following six data values, the value 9.5 lies far from the rest.

```r
y <- c(-1.2, 0.3, 0.8, 1.1, 1.6, 9.5)
nll <- function(th) -sum(dt(y - th, df = 1, log = TRUE))
optimize(nll, interval = c(-10, 20))$minimum
mean(y)
median(y)
```

```text
[1] 0.8338211
[1] 2.016667
[1] 0.95
```

The maximum likelihood estimate 0.834 is closer to the sample median 0.95 than to the sample mean 2.017. A heavy-tailed model treats values like 9.5 as not unusual, so the estimate is not pulled toward them. Even for the same data, the maximum likelihood estimate depends on which distribution model is assumed.

> **Caution:** `optimize()` only finds one local minimum in the given interval, with no guarantee that it is the smallest value overall. If the likelihood may have several peaks, plot the log-likelihood on a grid or recompute from several starting values and compare the results. For the data above, a grid from $-10$ to 20 with step 0.001 also shows a single peak at 0.834.

### 3.5 Properties of Maximum Likelihood Estimators

Maximum likelihood estimators are widely used because of the following properties. Consistency and asymptotic normality are large-sample properties that hold when the model is correct and the distribution is smooth enough (regularity conditions).

- **Invariance:** If the maximum likelihood estimate of $\theta$ is $\hat{\theta}$, the maximum likelihood estimate of a function $g(\theta)$ is $g(\hat{\theta})$. The estimate of the coin's odds of heads $p/(1-p)$ is $0.7/0.3 \approx 2.333$, and the estimate of $\sigma$ in the example of Section 3.3 is $\sqrt{4} = 2$.
- **Consistency:** As $n$ grows, $\hat{\theta}$ converges in probability to the true value $\theta$. This is the same kind of convergence as the law of large numbers in Section 2.2 of Lecture 2.
- **Asymptotic normality:** For large $n$, the distribution of $\hat{\theta}$ is close to a normal distribution with mean $\theta$ and variance $1/I_n(\theta)$, where $I_n(\theta)$ is the Fisher information below.

> **Definition:** The **Fisher information** is the negative of the expected second derivative of the log-likelihood, $I_n(\theta) = -E[\ell''(\theta)]$. It is larger when the log-likelihood is sharper at its peak, and it measures how much information the data carry about the parameter.

For the Bernoulli distribution, $\ell''(p) = -y/p^2 - (n-y)/(1-p)^2$ and $E(Y) = np$, so the result is as follows.

```math
I_n(p) = \frac{np}{p^2} + \frac{n - np}{(1-p)^2} = \frac{n}{p} + \frac{n}{1-p} = \frac{n}{p(1-p)}
```

So the variance of $\hat{p}$ is approximately $p(1-p)/n$, exactly $Var(Y/n)$, the binomial variance $np(1-p)$ of Lecture 4, Section 4.2 divided by $n^2$. Putting $\hat{p}$ in place of the unknown $p$ gives an approximate standard error and a 95% confidence interval. The interval has the same form as $`\bar{x} \pm 1.96\,\sigma/\sqrt{n}`$ in Lecture 6, Section 3.2, and it is called the **Wald interval**.

```math
SE(\hat{p}) \approx \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}, \qquad \hat{p} \pm 1.96 \times SE(\hat{p})
```

In the coin example, $SE = \sqrt{0.7 \times 0.3/10} = 0.1449$, so the 95% confidence interval is $0.7 \pm 1.96 \times 0.1449 = (0.416, 0.984)$. Had heads come up 70 times in 100 tosses, the same proportion, then $SE = 0.0458$ and the interval narrows to $(0.610, 0.790)$.

> **Caution:** Asymptotic normality is an approximation for large $n$. In the coin example $n(1-\hat{p}) = 3$, which fails the rule of thumb in Lecture 5, Section 6.1 ($np \geq 5$ and $n(1-p) \geq 5$), so the probability that the interval $(0.416, 0.984)$ actually covers the true value may differ from 95%. When $\hat{p}$ is 0 or 1, the standard error is 0 and the interval has width 0, which is another problem.

### 3.6 Negative Log-Likelihood and Loss Functions

Most machine learning models are trained by minimizing a loss function. Two common loss functions equal the negative log-likelihood of a particular probability model.

**Binary classification and cross-entropy.** Logistic regression in Section 2.3 of Lecture 7 sets the probability that the $i$th observation is 1 to $p_i = 1/(1 + e^{-(\beta_0 + \beta_1 x_i)})$. If $y_i \in \lbrace 0, 1 \rbrace$ follows a Bernoulli distribution with success probability $p_i$, the negative log-likelihood is as follows.

```math
-\ell(\beta_0, \beta_1) = -\sum_{i=1}^{n} \left\{ y_i \log p_i + (1 - y_i)\log(1 - p_i) \right\}
```

This is the **binary cross-entropy** loss used in binary classification, summed over all observations. Minimizing cross-entropy is therefore the same as maximum likelihood estimation of the logistic regression model. The following code computes the coefficients of `glm(am ~ wt, family = binomial, data = mtcars)` from Section 2.3 of Lecture 7 directly with `optim()`. `plogis(z)` is the function $1/(1 + e^{-z})$ above.

```r
nll <- function(b) {                    # b = (b0, b1)
  p <- plogis(b[1] + b[2] * mtcars$wt)  # P(am = 1) for each car
  -sum(dbinom(mtcars$am, 1, p, log = TRUE))
}
fit <- optim(c(0, 0), nll, method = "BFGS",
             control = list(reltol = 1e-10))
round(fit$par, 4)                       # MLE of b0, b1
-fit$value                              # maximum log-likelihood
```

```text
[1] 12.0404 -4.0240
[1] -9.588042
```

- The estimates 12.0404 and -4.0240 match the `glm()` output in Section 2.3 of Lecture 7. `glm()` maximizes the same likelihood with a different computational method, and `logLik()` applied to the `glm()` fit shows the same maximum log-likelihood, -9.588.
- `dbinom(mtcars$am, 1, p, log = TRUE)` computes $y_i \log p_i + (1 - y_i)\log(1 - p_i)$ for each car, because a binomial distribution with one trial is a Bernoulli distribution.
- `optim()` starts from the initial values $(0, 0)$ and adjusts the parameters in the direction that decreases `nll`. `control = list(reltol = 1e-10)` makes the stopping rule stricter than the default (about $1.5 \times 10^{-8}$) so the result matches `glm()` to four decimal places.

**Regression and squared error.** In the simple linear regression $y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$ of Section 5.3 of Lecture 7, if the errors $\varepsilon_i$ are independent and follow $N(0, \sigma^2)$, the negative log-likelihood is as follows.

```math
-\ell(\beta_0, \beta_1, \sigma^2) = \frac{n}{2}\log(2\pi\sigma^2) + \frac{1}{2\sigma^2}\sum_{i=1}^{n} (y_i - \beta_0 - \beta_1 x_i)^2
```

Whatever $\sigma^2$ is, minimizing this expression over $\beta_0, \beta_1$ is the same as minimizing the residual sum of squares. So the maximum likelihood estimates of the normal-error model are the least squares estimates of Section 5.3 of Lecture 7 [1]. The mean squared error (MSE) loss of machine learning is this residual sum of squares divided by $n$.

> **Key Point:** Choosing a loss function amounts to assuming a distribution for the data. Using cross-entropy for binary labels assumes a Bernoulli distribution, and using squared error for continuous values assumes normal errors, and in each case the training is maximum likelihood estimation.

---

<br>

## 4. Bayesian Inference

### 4.1 Prior and Posterior Distributions

Bayesian inference treats the parameter $\theta$ as a random variable and expresses the belief held before seeing the data as a probability distribution.

> **Definition:** The **prior distribution** is the probability distribution $\pi(\theta)$ that expresses the uncertainty about the parameter $\theta$ before the data are seen.

> **Definition:** The **posterior distribution** is the conditional distribution $\pi(\theta \mid x)$ of the parameter after the data $x$ are seen.

Writing Bayes' theorem from Section 7.2 of Lecture 2 for a parameter and data instead of events gives the following.

```math
\pi(\theta \mid x) = \frac{f(x \mid \theta)\,\pi(\theta)}{f(x)}, \qquad f(x) = \int f(x \mid \theta)\,\pi(\theta)\,d\theta
```

The factor $f(x \mid \theta)$ in the numerator is the probability of the data with $\theta$ held fixed, that is, the likelihood $L(\theta)$ of Section 2. The denominator $f(x)$ is what remains after integrating $\theta$ out, a constant that does not depend on $\theta$. When $\theta$ is discrete the integral becomes a sum, which is the law of total probability of Lecture 2, Section 6.2. The posterior is therefore proportional to the product of the likelihood and the prior.

```math
\pi(\theta \mid x) \propto L(\theta)\,\pi(\theta) \qquad (\text{posterior} \propto \text{likelihood} \times \text{prior})
```

The prior probability, likelihood, marginal probability, and posterior probability of Table 3 in Lecture 2 have become the prior $\pi(\theta)$, the likelihood $L(\theta)$, $f(x)$, and the posterior $\pi(\theta \mid x)$.

### 4.2 Updating a Discrete Prior

If the parameter can take only a few values, the computation is exactly that of Section 7.3 of Lecture 2. Suppose a bag holds one coin each with heads probability 0.3, 0.5, and 0.7, one of them is drawn at random and tossed 10 times, and heads come up 7 times as in Section 1. Before the draw the three coins are equally likely, so each prior probability is 1/3.

| $p$ | Prior probability | Likelihood $p^7(1-p)^3$ | Prior × likelihood | Posterior probability |
|:-----|:-----|:-----|:-----|:-----|
| 0.3 | 1/3 | $7.501 \times 10^{-5}$ | $2.500 \times 10^{-5}$ | 0.0229 |
| 0.5 | 1/3 | $9.766 \times 10^{-4}$ | $3.255 \times 10^{-4}$ | 0.2982 |
| 0.7 | 1/3 | $2.224 \times 10^{-3}$ | $7.412 \times 10^{-4}$ | 0.6789 |
| Total | 1 | | $1.092 \times 10^{-3}$ | 1 |

*Table 1. Prior and posterior probabilities for three coins with different probabilities of heads*

The total of the fourth column, $1.092 \times 10^{-3}$, is the denominator $f(x)$, and dividing each row's fourth column by it gives the posterior probability. In R the computation is as follows.

```r
p <- c(0.3, 0.5, 0.7)                   # three candidate coins
prior <- rep(1/3, 3)                    # equally likely a priori
lik <- p^7 * (1 - p)^3
post <- prior * lik / sum(prior * lik)  # Bayes' theorem
round(post, 4)
```

```text
[1] 0.0229 0.2982 0.6789
```

The probability that the drawn coin is the $p = 0.7$ coin rose from 1/3 to 0.679. When all prior probabilities are equal, the posterior probabilities are proportional to the likelihoods, so the candidate with the largest posterior probability is the candidate with the largest likelihood.

### 4.3 The Beta Distribution and Conjugate Priors

If $p$ can be any value between 0 and 1, the prior must also be a continuous distribution on $[0, 1]$. The beta distribution $Beta(\alpha, \beta)$ of Lecture 5, Section 2 suits this role. Its density is $p^{\alpha-1}(1-p)^{\beta-1}/B(\alpha, \beta)$ and its expected value is $\alpha/(\alpha+\beta)$ [2]. When $\alpha, \beta > 1$, differentiating the log density $(\alpha - 1)\log p + (\beta - 1)\log(1-p)$ and setting it to zero gives the point of highest density (the mode), $(\alpha - 1)/(\alpha + \beta - 2)$.

If the prior is $Beta(\alpha, \beta)$ and heads came up $y$ times in $n$ tosses, the posterior is proportional to the following.

```math
\pi(p \mid y) \propto \underbrace{p^{y}(1-p)^{n-y}}_{\text{likelihood}} \times \underbrace{p^{\alpha-1}(1-p)^{\beta-1}}_{\text{prior}} = p^{\alpha + y - 1}(1-p)^{\beta + n - y - 1}
```

The right side is the density of $Beta(\alpha + y, \beta + n - y)$ without its constant $1/B(\alpha + y, \beta + n - y)$. The posterior must also integrate to 1, which fixes that constant, so the posterior is a beta distribution.

> **Key Point:** If the prior is $Beta(\alpha, \beta)$ and there are $y$ successes in $n$ independent trials, the posterior is $Beta(\alpha + y, \beta + n - y)$ [2], [3]. The number of successes is added to the first parameter and the number of failures to the second.

> **Definition:** A **conjugate prior** is a prior for which the posterior belongs to the same family of distributions as the prior. The beta distribution is the conjugate prior for the success probability of the Bernoulli and binomial distributions.

The prior $Beta(\alpha, \beta)$ can be read as starting from the uniform distribution $Beta(1, 1) = U(0, 1)$ and having already seen $\alpha - 1$ successes and $\beta - 1$ failures [2]. A uniform prior means no value of $p$ is favored, and the mode of the posterior $Beta(y + 1, n - y + 1)$ is $y/n$, equal to the maximum likelihood estimate.

In the coin example, take $Beta(2, 2)$ as a prior that leans slightly toward $p$ near 0.5 without ruling out any value. It is the prior of having already seen 1 head and 1 tail. After observing 7 heads and 3 tails, the posterior is $Beta(2 + 7, 2 + 3) = Beta(9, 5)$.

![Figure 2. The prior Beta(2, 2), the likelihood scaled to area 1, the posterior Beta(9, 5), and its 95% credible interval](../../images/Lec09_Beta-Binomial-Update.png)

*Figure 2. The prior Beta(2, 2), the likelihood scaled to area 1, the posterior Beta(9, 5), and its 95% credible interval*

In Figure 2 the gray dashed curve is the prior, the orange curve is the likelihood $p^7(1-p)^3$ divided by $B(8, 4)$ to have area 1 (that is, the density of $Beta(8, 4)$), and the blue curve is the posterior. The posterior lies between the likelihood and the prior, pulled slightly from the likelihood's peak at 0.7 toward the prior's center at 0.5. The blue region is the 95% credible interval of Section 4.4.

Conjugate pairs exist for other distributions too. Common pairs are listed in Table 2 [3].

| Distribution of the data | Parameter | Conjugate prior | Posterior |
|:-----|:-----|:-----|:-----|
| Bernoulli, binomial | Success probability $p$ | $Beta(\alpha, \beta)$ | $Beta(\alpha + \text{successes}, \beta + \text{failures})$ |
| Poisson, exponential | $\lambda$ | Gamma distribution $Gamma(\alpha, \beta)$ ($\beta$ is a rate parameter) | For Poisson data, $`Gamma(\alpha + \sum x_i, \beta + n)`$ |
| Multinomial | Category probabilities $p_1, \ldots, p_m$ | Dirichlet distribution $Dir(\alpha_1, \ldots, \alpha_m)$ | $Dir(\alpha_1 + n_1, \ldots, \alpha_m + n_m)$ ($n_j$ is the count of category $j$) |
| Normal ($\sigma^2$ known) | Mean $\mu$ | Normal | Normal (Section 4.7) |

*Table 2. Common conjugate priors*

The gamma distribution in Table 2 uses the rate parameter $\beta$, the reciprocal of the scale parameter of Lecture 5, Section 2. For example, the prior $Gamma(10, 5)$ is the belief of having seen 10 events in 5 hours; if 11 more events then occur in 2 hours, the posterior is $Gamma(21, 7)$, whose mean is $21/7 = 3$ events per hour [3]. The Dirichlet distribution extends the beta distribution to three or more categories.

### 4.4 Summarizing the Posterior

The whole posterior is the result of Bayesian inference, but it is reported through a few numbers. Point estimates include the posterior mean, the posterior median, and the MAP estimate below.

> **Definition:** The **MAP estimate**, short for maximum a posteriori estimate, is the parameter value that maximizes the posterior density, that is, the mode of the posterior, $`\hat{\theta}_{\text{MAP}} = \arg\max_{\theta} \pi(\theta \mid x) = \arg\max_{\theta} \lbrace \ell(\theta) + \log \pi(\theta) \rbrace`$ [3].

The second equality holds because the denominator $f(x)$ does not depend on $\theta$ and the logarithm is increasing. MAP estimation adds the log prior $\log \pi(\theta)$ to the objective of maximum likelihood estimation. With a uniform prior, $\log \pi(\theta)$ is constant, so the MAP estimate equals the maximum likelihood estimate. With the prior $N(0, \tau^2)$, $\log \pi(\theta) = -\theta^2/(2\tau^2) + \text{constant}$, so MAP estimation is the same as minimizing the negative log-likelihood plus $\theta^2/(2\tau^2)$. The squared penalty added to a loss in machine learning to keep weights small has the same form as this term.

> **Definition:** A **credible interval** is an interval in which, under the posterior, the parameter lies with probability $1 - \alpha$. Its endpoints are usually the $\alpha/2$ and $1 - \alpha/2$ quantiles of the posterior.

The posterior $Beta(9, 5)$ is summarized as follows.

```r
a <- 2 + 7                              # prior Beta(2, 2), 7 H
b <- 2 + 3                              # and 3 T: Beta(9, 5)
a / (a + b)                             # posterior mean
(a - 1) / (a + b - 2)                   # MAP (posterior mode)
qbeta(c(0.025, 0.975), a, b)            # 95% credible interval
1 - pbeta(0.5, a, b)                    # P(p > 0.5 | data)
```

```text
[1] 0.6428571
[1] 0.6666667
[1] 0.3857383 0.8614207
[1] 0.8665771
```

- The **posterior mean** $9/14 = 0.643$ is a weighted average of the maximum likelihood estimate 0.7 and the prior mean 0.5. In general $\frac{\alpha + y}{\alpha + \beta + n} = \frac{n}{\alpha + \beta + n} \cdot \frac{y}{n} + \frac{\alpha + \beta}{\alpha + \beta + n} \cdot \frac{\alpha}{\alpha + \beta}$, here $\frac{10}{14} \times 0.7 + \frac{4}{14} \times 0.5 = 0.643$. The prior carries the weight of $\alpha + \beta = 4$ imaginary trials.
- The **MAP estimate** $8/12 = 0.667$ is the peak of the posterior, the highest point of the blue curve in Figure 2.
- The **95% credible interval** $(0.386, 0.861)$ consists of the 2.5% and 97.5% quantiles of the posterior, obtained with `qbeta()`. It can be read directly as "after seeing the data, $p$ lies in this interval with probability 0.95." As the caution in Section 3.3 of Lecture 6 explains, a frequentist confidence interval cannot be read this way. This probability, however, holds only if the prior $Beta(2, 2)$ and the model are accepted.
- The **posterior probability** $P(p > 0.5 \mid \text{data}) = 0.867$ is the probability of the hypothesis "this coin is biased toward heads." The p-value of a hypothesis test is the probability that the data are this extreme when $H_0$ is true, so its meaning differs from this value, which is a probability of the hypothesis itself.

### 4.5 The Posterior as Data Accumulate

Keeping the proportion of heads at 0.7 while raising the number of tosses to 10, 40, and 160, the posterior that starts from the same prior $Beta(2, 2)$ changes as in Table 3 and Figure 3.

| $n$ | Heads $y$ | Posterior | Posterior mean | Posterior SD | 95% credible interval |
|:-----|:-----|:-----|:-----|:-----|:-----|
| 10 | 7 | $Beta(9, 5)$ | 0.643 | 0.124 | $(0.386, 0.861)$ |
| 40 | 28 | $Beta(30, 14)$ | 0.682 | 0.069 | $(0.539, 0.809)$ |
| 160 | 112 | $Beta(114, 50)$ | 0.695 | 0.036 | $(0.623, 0.763)$ |

*Table 3. Posterior summaries as n grows with the proportion of heads held at 0.7 (prior Beta(2, 2))*

![Figure 3. Posteriors after starting from the prior Beta(2, 2) and seeing data with 70% heads for n = 10, 40, and 160](../../images/Lec09_Posterior-Concentration.png)

*Figure 3. Posteriors after starting from the prior Beta(2, 2) and seeing data with 70% heads for n = 10, 40, and 160*

- The prior's weight $4/(4 + n)$ shrinks, so the posterior mean moves through 0.643, 0.682, and 0.695 toward the maximum likelihood estimate 0.7.
- Each time $n$ is multiplied by 4, the posterior standard deviation roughly halves. This mirrors the standard error of Lecture 6, Section 2.2, which shrinks in proportion to $1/\sqrt{n}$.
- At $n = 160$, the Wald interval of Section 3.5 is $0.7 \pm 1.96 \times 0.0362 = (0.629, 0.771)$, similar to the credible interval $(0.623, 0.763)$. With plenty of data, the prior's influence fades and the conclusions of the two views draw close.

### 4.6 Posterior Predictive Probability and Laplace Smoothing

After the data are seen, the probability that the next single trial succeeds is $p$ averaged over the posterior. This is the law of total probability of Lecture 2, Section 6 applied to a continuous $p$.

```math
P(X_{n+1} = 1 \mid y) = \int_0^1 p\,\pi(p \mid y)\,dp = E(p \mid y) = \frac{\alpha + y}{\alpha + \beta + n}
```

With the uniform prior $Beta(1, 1)$ this probability is $(y + 1)/(n + 2)$, known as **Laplace's rule of succession**. For example, if 20 new parts are inspected and none is defective, the maximum likelihood estimate is $0/20 = 0$, but the rule of succession gives a defect probability of $1/22 \approx 0.045$ for the next part. It avoids concluding from only 20 parts that the defect probability is 0.

For data with $m$ categories in which category $j$ appeared $n_j$ times ($n$ in total), adding one imaginary observation to each category and estimating the probabilities as $(n_j + 1)/(n + m)$ is called **Laplace smoothing**. This is the MAP estimate from the posterior $Dir(n_1 + 2, \ldots, n_m + 2)$ under the prior $Dir(2, \ldots, 2)$, and it keeps every probability away from 0 and 1 [3]. With $m = 2$ it becomes $(y + 1)/(n + 2)$, the same value as the rule of succession. It prevents zero probabilities where there are many categories and few data, so unobserved categories are likely (for example, frequencies of words in documents).

### 4.7 Bayesian Inference for a Normal Mean

Let $x_1, \ldots, x_n$ be observations of $N(\mu, \sigma^2)$ with $\sigma^2$ known. With the prior $N(\mu_0, \tau_0^2)$ for $\mu$, the log of the posterior, up to constants, is as follows.

```math
\log \pi(\mu \mid x) = -\frac{(\mu - \mu_0)^2}{2\tau_0^2} - \frac{1}{2\sigma^2}\sum_{i=1}^{n} (x_i - \mu)^2 + C = -\frac{1}{2}\left(\frac{1}{\tau_0^2} + \frac{n}{\sigma^2}\right)\mu^2 + \left(\frac{\mu_0}{\tau_0^2} + \frac{n\bar{x}}{\sigma^2}\right)\mu + C'
```

This is a quadratic in $\mu$ with a negative coefficient on $\mu^2$, so the posterior is normal. The log density of $N(m, v)$ is $-\mu^2/(2v) + (m/v)\mu + \text{constant}$, so matching coefficients gives the posterior $N(\mu_n, \tau_n^2)$.

```math
\frac{1}{\tau_n^2} = \frac{1}{\tau_0^2} + \frac{n}{\sigma^2}, \qquad \mu_n = \tau_n^2\left(\frac{\mu_0}{\tau_0^2} + \frac{n\bar{x}}{\sigma^2}\right)
```

Calling the reciprocal of a variance the **precision**, the posterior precision is the sum of the prior precision $1/\tau_0^2$ and the data precision $n/\sigma^2$. The quantity $n/\sigma^2$ is the reciprocal of $Var(\bar{X}) = \sigma^2/n$ from Lecture 6, Section 1.3. The posterior mean $\mu_n$ is the average of the prior mean $\mu_0$ and the sample mean $\bar{x}$ weighted by their precisions.

For example, suppose the mean fill $\mu$ (g) of a beverage filling machine is to be estimated. Experience with machines of the same model gives the prior $N(500, 4^2)$, and the standard deviation of fills is known to be $\sigma = 6$. Nine bottles from this machine were weighed, giving $\bar{x} = 506$.

- Posterior precision: $1/16 + 9/36 = 0.0625 + 0.25 = 0.3125$, so $\tau_n^2 = 3.2$ and $\tau_n = 1.789$.
- Posterior mean: $\mu_n = 3.2 \times (500/16 + 9 \times 506/36) = 3.2 \times 157.75 = 504.8$. The data precision is $0.25/0.3125 = 0.8$ of the total, so $0.8 \times 506 + 0.2 \times 500 = 504.8$ gives the same value.
- 95% credible interval: $504.8 \pm 1.96 \times 1.789 = (501.29, 508.31)$.
- Comparison: the confidence interval of Lecture 6, Section 3.2 is $506 \pm 1.96 \times 6/\sqrt{9} = (502.08, 509.92)$. The credible interval is slightly narrower because the prior adds information, and its center is pulled toward 500.

> **Caution:** The prior affects the result. If this machine is in fact calibrated differently from the others, a prior that pulls toward 500 makes the estimate worse. When using a prior, state its basis (past data, measurements of the same kind) and check that the conclusion holds under other priors as well.

---

<br>

## 5. Comparing the Two Views

| Aspect | Maximum likelihood and confidence intervals | Bayesian inference |
|:-----|:-----|:-----|
| Parameter | A fixed unknown constant | A random variable with a probability distribution |
| Information used | Likelihood | Likelihood and prior |
| Point estimate | Maximum likelihood estimate $\hat{\theta}$ | Posterior mean, posterior median, MAP estimate |
| Interval estimate | Confidence interval: if the procedure is repeated, 95% of the intervals cover the true value | Credible interval: given the data, the parameter lies in the interval with probability 0.95 |
| Coin example ($n = 10$) | $\hat{p} = 0.7$, Wald interval $(0.416, 0.984)$ | Posterior mean 0.643, credible interval $(0.386, 0.861)$ |
| With plenty of data | $\hat{\theta}$ approaches the true value, and intervals come from asymptotic normality | The prior's influence fades and results approach those of maximum likelihood |
| Points of care | With small samples, large-sample approximations can be inaccurate | Results depend on the prior, so its basis must be stated |

*Table 4. Comparison of maximum likelihood estimation and Bayesian inference*

The two views are not mutually exclusive. The MAP estimate under a uniform prior is the maximum likelihood estimate, and with plenty of data credible and confidence intervals become nearly the same. When samples are small and trustworthy prior information exists, Bayesian inference puts that information to use; when there is no prior information or it may be disputed, maximum likelihood estimation and confidence intervals demand fewer assumptions.

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| Integrating the likelihood function $L(\theta)$ over $\theta$ gives 1. | **F.** The likelihood is not a probability distribution over $\theta$. In the coin example of Section 2.1, the integral of $L(p)$ is $1/1320$. |
| The $\theta$ that maximizes the log-likelihood is the same as the $\theta$ that maximizes the likelihood. | **T.** The logarithm is increasing, so the two functions order values the same way. |
| The maximum likelihood estimator of the variance of a normal distribution is unbiased. | **F.** It divides by $n$, so $E(\hat{\sigma}^2) = (n-1)\sigma^2/n$. The unbiased estimator is $S^2$, which divides by $n - 1$. |
| With the uniform prior $Beta(1, 1)$, the MAP estimate equals the maximum likelihood estimate. | **T.** $\log \pi(p)$ is constant, so the MAP objective differs from the log-likelihood only by a constant. The mode of the posterior $Beta(y + 1, n - y + 1)$ is $y/n$. |
| As data accumulate, the posterior moves closer to the prior. | **F.** The prior's weight shrinks, and the posterior concentrates near the value the likelihood points to (Section 4.5). |
| A 95% credible interval is an interval in which, given the data, the parameter lies with posterior probability 0.95. | **T.** This is the definition in Section 4.4. The interpretation holds once the prior and the model are accepted. |
| In logistic regression, minimizing the binary cross-entropy loss is the same as maximum likelihood estimation. | **T.** The summed cross-entropy is the negative log-likelihood of the Bernoulli model (Section 3.6). |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Likelihood function | The joint probability viewed as a function of the parameter with the data fixed, $`L(\theta) = \prod f(x_i; \theta)`$. It is not a probability distribution over the parameter and is used to compare parameter values. |
| Log-likelihood | $`\ell(\theta) = \sum \log f(x_i; \theta)`$. It has the same maximizer as the likelihood, is easier to differentiate, and avoids underflow. |
| Maximum likelihood estimator | Found by solving $\ell'(\theta) = 0$. For the Bernoulli distribution $\hat{p} = y/n$, for the Poisson distribution $\hat{\lambda} = \bar{x}$, and for the normal distribution $\hat{\mu} = \bar{x}$ and $`\hat{\sigma}^2 = \frac{1}{n}\sum (x_i - \bar{x})^2`$. |
| Numerical optimization | When no closed form exists, minimize the negative log-likelihood with `optimize()` (one parameter) or `optim()` (several). Watch out for local minima. |
| Properties of maximum likelihood estimators | They have invariance, consistency, and asymptotic normality. The approximate variance is the reciprocal of the Fisher information, $\hat{p}(1-\hat{p})/n$ for the Bernoulli distribution. |
| Loss functions | Binary cross-entropy is the negative log-likelihood of a Bernoulli model, and squared error that of a normal-error model. |
| Posterior | By Bayes' theorem, the posterior is proportional to the product of the likelihood and the prior. |
| Conjugate prior | A prior whose posterior lies in the same family. $Beta(\alpha, \beta)$ with $y$ successes and $n - y$ failures becomes $Beta(\alpha + y, \beta + n - y)$. |
| Summaries of the posterior | The posterior mean is a weighted average of the maximum likelihood estimate and the prior mean. The MAP estimate is the posterior mode, and a credible interval comes from posterior quantiles. |
| Posterior predictive probability | The success probability of the next trial is the posterior mean. With a uniform prior it is $(y + 1)/(n + 2)$, and Laplace smoothing adds one imaginary observation to each category. |
| Normal mean | The posterior precision is the sum of the prior precision and the data precision $n/\sigma^2$, and the posterior mean averages $\mu_0$ and $\bar{x}$ weighted by precision. |
| Two views | The 95% of a confidence interval is a property of the procedure, while the 0.95 of a credible interval is a probability about the parameter. With plenty of data the two results draw close. |

---

<br>

## Self-Check Questions

1. **MLE for the Bernoulli distribution:** A coin tossed 20 times landed heads 5 times. Find the maximum likelihood estimate of $p$, its approximate standard error, and the 95% Wald interval, and check whether the rule of thumb of Lecture 5, Section 6.1 is met.

   <details>
   <summary>Answer</summary>

   $\hat{p} = 5/20 = 0.25$. $SE = \sqrt{0.25 \times 0.75/20} = \sqrt{0.009375} = 0.0968$, so the interval is $0.25 \pm 1.96 \times 0.0968 = (0.060, 0.440)$. Since $n\hat{p} = 5$ and $n(1 - \hat{p}) = 15$ are both at least 5, the rule is met, just at its boundary.

   </details>

2. **Poisson distribution and invariance:** The numbers of bug reports received per day over 5 days were 2, 0, 3, 1, and 4. Assuming the counts follow $Poi(\lambda)$, find the maximum likelihood estimate of $\lambda$ and the maximum likelihood estimate of the probability $P(X = 0) = e^{-\lambda}$ that a day has no reports.

   <details>
   <summary>Answer</summary>

   $\hat{\lambda} = \bar{x} = 10/5 = 2$. By invariance, the estimate of $P(X = 0)$ is $e^{-\hat{\lambda}} = e^{-2} \approx 0.135$.

   </details>

3. **MLE for the exponential distribution:** For the exponential distribution $f(x; \lambda) = \lambda e^{-\lambda x}$ ($x > 0$) of Lecture 5, Section 2, derive the maximum likelihood estimator of $\lambda$, and find the estimate for waiting times of 2, 5, 3, and 6 minutes.

   <details>
   <summary>Answer</summary>

   $\ell(\lambda) = n\log\lambda - \lambda\sum x_i$, so $\ell'(\lambda) = n/\lambda - \sum x_i = 0$ gives $\hat{\lambda} = n/\sum x_i = 1/\bar{x}$. Since $\ell''(\lambda) = -n/\lambda^2 < 0$, it is the maximum. The data average $16/4 = 4$ minutes, so $\hat{\lambda} = 0.25$ (per minute). The mean of the exponential distribution is $1/\lambda$, which agrees with the estimated mean waiting time of 4 minutes.

   </details>

4. **Variance of a normal distribution:** For the data 10, 12, 14, 16, 18, find $\hat{\mu}$, the maximum likelihood estimate of the variance $\hat{\sigma}^2$, and the sample variance $s^2$. Which of the two variance estimators is unbiased?

   <details>
   <summary>Answer</summary>

   $\hat{\mu} = 14$, and the sum of squared deviations is $16 + 4 + 0 + 4 + 16 = 40$. $\hat{\sigma}^2 = 40/5 = 8$ and $s^2 = 40/4 = 10$. The unbiased one is $s^2$; the expected value of $\hat{\sigma}^2$ is $\frac{4}{5}\sigma^2$.

   </details>

5. **Updating a discrete prior:** A coin is fair ($p = 0.5$) with prior probability 0.9 and biased toward heads ($p = 0.8$) with prior probability 0.1. It is tossed 4 times and lands heads every time. Find the posterior probability that the coin is biased.

   <details>
   <summary>Answer</summary>

   The likelihoods are $0.5^4 = 0.0625$ and $0.8^4 = 0.4096$. Multiplying by the priors gives $0.9 \times 0.0625 = 0.05625$ and $0.1 \times 0.4096 = 0.04096$, which sum to $0.09721$. The posterior probability is $0.04096/0.09721 \approx 0.421$. Four observations raised the prior probability 0.1 to 0.421.

   </details>

6. **Beta-binomial update:** Starting from the prior $Beta(1, 1)$, 12 trials gave 9 successes. Find the posterior, the posterior mean, the MAP estimate, and the probability that the next trial succeeds. Compare the MAP estimate with the maximum likelihood estimate.

   <details>
   <summary>Answer</summary>

   The posterior is $Beta(1 + 9, 1 + 3) = Beta(10, 4)$. The posterior mean is $10/14 \approx 0.714$, and the MAP estimate is $(10 - 1)/(10 + 4 - 2) = 9/12 = 0.75$. The success probability of the next trial is the posterior mean, $(9 + 1)/(12 + 2) \approx 0.714$. Because the prior is uniform, the MAP estimate 0.75 equals the maximum likelihood estimate $9/12$.

   </details>

7. **Posterior of a normal mean:** With $\sigma = 15$ known and the prior $N(100, 10^2)$ for $\mu$, the mean of $n = 25$ observations is $\bar{x} = 106$. Find the posterior $N(\mu_n, \tau_n^2)$.

   <details>
   <summary>Answer</summary>

   The prior precision is $1/100 = 0.01$ and the data precision is $25/225 = 0.1111$, so the posterior precision is $0.1211$ and $\tau_n^2 = 8.257$ ($\tau_n = 2.873$). $\mu_n = 8.257 \times (100 \times 0.01 + 106 \times 0.1111) = 8.257 \times 12.778 \approx 105.50$. The data precision is about 92% of the total, so the posterior mean is close to $\bar{x} = 106$.

   </details>

8. **Loss functions and likelihood:** In linear regression, what assumption about the errors makes the estimates that minimize the residual sum of squares equal the maximum likelihood estimates? Explain why using the expression for the negative log-likelihood.

   <details>
   <summary>Answer</summary>

   The errors $\varepsilon_i$ must be assumed independent and normally distributed with a common variance, $N(0, \sigma^2)$. The negative log-likelihood is then $\frac{n}{2}\log(2\pi\sigma^2) + \frac{1}{2\sigma^2}\sum (y_i - \beta_0 - \beta_1 x_i)^2$, and the only part involving $\beta_0, \beta_1$ is the residual sum of squares times the positive number $1/(2\sigma^2)$. The two therefore have the same minimizer.

   </details>

---

<br>

## References

1. C. Piech, "Maximum Likelihood Estimation," in *Probability for Computer Scientists*, Course Reader for Stanford CS109, v0.923, Oct. 2023, accessed Dec. 20, 2026. https://chrispiech.github.io/probabilityForComputerScientists/en/part5/mle/
2. C. Piech, "Beta Distribution," in *Probability for Computer Scientists*, Course Reader for Stanford CS109, v0.923, Oct. 2023, accessed Dec. 20, 2026. https://chrispiech.github.io/probabilityForComputerScientists/en/part4/beta/
3. C. Piech, "Maximum A Posteriori," in *Probability for Computer Scientists*, Course Reader for Stanford CS109, v0.923, Oct. 2023, accessed Dec. 20, 2026. https://chrispiech.github.io/probabilityForComputerScientists/en/part5/map/
