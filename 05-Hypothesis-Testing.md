TUT/HW Topics
1. [The null hypothesis [and alternative hypothesis]](https://github.com/BardyBard/STA130_ChatGPT/wiki/05-Hypothesis-Testing#null-hypothesis)
2. [Hypothesis testing using simulation](https://github.com/BardyBard/STA130_ChatGPT/wiki/05-Hypothesis-Testing#one-sided-vs-two-sided-hypothesis-test)
3. P-value
4. One-sided vs two-sided hypothesis test

# TUT/HW Topics

## Null hypothesis and alternative hypothesis

Hypothesis testing is a fundamental concept in statistics, used extensively across various fields. It provides a methodical approach to making inferences or decisions about a population based on sample data by determining whether there is enough evidence in a sample of data to infer that a certain condition holds true for the entire population. In essence, hypothesis testing allows researchers to make probabilistic statements about [population parameters](https://github.com/pointOfive/STA130_ChatGPT/wiki/03-Data-Visualization#statistics-estimate-parameters).

The null hypothesis is a fundamental concept in statistics that represents a default position that there is no effect or no difference. It is denoted as $H_0$. It provides a baseline against which the alternative hypothesis ($H_1$ or $H_a$) is tested. The null hypothesis is assumed to be true until there is sufficient evidence to suggest otherwise.

Mathematically, if we are comparing the means of two groups, the null hypothesis can be written as:
```math
\Large H_0: \mu_1 = \mu_2
```
Where $\mu_1$ and $\mu_2$ are the population means of the two groups.

### Two-sided vs one-sided hypothesis test

The alternative hypothesis can take different forms depending on the research question. A two-tailed test is used when we are interested in detecting any significant difference from the null hypothesis, regardless of the direction. This means that we are testing for the possibility of an effect in both directions — either greater than or less than a certain value. A one-tailed test is used when we are specifically interested in detecting an effect in one direction only. This means we have a directional hypothesis and are only looking for evidence of an effect greater than or less than a certain value, not both.

Two-sided (two-tailed): Suggests that there is a difference, but does not specify the direction of the difference. Such as:
```math
\Large H_1: \mu_1 \neq \mu_2
```
One-sided (one-tailed): Suggests that there is a difference in a specific direction. Such as:
```math
\Large H_1: \mu_1 > \mu_2 \quad\text{ or }\quad H_1: \mu_1 < \mu_2
```


## P-value

_**A p-value is the probability of obtaining test results at least as extreme as the observed data, assuming that the null hypothesis is true.**_

The p-value is a measure of strength of the evidence against $H_0$. The lower the p-value the stronger the evidence against the null hypothesis. We do not prove $H_0$ false, we instead give evidence against the $H_0$. 
    > "We reject the null hypothesis with a p-value of abc, meaning we have xyz evidence against the null hypothesis"
We do not prove $H_0$ is true, we instead do not have evidence to reject $H_0$
    > "We fail to reject the null hypothesis with a p-value of abc"

|p-value|Evidence|
|-|-|
|$$p > 0.1$$|No evidence against the null hypothesis|
|$$0.1 \ge p > 0.05$$|Weak evidence against the null hypothesis|
|$$0.05 \ge p > 0.01$$|Moderate evidence against the null hypothesis|
|$$0.01 \ge p > 0.001$$|Strong evidence against the null hypothesis|
|$$0.001 \ge p$$|Very strong evidence against the null hypothesis|


Steps in Hypothesis Testing

Formulate the Null Hypothesis (H₀): This hypothesis states that there is no effect or no difference.
Formulate the Alternative Hypothesis (H₁): This hypothesis states that there is an effect or a difference.
Collect Data and Perform the Test: Use statistical methods to test the null hypothesis.
Make a Decision: Based on the statistical analysis, decide whether to accept or reject the null hypothesis.
Example

Suppose we want to test if a coin is fair. Our hypotheses would be:

H₀: The coin is fair (i.e., the probability of heads is 0.5).
H₁: The coin is not fair (i.e., the probability of heads is not 0.5).
We would then flip the coin many times, collect the data, and use a statistical test to determine whether to accept or reject the null hypothesis.