# Observations

## **Linear Fit**
Parameters:
- $X$ range: `1` to `10` (`20` evenly spaced points)
- True underlying model: $y = 2.5x + 1.8 + \varepsilon$, with Gaussian noise $\varepsilon \sim N(0, 5^2)$ (`seed=42`)

Output:
- Fitted Equation: `y = 1.4490x + 6.7238`
- Coefficient of Determination: `R² = 0.5344`

Observations:
1. Using the Least Squares Normal Equations, a straight line is fitted to the noisy linear dataset.
2. The positive slope (`1.4490`) captures the upward trend of $Y$ with respect to $X$, while the intercept (`6.7238`) estimates $Y$ at $X = 0$.
3. Because heavy random noise ($\sigma = 5$) was added, the estimated parameters deviate from the true generating parameters ($a = 2.5, b = 1.8$).
4. An $R^2$ of `0.5344` indicates that `53.44%` of the variance in $Y$ is explained by the linear model, while the remaining `46.56%` is due to random scatter around the line.

Effect of varying parameters:
- **Increasing noise ($\sigma$):** Scatters observations further from the trend line, increasing residual error and lowering $R^2$.
- **Decreasing noise ($\sigma \to 0$):** Pulls data points onto the line, driving $R^2 \to 1.0000$ and recovering the exact true slope and intercept.
- **Increasing slope ($a$):** Steepens the fitted regression line.
- **Changing intercept ($b$):** Shifts the line vertically without altering its tilt.

---

## **Quadratic Fit**
Parameters:
- $X$ range: `-3` to `+3` (`25` points)
- True relationship: $y = 1.5x^2 - 2x + 3 + \varepsilon$, with noise $\varepsilon \sim N(0, 1^2)$

Output:
- Fitted Equation: `y = 1.5108x² - 2.0773x + 2.7127`
- Coefficient of Determination: `R² = 0.9765`

Observations:
1. A second-degree polynomial is fitted using `np.polyfit(x2, y2, 2)`, producing a U-shaped parabolic curve.
2. The positive leading coefficient (`1.5108`) confirms that the parabola opens upward, closely matching the true value of `1.5`.
3. All three estimated coefficients closely recover the true polynomial parameters (`1.5`, `-2.0`, `3.0`).
4. The high $R^2$ value (`0.9765`) shows that the quadratic curve accounts for `97.65%` of total variation in the dataset.

Effect of varying parameters:
- **Increasing the $x^2$ coefficient:** Makes the parabola narrower and steeper.
- **Changing sign of the $x^2$ coefficient to negative:** Flips the parabola to open downward.
- **Changing the linear ($x$) coefficient:** Shifts the horizontal and vertical position of the vertex.
- **Changing the constant term:** Translates the entire parabola vertically.

---

## **Exponential Fit**
Parameters:
- $X$ range: `0` to `3` (`20` points)
- True relationship: $y = 2.0 \cdot e^{0.8x} + \varepsilon$, with noise $\varepsilon \sim N(0, 0.5^2)$
- Linearization used: $\ln(y) = \ln(a) + bx$

Output:
- Fitted Equation: `y = 1.8999 • e^(0.8231x)`
- Coefficient of Determination: `R² = 0.9943`

Observations:
1. By taking the natural logarithm of $y$, the nonlinear exponential model $y = a e^{bx}$ is transformed into a linear regression problem in $\ln(y)$ versus $x$.
2. Back-transforming the intercept via $a = e^{c_0}$ gives the initial scale factor `1.8999` (true: `2.0`), and the slope gives the growth rate `0.8231` (true: `0.8`).
3. The curve rises rapidly as $X$ increases, accurately tracking exponential growth.
4. With `R² = 0.9943` (`99.43%` variance explained), the exponential model achieves the strongest fit among the four baseline experiments.

Effect of varying parameters:
- **Increasing growth rate ($b > 0$):** Causes steeper, faster upward acceleration.
- **Setting $b < 0$:** Converts exponential growth into exponential decay approaching zero asymptotically.
- **Varying scale factor ($a$):** Multiplies all predicted heights proportionally and sets the y-intercept at $x = 0$.

---

## **Power Fit**
Parameters:
- $X$ range: `0.5` to `5.0` (`20` points)
- True relationship: $y = 1.5 \cdot x^{2.3} + \varepsilon$, with noise $\varepsilon \sim N(0, 0.5^2)$
- Log-log linearization used: $\ln(y) = \ln(a) + b \ln(x)$

Output:
- Fitted Equation: `y = 2.0010 • x^2.0478`
- Coefficient of Determination: `R² = 0.9831`

Observations:
1. Applying logarithms to both $X$ and $Y$ linearizes the power law $y = a x^b$ so ordinary linear polyfit can estimate $b$ and $\ln(a)$.
2. The fitted exponent `2.0478` and scaling constant `2.0010` capture the strong super-linear rise across $X \in [0.5, 5]$.
3. Minor differences from the true parameters (`1.5` and `2.3`) arise because additive noise at small $X$ values is amplified under log transformation.
4. Despite log-scale sensitivity near small $X$, the model explains `98.31%` (`R² = 0.9831`) of the variance on the original scale.

Effect of varying parameters:
- **Increasing exponent ($b$):** Produces much steeper curvature for $X > 1$.
- **Setting $b = 1$:** Reduces the power curve to a straight line through the origin ($y = ax$).
- **Note on domain:** Log-log linearization requires strictly positive values ($x > 0$ and $y > 0$); additive noise driving any $y_i \le 0$ makes $\ln(y_i)$ undefined (`NaN`).

---

## **Visualization – 2×2 Comparison of Curve Fitting Models**
Graph Observations:
1. **Top-Left (Linear Fit):** Blue scatter points show noticeable spread around the red regression line, with green dashed vertical segments explicitly illustrating the residuals ($y_i - \hat{y}_i$).
2. **Top-Right (Quadratic Fit):** Blue data points hug the red U-shaped parabola tightly across $[-3, 3]$, reflecting `R² = 0.9765`.
3. **Bottom-Left (Exponential Fit):** Points follow a smooth, accelerating J-curve with minimal deviation (`R² = 0.9943`).
4. **Bottom-Right (Power Fit):** Points trace a rising power-law curve from $X = 0.5$ to $5.0$ with close alignment (`R² = 0.9831`).

---

## **Exercise Questions Observations (`Program4_Exercise.ipynb`)**
1. **Q1 – Linear Fit with High Noise ($\sigma = 5$):** Produces `y = 1.4490x + 6.7238` with `R² = 0.5344`, showing substantial residual vertical bars due to high variance.
2. **Q2 – Linear Fit with Zero Noise ($\sigma = 0$):** Recovers the exact generating equation `y = 2.5000x + 1.8000` with a perfect `R² = 1.0000` and zero residuals.
3. **Q3 – Quadratic Fit on Degree-1 Base Data ($y = 1.5x - 2x + 3 + \varepsilon = -0.5x + 3 + \varepsilon$):** Fitting a degree-2 polynomial yields a near-zero quadratic term (`y = -0.0092x² - 0.4984x + 2.9224`, `R² = 0.5567`), collapsing to an essentially straight line.
4. **Q4 – Quadratic Fit on Degree-15 Base Data ($y = 1.5x^{15} - 2x + 3 + \varepsilon$):** A degree-2 parabola cannot capture extreme degree-15 end-behavior ($\pm 3^{15}$), causing severe underfitting (`R² = 0.3551`).
5. **Q5 – Exponential Decay ($b = -0.8$, low noise $\sigma = 0.02$):** Accurately fits a downward-sloping decay curve `y = 1.9713 • e^(-0.7896x)` with `R² = 0.9989`.
6. **Q6 – Power Fit with Exponent `1` and Additive Noise ($\sigma = 0.5$):** At small $X$, random negative noise produces a non-positive $y_i \le 0$ value, triggering a `RuntimeWarning: invalid value encountered in log` and returning `NaN`—demonstrating a key practical limitation of log-linearizing noisy data near zero.
