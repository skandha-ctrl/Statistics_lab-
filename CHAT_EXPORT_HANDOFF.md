# SDAV Lab — Chat Export & Handoff Summary

> Paste or upload this file into a new Antigravity chat on your new account to continue right where we left off.

## 1. Student & Course Info
- **Student Name:** Bala skandha C
- **USN:** 1BY25AI048
- **Section:** AIML-1
- **Course:** Statistical Data Analysis & Visualization Lab (`1BAIL307A`)
- **Institution:** BMS Institute of Technology and Management (BMSIT&M), Dept. of AIML
- **Academic Year:** 2026–27
- **Faculty in-charge:** Prof. Sanjay M Belgaonkar / Dr. SVN Murthy

---

## 2. GitHub Repositories
1. **Statistics Lab Repo:** `https://github.com/skandha-ctrl/Statistics_lab-`
   - `lab-1/` through `lab-8/` (`Program1.ipynb`–`Program8.ipynb`, exercise notebooks, and `Observation.md`)
   - `open-ended-case-studies/` (all 6 solved & executed `OE1`–`OE6` notebooks)
   - `SDAV_Lab_Report_1BAIL307A_Full.pdf` (42-page print-ready lab report with BMSIT&M cover sheets, all 14 programs, and both repo QR codes on page 42)
2. **SDAV Workshop Repo:** `https://github.com/skandha-ctrl/sdav-workshop`
   - `student_notebooks/` (`OE1`–`OE6`), `datasets/`, `docs/`, `src/`
   - Note: `lab-6/` was removed from `sdav-workshop` (`782f97c`) and moved to `Statistics_lab-`.
3. **Reference Google Drive Folder (SDAV Lab - 3 Sem 2026):**
   - `https://drive.google.com/drive/folders/15Dfargy52U2-3WDuQx4aYUlaU-WK3Jzi?usp=sharing`

---

## 3. Completed Work Summary

### A. Regular Lab Programs 6, 7, 8 (in `skandha-ctrl/Statistics_lab-`)
- Downloaded `Lab_Pgm_6.ipynb`, `Lab_Pgm_7.ipynb`, `Lab_Pgm_8.ipynb` from Drive, renamed to `Program6.ipynb`, `Program7.ipynb`, `Program8.ipynb` to match `lab-1`–`lab-4`, executed all three cleanly with 0 errors, and wrote original `Observation.md` files for each:
  - **Lab 6 (`lab-6/`):** Sampling distributions, SE ($\sigma/\sqrt{n}$), 90%/95%/99% CIs, One-Sample Mean Z-Test ($Z = 0.4579, p = 0.6470$, Fail to Reject $H_0$), Proportion Z-Test ($Z = 1.4434, p = 0.1489$).
  - **Lab 7 (`lab-7/`):** One-sample t-test ($t = 2.1009, p = 0.0595$), Two-sample t-test ($t = 2.8649, p = 0.0103$), Paired t-test ($t = -22.5780, p < 0.0001$), Chi-Square GoF ($\chi^2 = 5.16, p = 0.3967$), Chi-Square Independence ($\chi^2 = 20.28, p < 0.0001$, Cramér's $V = 0.2252$).
  - **Lab 8 (`lab-8/`):** Additive decomposition, ADF test (raw $p = 0.9976$ non-stationary → 1st diff $p < 0.0001$ stationary), MA(3/6/12) vs Holt-Winters Additive ($\text{RMSE} = 4.0972$) vs ARIMA ($\text{AIC} = 307.39, \text{RMSE} = 4.4580, \text{MAPE} = 2.48\%$).

### B. All 6 Open-Ended Case Studies (`open-ended-case-studies/` in `Statistics_lab-`)
All 6 notebooks were solved (every code TODO + every markdown interpretation/viva question) and executed end-to-end with 0 errors:
1. **OE1 — Spam Detection:** UCI SMS Spam Collection (5,572 messages), Multinomial Naive Bayes ($\alpha = 1.0$).
2. **OE2 — Manufacturing Quality Control:** Poisson(3) & Normal(50, 2²) GoF + SECOM dataset (1,567 wafers × 590 sensors; top sensor `Sensor_060`, $d = 0.6341$, Welch $t = 5.4837, p = 2.53 \times 10^{-7}$).
3. **OE3 — House Price Prediction:** Ames Housing (2,051 homes), `Gr Liv Area` vs `SalePrice` ($r = 0.6970, \rho = 0.7270, R^2 = 0.4859, \text{RMSE} = \$56{,}817.28$).
4. **OE4 — Student Performance Analysis:** UCI `student-mat.csv` (395 students), t-tests, Chi-square, correlation, simple & multiple regression ($R^2 > 0.80$ with prior grades).
5. **OE5 — Stock Market Return Analysis:** `INFY.NS` (3y daily), log returns, Shapiro-Wilk/D'Agostino normality, ADF, Ljung-Box, ARIMA(0,1,0) vs SMA vs Holt, 30-day forecast.
6. **OE6 — COVID-19 Data Analysis:** OWID India (2020–2026, 2,532 days), 7-day MA peak `391,279.57` (2021-05-09), paired Pearson $r = 0.7891$, regression `new_deaths ~ new_cases` ($R^2 = 0.6227, \text{RMSE} = 364.88$).

### C. Print-Ready Lab Report (`SDAV_Lab_Report_1BAIL307A_Full.pdf`)
- **42 pages** (`1.88 MB`), matching BMSIT&M `1BAIL307A` template.
- Pages 1–2: Official BMSIT&M cover sheet (filled with `Bala skandha C`, `1BY25AI048`, `AIML-1`) + Index Sheet.
- Parts A & B: All 8 Regular Programs (with exercises & `Observation.md`) + all 6 Open-Ended Case Studies.
- Page 42: Side-by-side QR codes for `skandha-ctrl/Statistics_lab-` and `skandha-ctrl/sdav-workshop`.
- Direct PDF link: `https://github.com/skandha-ctrl/Statistics_lab-/raw/main/SDAV_Lab_Report_1BAIL307A_Full.pdf`

---

## 4. Case Study 36: Forecasting Users of the University E-Learning Portal
- **Data (48 months, Jan 2022–Dec 2025, in thousands):**
  - 2022: `41.8, 42.8, 44.1, 46.0, 48.4, 49.4, 49.3, 48.6, 48.5, 47.1, 48.0, 48.3`
  - 2023: `48.6, 50.6, 51.1, 51.8, 51.9, 52.8, 53.1, 53.8, 53.9, 55.1, 55.7, 55.2`
  - 2024: `55.6, 54.2, 55.3, 56.6, 58.0, 59.2, 61.4, 63.0, 64.0, 64.5, 65.2, 67.5`
  - 2025: `68.1, 69.6, 70.9, 72.4, 74.9, 77.2, 77.9, 78.5, 77.9, 77.9, 77.4, 78.7`
- **Key Results:**
  - **ADF:** Raw `ADF = 0.2257 (p = 0.9737)` non-stationary; 1st diff `ADF = -4.4393 (p = 0.0003)` stationary → **$d = 1$**.
  - **ACF/PACF ($\pm 0.2859$):** PACF cuts off after lag 1 (`+0.3842`), ACF significant at lags 1–2 (`+0.3760`, `+0.2987`).
  - **Model Comparison (with drift):**
    - **ARIMA(1,1,0):** `AIC = 124.54`, $\hat{\sigma}^2 = 0.7269$, $c = 0.7940$, $\phi_1 = 0.3711$ (**Selected**)
    - **ARIMA(0,1,1):** `AIC = 126.93`, $\hat{\sigma}^2 = 0.7661$
    - **ARIMA(1,1,1):** `AIC = 125.89`, $\hat{\sigma}^2 = 0.7167$
  - **Ljung–Box (lag 10):** $Q(10) = 8.7371, p = 0.5572$ → residuals consistent with white noise.
  - **Jan–Jun 2026 Forecast (95% PI):**
    - Jan: `79.68` (`78.01–81.35`), Feb: `80.55` (`77.71–83.38`), Mar: `81.37` (`77.57–85.16`), Apr: `82.17` (`77.57–86.77`), May: `82.97` (`77.66–88.27`), Jun: `83.76` (`77.83–89.69`).
  - **Back-test (Jul–Dec 2025):** ARIMA(1,1,0) `RMSE = 3.4862` vs Simple Drift (`+0.8634/mo`) `RMSE = 2.6414` (late-2025 plateau around 77.4–78.7k caused ARIMA to overshoot).
  - **Capacity Recommendation:** Plan for **~90k active users** by June 2026 (upper 95% bound `89.69k`; baseline `~84k`).
