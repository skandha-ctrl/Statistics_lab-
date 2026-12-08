# Industry Use Cases for Discrete Probability Distributions (`index.html`)

## Web Application: `./index.html` (GitHub Pages: `https://skandha-ctrl.github.io/Statistics_lab-/lab-2/`)

---

### CASE 1: Manufacturing Quality Control — Analyzing Defective Products on a Production Line

#### 1. Open the Binomial Module in the Web Application
Opening `index.html` loads the **Discrete Probability Distributions | AIML Lab** interface with top navigation tabs for **Home**, **Binomial**, **Poisson**, and **Geometric**.

#### 2. Configure Inspection Batch Parameters ($n = 20,\ p = 0.05$)
For a batch of `20` manufactured items where each unit independently has a `5%` defect probability (`p = 0.05`), entering `n = 20` and `p = 0.05` updates the summary statistics and PMF chart automatically.

#### 3. Numerical Results for $n = 20,\ p = 0.05$ (and $k = 2$)

| Metric | Formula | Calculated Value |
| :--- | :--- | :---: |
| Mean ($\mu$) | $np$ | `1.0000` |
| Variance ($\sigma^2$) | $np(1 - p)$ | `0.9500` |
| Standard Deviation ($\sigma$) | $\sqrt{np(1 - p)}$ | `0.9747` |
| Second Moment ($E[X^2]$) | $\sigma^2 + \mu^2$ | `1.9500` |
| Skewness | $(1 - 2p)/\sigma$ | `0.9234` |
| $P(X = 2)$ | $\binom{20}{2}(0.05)^2(0.95)^{18}$ | `0.188677` (`18.87%`) |
| $P(X \le 2)$ | $\sum_{i=0}^{2} P(X = i)$ | `0.924516` (`92.45%`) |
| $P(X > 2)$ | $1 - P(X \le 2)$ | `0.075484` (`7.55%`) |

#### 4. Shift When Defect Rate Doubles ($p = 0.05 \rightarrow p = 0.10$)
Changing `p` from `0.05` to `0.10` (with `n = 20`):
- **Rightward Shift (Mean Doubles):** Expected defects double from $E[X] = 1.0$ to $E[X] = 2.0$, shifting the peak of the PMF rightward.
- **Wider Dispersion (Variance Nearly Doubles):** Variance increases from $20(0.05)(0.95) = 0.95$ to $20(0.10)(0.90) = 1.80$, flattening the distribution across larger defect counts and reducing skewness from `0.9234` to `0.5963`.

#### 5. Poisson Approximation for High-Volume Inspection ($n = 100,\ p = 0.05 \approx \text{Poisson}(\lambda = 5)$)
Comparing `Binomial(n = 100, p = 0.05)` against `Poisson(λ = 5)` ($\lambda = np = 5$):

| Defect Count ($k$) | Binomial $(n=100, p=0.05)$ | Poisson $(\lambda = 5)$ |
| :---: | :---: | :---: |
| 0 | `0.005921` | `0.006738` |
| 2 | `0.081182` | `0.084224` |
| 5 (Mean) | `0.180018` | `0.175467` |
| $P(X \le 5)$ | `0.615999` | `0.615961` |

The Poisson module closely approximates the Binomial probabilities while requiring only a single rate parameter $\lambda = 5$ (`Mean = 5.0000`, `Variance = 5.0000`, `Skewness = 0.4472`).

#### 6. Geometric Waiting-Time Analysis ($p = 0.05$)
Entering `p = 0.05` in the **Geometric** module models the number of units inspected until the first defective item is found:
- **Expected inspections to first defect:** $E[X] = 1 / 0.05 = 20.0000$ units (`Variance = 380.0000`, `Std. Dev. = 19.4936`).
- **Trial probabilities:**
  - $P(X = 1) = 0.050000$ (`5.00%`)
  - $P(X = 2) = 0.047500$ (`4.75%`)
  - $P(X = 3) = 0.045125$ (`4.51%`)
  - $P(X \le 5) = 0.226219$ (`22.62%` chance of finding a defect within the first 5 units)
  - $P(X > 20) = (0.95)^{20} = 0.358486$ (`35.85%` chance of passing 20 consecutive inspections defect-free)

#### 7. Quality-Control Process Inference
1. **Batch Acceptance (Binomial):** Under normal operating conditions (`p = 0.05`), `92.45%` of 20-unit batches contain at most 2 defects; observing 4 or more defects (`P(X >= 4) = 1.59%`) is a strong statistical signal of machine degradation.
2. **Continuous Line Monitoring (Poisson):** For large inspection lots (`n >= 100`, small `p`), `Poisson(λ = np)` provides an accurate real-time defect-rate model.
3. **Sampling Cadence (Geometric):** Inspectors will test `20` items on average before encountering a defective unit, though the strictly decreasing geometric curve shows early detections remain individually more probable than any single late trial.

---

### CASE 2: Cloud Operations and Cybersecurity Monitoring

#### 1. Baseline Telemetry Parameters (12 intervals of 10 minutes each)
- Total API Requests = `1,200` (`100` requests per 10-minute window)
- Total Failed Requests = `27` $\implies$ Baseline failure probability $p = 27 / 1200 = 0.0225$ (`2.25%`)
- Total Security Alerts = `36` $\implies$ Average alert arrival rate $\lambda = 36 / 12 = 3.0$ alerts per 10-minute interval

#### 2. API Request Failures — Binomial Module ($n = 100,\ p = 0.0225$)
- **Summary Statistics:** `Mean = 2.2500`, `Variance = 2.1994`, `Std. Dev. = 1.4830`, `Skewness = 0.6439`.
- **Key Probabilities:**
  - $P(X = 3) = 0.201725$ (`20.17%` chance of exactly 3 failed requests)
  - $P(X \le 5) = 0.974689$ (`97.47%` chance of 5 or fewer failures)
  - $P(X > 5) = 0.025311$ (`2.53%` chance of exceeding 5 failures)

#### 3. Security Alert Counts — Poisson Module ($\lambda = 3$)
- **Summary Statistics:** `Mean = 3.0000`, `Variance = 3.0000`, `Std. Dev. = 1.7321`, `Second Moment = 12.0000`, `Skewness = 0.5774`.
- **Alert Count Distribution:**

| Alerts ($k$) | $P(X = k)$ | $P(X \le k)$ | $P(X > k)$ |
| :---: | :---: | :---: | :---: |
| 0 | `0.049787` (`4.98%`) | `0.049787` | `0.950213` |
| 1 | `0.149361` (`14.94%`) | `0.199148` | `0.800852` |
| 2 | `0.224042` (`22.40%`) | `0.423190` | `0.576810` |
| 3 | `0.224042` (`22.40%`) | `0.647232` | `0.352768` |
| 5 | `0.100819` (`10.08%`) | `0.916082` | `0.083918` |
| 6 | `0.050409` (`5.04%`) | `0.966491` | `0.033509` |

- **Comparing $\lambda = 2,\ 3,\ 5$:** As average alert rate grows from `2` to `5`, the PMF shifts right, spreads wider ($\sigma$ rises from `1.4142` to `2.2361`), and becomes more symmetric (`skewness` drops from `0.7071` to `0.4472`).

#### 4. Request Retry Policy — Geometric Module ($p = 0.80$)
When an automated retry succeeds independently with probability $p = 0.80$:
- **Mean attempts to succeed:** $E[X] = 1 / 0.80 = 1.2500$ attempts (`Variance = 0.3125`).
- $P(X = 1) = 0.800000$ (`80.00%` succeed on first attempt)
- $P(X = 2) = 0.160000$ (`16.00%` succeed on second attempt)
- $P(X = 3) = 0.032000$ (`3.20%` succeed on third attempt)
- **Cumulative resolution within 3 attempts:** $P(X \le 3) = 0.992000$ (`99.20%`); residual failure probability $P(X > 3) = (0.2)^3 = 0.008000$ (`0.80%`).

#### 5. Operational Interpretation
1. **Failure Anomaly Detection (Binomial):** Because $>5$ failed requests per 100 calls occurs only `2.53%` of the time under normal load, triggering an automated health check at $\ge 6$ failures catches genuine service regressions quickly.
2. **SIEM Alert Thresholding (Poisson):** Setting an escalation threshold at $\ge 6$ or $\ge 7$ alerts per 10-minute window (`8.39%` or `3.35%` tail probability) balances low false-alarm fatigue against rapid incident response.
3. **Retry Cap Sizing (Geometric):** Since `99.2%` of recoverable requests succeed within 3 tries, capping retries at `3` prevents retry storms during downstream outages without hurting user reliability.
