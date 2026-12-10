# Performance Evaluation : Course Takeaways

My main takeaways from the sessions, organised by topic.

---

## 1. Data Handling and Visualisation

### Reading data
- After loading a CSV (R or Python), **check the column types** (`str(df)` in R, `df.dtypes` in Python).

### Good practices
- **Plot the data first**, before any model, so you can see the patterns.
- **Join the dots only if the relation is continuous.** For discrete or independent points, do not draw lines.
- Show **uncertainty**: without confidence intervals, "MINE" can look clearly better than "YOURS".
  With the intervals shown, they may overlap, which means there is no real difference.

### Feelings, culture and ethics
- A visualisation carries **feelings**, and colours and symbols can mean different things in different **cultures**.
- Whether to change a chart because of the feeling it gives is an **ethical question**.
  Discuss it with your colleagues.

---

## 2. Scientific Publishing

### Ethics and authorship
- Always **ask permission** from your co-authors before publishing work that includes their contribution.
- **Never use someone else's work** without citing them or getting their permission.
- In some fields, authors are listed in **alphabetical order**.

### Where to publish
- **National rankings** of journals and conferences (e.g. Brazil, Australia).
- **Free access vs toll access**: open to everyone, or behind a paywall.
- **Peer-reviewed vs non-peer-reviewed**: peer review means experts checked the work before it was published.

### Citations
- A **citation** is when paper B refers to paper A, and every citation adds one to A's count.
- Watch out for manipulation: citations can be **added to the metadata** so they get counted,
  even though they do not appear in the paper itself.

### Impact Factor vs. h-index

| | Impact Factor | h-index |
|---|---|---|
| **Measures** | A **journal** | A **researcher** |
| **Definition** | Average number of citations to the papers the journal published over the **last two years** | *h* of the researcher's papers have **at least h citations each**, and the others have ≤ h |
| **Example** | IF = 5 ->  each recent article was cited 5 times on average | h = 10 -> 10 papers with ≥ 10 citations each |

h-index examples:
- 50 papers that nobody cited -> h = **0**
- 1 paper cited 10,000 times -> h = **1**
- h = 20 → 20 papers with ≥ 20 citations each, and the 21st has ≤ 20

The h-index rewards **consistent** impact, so one famous paper is not enough for a high score.

---

## 3. Measurement Protocol

- Goal: find the **interval a device can wait to avoid collisions**.
- Method: control when the device sends its messages, **measure the intervals**,
  then **check whether the values match the specification**.
- From the measurements, **estimate** the parameters of a **stochastic model** (parametric estimation).

---

## 4. Statistics and Estimation

- **Statistic vs. estimator**: a statistic is computed from the data, and an estimator is a statistic
  used to guess a model parameter. We compute the statistic, then use it to estimate.
- **Biased vs. unbiased estimators**: an unbiased estimator gives the true value on average.
- **Remove outliers first**, before estimating anything.
- **Stationary process**: the variance stays constant over time.
  **Non-stationary process**: the spread keeps growing, and the variance can go to infinity.

---

## 5. Linear Regression

- Model: **Y = a + bX + ε**, where *a* is the **intercept**, *b* is the **slope**, and ε is the **noise**.
- Assumption: the **errors are independent**.
- Ways to fit the line:
  - **Least squares** (vertical distances)
  - **Least rectangles**
  - **Least squares in both directions**
- **Interpolation**: predicting *inside* the observed range (safe).
  **Extrapolation**: predicting *outside* the observed range (risky).
- Always **plot the data before** fitting a regression.

### What "linear" means
- The model must be linear in the **parameters** (β), not in X.
- **Y = β₀ + β₁e^X₁ + β₂log(X₂) + β₃X₃² + ε** is still linear: each term is a β times something.
  You can call z = e^X₁ a new variable and use normal linear regression.
- **Not linear**: when a parameter is inside a function or multiplied by another parameter,
  e.g. Y = β₀ + e^(β₁X) + ε, or Y = β₀ + β₁β₂X + ε.
- Notation (in R): `z ~ x1 + x2` means **z = a + b·x1 + c·x2 + ε**.

### Assumptions (Gauss-Markov)
- The noise ε has mean 0, is **independent**, and has the **same variance everywhere** (homoscedastic).
- If this is true, the least squares estimators are **unbiased** (E[b̂] = b, E[â] = a)
  and have the **smallest variance** among linear unbiased estimators.
- **If the assumptions are broken, everything after is garbage**, even with R² = 1.
- Use plots to check the assumptions:
  - if the data is **quadratic**, a straight line is not a good model,
  - if the residuals show a **structure**, there may be a dependency.

### Coefficient of determination (R²)
- **R² = 1 − (error knowing X) / (error without knowing X)**.
- "Without knowing X" means always guessing the mean Ȳ.
- So R² is the **part of the error we remove by using X**. Close to 1 means a better fit.
- Look at the R example with homoscedastic data in the course (important).

### Uncertainty
- With many measurements, the estimators â and b̂ become **normal** (central limit theorem).
- Few measurements → **big uncertainty**.
- One model is better than another only if their **confidence intervals don't overlap**.
- **Overfitting**: adding more and more variables makes the model fit the data better,
  but it doesn't make it right. A simple model can also be wrong.
- Sum of squared normal variables → χ² distribution. The ratio of two χ² (each divided by its
  degrees of freedom) → **F distribution**. This is how we know how the test statistics behave.
- **ANOVA**: for a discrete factor (groups A, B, C), compare the variance **between** the groups
  with the variance **inside** the groups.

---

## 6. Experiment Design

- If several people do the measurements, they will get **different values**: this is normal, it's the noise.
- The experiment design tells us if our model is good, so the measurements must be done in **good conditions**.
- **Outliers** come from bad conditions. Example from my quicksort benchmark: the laptop went to sleep
  (on battery) during a run, and one measurement took 2390 s instead of 12 s.
- If you have a doubt, **add more measurements**.
- If you already know the model is linear, put the measurements in **two groups at the two ends** of X:
  it gives the most precise slope.
- **Order of the runs:**
  - Bad: **A A A A B B B B**. If something changes in the middle (someone unplugs the charger),
    only B gets the noise, and you wrongly think A is better.
  - Better: **A B A B A B**.
  - Best: **A B B A A B B A**, because A might leave something (cache, heat) that makes the next B behave differently,
    so each one must come first as often as the other.
- External noise can affect measurements. In computer experiments, other activity on the computer,
  changes in temperature, or background processes can change the results. A video from the course
  showed how external noise affects measurements.
- Before an experiment, list the factors that could affect the result. Some factors are **controllable**
  (we can set them, such as the input size); others are **uncontrollable** (we cannot fully control them,
  such as background activity).
- Start by choosing the problem, then define the **inputs** (factors) and the **output** (response)
  you want to measure. Find out which inputs have the biggest effect on the output.
- **Randomize** the order of the runs to reduce bias from changes over time. **Replicate** runs to see
  how reliable the results are. Randomization and replication help make conclusions more trustworthy.
- An **experimental study** changes inputs on purpose and measures the results. An **observational study**
  records what happens without changing the inputs.
- Observations can suggest a **hypothesis** (an idea that can be tested). Use an experiment to check it.
- A common workflow is to prepare a CSV file listing the experiments, run them one by one with the
  experiment program, and save the results together with metadata about each run. Then analyze the results.
- **Analysis of variance (ANOVA)** can help determine whether differences between groups are larger
  than the variation within each group.
