# Retail Customer Behaviour Analysis Across Store Locations

## 📌 Overview
This repository contains a statistical analysis evaluating customer purchasing behavior, satisfaction ratings, product category preferences, and promotional campaign effectiveness across three retail store regions: **City Center**, **Suburb**, and **Rural**. Completed as part of **Module 3: Summative Assessment 2**, this project pairs formal hypothesis testing with business-relevant **Minimum Detectable Effect (MDE)** thresholds to translate statistical results into actionable retail strategies.

## 📂 Repository Structure
```text
customer-retail-behaviour/
└── module_3/
    └── Summative_Assesment_2/
        ├── [your_notebook_name].ipynb      # Main statistical analysis and visualizations
        └── retail_store_customer_data.csv # Retail dataset (1,500 customer records)
```

## 🎯 Business Questions & MDE Benchmarks
The analysis evaluates four core hypotheses against pre-defined practical business thresholds (α = 0.05):

1. **Spending Across Locations:** Do average customer spend amounts differ across City Center, Suburb, and Rural stores?
   * *Business MDE:* ≥ 15% difference in spending between locations.
2. **Customer Satisfaction Across Locations:** Do satisfaction ratings (1–10 scale) vary by store location?
   * *Business MDE:* ≥ 1.0-point difference between locations.
3. **Promotional Impact:** Do promotional periods generate significantly higher spending than non-promotional periods?
   * *Business MDE:* ≥ $15 increase (or ≥ 25% uplift target to justify margin reduction).
4. **Product Category Preferences:** Is product mix (`Electronics`, `Clothing`, `Groceries`) associated with store location?

## 🛠️ Tools & Statistical Methods
* **Language:** Python 3.x
* **Libraries:** `pandas`, `numpy`, `scipy.stats`, `statsmodels`, `matplotlib`, `seaborn`
* **Data Quality & Assumption Checks:** Shapiro-Wilk normality tests, median-centered Levene tests for variance homogeneity, and contingency table expected-frequency checks.
* **Hypothesis Tests:**
  * **Welch's One-Way ANOVA** + Holm-adjusted pairwise Welch *t*-tests (Spending across locations)
  * **Kruskal–Wallis Test** + Holm-adjusted pairwise Mann–Whitney *U* tests (Customer satisfaction)
  * **Welch's Independent-Samples *t*-Test** (Promotional vs. Non-Promotional spending)
  * **Chi-Square Test of Independence** (Product category preferences)

## 📊 Key Findings

| Analysis Area | Statistical Result | Effect Size | Practical / Business Impact |
| :--- | :--- | :--- | :--- |
| **Spending by Location** | $F(2, 955.9) = 1457.41, p < 0.001$ (Reject $H_0$) | $\eta^2 = 0.649$ (Large) | **Met MDE:** City Center ($78.89), Suburb ($59.16), and Rural ($40.46) all differ by > 33% pairwise. |
| **Customer Satisfaction** | $H(2) = 359.55, p < 0.001$ (Reject $H_0$) | $\eta^2 = 0.244$ (Descriptive) | **Met MDE:** City Center (7.95), Suburb (7.01), and Rural (5.96) show 1.0–2.0 point gaps. |
| **Promotional Spending** | $t(1295.8) = 0.244, p = 0.807$ (Fail to reject $H_0$) | Cohen's $d = 0.013$ (Negligible) | **Failed MDE:** Promotional ($60.02) vs. Non-Promotional ($59.77) yielded only a $0.25 (+0.42%) lift. |
| **Product Preferences** | $\chi^2(4) = 4.768, p = 0.312$ (Fail to reject $H_0$) | Cramér's $V = 0.040$ (Negligible) | **No Association:** Category share is broadly consistent across all three regions. |

## 💡 Business Recommendations
* **Tailor Location Operations:** Align inventory depth, staffing, and service capacity with local demand—particularly accounting for higher basket sizes in City Center versus Rural stores.
* **Prioritize Rural Service Quality:** Address the ~2.0-point satisfaction gap in Rural locations by investigating checkout experience, stock availability, and customer feedback.
* **Reassess Promotional Strategy:** Avoid scaling broad promotions assuming automatic basket-size increases; run controlled A/B experiments measuring incremental gross margin and repeat visits.
* **Maintain Consistent Core Assortment:** Keep broad category mixes uniform across regions while optimizing at the local SKU level.

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd customer-retail-behaviour/module_3/Summative_Assesment_2
   ```

2. **Install required dependencies:**
   ```bash
   pip install pandas numpy scipy statsmodels matplotlib seaborn jupyter
   ```

3. **Run the notebook:**
   Ensure `retail_store_customer_data.csv` is in the same directory as the notebook, then launch Jupyter:
   ```bash
   jupyter notebook
   ```

## 👤 Author
* **Muielvis** – [GitHub Profile](https://github.com)

