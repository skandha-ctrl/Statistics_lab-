# Observations

## **Normal Distribution**
Parameters:
- Mean ($\mu$) = `0`
- Standard deviation ($\sigma$) = `1`
- Range of $X$ = `-4` to `+4`

Output: **68–95–99.7 Empirical Rule Verification**

| Standard Normal Interval | Probability | Percentage |
| :--- | :---: | :---: |
| $P(-1 < Z < 1)$ | `0.682689` | `68.27%` |
| $P(-2 < Z < 2)$ | `0.954500` | `95.45%` |
| $P(-3 < Z < 3)$ | `0.997300` | `99.73%` |

Observations:
1. The standard normal distribution $N(0, 1)$ is centered at $\mu = 0$ with unit standard deviation $\sigma = 1$.
2. Its probability density curve is bell-shaped and perfectly symmetric about the mean.
3. Approximately `68.27%` of observations fall within $\pm 1\sigma$, `95.45%` within $\pm 2\sigma$, and `99.73%` within $\pm 3\sigma$, confirming the empirical 68–95–99.7 rule.
4. Values beyond $\pm 3\sigma$ account for only `0.27%` of total probability mass, showing how rapidly density decays in the tails.

Effect of varying parameters:
- **Increasing $\mu$:** Translates the entire bell curve horizontally to the right without changing its height or width.
- **Decreasing $\mu$:** Translates the bell curve horizontally to the left.
- **Increasing $\sigma$:** Flattens and widens the curve, dispersing probability further into the tails.
- **Decreasing $\sigma$:** Makes the peak taller and narrower, concentrating values tightly around $\mu$.

---

## **Z-Score Standardization**
Parameters:
- Exam Mean ($\mu$) = `75`
- Exam Standard Deviation ($\sigma$) = `12`
- Evaluated Scores = `60, 75, 90, 100`

Output:

| Exam Score ($X$) | Z-Score ($Z = \frac{X - \mu}{\sigma}$) | Percentile ($\Phi(Z) \times 100\%$) |
| :---: | :---: | :---: |
| 60 | `-1.25` | `10.6%` |
| 75 | `0.00` | `50.0%` |
| 90 | `+1.25` | `89.4%` |
| 100 | `+2.08` | `98.1%` |

**Formula:** $Z = \dfrac{X - \mu}{\sigma}$

Observations:
1. A Z-score expresses how many standard deviations a raw score lies above or below the population mean.
2. A score of `60` yields $Z = -1.25$ ($1.25\sigma$ below the mean), placing the student at the `10.6th` percentile.
3. A score of `75` equals the mean, resulting in $Z = 0.00$ and the exact median (`50.0th` percentile).
4. A score of `90` yields $Z = +1.25$ (`89.4th` percentile), symmetric to `60` around the mean (`10.6% + 89.4% = 100%`).
5. A score of `100` lies `2.08` standard deviations above average, outperforming `98.1%` of test-takers.

Effect of varying parameters:
- **Increasing $\mu$:** Lowers the Z-score and percentile rank of any fixed raw exam score.
- **Decreasing $\mu$:** Raises the Z-score and percentile rank of a fixed score.
- **Increasing $\sigma$:** Shrinks $|Z|$ toward `0`, moving extreme scores closer to the `50th` percentile.
- **Decreasing $\sigma$:** Magnifies $|Z|$, making deviations from the mean more statistically pronounced.

---

## **Exponential Distribution**
Parameter: Rate $\lambda = 1.5$ (Scale $\beta = 1/\lambda = 0.6667$)

Output:

| Statistical Property | Value |
| :--- | :---: |
| Mean ($1/\lambda$) | `0.6667` |
| Variance ($1/\lambda^2$) | `0.4444` |
| $P(X > 2)$ | `0.049787` (`4.98%`) |
| $P(X > 3 \mid X > 1)$ | `0.049787` (`4.98%`) |

Observations:
1. The exponential distribution models the continuous waiting or inter-arrival time between events in a Poisson process.
2. For $\lambda = 1.5$, the theoretical mean waiting time is $1/1.5 = 0.6667$ and the variance is $1/1.5^2 = 0.4444$.
3. The probability of waiting more than 2 units of time is $e^{-1.5 \times 2} = e^{-3} \approx 0.049787$.
4. The conditional probability $P(X > 1 + 2 \mid X > 1) = P(X > 3 \mid X > 1)$ equals `0.049787`, identical to $P(X > 2)$.
5. This exact equality verifies the **memoryless property**: past waiting time does not affect the probability distribution of remaining waiting time.

Effect of varying parameters:
- **Increasing $\lambda$:** Events occur more frequently, so mean waiting time ($1/\lambda$) and variance ($1/\lambda^2$) shrink, and the density curve drops steeply near zero.
- **Decreasing $\lambda$:** Events occur less frequently, increasing average waiting time and stretching the right tail outward.

---

## **Central Limit Theorem (CLT)**
Simulation Setup: `5,000` sample means drawn from $\text{Exp}(\lambda = 1.5)$ (true mean $\mu = 0.6667$) across sample sizes $n \in \{3, 15, 50, 250\}$.

Graph & Numerical Observations:
1. **For $n = 3$ (`Mean = 0.659`):** The histogram of sample means retains noticeable positive (right) skewness inherited from the underlying exponential population, with wide dispersion.
2. **For $n = 15$ (`Mean = 0.666`):** Skewness diminishes substantially and the histogram begins forming a recognizable bell shape.
3. **For $n = 50$ (`Mean = 0.668`):** The sampling distribution is nearly symmetric and closely approximates a normal curve centered near `0.667`.
4. **For $n = 250$ (`Mean = 0.667`):** The distribution becomes very narrow, tall, and tightly concentrated around the true population mean $1/1.5 \approx 0.667$.
5. This visually confirms the **Central Limit Theorem**: regardless of population skewness, the sampling distribution of $\bar{X}$ approaches $N(\mu, \sigma^2/n)$ as $n$ grows.

Effect of varying parameters:
- **Increasing sample size ($n$):** Reduces standard error ($\sigma/\sqrt{n}$), narrows the histogram around $\mu$, and accelerates convergence to normality.
- **Decreasing sample size ($n$):** Increases spread (larger standard error) and preserves the asymmetry of the parent exponential distribution.

---

## **Interactive Web Application Observations (`continuous-probability.html`)**
- The folder includes an interactive web application (**Continuous Probability Distributions: Industry Applications**) featuring three real-world engineering modules:
  1. **Normal Distribution — Manufacturing Quality Control:** Models machined shaft diameters (defaults: $\mu = 10.00\text{ mm}$, $\sigma = 0.05\text{ mm}$, $\text{LSL} = 9.90\text{ mm}$, $\text{USL} = 10.10\text{ mm}$), yielding `95.45%` within-spec yield and `4.55%` expected defect rate ($\pm 2\sigma$ limits) with shaded acceptable and scrap/rework tail regions on an HTML5 Canvas curve.
  2. **Exponential Distribution — Cloud Request Inter-arrival Time:** Models gaps between API requests ($\lambda = 12\text{ req/min} = 0.2\text{ req/sec}$, mean gap $= 5.00\text{ s}$, variance $= 25.00\text{ s}^2$), computing $P(T \le 5\text{ s}) = 63.21\%$, $P(T > 5\text{ s}) = 36.79\%$, and verifying the memoryless conditional probability $P(T > 10\text{ s} \mid T > 5\text{ s}) = 36.79\%$.
  3. **Central Limit Theorem — Warehouse Processing Time:** Models batch-average order picking times ($\mu = 20\text{ min}$, $\sigma = 6\text{ min}$, $n = 36\text{ orders}$), yielding standard error $\text{SE} = 1.000\text{ min}$ and $P(18 \le \bar{X} \le 22) = 95.45\%$, while overlaying reference sampling curves for $n = 4, 16, 36$ to illustrate variance reduction.
