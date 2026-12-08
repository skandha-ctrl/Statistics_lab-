# Observation

## **Classical Probability – Sample Space**
### **<ins>Experiment: Tossing two coins simultaneously.</ins>**
Output: `[('H', 'H'), ('H', 'T'), ('T', 'H'), ('T', 'T')]`

Observations:
1. The sample space contains four possible outcomes when two coins are tossed simultaneously.
2. Each outcome is equally likely, assuming both coins are fair.
3. The outcomes include two heads `('H', 'H')`, one head and one tail in either order `('H', 'T')` and `('T', 'H')`, and two tails `('T', 'T')`.
4. Classical probability is calculated by dividing the number of favourable outcomes by the total number of possible outcomes in the sample space.

Effect of varying parameters:
- If the number of coins increases, the total number of possible outcomes grows exponentially.
- For $n$ fair coins, the size of the sample space is $2^n$.
- For example, tossing 3 coins produces $2^3 = 8$ possible outcomes, while 4 coins produce $2^4 = 16$ outcomes.

### **<ins>Experiment: Finding the probability of getting two heads when tossing two coins.</ins>**
Output: `P(2 Heads) = 0.25` (25%)

Observations:
1. Only one outcome, `('H', 'H')`, corresponds to getting two heads.
2. There are 4 equally likely outcomes in total.
3. Therefore, the probability of obtaining two heads is $1/4 = 0.25$.
4. This confirms there is a 25% chance of getting two heads in a single two-coin toss experiment.

Effect of varying parameters:
- Increasing the number of coins increases the denominator of the probability fraction exponentially.
- Consequently, the probability of obtaining all heads decreases rapidly as more coins are added.
- For $n$ fair coins, the probability of getting all heads is $(1/2)^n = 1/2^n$.

---

## **Classical Probability – Dice Addition Rule**
### **<ins>Experiment: Rolling a fair six-sided die – Addition Rule of Probability.</ins>**
- Sample Space: `{1, 2, 3, 4, 5, 6}` (6 outcomes)
- Event A (Getting an even number): `{2, 4, 6}` $\rightarrow P(A) = 3/6 = 0.5$
- Event B (Getting a number greater than 3): `{4, 5, 6}` $\rightarrow P(B) = 3/6 = 0.5$
- Intersection $A \cap B$: `{4, 6}` $\rightarrow P(A \cap B) = 2/6 \approx 0.3333$

Output: `P(A ∪ B) = 0.6667` (66.67%)  
**Formula:** $P(A \cup B) = P(A) + P(B) - P(A \cap B)$

Observations:
1. The probability of rolling an even number is $3/6 = 0.5$.
2. The probability of rolling a number greater than 3 is also $3/6 = 0.5$.
3. The outcomes `4` and `6` satisfy both events simultaneously, giving $P(A \cap B) = 2/6$.
4. The addition rule subtracts $P(A \cap B)$ so that overlapping outcomes (`4` and `6`) are not counted twice.
5. The resulting probability of rolling an even number or a number greater than 3 is $4/6 \approx 0.6667$ (66.67%).

Effect of varying parameters:
- Modifying the conditions defining Event A or Event B alters the number of favourable outcomes and their overlap.
- If the two events share more common outcomes, $P(A \cap B)$ increases, reducing $P(A \cup B)$ relative to $P(A) + P(B)$.
- If the two events are mutually exclusive (disjoint), $P(A \cap B) = 0$, and the rule simplifies to $P(A \cup B) = P(A) + P(B)$.

---

## **Empirical Probability**
### **<ins>Experiment: Simulating fair coin tosses for increasing numbers of trials.</ins>**
Output:

| Number of trials ($n$) | Empirical Probability of Heads $P(H)$ |
| :--- | :--- |
| 10 | 0.6000 |
| 100 | 0.4500 |
| 1,000 | 0.5050 |
| 10,000 | 0.4940 |

Observations:
1. Empirical probability is estimated from observed outcomes of repeated random simulations rather than theoretical enumeration.
2. With only 10 trials, the observed probability is `0.6000`, showing a noticeable deviation from the true probability of `0.5000` due to sampling variability.
3. As the number of trials increases to 1,000 and 10,000, the empirical estimates (`0.5050` and `0.4940`) converge closely toward the theoretical value of `0.5`.
4. This confirms that experimental probability becomes more accurate and reliable as sample size grows.

Effect of varying parameters:
- Increasing the number of trials ($n$) reduces random sampling noise and improves precision.
- Decreasing $n$ produces wider fluctuations around the true probability.
- Increasing $n$ does not make the probability grow monotonically; rather, it stabilizes around the underlying probability parameter $p$.

---

## **Bayes' Theorem**
### **<ins>Experiment: Medical Diagnostic Test Problem.</ins>**
Given Parameters:

| Parameter | Value | Meaning |
| :--- | :--- | :--- |
| $P(\text{Disease})$ | 0.01 | 1% disease prevalence in the population |
| $P(\text{Positive} \mid \text{Disease})$ | 0.99 | 99% test sensitivity (true-positive rate) |
| $P(\text{Positive} \mid \text{No Disease})$ | 0.05 | 5% false-positive rate |

Output: `P(Disease | Positive) = 0.1667 (16.67%)`  
**Formula:** $P(D \mid +) = \dfrac{P(+ \mid D) \cdot P(D)}{P(+ \mid D)P(D) + P(+ \mid \neg D)P(\neg D)}$

Observations:
1. Prior to testing, an individual has only a 1% baseline probability of having the disease.
2. Although the diagnostic test has 99% sensitivity, it also produces false positives in 5% of healthy individuals.
3. Because 99% of the population is healthy, false positives ($0.05 \times 0.99 = 0.0495$) outnumber true positives ($0.99 \times 0.01 = 0.0099$).
4. Applying Bayes' theorem shows that a person who tests positive actually has only a `16.67%` posterior probability of having the disease.
5. This highlights the base-rate effect when screening for rare conditions.

Effect of varying parameters:
- **Increasing disease prevalence:** Raises the posterior probability $P(\text{Disease} \mid \text{Positive})$ because true positives make up a larger share of all positive results.
- **Decreasing disease prevalence:** Lowers the posterior probability further.
- **Increasing sensitivity:** Slightly increases the posterior probability by capturing more true cases.
- **Decreasing the false-positive rate:** Sharply increases the posterior probability by eliminating false alarms among healthy individuals.

---

## **Visualization – Empirical Probability Convergence**
Graph Observations:
1. The steel-blue curve tracks the running empirical probability of heads across 10,000 simulated coin tosses.
2. The red dashed horizontal line marks the true theoretical probability $P(H) = 0.5$.
3. During the initial trials ($n < 50$), the blue curve exhibits large swings above and below `0.5`.
4. As the trial count increases into the thousands, fluctuations dampen steadily and the curve settles tightly around the `0.5` reference line.
5. Using a logarithmic scale on the X-axis clearly reveals both the early volatility and the long-run convergence in a single view, illustrating the **Law of Large Numbers**.

What happens when parameters are varied?
- **A. Increasing total trials (`n_total`):** Extends the curve further right with even tighter stabilization near `0.5`.
- **B. Decreasing total trials (`n_total`):** Truncates the plot early, leaving visible sampling fluctuations and a less reliable estimate.
- **C. Changing coin bias (`p`):** If `p` is set to `0.7` (or `0.3`), the running empirical probability converges to `0.7` (or `0.3`), and the theoretical reference line shifts accordingly.

---

## **Exercise Questions Observations (`lab_Program1_Exersice_qs.ipynb`)**
1. **Three-Coin Toss Sample Space ($2^3 = 8$ outcomes):**
   - `P(3 Heads) = 0.125` ($1/8$), `P(2 Heads) = 0.375` ($3/8$), and `P(At least 1 Head) = 0.875` ($7/8 = 1 - P(\text{TTT})$).
2. **Single-Die Events:**
   - `P(Even) = 0.50`, `P(Odd) = 0.50`, `P(Value > 4) = 0.3333` ($2/6$), and `P(Value <= 3) = 0.50` ($3/6$).
3. **Two-Dice Experiment ($6 \times 6 = 36$ outcomes):**
   - `P(Sum = 7) = 0.1667` ($6/36$, the most likely two-dice sum), `P(Sum > 8) = 0.2778` ($10/36$), `P(Doubles) = 0.1667` ($6/36$), and `P(At least one 6) = 0.3056` ($11/36$).
4. **Law of Large Numbers Simulation (10,000 tosses, `seed=101`):**
   - Confirms rapid dampening of variance as cumulative relative frequency converges to the `0.5` fair-coin target on a log-scaled trial axis.
5. **Conditional Probability with Dice ($A$: Even, $B$: $>3$):**
   - Given $B = \{4, 5, 6\}$, the favourable subset is $A \cap B = \{4, 6\}$, yielding `P(Even | >3) = 0.6667` ($2/3$).
6. **Bayes' Theorem – Updated Medical Test (Prevalence = 2%, Sensitivity = 95%, False-Positive = 4%):**
   - Higher prevalence (2% vs. 1%) and lower false-positive rate (4% vs. 5%) raise the posterior probability `P(Disease | Positive)` to `32.65%` (`0.326460`).
7. **Bayesian Email Spam Filter (`P(Spam) = 0.20`, `P("offer"|Spam) = 0.80`, `P("offer"|Ham) = 0.10`):**
   - Detecting the keyword `"offer"` increases spam probability from the 20% prior to `66.67%` (`0.6667`).
