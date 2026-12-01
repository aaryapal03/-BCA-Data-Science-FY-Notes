# Applied Mathematics for AI & Data Science

**Class:** F.Y.B.C.A (Data Science) | **Semester:** I

---

## Table of Contents

- [Unit I: Introduction to IKS and Descriptive Statistics](#unit-i-introduction-to-iks-and-descriptive-statistics)
- [Unit II: Skewness, Kurtosis, Correlation and Regression](#unit-ii-skewness-kurtosis-correlation-and-regression)
- [Unit III: Matrix Operations](#unit-iii-matrix-operations)
- [Unit IV: Derivatives and its Applications](#unit-iv-derivatives-and-its-applications)

---

# Unit I: Introduction to IKS and Descriptive Statistics

## 1.1 Vedic Mathematics

**IKS (Indian Knowledge System)** includes India's traditional knowledge. **Vedic Mathematics** is a system of short methods based on *sutras* (word formulas), presented by **Bharati Krishna Tirthaji** in the book *Vedic Mathematics* (published 1965).

### Nikhilam Sutra
*"All from 9 and the last from 10."* Used when both numbers are **close to a power of 10** (10, 100, 1000).

**Steps**
1. Choose the base. Find each **deviation** = number − base.
2. **Left part** = one number + the other number's deviation (cross addition).
3. **Right part** = product of the deviations.
4. The right part must have **as many digits as there are zeros in the base** (add leading zeros, or carry extra digits to the left).

In general: `Answer = Left part × Base + Right part`

**Example 1 (below the base): 97 × 96**, base 100
```
97    -3
96    -4
-----------
Left  : 97 - 4      = 93
Right : (-3)×(-4)   = 12
Answer: 9312
```
**Example 2 (above the base): 104 × 108** → left `104 + 8 = 112`, right `4 × 8 = 32` → **11232**

**Example 3 (one above, one below): 103 × 96** → left `103 − 4 = 99`, right `3 × (−4) = −12` → `99 × 100 − 12` = **9888**

**Example 4 (with carry): 85 × 88** → left `85 − 12 = 73`, right `15 × 12 = 180` → keep `80`, carry `1` → **7480**

**Finding the complement using the sutra:** for 1000 − 647, subtract 6 and 4 from 9, and 7 from 10 → **353**.

### Anurupyena Sutra
*"Proportionately."* Used when both numbers are close to each other but **far from a power of 10**. We choose a convenient **working base** (such as 50 or 30).

**Steps**
1. Write the working base as a multiple or fraction of a power of 10.
2. Find the deviations from the working base.
3. Cross-add, then **multiply or divide this left part** by the same ratio.
4. Right part = product of the deviations (do **not** scale it).

**Example 1: 46 × 48**, working base 50 = 100 ÷ 2
```
46    -4
48    -2
-----------
Cross add : 46 - 2 = 44
Scale     : 44 ÷ 2 = 22
Right     : (-4)×(-2) = 08
Answer    : 2208
```
**Example 2: 32 × 34**, working base 30 = 10 × 3 → left `(32 + 4) × 3 = 108`, right `2 × 4 = 8` → **1088**

**Example 3 (fraction in left part): 47 × 48**, working base 50 = 100 ÷ 2 → left `45 ÷ 2 = 22.5`, right `3 × 2 = 06` → `22.5 × 100 + 6` = **2256**

### Urdhva Tiryagbhyam Sutra
*"Vertically and crosswise."* (Written as *Urdhava Tiryak* in the syllabus.) It is a **general method** that works for **any** numbers. Work from **right to left**, writing one digit at each step and carrying the rest.

**2-digit pattern** for `ab × cd`
```
Step 1 (vertical, right) : b×d
Step 2 (crosswise)       : a×d + b×c
Step 3 (vertical, left)  : a×c
```
**Example: 23 × 41**

| Step | Calculation | + Carry | Write | Carry |
|---|---|---|---|---|
| 1 | 3×1 = 3 | 3 | 3 | 0 |
| 2 | 2×1 + 3×4 = 14 | 14 | 4 | 1 |
| 3 | 2×4 = 8 | 9 | 9 | 0 |

Answer = **943**

**3-digit pattern: 123 × 456**

| Step | Calculation | + Carry | Write | Carry |
|---|---|---|---|---|
| 1 | 3×6 = 18 | 18 | 8 | 1 |
| 2 | 2×6 + 3×5 = 27 | 28 | 8 | 2 |
| 3 | 1×6 + 3×4 + 2×5 = 28 | 30 | 0 | 3 |
| 4 | 1×5 + 2×4 = 13 | 16 | 6 | 1 |
| 5 | 1×4 = 4 | 5 | 5 | 0 |

Answer (read the written digits from bottom to top) = **56088**

### Comparison of Methods and Strategy for Selection
| Feature | Nikhilam | Anurupyena | Urdhva Tiryagbhyam |
|---|---|---|---|
| Best when | Numbers near 10, 100, 1000 | Numbers near 50, 30, 200, etc. | Any numbers |
| Main idea | Deviations from base | Deviations + scaling | Vertical and crosswise products |
| Type | Special | Special (extension of Nikhilam) | General |
| Speed | Very fast near base | Fast near working base | Consistent |
| Example | 98 × 97 | 48 × 49 | 63 × 28 |

**Selection strategy**
1. Both numbers near a power of 10? → **Nikhilam**
2. Both near some other convenient number? → **Anurupyena**
3. Otherwise → **Urdhva Tiryagbhyam**

### Duplex (Dwandwa Yoga)
The **duplex** `D` of a number is found using its digits:
- Multiply the **first and last** digits and double it, then move inwards pair by pair.
- If there is a **single middle digit**, add its **square**.

| Digits | Duplex formula | Example |
|---|---|---|
| 1 (`a`) | a² | D(7) = 49 |
| 2 (`ab`) | 2ab | D(47) = 2×4×7 = 56 |
| 3 (`abc`) | 2ac + b² | D(326) = 36 + 4 = 40 |
| 4 (`abcd`) | 2ad + 2bc | D(1234) = 8 + 12 = 20 |
| 5 (`abcde`) | 2ae + 2bd + c² | D(12345) = 10 + 16 + 9 = 35 |

> For a number with any number of digits: add twice the product of each outer-to-inner pair, plus the square of the middle digit if there is one.

### Straight Squaring using the Duplex Method
Take duplexes of the digit groups, growing from one side and then shrinking. Then add carries from **right to left**. An n-digit number needs **2n − 1** duplexes.

**Example 1: 47²** → groups: `4`, `47`, `7`

| Step (right to left) | Duplex | + Carry | Write | Carry |
|---|---|---|---|---|
| D(7) | 49 | 49 | 9 | 4 |
| D(47) | 56 | 60 | 0 | 6 |
| D(4) | 16 | 22 | 22 | 0 |

**47² = 2209**

**Example 2: 326²** → groups: `3`, `32`, `326`, `26`, `6`

| Step (right to left) | Duplex | + Carry | Write | Carry |
|---|---|---|---|---|
| D(6) | 36 | 36 | 6 | 3 |
| D(26) | 24 | 27 | 7 | 2 |
| D(326) | 40 | 42 | 2 | 4 |
| D(32) | 12 | 16 | 6 | 1 |
| D(3) | 9 | 10 | 10 | 0 |

**326² = 106276**

### Square Root: Vedic Digit-Pair Method
**Steps**
1. Make **pairs of digits from the right**. Number of pairs (a single leftover digit counts as one) = number of digits in the root.
2. Take the first group. Find the largest digit whose square is not more than it. This is the first root digit.
3. **Divisor = 2 × first root digit** (it stays fixed).
4. Make the new dividend: `remainder × 10 + next digit`.
5. From the 3rd root-digit step onward, first **subtract the duplex** of the root digits found after the first one. Then divide by the divisor.
6. After all root digits are found, continue subtracting duplexes. If everything ends in **0**, the number is a perfect square.

> If a later subtraction gives a negative number, reduce the previous quotient digit by 1 and increase its remainder by the divisor.

**Example 1: √2209** → pairs `22 | 09` → 2-digit root
```
First group 22 : 4² = 16, remainder 6        → first digit 4, divisor 8
Next digit 0   : 60 ÷ 8 = 7, remainder 4     → second digit 7
Next digit 9   : 49 - D(7) = 49 - 49 = 0     → perfect square
√2209 = 47
```
**Example 2: √106276** → pairs `10 | 62 | 76` → 3-digit root
```
First group 10 : 3² = 9, remainder 1                    → digit 3, divisor 6
Next digit 6   : 16 ÷ 6 = 2, remainder 4                → digit 2
Next digit 2   : 42 - D(2) = 38;  38 ÷ 6 = 6, rem 2     → digit 6
Next digit 7   : 27 - D(26) = 27 - 24 = 3               → carry 3
Next digit 6   : 36 - D(6)  = 36 - 36 = 0               → perfect square
√106276 = 326
```

### Exercises and Self-Assessment
| No. | Question | Method | Answer |
|---|---|---|---|
| 1 | 94 × 92 | Nikhilam | 8648 |
| 2 | 1006 × 1009 | Nikhilam | 1015054 |
| 3 | 52 × 54 | Anurupyena | 2808 |
| 4 | 64 × 37 | Urdhva Tiryagbhyam | 2368 |
| 5 | D(5237) | Duplex | 82 |
| 6 | 68² | Duplex squaring | 4624 |
| 7 | 213² | Duplex squaring | 45369 |
| 8 | √5476 | Digit-pair | 74 |

---

## 1.2 Introduction to Statistics and Central Tendency

### Definition, Scope and Importance
**Statistics** is the science of **collecting, organizing, presenting, analyzing and interpreting** data.

| Branch | Meaning |
|---|---|
| **Descriptive** | Summarizes the data we have (mean, SD, graphs) |
| **Inferential** | Draws conclusions about a population from a sample |

- **Scope:** business, economics, medicine, government planning, research, computer science.
- **Importance:** simplifies large data, helps comparison, shows trends and relationships, supports decisions and prediction.

### Applications of Statistics in Machine Learning
| Stage | Use of statistics | Example |
|---|---|---|
| **Data preprocessing** | Handle missing values, outliers and scaling | Fill missing age with the median; standardize using mean and SD |
| **Feature analysis** | Study the spread, shape and relationship of features | Use correlation to find similar features; check skewness |
| **Model evaluation** | Measure how good the predictions are | Accuracy, mean squared error, mean and SD of cross-validation scores |

### Sample Data used in Unit I and Unit II
The same three datasets are used for central tendency, dispersion, skewness and kurtosis.

**A. Raw data** (marks of 9 students): `45, 52, 58, 60, 60, 67, 72, 78, 84`

**B. Discrete data**
| x | 10 | 20 | 30 | 40 | 50 |
|---|---|---|---|---|---|
| f | 3 | 5 | 8 | 3 | 1 |
| Cumulative frequency (cf) | 3 | 8 | 16 | 19 | 20 |

**C. Grouped data** (continuous)
| Class | 0–10 | 10–20 | 20–30 | 30–40 | 40–50 |
|---|---|---|---|---|---|
| f | 5 | 8 | 15 | 16 | 6 |
| Mid-point m | 5 | 15 | 25 | 35 | 45 |
| cf | 5 | 13 | 28 | 44 | 50 |

### Measures of Central Tendency
A **single value** that represents the centre of the data.

### Mean
| Data type | Formula |
|---|---|
| Raw | x̄ = Σx / n |
| Discrete | x̄ = Σfx / N, where N = Σf |
| Grouped | x̄ = Σfm / N |

- **Raw:** `576 / 9 =` **64**
- **Discrete:** `Σfx = 30 + 100 + 240 + 120 + 50 = 540` → `540 / 20 =` **27**
- **Grouped:** `Σfm = 25 + 120 + 375 + 560 + 270 = 1350` → `1350 / 50 =` **27**

### Median
The **middle value** of ordered data. It divides the data into two equal halves.

| Data type | Method |
|---|---|
| Raw | Sort. Value at position (n + 1)/2. For even n this is the average of the two middle values |
| Discrete | First x whose cf reaches position (N + 1)/2 (if the position falls between two x values, average them) |
| Grouped | Median = L + ((N/2 − cf) / f) × h |

`L` = lower limit of the median class, `cf` = cumulative frequency **before** it, `f` = its frequency, `h` = class width.

- **Raw:** position 5 → **60**
- **Discrete:** position 10.5 → first cf reaching it is 16 → **30**
- **Grouped:** N/2 = 25 → median class 20–30 → `20 + ((25 − 13)/15) × 10 =` **28**

### Mode
The value that occurs **most often**.

- **Raw:** 60 appears twice → **60**
- **Discrete:** highest frequency is 8 → **30**
- **Grouped:** Mode = L + ((f₁ − f₀) / (2f₁ − f₀ − f₂)) × h

Here the modal class is 30–40, f₁ = 16, f₀ = 15 (previous), f₂ = 6 (next):
`30 + (1 / (32 − 15 − 6)) × 10 =` **30.91**

> For a moderately skewed distribution, the **empirical relation** is approximately: `Mode = 3 Median − 2 Mean`.

### Quartiles
**Quartiles** (Q1, Q2, Q3) divide ordered data into **four equal parts**. Q2 = Median.

| Data type | Method for Qₖ (k = 1, 2, 3) |
|---|---|
| Raw | Value at position k(n + 1)/4; interpolate if the position is a fraction |
| Discrete | x whose cf covers position k(N + 1)/4 |
| Grouped | Qₖ = L + ((kN/4 − cf) / f) × h |

**Raw data**
- Q1: position 2.5 → `52 + 0.5 × (58 − 52) =` **55**
- Q3: position 7.5 → `72 + 0.5 × (78 − 72) =` **75**

**Discrete data**
- Q1: position 5.25 → **20**
- Q3: position 15.75 → **30**

**Grouped data**
- Q1: N/4 = 12.5 → class 10–20 → `10 + ((12.5 − 5)/8) × 10 =` **19.38**
- Q3: 3N/4 = 37.5 → class 30–40 → `30 + ((37.5 − 28)/16) × 10 =` **35.94**

> Different books and software use slightly different quartile rules, so Python may give a different value. Follow the method taught in class.

### Interpretation
| Measure | Meaning | When to use |
|---|---|---|
| Mean | Arithmetic average; uses all values | Data without extreme values |
| Median | 50% of values lie on each side | Skewed data or outliers (e.g., salaries) |
| Mode | Most common value | Categorical data (e.g., most sold size) |
| Quartiles | 25%, 50%, 75% positions | To study position and spread |

---

## 1.3 Measures of Dispersion

**Dispersion** tells how much the data is **spread out**. Two datasets can have the same mean but very different spread.

| Absolute measures | Relative measures |
|---|---|
| Have the **same unit** as data (variance has squared units) | **Unit-free** ratios or percentages |
| Describe spread in one dataset | **Compare** spread of different datasets |
| Range, QD, Mean Deviation, Variance, SD | Coefficients of Range, QD and Variation |

### Formulas
For raw data take f = 1 and N = n. For grouped data, x means the **class mid-point**.

| Measure | Formula |
|---|---|
| Range | L − S (largest − smallest). Grouped: highest upper limit − lowest lower limit |
| Coefficient of Range | (L − S) / (L + S) |
| Quartile Deviation (QD) | (Q3 − Q1) / 2 |
| Coefficient of QD | (Q3 − Q1) / (Q3 + Q1) |
| Mean Deviation from Mean (MD) | Σf·abs(x − x̄) / N |
| Variance (σ²) | Σf(x − x̄)² / N |
| Standard Deviation (σ) | √Variance |
| Coefficient of Variation (CV) | (σ / x̄) × 100 |

> These notes use the **population formula** (divide by N). Sample variance divides by n − 1.

### Solved Example: Raw Data (mean = 64)
| x | x − x̄ | abs(x − x̄) | (x − x̄)² |
|---|---|---|---|
| 45 | −19 | 19 | 361 |
| 52 | −12 | 12 | 144 |
| 58 | −6 | 6 | 36 |
| 60 | −4 | 4 | 16 |
| 60 | −4 | 4 | 16 |
| 67 | 3 | 3 | 9 |
| 72 | 8 | 8 | 64 |
| 78 | 14 | 14 | 196 |
| 84 | 20 | 20 | 400 |
| **Total** | 0 | **90** | **1242** |

- Range = 84 − 45 = **39**; Coefficient = 39/129 = **0.302**
- QD = (75 − 55)/2 = **10**; Coefficient = 20/130 = **0.154**
- MD = 90/9 = **10**
- Variance = 1242/9 = **138**; SD = **11.75**
- CV = (11.75/64) × 100 = **18.36%**

### Solved Example: Discrete Data (mean = 27)
| x | f | x − x̄ | f·abs(x − x̄) | f(x − x̄)² |
|---|---|---|---|---|
| 10 | 3 | −17 | 51 | 867 |
| 20 | 5 | −7 | 35 | 245 |
| 30 | 8 | 3 | 24 | 72 |
| 40 | 3 | 13 | 39 | 507 |
| 50 | 1 | 23 | 23 | 529 |
| **Total** | **20** |  | **172** | **2220** |

- Range = **40**; Coefficient = 40/60 = **0.667**
- QD = (30 − 20)/2 = **5**; Coefficient = 10/50 = **0.2**
- MD = 172/20 = **8.6**
- Variance = 2220/20 = **111**; SD = **10.54**
- CV = **39.02%**

### Solved Example: Grouped Data (mean = 27)
| Class | f | m | m − x̄ | f·abs(m − x̄) | f(m − x̄)² |
|---|---|---|---|---|---|
| 0–10 | 5 | 5 | −22 | 110 | 2420 |
| 10–20 | 8 | 15 | −12 | 96 | 1152 |
| 20–30 | 15 | 25 | −2 | 30 | 60 |
| 30–40 | 16 | 35 | 8 | 128 | 1024 |
| 40–50 | 6 | 45 | 18 | 108 | 1944 |
| **Total** | **50** |  |  | **472** | **6600** |

- Range = 50 − 0 = **50**; Coefficient = 50/50 = **1**
- QD = (35.94 − 19.38)/2 = **8.28**; Coefficient = **0.299**
- MD = 472/50 = **9.44**
- Variance = 6600/50 = **132**; SD = **11.49**
- CV = **42.55%**

### Interpretation
- **Small** dispersion → values are close together (more **consistent**).
- **Large** dispersion → values are widely spread (less consistent).
- **Lower CV = more consistent.** Among the three examples, the raw data (CV = 18.36%) has the least relative spread.
- QD ignores extreme values; Range depends only on them.

---

# Unit II: Skewness, Kurtosis, Correlation and Regression

## 2.1 Skewness and Kurtosis

### Skewness
**Skewness** measures the **lack of symmetry** of a distribution.

| Type | Shape | Usual order (unimodal data) |
|---|---|---|
| **Symmetric** (zero skew) | Both sides alike | Mean = Median = Mode |
| **Positive (right) skew** | Longer tail on the right | Mean > Median > Mode |
| **Negative (left) skew** | Longer tail on the left | Mean < Median < Mode |

```
 Positive skew          Symmetric            Negative skew
    __                      __                        __
   /  \                    /  \                      /  \
  /    \____             _/    \_              _____/    \
 /          \___        /        \          __/           \
```

### Measures of Skewness
| Measure | Formula |
|---|---|
| Karl Pearson's coefficient | (Mean − Mode) / SD |
| Karl Pearson (if mode is unclear) | 3(Mean − Median) / SD |
| Bowley's (quartile) coefficient | (Q3 + Q1 − 2 Median) / (Q3 − Q1) |
| Moment coefficient β₁ | μ₃² / μ₂³ |
| Moment coefficient γ₁ | μ₃ / μ₂^(3/2) = μ₃ / σ³ |

**Central moments:** `μᵣ = Σf(x − x̄)ʳ / N` (μ₁ = 0 and μ₂ = variance)

> β₁ is never negative, so the **sign of skewness comes from μ₃** (or γ₁).

### Kurtosis
**Kurtosis** describes the shape of a distribution in terms of **heaviness of tails** (traditionally called peakedness), compared with the normal curve.

`β₂ = μ₄ / μ₂²`  and  `γ₂ = β₂ − 3` (excess kurtosis)

| Type | β₂ | γ₂ | Meaning |
|---|---|---|---|
| **Leptokurtic** | > 3 | > 0 | Heavier tails, usually a sharper peak |
| **Mesokurtic** | = 3 | = 0 | Like the normal curve |
| **Platykurtic** | < 3 | < 0 | Lighter tails, usually a flatter peak |

### Relation between Skewness and Kurtosis
`β₂ ≥ β₁ + 1`

- This is **Pearson's inequality**; it holds for every distribution with finite fourth moment.
- Skewness uses the **3rd** moment (direction of asymmetry); kurtosis uses the **4th** moment (tails).
- One does not decide the other: a symmetric distribution can have any of the three types of kurtosis.

### Problem 1: Raw Data
Using `45, 52, 58, 60, 60, 67, 72, 78, 84` (mean 64, median 60, mode 60, SD 11.75, Q1 55, Q3 75):

| Total | Σ(x − x̄)² | Σ(x − x̄)³ | Σ(x − x̄)⁴ |
|---|---|---|---|
| Value | 1242 | 2352 | 355458 |
| Moment (÷ 9) | μ₂ = 138 | μ₃ = 261.33 | μ₄ = 39495.33 |

- Karl Pearson = (64 − 60)/11.75 = **0.341**
- Bowley = (75 + 55 − 120)/20 = **0.5**
- β₁ = **0.026**, γ₁ = **0.161**
- β₂ = 39495.33/138² = **2.074**, γ₂ = **−0.926**

**Interpretation:** positively skewed and platykurtic.

### Problem 2: Discrete Data
| x | f | f(x − x̄)² | f(x − x̄)³ | f(x − x̄)⁴ |
|---|---|---|---|---|
| 10 | 3 | 867 | −14739 | 250563 |
| 20 | 5 | 245 | −1715 | 12005 |
| 30 | 8 | 72 | 216 | 648 |
| 40 | 3 | 507 | 6591 | 85683 |
| 50 | 1 | 529 | 12167 | 279841 |
| **Total** | **20** | **2220** | **2520** | **628740** |

μ₂ = 111, μ₃ = 126, μ₄ = 31437
- Karl Pearson = (27 − 30)/10.54 = **−0.285**
- Bowley = (30 + 20 − 60)/10 = **−1**
- β₁ = **0.012**, γ₁ = **0.108**
- β₂ = **2.551**, γ₂ = **−0.449** → platykurtic

> **Important:** here the moment measure is slightly positive but Pearson's and Bowley's are negative. Different measures look at different parts of the data, so they can disagree, especially when skewness is weak or data is discrete. Always **name the measure** used in your answer.

### Problem 3: Continuous (Grouped) Data
| m | f | f(m − x̄)² | f(m − x̄)³ | f(m − x̄)⁴ |
|---|---|---|---|---|
| 5 | 5 | 2420 | −53240 | 1171280 |
| 15 | 8 | 1152 | −13824 | 165888 |
| 25 | 15 | 60 | −120 | 240 |
| 35 | 16 | 1024 | 8192 | 65536 |
| 45 | 6 | 1944 | 34992 | 629856 |
| **Total** | **50** | **6600** | **−24000** | **2032800** |

μ₂ = 132, μ₃ = −480, μ₄ = 40656
- Karl Pearson = (27 − 30.91)/11.49 = **−0.340**
- Bowley = (35.94 + 19.38 − 56)/16.56 = **−0.042**
- β₁ = **0.100**, γ₁ = **−0.317**
- β₂ = **2.333**, γ₂ = **−0.667**

**Interpretation:** negatively skewed and platykurtic.

### Applications
- **Skewness:** study of income, prices and marks; in ML, highly skewed features may be transformed (e.g., log transformation for positive values).
- **Kurtosis:** detecting heavy tails and a tendency to extreme values, e.g., risk analysis in finance.

---

## 2.2 Correlation

### Concept
**Correlation** measures the **strength and direction** of the relationship between two variables. The coefficient `r` lies between **−1 and +1**.

> Correlation does **not** prove causation.

### Types of Correlation
| Type | Value of r | Meaning |
|---|---|---|
| **Perfect positive** | r = +1 | All points on a rising straight line |
| **Moderate positive** | about +0.5 | Y generally increases with X |
| **No correlation** | r = 0 | No **linear** relationship |
| **Moderate negative** | about −0.5 | Y generally decreases as X increases |
| **Perfect negative** | r = −1 | All points on a falling straight line |

> The limits used for "moderate" vary between books.

### Scatter Diagram
A graph of the pairs (X, Y) as points.
```
Perfect positive       Moderate positive       No correlation
Y|          *          Y|        *   *         Y|  *     *   *
 |       *              |    *     *            |     *
 |    *                 |  *    *               |  *    *   *
 | *                    | *   *                 |    *     *
 +------------ X        +------------ X         +------------ X

Perfect negative       Moderate negative
Y| *                   Y| *   *
 |    *                 |   *    *
 |       *              |     *     *
 |          *           |        *    *
 +------------ X        +------------ X
```

### Karl Pearson's Coefficient of Correlation
```math
r = \frac{N\Sigma XY - \Sigma X \, \Sigma Y}{\sqrt{N\Sigma X^2 - (\Sigma X)^2}\ \sqrt{N\Sigma Y^2 - (\Sigma Y)^2}}
```
It measures **linear** relationship.

**Example** (X = hours of study, Y = marks in a short test)
| X | Y | X² | Y² | XY |
|---|---|---|---|---|
| 2 | 4 | 4 | 16 | 8 |
| 3 | 5 | 9 | 25 | 15 |
| 5 | 7 | 25 | 49 | 35 |
| 6 | 10 | 36 | 100 | 60 |
| 9 | 14 | 81 | 196 | 126 |
| **25** | **40** | **155** | **386** | **244** |

```
r = (5×244 − 25×40) / √[(5×155 − 25²)(5×386 − 40²)]
  = 220 / √(150 × 330)
  = 0.989
```
**Interpretation:** very strong positive correlation.

### Spearman's Rank Correlation Coefficient
Used for **ranked** data or when values can be arranged in order.

**Without repeated ranks**
```math
\rho = 1 - \frac{6\Sigma d^2}{n(n^2-1)}
```
where `d` = difference between the two ranks. (Rank 1 = highest value.)

| X | Y | R₁ | R₂ | d = R₁ − R₂ | d² |
|---|---|---|---|---|---|
| 86 | 80 | 2 | 2 | 0 | 0 |
| 72 | 75 | 4 | 3 | 1 | 1 |
| 91 | 88 | 1 | 1 | 0 | 0 |
| 65 | 60 | 5 | 5 | 0 | 0 |
| 78 | 70 | 3 | 4 | −1 | 1 |
| 55 | 58 | 6 | 6 | 0 | 0 |
| **Total** |  |  |  | 0 | **2** |

`ρ = 1 − (6×2)/(6×35) =` **0.943** → very strong agreement.

**With repeated (tied) ranks**
- Give each tied value the **average** of the ranks it would occupy.
- For **each** tied group of size `m` (in either series), add the correction `(m³ − m)/12` to Σd².

```math
\rho = 1 - \frac{6\left[\Sigma d^2 + \Sigma \frac{m^3-m}{12}\right]}{n(n^2-1)}
```

| X | Y | R₁ | R₂ | d | d² |
|---|---|---|---|---|---|
| 50 | 40 | 6 | 6 | 0 | 0 |
| 60 | 50 | 4 | 3.5 | 0.5 | 0.25 |
| 60 | 45 | 4 | 5 | −1 | 1 |
| 70 | 50 | 2 | 3.5 | −1.5 | 2.25 |
| 80 | 70 | 1 | 1 | 0 | 0 |
| 60 | 60 | 4 | 2 | 2 | 4 |
| **Total** |  |  |  | 0 | **7.5** |

- In X, 60 occurs 3 times: correction = (27 − 3)/12 = 2
- In Y, 50 occurs 2 times: correction = (8 − 2)/12 = 0.5

`ρ = 1 − 6(7.5 + 2.5)/210 =` **0.714** → strong positive agreement.

### Applications
Study hours and marks, advertising and sales, height and weight, comparing two judges' rankings, feature selection in ML.

---

## 2.3 Regression

### Concept, Definition and Importance
**Regression** is a method of expressing the **average relationship** between variables as an equation, used to **estimate** one variable from another.

- **Independent variable:** used for prediction.
- **Dependent variable:** the one being predicted.
- **Importance:** prediction, forecasting, measuring how much one variable changes with another; basis of **linear regression** in ML.

| Correlation | Regression |
|---|---|
| Measures strength and direction | Gives an equation for estimation |
| Symmetric (X with Y = Y with X) | Y on X and X on Y are different |
| Unit-free | Regression coefficients depend on units |

### Regression Equations
| Line | Equation | Use |
|---|---|---|
| **Y on X** | Y − Ȳ = b_yx (X − X̄) | Predict Y from X |
| **X on Y** | X − X̄ = b_xy (Y − Ȳ) | Predict X from Y |

```math
b_{yx} = \frac{N\Sigma XY - \Sigma X\Sigma Y}{N\Sigma X^2 - (\Sigma X)^2} = r\frac{\sigma_y}{\sigma_x}
```
```math
b_{xy} = \frac{N\Sigma XY - \Sigma X\Sigma Y}{N\Sigma Y^2 - (\Sigma Y)^2} = r\frac{\sigma_x}{\sigma_y}
```

### Step-by-Step Derivation (Y on X)
1. Assume the line `Y = a + bX`.
2. **Least squares:** choose a and b so that `S = Σ(Y − a − bX)²` is minimum.
3. Differentiate partially with respect to a and b (treating the other as constant) and equate to 0. This gives the **normal equations**:
   - `ΣY = Na + bΣX`
   - `ΣXY = aΣX + bΣX²`
4. Divide the first by N: `Ȳ = a + bX̄`. So the line passes through (X̄, Ȳ) and `a = Ȳ − bX̄`.
5. Solve the two normal equations for b: `b_yx = (NΣXY − ΣXΣY) / (NΣX² − (ΣX)²)`.
6. Substitute a: `Y − Ȳ = b_yx (X − X̄)`.

> For **X on Y**, start with `X = c + dY` and repeat the steps, minimizing the errors in X.

### Properties of Regression Equations
| Property | Explanation |
|---|---|
| **Linearity** | Both equations are straight lines |
| **Common point** | Both lines pass through the **means** (X̄, Ȳ) |
| **Relation with r** | r² = b_yx × b_xy, so r = ±√(b_yx × b_xy) |
| **Same sign** | r, b_yx and b_xy have the same sign (when both variables vary) |
| **Product limit** | b_yx × b_xy ≤ 1 |
| **Slope relationship** | In the X–Y plane, slope of Y on X is b_yx; slope of X on Y is 1/b_xy (if b_xy ≠ 0) |
| **Angle between lines** | r = ±1: lines coincide. r = 0: lines are perpendicular (Y = Ȳ and X = X̄) |
| **Sum of residuals** | For a least-squares line with intercept, Σ(observed − estimated) = 0 |
| **Change of origin and scale** | Coefficients are not affected by change of origin, but are affected by change of scale |

### Problem 1: Raw Data
Using the correlation example: N = 5, ΣX = 25, ΣY = 40, ΣX² = 155, ΣY² = 386, ΣXY = 244.

```
X̄ = 5,  Ȳ = 8
b_yx = 220/150 = 1.4667
b_xy = 220/330 = 0.6667

Y on X :  Y − 8 = 1.4667(X − 5)   →  Y = 1.4667X + 0.6667
X on Y :  X − 5 = 0.6667(Y − 8)   →  X = 0.6667Y − 0.3333
```
**Estimation**
- Y when X = 7: `1.4667×7 + 0.6667 =` **10.93**
- X when Y = 12: `0.6667×12 − 0.3333 =` **7.67**

**Check of residuals** (Y on X; rounded values)
| X | Y | Estimated Ŷ | Residual Y − Ŷ |
|---|---|---|---|
| 2 | 4 | 3.60 | 0.40 |
| 3 | 5 | 5.07 | −0.07 |
| 5 | 7 | 8.00 | −1.00 |
| 6 | 10 | 9.47 | 0.53 |
| 9 | 14 | 13.87 | 0.13 |
| **Total** |  |  | ≈ **0** (−0.01 is due to rounding) |

Also, √(1.4667 × 0.6667) = **0.989** = r.

### Problem 2: Discrete Data (with frequencies)
Here f is the number of times each pair (X, Y) occurs.

| X | Y | f | fX | fY | fX² | fY² | fXY |
|---|---|---|---|---|---|---|---|
| 1 | 3 | 2 | 2 | 6 | 2 | 18 | 6 |
| 2 | 5 | 3 | 6 | 15 | 12 | 75 | 30 |
| 3 | 6 | 5 | 15 | 30 | 45 | 180 | 90 |
| 4 | 8 | 3 | 12 | 24 | 48 | 192 | 96 |
| 5 | 9 | 2 | 10 | 18 | 50 | 162 | 90 |
| **Total** |  | **15** | **45** | **93** | **157** | **627** | **312** |

```
X̄ = 3,  Ȳ = 6.2
Numerator = 15×312 − 45×93 = 495
b_yx = 495 / (15×157 − 45²) = 495/330 = 1.5
b_xy = 495 / (15×627 − 93²) = 495/756 = 0.6548

Y on X :  Y = 1.5X + 1.7
X on Y :  X = 0.6548Y − 1.0595
r = √(1.5 × 0.6548) = 0.991
```
- Y when X = 6: **10.7**

### Problem 3: Grouped Frequency Distribution (Bivariate)
| Y \ X | 0–10 | 10–20 | 20–30 | Total |
|---|---|---|---|---|
| **0–20** | 4 | 2 | 0 | 6 |
| **20–40** | 1 | 6 | 1 | 8 |
| **40–60** | 0 | 2 | 4 | 6 |
| **Total** | 5 | 10 | 5 | **20** |

**Step deviations** using mid-points: `u = (x − 15)/10` (h = 10) and `v = (y − 30)/20` (k = 20). So u and v take the values −1, 0, 1.

```
Σfu = −5 + 0 + 5 = 0          Σfv = −6 + 0 + 6 = 0
Σfu² = 5 + 5 = 10             Σfv² = 6 + 6 = 12
Σfuv = 4(1) + 4(1) = 8        (other non-empty cells have uv = 0)

X̄ = 15,  Ȳ = 30
b_vu = (NΣfuv − Σfu Σfv)/(NΣfu² − (Σfu)²) = 160/200 = 0.8
b_uv = (NΣfuv − Σfu Σfv)/(NΣfv² − (Σfv)²) = 160/240 = 0.6667

b_yx = b_vu × (k/h) = 0.8 × 2      = 1.6
b_xy = b_uv × (h/k) = 0.6667 × 0.5 = 0.3333

Y on X :  Y = 1.6X + 6
X on Y :  X = 0.3333Y + 5
r = √(1.6 × 0.3333) = 0.730
```
- Y when X = 18: **34.8**
- X when Y = 45: **20**

### Applications
Predicting sales from advertising, marks from study hours, house price from area, demand from price.

---

# Unit III: Matrix Operations

## 3.1 Scalars, Vectors, Matrices and Determinants

### Scalars and Vectors
| | Scalar | Vector |
|---|---|---|
| Definition | Has **magnitude** only (can be a signed number) | Has **magnitude and direction** |
| Examples | Temperature, mass, speed (50 km/h) | Velocity, force, displacement |
| In data science | A single value | An ordered list of values, e.g., features `(19, 85, 6)` |

**Types of vectors**
| Type | Meaning |
|---|---|
| Zero (null) | Magnitude 0 |
| Unit | Magnitude 1 |
| Row / Column | Written as one row / one column |
| Equal | Same magnitude and direction |
| Negative | Same magnitude, opposite direction |
| Parallel (collinear) | Along the same or opposite direction |

**Operations on vectors** (let a = (2, 3), b = (4, 1))
| Operation | Rule | Result |
|---|---|---|
| Addition | Add components | (6, 4) |
| Subtraction | Subtract components | (−2, 2) |
| Scalar multiplication | Multiply each component, 3a | (6, 9) |
| Dot product (result is a scalar) | a₁b₁ + a₂b₂ | 11 |
| Magnitude | √(a₁² + a₂²) | √13 |

### Introduction to Matrices
A **matrix** is a rectangular arrangement of elements in **rows and columns**.

```math
A = \begin{bmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \end{bmatrix}
```
- **Order** = rows × columns (here 2 × 3).
- **Element** `aᵢⱼ` = element in row i and column j.
- **Equality:** two matrices are equal if they have the **same order** and **all corresponding elements are equal**.

### Types of Matrices
| Type | Condition | Example (rows separated by `;`) |
|---|---|---|
| Row | Only one row | [1 2 3] |
| Column | Only one column | [1; 2; 3] |
| Square | Rows = columns | [1 2; 3 4] |
| Diagonal | Square; all non-diagonal elements 0 | [2 0; 0 5] |
| Identity (I) | Diagonal with all diagonal elements 1 | [1 0; 0 1] |
| Zero (O) | All elements 0 | [0 0; 0 0] |
| Symmetric | Aᵀ = A | [1 7; 7 3] |
| Skew-symmetric | Aᵀ = −A (diagonal elements are 0) | [0 4; −4 0] |

### Determinants
A **determinant** is a number associated with a **square** matrix. It is written `det A` or `|A|`.

**2 × 2**
```math
\begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc
```
Example: for A = [2 3; 1 4], det A = 8 − 3 = **5**

**3 × 3** (expansion along the first row, signs **+ − +**)
```math
\begin{vmatrix} a & b & c \\ d & e & f \\ g & h & i \end{vmatrix} = a(ei - fh) - b(di - fg) + c(dh - eg)
```
**Example**
```math
\begin{vmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 1 & 0 & 6 \end{vmatrix} = 1(24 - 0) - 2(0 - 5) + 3(0 - 4) = 22
```
> If det A = 0, the matrix is **singular**; otherwise it is **non-singular**.

---

## 3.2 Matrix Operations

Examples use `A = [2 3; 1 4]` and `B = [5 1; 2 3]`.

### Addition and Subtraction
**Rule:** matrices must have the **same order**; add or subtract corresponding elements.

```math
A + B = \begin{bmatrix} 7 & 4 \\ 3 & 7 \end{bmatrix}, \qquad A - B = \begin{bmatrix} -3 & 2 \\ -1 & 1 \end{bmatrix}
```
| Property of addition | Rule |
|---|---|
| Commutative | A + B = B + A |
| Associative | (A + B) + C = A + (B + C) |
| Additive identity | A + O = A |
| Additive inverse | A + (−A) = O |

> Subtraction is **not** commutative: A − B ≠ B − A in general.

### Scalar Multiplication
Multiply **every element** by the scalar k.
```math
3A = \begin{bmatrix} 6 & 9 \\ 3 & 12 \end{bmatrix}
```
- Properties: k(A + B) = kA + kB; (k + l)A = kA + lA; k(lA) = (kl)A.
- **Applications:** increasing all prices by 10% (multiply by 1.1), changing image brightness, scaling data.

### Matrix Multiplication
**Condition:** AB exists only if **columns of A = rows of B**. If A is m × n and B is n × p, then AB is **m × p**.

**Rule:** multiply a **row** of the first by a **column** of the second and add.
```math
AB = \begin{bmatrix} 2(5)+3(2) & 2(1)+3(3) \\ 1(5)+4(2) & 1(1)+4(3) \end{bmatrix} = \begin{bmatrix} 16 & 11 \\ 13 & 13 \end{bmatrix}
```
```math
BA = \begin{bmatrix} 11 & 19 \\ 7 & 18 \end{bmatrix}
```
| Property (when the products are defined) | Rule |
|---|---|
| Not commutative in general | AB ≠ BA |
| Associative | (AB)C = A(BC) |
| Distributive | A(B + C) = AB + AC |
| Identity | AI = IA = A (square A, I of same order) |

### Transpose
The **transpose** Aᵀ is obtained by **interchanging rows and columns**. An m × n matrix becomes n × m.
```math
A^T = \begin{bmatrix} 2 & 1 \\ 3 & 4 \end{bmatrix}
```
| Property | Rule |
|---|---|
| Double transpose | (Aᵀ)ᵀ = A |
| Sum | (A + B)ᵀ = Aᵀ + Bᵀ |
| Scalar | (kA)ᵀ = kAᵀ |
| Product | (AB)ᵀ = BᵀAᵀ (order reverses) |

**Applications:** checking symmetric and skew-symmetric matrices, switching rows and columns of datasets, formulas in ML such as XᵀX.

### Solving Linear Equations using Cramer's Rule
For a system `AX = B` with as many equations as unknowns:

**Procedure**
1. Write the coefficient determinant **D**.
2. Form Dx by replacing the **x-column** with the constants. Similarly form Dy and Dz.
3. If **D ≠ 0**: `x = Dx/D`, `y = Dy/D`, `z = Dz/D`.

> If D = 0, Cramer's rule cannot be used (the system has either no solution or infinitely many).

**Example 1 (2 variables):** `3x + 2y = 12`, `x − y = −1`

| Determinant | Calculation | Value |
|---|---|---|
| D = [3 2; 1 −1] | 3(−1) − 2(1) | −5 |
| Dx = [12 2; −1 −1] | 12(−1) − 2(−1) | −10 |
| Dy = [3 12; 1 −1] | 3(−1) − 12(1) | −15 |

**x = 2, y = 3**

**Example 2 (3 variables):**
```
x + y + z = 6
2x − y + z = 3
x + 2y − z = 2
```
D = 7, Dx = 7, Dy = 14, Dz = 21

**x = 1, y = 2, z = 3**

---

## 3.3 Advanced Applications of Matrices

### Eigenvalues and Eigenvectors
For a square matrix A, if
```math
A v = \lambda v, \qquad v \neq 0
```
then **λ** is an **eigenvalue** and **v** is the corresponding **eigenvector**. A only scales v (a negative λ reverses it, and λ = 0 sends it to zero).

**Steps for a 2 × 2 matrix**
1. Solve the **characteristic equation** det(A − λI) = 0.
2. Shortcut: `λ² − (trace)λ + det A = 0`, where trace = sum of diagonal elements.
3. For each λ, solve (A − λI)v = 0.

**Example:** A = [4 1; 2 3]
```
trace = 7,  det = 10
λ² − 7λ + 10 = 0
(λ − 5)(λ − 2) = 0   →   λ = 5, 2

For λ = 5 :  −x + y = 0   →  y = x     →  v = (1, 1)
For λ = 2 :  2x + y = 0   →  y = −2x   →  v = (1, −2)
```
> Any **non-zero multiple** of an eigenvector is also an eigenvector.
> **Check:** sum of eigenvalues = trace (7); product = determinant (10).

### Role of Matrices in Machine Learning (Concept)
| Use | Role of matrices |
|---|---|
| **Data representation** | A dataset is a matrix: rows = samples, columns = features |
| **Images** | A grayscale image is a matrix of pixel values |
| **Linear regression** | Predictions are written as ŷ = Xw |
| **Neural networks** | Each layer uses matrix multiplication with weights |
| **PCA** | Eigenvectors of the covariance matrix give the main directions of variation; eigenvalues give the variance along them |
| **Recommendation systems** | User–item ratings form a matrix |

---

# Unit IV: Derivatives and its Applications

## 4.1 Introduction to Derivatives

### Concept of Derivative
The **derivative** of a function is its **instantaneous rate of change**. Geometrically, it is the **slope of the tangent** to the curve.

```math
f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}
```
(provided the limit exists)

**Notation:** f′(x), dy/dx, d/dx f(x)

**Example from the definition:** f(x) = x²
```
[(x + h)² − x²] / h  =  (2xh + h²) / h  =  2x + h   →  2x  as h → 0
```

### Basic Rules of Differentiation
Here u and v are differentiable functions of x, and c and n are constants.

| Rule | Formula |
|---|---|
| Constant | d/dx (c) = 0 |
| **Power** | d/dx (xⁿ) = n·xⁿ⁻¹ |
| **Constant multiple** | (cu)′ = c·u′ |
| **Sum and difference** | (u ± v)′ = u′ ± v′ |
| **Product** | (uv)′ = u′v + uv′ |
| **Quotient** | (u/v)′ = (u′v − uv′) / v², where v ≠ 0 |

> The power rule applies wherever the expressions are defined.

### Solved Problems
**1. Power rule:** y = x⁵ → dy/dx = **5x⁴**
Also, y = √x = x^(1/2) → dy/dx = **1/(2√x)**, x > 0

**2. Constant multiple rule:** y = 7x³ → dy/dx = 7 × 3x² = **21x²**

**3. Sum and difference rule:** y = x⁴ + 3x² − 5x + 8 → dy/dx = **4x³ + 6x − 5**

**4. Product rule:** y = (x² + 1)(x − 3)
```
u = x² + 1,  u′ = 2x
v = x − 3,   v′ = 1
y′ = 2x(x − 3) + (x² + 1)(1) = 3x² − 6x + 1
```

**5. Quotient rule:** y = (x² + 1)/(x − 1), x ≠ 1
```
y′ = [2x(x − 1) − (x² + 1)(1)] / (x − 1)²
   = (x² − 2x − 1) / (x − 1)²
```

---

## 4.2 Techniques of Differentiation

### Standard Derivatives
| Function | Derivative |
|---|---|
| xⁿ | n·xⁿ⁻¹ |
| eˣ | eˣ |
| aˣ (a > 0) | aˣ ln a |
| sin x | cos x |
| cos x | −sin x |
| tan x | sec² x |
| cot x | −cosec² x |
| sec x | sec x · tan x |
| cosec x | −cosec x · cot x |

> Trigonometric formulas assume x is in **radians** and the function is defined.

### Polynomial Functions
y = 2x⁴ − 5x³ + x − 9 → dy/dx = **8x³ − 15x² + 1**

### Exponential Functions
- y = 5eˣ → **5eˣ**
- y = 2ˣ → **2ˣ ln 2**
- y = x²eˣ → (product rule) **eˣ(x² + 2x)**

### Trigonometric Functions
- y = 3 sin x + 4 cos x → **3 cos x − 4 sin x**
- y = x sin x → **sin x + x cos x**
- y = sin x / x (x ≠ 0) → **(x cos x − sin x)/x²**

### Higher Order Derivatives
Differentiating again and again gives higher order derivatives.

| Order | Notation |
|---|---|
| First | f′(x) or dy/dx |
| Second | f″(x) or d²y/dx² |
| Third | f‴(x) or d³y/dx³ |

| Function | f′ | f″ | f‴ |
|---|---|---|---|
| x⁴ − 2x³ + 5x | 4x³ − 6x² + 5 | 12x² − 12x | 24x − 12 |
| e²ˣ | 2e²ˣ | 4e²ˣ | 8e²ˣ |
| sin x | cos x | −sin x | −cos x |

> For e²ˣ, write it as eˣ·eˣ and apply the product rule to get 2e²ˣ.

**Meaning:** if s(t) is position, s′ is **velocity**, s″ is **acceleration**, and s‴ is the rate of change of acceleration (jerk).

---

## 4.3 Optimization using Derivatives

### Increasing and Decreasing Functions
For a differentiable function on an interval:

| Condition on the interval | Function is |
|---|---|
| f′(x) > 0 | **Increasing** |
| f′(x) < 0 | **Decreasing** |
| f′(x) = 0 throughout | **Constant** |

A **critical point** is a point in the domain where f′(x) = 0 or f′(x) does not exist.

### First Derivative Test
At a critical point c where f is continuous:

| Sign of f′ around c | Result |
|---|---|
| Changes **+ to −** | **Local maximum** |
| Changes **− to +** | **Local minimum** |
| No change | Neither |

### Steps to find Maxima and Minima
1. Find f′(x).
2. Find the critical points.
3. Divide the domain into intervals at these points (and at any breaks in the domain).
4. Check the sign of f′ in each interval.
5. Apply the test and substitute in **f(x)** to get the values.

> **Second derivative check:** if f′(c) = 0, then f″(c) < 0 gives a local maximum and f″(c) > 0 gives a local minimum. If f″(c) = 0, the check gives no conclusion.

### Solved Problem 1
f(x) = 2x³ − 9x² + 12x + 1

```
f′(x) = 6x² − 18x + 12 = 6(x − 1)(x − 2)
Critical points: x = 1, 2
```
| Interval | Test point | Sign of f′ | Behaviour |
|---|---|---|---|
| x < 1 | 0 | + | Increasing |
| 1 < x < 2 | 1.5 | − | Decreasing |
| x > 2 | 3 | + | Increasing |

- **Local maximum** at x = 1: f(1) = **6**
- **Local minimum** at x = 2: f(2) = **5**
- Check: f″(x) = 12x − 18, so f″(1) = −6 and f″(2) = 6.

### Solved Problem 2: Real-life Application
Profit (in ₹ thousand) from x units: P(x) = −2x² + 40x − 50, where 0 ≤ x ≤ 18.

```
P′(x) = −4x + 40 = 0   →   x = 10
x < 10 : P′ > 0 (increasing)
x > 10 : P′ < 0 (decreasing)
P(10) = −200 + 400 − 50 = 150
```
**Maximum profit is ₹150 thousand at 10 units.** (It is the absolute maximum here, as P increases before 10 and decreases after it.)

### Applications of Optimization
Maximizing profit, minimizing cost or material, and **minimizing error (loss)** while training ML models.
