# Lab 6 — Observations: Sampling Distributions, Confidence Intervals, and Z-Tests

## 1. Sampling Distribution & Standard Error
- As the sample size $n$ increases from $5$ to $100$, the spread of the sampling distribution of the sample mean ($\bar{X}$) narrows noticeably, confirming the inverse square-root relationship $\text{SE} = \sigma / \sqrt{n}$.
- Across all tested sample sizes ($n = 5, 10, 30, 50, 100$), the simulated standard errors from $3{,}000$ repeated samples closely match the theoretical values (e.g., at $n = 5$, theoretical $\text{SE} = 4.4721$ vs. simulated $4.4094$; at $n = 100$, theoretical $\text{SE} = 1.0000$ vs. simulated $1.0141$).
- In the histogram, larger sample sizes produce taller, more sharply peaked curves centered tightly around the true population mean ($\mu = 50$).

## 2. Confidence Intervals (CI)
- For a random sample of size $n = 100$ with sample mean $\bar{x} = 49.3693$ and $\text{SE} = 1.0$:
  - **90% CI:** $(47.7243, 51.0143)$ — Width = $3.2900$
  - **95% CI:** $(47.4093, 51.3293)$ — Width = $3.9200$
  - **99% CI:** $(46.7933, 51.9453)$ — Width = $5.1520$
- Higher confidence levels require larger critical $z$-values ($1.645 \to 1.960 \to 2.576$), which directly widens the interval—illustrating the trade-off between confidence and precision.
- All three intervals successfully capture the true population mean $\mu = 50$.

## 3. One-Sample Z-Test for Mean
- Testing $H_0: \mu = 50$ against a two-sided alternative using a sample of $n = 50$ drawn from $\mathcal{N}(52, 10^2)$ yields $Z = 0.4579$ and $p = 0.6470$.
- Since $p = 0.6470 \ge 0.05$, we **fail to reject $H_0$**.
- Even though the sample was generated from a distribution with true mean $52 \neq 50$, the combination of moderate sample size ($n = 50$) and relatively large standard deviation ($\sigma = 10$) led to a Type II error (insufficient statistical power to detect the $2$-unit shift in this particular draw).

## 4. One-Sample Z-Test for Proportion
- With $x = 90$ successes out of $n = 200$ trials ($\hat{p} = 0.45$) tested against $p_0 = 0.40$, the test produces $Z = 1.4434$ and $p = 0.1489$.
- Because $p = 0.1489 > 0.05$, there is not enough statistical evidence at the $5\%$ significance level to conclude that the true population proportion differs from $0.40$.

## 5. Overall Takeaway
- Increasing sample size reduces sampling variability ($\text{SE}$), narrows confidence intervals, and improves the ability of hypothesis tests to detect real differences from the null value.
