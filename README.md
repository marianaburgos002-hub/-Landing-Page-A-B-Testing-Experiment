# 🧪 Landing Page A/B Testing Experiment

Statistical analysis of an A/B experiment conducted on **40,000 unique users** to evaluate the impact of two landing page versions (**Version A** vs. **Version B**) on **conversion rate** and **average spend per converted user**, complemented by segmentation analyses across **traffic source** and **user type**.

---
## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset and Variables](#-dataset-and-variables)
- [Methodology and Statistical Tests](#-methodology-and-statistical-tests)
- [Key Findings](#-key-findings)
- [Visualizations](#-visualizations)
- [Business Recommendations](#-business-recommendations)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)

---
## 🎯 Project Overview

The primary goal is to support a **data-driven business decision** by identifying which landing page version maximizes both conversion volume and economic value per user, while examining how acquisition channels and user history relate to conversion outcomes.

The analysis follows seven structured stages:
1. **Data Exploration and Validation (EDA):** Checking data integrity, column types, user uniqueness, and category distributions.
2. **Average Spend Analysis (A vs. B):** Testing variance equality and comparing mean spend among converted users.
3. **Conversion Rate Analysis (A vs. B):** Comparing conversion proportions between both landing page variants.
4. **Traffic Source vs. Conversion:** Testing statistical independence between acquisition channels and conversion.
5. **User Type vs. Conversion:** Evaluating whether new and returning users convert at different rates.
6. **Data Visualization:** Plotting absolute counts and relative proportions side by side to prevent sample-size misinterpretation.
7. **Executive Insights:** Translating statistical results into actionable recommendations for stakeholders.

---
## 🗂️ Dataset and Variables

- **File:** `landing_experiment.csv`
- **Sample Size:** 40,000 unique users (no missing values or duplicate `user_id` records)
- **Experiment Window:** `2026-01-01` to `2026-01-28` (28 days)
- **Variant Split:**
  - **Landing A:** 19,982 users (49.96%)
  - **Landing B:** 20,018 users (50.05%)

| Variable | Data Type | Description |
| :--- | :--- | :--- |
| `user_id` | `object` | Unique user identifier |
| `date` | `datetime64` | Date when the user was exposed to the landing page |
| `landing` | `object` | Assigned landing page variant (`A` or `B`) |
| `region` | `object` | User geographic region (`Norte`, `Centro`, `Sur`, `Occidente`, `Oriente`) |
| `dispositivo` | `object` | Device used (`Mobile`: 24,829 / `Desktop`: 15,171) |
| `traffic_source` | `object` | Acquisition channel (`Organic`, `Ads`, `Email`, `Referral`) |
| `user_type` | `object` | User history segment (`Nuevo`: 26,033 / `Recurrente`: 13,967) |
| `converted` | `int64` | Conversion flag (`1` = Converted [5,706], `0` = Did not convert [34,294]) |
| `gasto` | `float64` | Amount spent by the user (`0.00` if not converted; mean of `$65.37` among converted users) |

---

## 🔬 Methodology and Statistical Tests
All hypothesis tests were evaluated at a significance level of **$\alpha = 0.05$**:

1. **Variance Homogeneity and Average Spend (`gasto` among converted users):**
   - **Levene's Test:** Assessed equality of variances between converted users on Landing A ($n = 2,512$) and Landing B ($n = 3,194$).
   - **Welch's t-test (`equal_var=False`):** Applied for independent samples given unequal variances between groups.
2. **Conversion Rate (`converted` by landing variant):**
   - **Two-proportion Z-test (`proportions_ztest`):** Tested whether conversion rates differed significantly between Landing A and Landing B.
3. **Categorical Association (`traffic_source` and `user_type` vs. `converted`):**
   - **Pearson's Chi-square test ($\chi^2$):** Evaluated independence using contingency tables.

---
## 📊 Key Findings

### Hypothesis Test Summary ($\alpha = 0.05$)

| Analysis | Statistical Test | Statistic | $p$-value | Null ($H_0$) Decision | Takeaway |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Spend Variance (A vs. B)** | Levene's Test | `29.1765` | `0.000000` | Rejected | Unequal variances; justifies Welch's t-test |
| **Average Spend (A vs. B)** | Welch's t-test | `-9.4810` | `0.0000` | **Rejected** | **Version B** yields higher average spend per converted user |
| **Conversion Rate (A vs. B)** | Two-proportion Z-test | `-9.6774` | `3.76e-22` | **Rejected** | **Version B (15.96%)** outperforms **A (12.57%)** (+3.39 pp) |
| **Traffic Source vs. Conversion** | Chi-square ($\chi^2$) | `8.6621` | `0.0341` | **Rejected** | Significant association (modest differences across channels) |
| **User Type vs. Conversion** | Chi-square ($\chi^2$) | `0.5135` | `0.4736` | Fail to reject | No significant difference between New and Returning users |

### Segment Breakdown
- **By Landing Page Version:**
  - **Page A:** 2,512 conversions / 19,982 users → **12.57%** conversion rate.
  - **Page B:** 3,194 conversions / 20,018 users → **15.96%** conversion rate.
- **By Traffic Source (`traffic_source`):**
  - **Email:** 918 / 6,123 → **14.99%**
  - **Ads:** 1,759 / 11,935 → **14.74%**
  - **Referral:** 549 / 3,955 → **13.88%**
  - **Organic:** 2,480 / 17,987 → **13.79%** *(highest raw volume, lowest relative conversion rate)*
- **By User Type (`user_type`):**
  - **Nuevo (New):** 3,738 / 26,033 → **14.36%**
  - **Recurrente (Returning):** 1,968 / 13,967 → **14.09%**

---
## 📈 Visualizations

The notebook pairs grouped bar charts (raw counts) with 100% stacked bar charts (relative proportions) to avoid volume-driven misreadings:
- **Conversion by Traffic Source:** Shows that while `Organic` generates the highest total conversions (~2,480 out of ~18,000 users), `Email` (~15.0%) and `Ads` (~14.7%) achieve slightly higher conversion efficiency.
- **Conversion by User Type:** Visually confirms nearly identical conversion proportions (~14%) across new and returning users, aligning with the Chi-square result ($p = 0.4736$).

---
## 💡 Business Recommendations

1. **Roll out Version B as the primary landing page:** Version B demonstrates statistically significant gains in both conversion rate ($15.96\%$ vs. $12.57\%$, $p = 3.76 \times 10^{-22}$) and average spend per converted user ($t = -9.4810$, $p < 0.0001$).
2. **Focus acquisition investment on higher-efficiency channels:** Prioritize marketing spend and campaigns on **Email (14.99%)** and **Ads (14.74%)**, while continuing to optimize **Organic** traffic to capture value from its large volume.
3. **Keep user-type messaging unified and run follow-up A/B tests:** Because new and returning users convert at statistically similar rates ($p = 0.4736$), segmenting the landing page solely by user history is not warranted; continue iterating with targeted A/B tests on layout and UX to drive further gains.

---
## 🛠️ Tech Stack

- **Language:** Python 3.9
- **Data Manipulation & Analysis:** `pandas`, `numpy`
- **Inferential Statistics:** `scipy.stats` (`levene`, `ttest_ind`, `chi2_contingency`), `statsmodels` (`proportions_ztest`)
- **Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook

---
