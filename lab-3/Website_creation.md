# Prompts and Observations for the Continuous Probability Web Application (`continuous-probability.html`)

## Web Application: `./continuous-probability.html` (GitHub Pages: `https://skandha-ctrl.github.io/Statistics_lab-/lab-3/continuous-probability.html`)

---

### Module 1: Application Shell & Home Page (`#/home`)
- **Design & Routing:** Built as a responsive, zero-dependency HTML5/CSS3/Canvas single-page application titled **Continuous Probability Distributions: Industry Applications** with hash-based routing (`#/home`, `#/normal`, `#/exponential`, `#/clt`).
- **Structure of Every Module:**
  1. Industry problem statement
  2. Validated interactive input parameters
  3. Substituted mathematical formulas with units
  4. Real-time calculated probability readouts (decimal and percentage)
  5. High-DPI HTML5 `<canvas>` dynamic density visualization with shaded regions
  6. Plain-language engineering interpretation

---

### Module 2: Normal Distribution — Manufacturing Quality Control (`#/normal`)
- **Industry Scenario:** A bearing plant machines shafts to a nominal diameter of `10.00 mm`. Natural machining variation follows $X \sim N(\mu, \sigma^2)$, and parts outside `[LSL, USL]` are rejected as scrap (too thin) or rework (too thick).
- **Default Parameters:**
  - Mean $\mu = 10.00\text{ mm}$
  - Standard deviation $\sigma = 0.05\text{ mm}$
  - Lower Specification Limit $\text{LSL} = 9.90\text{ mm}$ ($z_{\text{LSL}} = -2.000$)
  - Upper Specification Limit $\text{USL} = 10.10\text{ mm}$ ($z_{\text{USL}} = +2.000$)
  - Selected diameter $x = 10.00\text{ mm}$
- **Calculated Default Outputs:**
  - Probability density at $x = 10.00\text{ mm}$: $f(10.00) = 7.9788\text{ /mm}$
  - Within specification $P(9.90 \le X \le 10.10)$: `95.45%` (`0.9545`)
  - Below LSL (scrap) $P(X < 9.90)$: `2.28%` (`0.0228`)
  - Above USL (rework) $P(X > 10.10)$: `2.28%` (`0.0228`)
  - Expected Defective Rate: `4.55%` (`0.0455`)
- **Interactive Observations:**
  - Shifting $\mu$ toward either tolerance limit (machine drift) asymmetrically inflates one defective tail and raises overall defect rate.
  - Increasing $\sigma$ (tool wear) flattens the bell curve and expands both scrap and rework tails simultaneously.

---

### Module 3: Exponential Distribution — Cloud Request Inter-arrival Time (`#/exponential`)
- **Industry Scenario:** A cloud API receives requests following a constant-rate Poisson arrival process at rate $\lambda$ requests per minute. Traffic engineers model the continuous gap $T$ *between* consecutive requests (inter-arrival time, not server response latency) to tune autoscaling and idle timeouts.
- **Default Parameters:**
  - Arrival rate $\lambda = 12\text{ req/min} = 0.2000\text{ req/sec}$
  - Main threshold $t = 5\text{ sec}$
  - Conditional thresholds $t_1 = 5\text{ sec}$, $t_2 = 10\text{ sec}$
- **Calculated Default Outputs:**
  - Mean inter-arrival gap $E[T] = 1/\lambda$: `5.00 sec`
  - Variance $\text{Var}(T) = 1/\lambda^2$: `25.00 sec²`
  - $P(T \le 5\text{ s}) = 1 - e^{-0.2 \times 5} = 1 - e^{-1}$: `63.21%` (`0.6321`)
  - $P(T > 5\text{ s}) = e^{-1}$: `36.79%` (`0.3679`)
  - Conditional probability $P(T > 10\text{ s} \mid T > 5\text{ s}) = e^{-0.2 \times (10 - 5)}$: `36.79%` (`0.3679`)
- **Interactive Observations:**
  - Demonstrates the **memoryless property** directly: having already waited `5 s` without a request, the probability of waiting at least `5 s` more (`t₂ = 10 s`) is still `36.79%`, identical to $P(T > 5\text{ s})$ from scratch.
  - Increasing $\lambda$ compresses mean gap and pulls the exponential curve steeply toward `0 sec`.

---

### Module 4: Central Limit Theorem — Warehouse Processing Time (`#/clt`)
- **Industry Scenario:** Individual order pick-and-pack times in a fulfilment warehouse are heavily right-skewed with mean $\mu$ and standard deviation $\sigma$. Operations managers schedule work in batches of $n$ orders, relying on the CLT: $\bar{X} \approx N(\mu, \sigma^2/n)$.
- **Default Parameters:**
  - Population mean $\mu = 20.0\text{ min}$
  - Population standard deviation $\sigma = 6.0\text{ min}$
  - Batch sample size $n = 36\text{ orders}$
  - Batch-average thresholds $\bar{x}_1 = 18.0\text{ min}$, $\bar{x}_2 = 22.0\text{ min}$
- **Calculated Default Outputs:**
  - Mean of sampling distribution $\mu_{\bar{X}}$: `20.00 min`
  - Standard error $\text{SE} = \sigma/\sqrt{n} = 6/\sqrt{36}$: `1.000 min`
  - Variance of sampling distribution $\sigma^2/n = 36/36$: `1.000 min²`
  - $P(\bar{X} < 18.0\text{ min})$ ($z_1 = -2.000$): `2.28%` (`0.0228`)
  - $P(18.0 \le \bar{X} \le 22.0\text{ min})$: `95.45%` (`0.9545`)
  - Service-level risk $P(\bar{X} > 22.0\text{ min})$ ($z_2 = +2.000$): `2.28%` (`0.0228`)
- **Interactive Observations:**
  - The canvas simultaneously plots dashed reference curves for $n = 4$ ($\text{SE} = 3.0$), $n = 16$ ($\text{SE} = 1.5$), and $n = 36$ ($\text{SE} = 1.0$) alongside the active $n$ curve, clearly showing how larger batch sizes shrink standard error and concentrate batch averages tightly around `20 min`.
