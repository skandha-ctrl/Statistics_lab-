# Prompts and Architecture Used to Create the Discrete Probability Web Application (`index.html`)

## Application Overview
`index.html` is a standalone, dependency-free educational web application (**Discrete Probability Distributions | AIML Lab**) built for undergraduate AIML laboratory exploration of the **Binomial**, **Poisson**, and **Geometric** probability distributions.

---

### 1. Application Shell & Navigation
- **Prompt Objective:** Build a clean, distraction-free single-page educational web app titled **Discrete Probability Distributions** with header navigation across four views: **Home**, **Binomial**, **Poisson**, and **Geometric**.
- **What the Program Does:**
  - Uses lightweight client-side view switching (`navigate(pageId)`) with zero external JS/CSS frameworks.
  - Presents a **Home** overview comparing the three distributions alongside quick-launch module cards.

---

### 2. Binomial Distribution Module
- **Inputs & Defaults:** Number of trials `n = 20` ($1 \le n \le 200$, integer), probability of success `p = 0.35` ($0 \le p \le 1$).
- **Statistical Cards Computed:**
  - Mean: $\mu = np$ (`7.0000` at defaults)
  - Variance: $\sigma^2 = np(1 - p)$ (`4.5500` at defaults)
  - Standard Deviation: $\sigma = \sqrt{np(1 - p)}$ (`2.1331`)
  - Second Moment: $E[X^2] = \sigma^2 + \mu^2$ (`53.5500`)
  - Skewness: $(1 - 2p) / \sqrt{np(1 - p)}$ (`0.1406`)
- **Calculators & Visualization:**
  - Computes exact PMF values iteratively using the stable recurrence $P(k) = P(k-1) \cdot \frac{n - k + 1}{k} \cdot \frac{p}{1 - p}$ to avoid factorial overflow.
  - **PMF Calculator:** Evaluates $P(X = k) = \binom{n}{k} p^k (1-p)^{n-k}$, displays the combinatoric coefficient $\binom{n}{k}$, highlights bar `k` on the chart, and writes a plain-English interpretation.
  - **CDF Calculator:** Computes both $P(X \le k)$ and complement $P(X > k) = 1 - P(X \le k)$.
  - **Dynamic Bar Chart:** Plots $X = 0, 1, \dots, n$ with a vertical dashed mean line ($\mu$) and interactive hover tooltips (`X = k`, `P(X = k)`).

---

### 3. Poisson Distribution Module
- **Inputs & Defaults:** Average rate $\lambda = 5$ ($0 < \lambda \le 200$) and highlighted occurrence count `x = 3` ($x \ge 0$, integer).
- **Statistical Cards Computed:**
  - Mean: $\lambda$ (`5.0000`)
  - Variance: $\lambda$ (`5.0000`)
  - Standard Deviation: $\sqrt{\lambda}$ (`2.2361`)
  - Second Moment: $E[X^2] = \lambda^2 + \lambda$ (`30.0000`)
  - Skewness: $1 / \sqrt{\lambda}$ (`0.4472`)
- **Calculators & Visualization:**
  - Evaluates $P(X = k) = \dfrac{e^{-\lambda}\lambda^k}{k!}$ in log-space (with Stirling's approximation for $k > 170$ and exact `BigInt` factorials for $k \le 20$).
  - Automatically scales the chart domain up to $\max(10, \lceil \lambda + 4\sqrt{\lambda} \rceil)$ (capped at `200`) so $>99.99\%$ of probability mass is visible, complete with mean reference line ($\mu = \lambda$), PMF calculator, and CDF calculator.

---

### 4. Geometric Distribution Module
- **Inputs & Defaults:** Probability of success `p = 0.35` ($0 < p \le 1$), trial query `k = 3` ($k \ge 1$, integer).
- **Statistical Cards Computed:**
  - Mean: $1/p$ (`2.8571` at $p = 0.35$)
  - Variance: $(1 - p)/p^2$ (`5.3061` at $p = 0.35$)
  - Standard Deviation: $\sqrt{1 - p}/p$ (`2.3035`)
  - Second Moment: $E[X^2] = \text{Var}(X) + \mu^2$ (`13.4694`)
  - Skewness: $(2 - p)/\sqrt{1 - p}$ (`2.0466`)
- **Calculators & Visualization:**
  - Implements $P(X = k) = (1 - p)^{k - 1} p$ for PMF and closed-form tail probability $P(X > k) = (1 - p)^k$ alongside $P(X \le k) = 1 - (1 - p)^k$ for CDF.
  - Dynamically selects the plotted trial range to capture at least `99.9%` of total probability mass and reports the exact remaining tail $(1 - p)^n$.
