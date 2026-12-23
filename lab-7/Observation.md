# Lab 7 — Observations: Student's t-Test & Chi-Square Tests

## 1. One-Sample t-Test
- Testing a small sample of $n = 12$ scores ($\bar{x} = 72.6667$, $s = 4.3970$, $\text{df} = 11$) against the hypothesized population mean $\mu_0 = 70$ yields $t = 2.1009$ and $p = 0.0595$.
- Since $p = 0.0595 > 0.05$, we **fail to reject $H_0$** at the $5\%$ significance level. Although the sample mean is $2.67$ points above $70$, the evidence is just short of statistical significance for this small sample size.

## 2. Independent Two-Sample t-Test
- Comparing Group A and Group B (equal variances assumed) produces $t = 2.8649$ and $p = 0.0103$.
- Because $p = 0.0103 < 0.05$, we **reject $H_0$** and conclude that there is a statistically significant difference between the mean scores of the two groups.

## 3. Paired t-Test
- Comparing paired before-and-after measurements ($n = 10$ pairs) gives a mean difference of $-7.1000$, $t = -22.5780$, and one-tailed $p < 0.0001$.
- Since $p < 0.05$, we **reject $H_0$**. The consistent reduction across all paired observations demonstrates a highly significant treatment effect.

## 4. Chi-Square Goodness-of-Fit Test (Dice Fairness)
- Testing $300$ dice rolls (`[52, 48, 45, 55, 60, 40]`) against uniform expected frequencies ($50$ per face) yields $\chi^2 = 5.1600$ ($\text{df} = 5$, critical value $= 11.0705$, $p = 0.3967$).
- Because $\chi^2 = 5.1600 < 11.0705$ ($p = 0.3967 > 0.05$), we **fail to reject $H_0$** — the observed roll frequencies are consistent with a fair die.

## 5. Chi-Square Test of Independence (Vaccine vs. Infection)
- Analyzing the $2 \times 2$ contingency table yields $\chi^2 = 20.2800$ ($\text{df} = 1$, $p < 0.0001$) and Cramér's $V = 0.2252$.
- Since $p < 0.05$, we **reject $H_0$** and conclude that vaccination status and infection outcome are statistically dependent, with a moderate association strength ($V = 0.2252$).

## 6. t-Distribution Visualization Takeaway
- As degrees of freedom increase ($\text{df} = 2 \to 5 \to 30$), the Student's $t$-distribution has progressively lighter tails and converges closely to the standard normal ($Z$) distribution.
