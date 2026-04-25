# Student Academic Performance — EDA Analysis
### AI/ML Internship Program | Week 1 of 8

**Student:** [Your Name]  
**Instructor:** Zain Ul Abideen  
**Dataset:** Students Performance in Exams  
**Tools:** Python, NumPy, Pandas, Matplotlib, Seaborn  

---

## Project Overview

This project is a complete Exploratory Data Analysis (EDA) of 1,000 student exam records. The goal was to uncover patterns in student performance across math, reading, and writing using Python data science libraries. The analysis covers statistical summaries, group comparisons, feature engineering, and professional visualizations.

---

## Dataset

| Property | Detail |
|----------|--------|
| Source | Kaggle — Students Performance in Exams |
| Rows | 1,000 students |
| Columns | 8 (5 categorical, 3 numerical) |
| Target Variables | Math Score, Reading Score, Writing Score |

**Columns:** `gender`, `race/ethnicity`, `parental level of education`, `lunch`, `test preparation course`, `math score`, `reading score`, `writing score`

---

## Key Findings

- **Test preparation works** — 358 students completed the course and scored 5–10% higher across all three subjects compared to the 642 who did not. Writing showed the largest improvement gap.
- **Parental education predicts performance** — Students with parents holding a master's degree averaged 73.6 overall, while those whose parents only completed high school averaged 63.1 — a gap of over 10 points.
- **Reading and writing are strongly linked** — The two subjects have a Pearson correlation of 0.95, meaning students who perform well in one almost always perform well in the other.

---

## Tools & Libraries

| Library | Version | Purpose |
|---------|---------|---------|
| Python | 3.10 | Core language |
| NumPy | 1.24+ | Array operations, manual statistics |
| Pandas | 2.0+ | Data loading, manipulation, grouping |
| Matplotlib | 3.7+ | Charts and dashboards |
| Seaborn | 0.12+ | Statistical visualizations |

---

## Project Structure

```
AIML-Internship-Week1-[YourName]/
│
├── Week1_Final_Notebook.ipynb     # Main notebook with all 17 steps
├── StudentsPerformance.csv        # Dataset
├── README.md                      # This file
│
├── eda_dashboard.png              # 6-chart EDA dashboard
├── pairplot_scores.png            # Pair plot by gender
├── pairplot_grades.png            # Pair plot by performance grade
├── correlation_heatmap.png        # Score correlation heatmap
├── categorical_distributions.png  # Bar charts for all categorical columns
├── parental_education_scores.png  # Grouped bar chart by parental education
├── gender_histograms.png          # Overlapping histograms by gender
├── test_prep_boxplots.png         # Box plots by test prep status
├── missing_values.png             # Missing value bar chart
├── pivot1_heatmap.png             # Parental education x gender heatmap
└── pivot2_heatmap.png             # Race/ethnicity x test prep heatmap
```

---

## EDA Dashboard

![EDA Dashboard](eda_dashboard.png)

---

## Notebook Structure

The notebook is divided into 4 parts across 17 steps:

**Part A — Setup & Data Loading (Steps 1–5)**  
Library setup, dataset loading, structure analysis, missing value check, descriptive statistics.

**Part B — Statistical Analysis (Steps 6–10)**  
Categorical distributions, group comparisons, correlation heatmap, test prep impact, gender deep-dive.

**Part C — Feature Engineering & NumPy (Steps 11–15)**  
5 new engineered columns, pair plots, pivot tables, 3 reusable functions, NumPy-only computations.

**Part D — Dashboard & Report (Steps 16–17)**  
6-chart professional dashboard, 7-section written analysis report.

---

## How to Run

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `Week1_Final_Notebook.ipynb`
3. When prompted in Step 2, upload `StudentsPerformance.csv`
4. Run all cells top to bottom (Runtime → Run All)

---

## Grading Breakdown

| Component | Points |
|-----------|--------|
| Part A — Setup & Inspection | 15 |
| Part B — Statistical Analysis | 25 |
| Part C — Feature Engineering & NumPy | 30 |
| Part D — Dashboard & Report | 20 |
| Code Quality & Documentation | 5 |
| Submission Completeness | 5 |
| **Total** | **100** |
