# Observations

## **Binomial Distribution**
Parameters: $n = 20,\ p = 0.35$

Output:
- Mean: `7.0000` (Theoretical: $np = 7.0$)
- Variance: `4.5500` ($np(1 - p)$)
- Second Moment $E[X^2]$: `53.5500` ($\text{Var}(X) + \mu^2 = 4.55 + 49$)
- Skewness: `0.1406`
- $P(X \le 10)$: `0.9468` (94.68%)
- $P(X = 7)$: `0.1844` (18.44%)

Observations:
1. The expected number of successes in 20 independent trials with success probability $0.35$ is `7.0`.
2. The variance of `4.55` measures the spread of the success counts around the mean.
3. The second raw moment $E[X^2] = 53.55$ satisfies the identity $E[X^2] = \sigma^2 + \mu^2$.
4. A small positive skewness (`0.1406`) indicates a slight right tail because $p = 0.35 < 0.5$.
5. Cumulative probability shows a `94.68%` chance of observing 10 or fewer successes, while the modal outcome $X = 7$ has the highest individual probability (`18.44%`).
6. In the PMF bar chart, probability peaks at $x = 7$ (marked by the red dashed mean line) and tapers off symmetrically-ish toward both tails.

---

## **Poisson Distribution**
Parameters: $\lambda \in \{1, 3, 5, 10\}$ with `5,000` simulated samples per parameter (`seed=42`)

Comparison of theoretical and simulated means:

| $\lambda$ | Theoretical Mean ($\lambda$) | Simulated Mean (`N = 5000`) |
| :--- | :---: | :---: |
| 1 | 1.0 | 0.9700 |
| 3 | 3.0 | 3.0136 |
| 5 | 5.0 | 4.9876 |
| 10 | 10.0 | 10.0718 |

Observations:
1. The Poisson distribution models the count of independent events occurring within a fixed interval of time or space at average rate $\lambda$.
2. For a Poisson random variable, both the theoretical mean and variance equal $\lambda$.
3. Across all four values of $\lambda$, the empirical means from 5,000 Monte Carlo draws closely match the theoretical means.
4. For small $\lambda$ ($\lambda = 1$), probability mass concentrates heavily near zero and exhibits strong right skewness.
5. As $\lambda$ increases toward `10`, the PMF curve shifts rightward, spreads out (since variance equals $\lambda$), lowers in peak height, and becomes increasingly bell-shaped and symmetric.

---

## **Geometric Distribution**
Parameter: $p = 0.3$

Output:
- Mean: `3.3333` ($1/p$)
- $P(X = 1)$: `0.3000` (30.00%)
- $P(X > 5)$: `0.16807` (16.81%)

Observations:
1. The geometric distribution models the number of independent Bernoulli trials needed to obtain the first success.
2. With $p = 0.3$, an average of $1 / 0.3 \approx 3.33$ trials is required to observe the first success.
3. The single most probable trial for the first success is always the very first trial, with $P(X = 1) = p = 0.30$.
4. The probability that more than 5 trials are needed before the first success is $(1 - 0.3)^5 = 0.7^5 = 0.16807$ (`16.81%`).
5. The PMF bar chart is strictly monotonically decreasing, decaying exponentially as trial number $x$ grows.

---

## **Effect of Varying Parameters on Graphs**

### **1. Binomial PMF Graph**
- **Varying $n$ (keeping $p$ constant):**
  - Increasing $n$ shifts the mean ($np$) rightward and widens the distribution because variance $np(1-p)$ grows proportionally.
  - For large $n$, the bar chart becomes smoother and more symmetric (approaching a normal curve).
  - Decreasing $n$ compresses the support $[0, n]$ into fewer bars with tighter spread.
- **Varying $p$ (keeping $n$ constant):**
  - Increasing $p$ shifts the peak toward larger success counts; decreasing $p$ shifts it toward zero.
  - When $p = 0.5$, the PMF is perfectly symmetric (`skewness = 0`). For $p < 0.5$ it is right-skewed, and for $p > 0.5$ it is left-skewed.

### **2. Poisson PMF Graph**
- **Increasing $\lambda$:** Increases both mean and variance equally, shifting the peak rightward, widening the horizontal spread, and reducing skewness ($1/\sqrt{\lambda} \to 0$).
- **Decreasing $\lambda$:** Pulls probability mass tightly against $x = 0$, making the distribution narrower, taller at low counts, and strongly right-skewed.

### **3. Geometric PMF Graph**
- **Increasing $p$:** Raises the initial bar at $x = 1$, steepens the exponential decay, and shortens the expected waiting time $1/p$.
- **Decreasing $p$:** Lowers the probability of immediate success, flattens the curve into a long right tail, and increases the average number of trials required.

---

## **Interactive Web Application Observations (`index.html`)**
- The folder also includes an interactive single-page web application (**Discrete Probability Distributions | AIML Lab**) covering the **Binomial** ($n=20, p=0.35$), **Poisson** ($\lambda=5, x=3$), and **Geometric** ($p=0.35$) modules.
- Each module validates parameter bounds in real time, computes five summary statistics (**Mean**, **Variance**, **Standard Deviation**, **Second Moment $E[X^2]$**, and **Skewness**), provides dedicated **PMF** ($P(X=k)$) and **CDF** ($P(X \le k)$, $P(X > k)$) calculators with substituted mathematical expressions, and renders an interactive bar chart with a dashed mean ($\mu$) reference line and hover tooltips.
