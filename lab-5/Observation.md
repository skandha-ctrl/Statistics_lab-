# Observations

## **Pearson Correlation Coefficient**
Dataset: Study Hours ($X$) vs. Exam Marks ($Y$) for 10 students  
- $X = [2, 3, 5, 6, 7, 8, 9, 10, 11, 12]$  
- $Y = [45, 50, 60, 65, 70, 75, 78, 82, 88, 92]$

Output:
- Manual Pearson correlation ($r$): `0.998829`
- SciPy Pearson correlation (`scipy.stats.pearsonr`): `0.998829`
- p-value: `0.000000` ($p < 10^{-6}$)

Observations:
1. Pearson's correlation coefficient ($r$) quantifies the strength and direction of the linear association between two continuous variables on a scale from `-1` to `+1`.
2. Here, $r = 0.998829$ is extremely close to `+1`, demonstrating a near-perfect positive linear relationship: as study hours increase, exam marks increase consistently.
3. Identical values from the manual covariance/standard-deviation formula and `scipy.stats.pearsonr` verify the mathematical implementation.
4. A p-value of `0.000000` confirms that the linear correlation is highly statistically significant.

Effect of varying parameters:
- **Stronger linear alignment:** Drives $r$ closer to `+1` (positive trend) or `-1` (inverse trend).
- **Adding outliers or random scatter:** Weakens linear association, pulling $r$ toward `0` and inflating the p-value.

---

## **Regression Coefficients & OLS Verification**
Output:

| Metric | Value | Meaning |
| :--- | :---: | :--- |
| $b_{yx}$ (Slope of $Y$ on $X$) | `4.6703` | Marks gained per additional study hour |
| $b_{xy}$ (Slope of $X$ on $Y$) | `0.2136` | Study hours change per unit mark |
| $R^2 = b_{yx} \times b_{xy}$ | `0.9977` | Proportion of variance explained ($r^2$) |

Observations:
1. The regression slope $b_{yx} = 4.6703$ indicates that each extra hour of study increases predicted exam score by approximately `4.67` marks.
2. Conversely, $b_{xy} = 0.2136$ estimates the rate of change of study hours with respect to marks when $X$ is regressed on $Y$.
3. Multiplying the two slopes gives $b_{yx} \times b_{xy} = 4.6703 \times 0.2136 = 0.9977 = r^2$, confirming the fundamental algebraic property linking dual regression slopes to Pearson's $r$.
4. The `statsmodels.api.OLS` summary independently validates the intercept (`36.4066`), slope (`4.6703`), and high goodness-of-fit ($R^2 = 0.998$).

---

## **Regression Equations**
Output:
- **Line of $Y$ on $X$:** `y = 4.6703x + 36.4066`
- **Line of $X$ on $Y$:** `x = 0.2136y - 7.7600`

Observations:
1. Two distinct least-squares lines are obtained depending on whether vertical errors ($Y$ on $X$) or horizontal errors ($X$ on $Y$) are minimized.
2. Both lines intersect at the exact centroid of the data, $(\bar{x}, \bar{y}) = (7.3,\ 70.5)$.
3. Because $r \approx 0.9988$ is very close to `1`, the angle between the two regression lines is almost zero, so they lie nearly on top of one another.

Effect of varying parameters:
- When $|r| = 1$, the two regression lines coincide completely.
- As $|r| \to 0$, the two lines diverge until they become perpendicular at $r = 0$.

---

## **Prediction**
Input: Study Hours `x = 7.5`  
Output: `Predicted marks for 7.5 hours = 71.43`

Observations:
1. Substituting $x = 7.5$ into the $Y$-on-$X$ model gives $\hat{y} = 4.6703(7.5) + 36.4066 = 71.43$.
2. Because `7.5` hours falls well inside the observed training range $[2, 12]$, this estimate represents **interpolation** and is highly reliable given $R^2 = 0.9977$.

---

## **Spearman Rank Correlation**
Data: Rankings of 10 items by Judge A and Judge B  
- Judge A: `[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`  
- Judge B: `[3, 4, 2, 1, 5, 8, 7, 6, 9, 10]`

Output:
- Manual Spearman $\rho$: `0.842424`
- SciPy Spearman $\rho$ (`scipy.stats.spearmanr`): `0.842424`

**Formula:** $\rho = 1 - \dfrac{6 \sum d_i^2}{n(n^2 - 1)}$

Observations:
1. Spearman's rank correlation assesses monotonic agreement between two ordinal rankings without assuming linearity.
2. A value of $\rho = 0.842424$ demonstrates strong positive agreement between Judge A and Judge B—both agree closely on top, middle (`5`), and bottom (`9, 10`) tiers despite minor swaps among `{1..4}` and `{6..8}`.
3. Manual rank-difference calculation matches `scipy.stats.spearmanr` to six decimal places.

---

## **Diagnostic Visualizations (`lab_Program5.ipynb`)**
1. **Graph 1 – Regression Lines:** Blue data points cluster tightly along both the red ($Y$ on $X$) and green ($X$ on $Y$) lines, which cross at the black star marking $(\bar{x}, \bar{y}) = (7.3, 70.5)$.
2. **Graph 2 – Residual Plot:** Purple residual points ($y_i - \hat{y}_i$) are small (within roughly $\pm 1.2$ marks) and scattered around the red dashed zero-error line without systematic curvature, indicating an appropriate linear fit (positive residuals = underprediction; negative residuals = overprediction).
3. **Graph 3 – Spearman Rank Plot:** Green rank pairs follow the upward red dashed $y = x$ perfect-agreement line closely, visually reflecting $\rho = 0.8424$.

---

## **Exercise Notebooks Observations**

### **1. `Program5_Exercise1.ipynb` (Outlier Sensitivity, Extrapolation & Rank Reversal)**
- **Q1 – Outlier Injection (Replacing final mark `92` at $x = 12$ with `40`):**
  - Introducing a single severe outlier drops Pearson's $r$ sharply from `0.998829` down to `0.456497` ($p = 0.184780$, no longer statistically significant) and reduces $R^2$ from `0.9977` to `0.2084`.
  - The $Y$-on-$X$ slope flattens to `y = 2.2288x + 49.0300`, the two regression lines visibly diverge around $(\bar{x}, \bar{y}) = (7.3, 65.3)$, and the residual plot exposes a massive negative outlier at $x = 12$ (overpredicted by $\approx 35.8$ marks).
- **Q2 – Interpolation vs. Extrapolation (`x = 4` vs. `x = 15` hours):**
  - Predicted marks are `57.95` at 4 hours (**interpolation**, within $[2, 12]$) and `82.46` at 15 hours (**extrapolation**, outside the observed domain $[2, 12]$, where linear trends may break down).
- **Q3 – Reversing Judge B's Ranks (`[10, 9, 6, 7, 8, 5, 1, 2, 4, 3]`):**
  - Flips the monotonic direction completely, changing Spearman's $\rho$ from `+0.842424` to `-0.842424`.

### **2. `Program5_Exercise2.ipynb` (EV Battery Charge % vs. Driving Range km)**
- **Correlation Analysis:** Across battery levels `10%` to `100%` and ranges `28 km` to `302 km`, Pearson's $r = 0.999563$ ($p = 0.000000$) and Spearman's $\rho = 1.000000$ (strictly monotonic increase).
- **Simple Linear Regression:** Fitted model is `y = 3.0224x - 0.9333`, meaning each `1%` increase in battery charge adds approximately `3.02 km` of driving range.
- **Prediction & Evaluation:** At `75%` battery charge, predicted range is `225.75 km` (interpolation). Model achieves `MSE = 6.5952` and `R² = 0.999126` (`99.91%` of range variance explained), with residuals tightly bounded around zero.
