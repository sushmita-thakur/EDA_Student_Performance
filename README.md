# Student Performance Exploratory Data Analysis (EDA)

An exploratory data analysis (EDA) workflow on secondary education student performance and lifestyle attributes (`student-por.csv`). The notebook covers data ingestion, missing-value checks, univariate/bivariate/multivariate visualizations, correlation analysis, IQR-based outlier detection, and feature/target splitting[cite: 4, 6, 9, 10, 19, 23, 28, 30].

---

## Dataset Overview

The dataset contains **649 records** and **33 columns** representing secondary education students, covering demographics, family background, school/family support, lifestyle habits, absences, and period grades (`G1`, `G2`, `G3` on a `0–20` scale)[cite: 4, 5, 8]. There are **0 missing/null values** across all columns (`16` `int64` and `17` string/object columns)[cite: 8, 9].

### Key Columns

* **Demographics & School:** `school` (`GP` or `MS`), `sex` (`F` or `M`), `age`, `address` (`U` urban or `R` rural), `reason`, `guardian`, `traveltime`, `studytime`, `failures`
* **Family & Support:** `famsize` (`LE3` or `GT3`), `Pstatus` (`T` or `A`), `Medu` (`0–4`), `Fedu` (`0–4`), `Mjob`, `Fjob`, `schoolsup`, `famsup`, `paid`, `activities`, `nursery`, `higher`, `internet`, `romantic`, `famrel` (`1–5`)
* **Lifestyle & Health:** `freetime` (`1–5`), `goout` (`1–5`), `Dalc` (`1–5` workday alcohol), `Walc` (`1–5` weekend alcohol), `health` (`1–5`), `absences`
* **Grades:** `G1` (first period), `G2` (second period), `G3` (final grade, `0–20`)[cite: 4, 5, 11, 13, 14, 15, 17, 18, 19, 22]

---

## Workflow

1. **Data Ingestion & Cleaning:** Loaded `student-por.csv` using `pandas`, inspected shape `(649, 33)`, data types, and verified zero null values (`df.isnull().sum()`)[cite: 6, 8, 9].
2. **Univariate Analysis:** Inspected distributions and proportions for `school`, `sex`, `age`, `address`, `reason`, `activities`, `Walc`, and `Dalc` using countplots, histograms with KDE, and pie charts[cite: 10, 11, 12, 13, 14, 15, 16, 17, 18].
3. **Bivariate & Multivariate Analysis:** Compared `Medu` and `Fedu` counts, `studytime` and `internet` against `G2`/`G3` averages, `sex` and `address` (`hue`) against `G3`, numerical boxplots (`age`, `traveltime`, `studytime`, `absences`, `G1`, `G2`, `G3`), and a numerical correlation heatmap[cite: 19, 20, 21, 22, 23, 24, 25].
4. **Outlier Detection & Dataset Split:** Copied `df` to `students_grades_df`, dropped `['G1', 'G2', 'G3']` (`649 x 30`), defined `detect_outliers(columns)` using `1.5 * IQR` on `['age', 'absences']`, and split `X` (`649 x 29`) and `y` (`absences`, length `649`)[cite: 27, 28, 29, 30].

---

## Key Insights

* **Data Completeness:** The dataset has 649 rows and 33 columns with zero missing/null values across all features.
* **Demographics & School Distribution:** Most students attend the `GP` school (65.18% vs. 34.82% in `MS`), are female, live in urban (`U`) areas, and fall in the 16–17 age group (median age 17, skewed distribution).
* **School Choice & Activities:** Choosing the school for the `course` is the top reason (43.9%, 285 students), and 48.5% participate in extra-curricular activities.
* **Alcohol Consumption:** Most students report low drinking levels (`1` on a 1–5 scale), though 45 students report maximum weekend alcohol consumption (`Walc = 5`) and 17 report maximum workday consumption (`Dalc = 5`).
* **Parental Education:** More mothers reach the highest education level (`4`) compared to fathers.
* **Study Time, Internet & Urban Advantage:** Average `G2` and `G3` scores increase as `studytime` moves from 1 to 3 (averaging ~11 at level 1 and ~12 at level 2 for `G3`), students with `internet` access average around 12 on `G3`, and both male and female urban students score higher on average than rural students.
* **Correlations & Outliers:** `G1`, `G2`, and `G3` strongly correlate positively with each other (0.83–0.92), `failures` negatively correlates with grades (-0.38 to -0.39), and `absences` has strong upper-tail outliers (30+ absences), with 22 unique outlier indices flagged across `age` and `absences` using `1.5 * IQR`[cite: 8, 10, 11, 13, 14, 15, 16, 17, 18, 19, 21, 22, 23, 24, 25, 27, 28, 30].

---

## Project Structure

* `EDA_Student_Performance/student-por.csv` — Input dataset path referenced during ingestion
* Notebook / Analysis Script — Contains data ingestion, cleaning, EDA plots, IQR outlier detection, and `X, y` split[cite: 6, 9, 10, 29, 30]

---

## Requirements

* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`[cite: 6]