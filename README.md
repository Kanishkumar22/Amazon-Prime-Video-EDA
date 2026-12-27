# Amazon Prime Video Content Analysis | EDA Notebook

## Project Overview

This project presents an Exploratory Data Analysis (EDA) and data wrangling workflow for an Amazon Prime Video catalog dataset developed individually using Python in Jupyter Notebook.

The project analyzes content types (`MOVIE` vs. `SHOW`), release years, runtimes, maturity ratings, genres, production countries, and audience scores (`IMDb` and `TMDb`).

It covers duplicate checks, missing-value profiling and imputation, list parsing, feature extraction, and univariate categorical visualizations.

The objective is to transform raw streaming catalog records into clean, structured features and actionable insights that support content strategy and retention analysis.

## Business Problem

Streaming platforms manage large catalogs with structural nulls, uncertified legacy titles, multi-label metadata, and skewed engagement metrics.

Without systematic cleaning and exploratory profiling, evaluating catalog balance, rating coverage, and audience appeal can be challenging.

This project addresses that problem by building a reproducible `pandas`-based wrangling and EDA pipeline to audit data quality and summarize catalog characteristics.

## Project Objectives

- Verify dataset dimensions, schema, and duplicate records.
- Quantify missing-value counts and percentages across all features.
- Parse stringified list columns (`genres` and `production_countries`) into native Python lists.
- Categorize missing `age_certification` entries as `'Unrated'` and impute rating gaps for exploratory features.
- Extract `primary_genre` and `primary_country` for clean categorical grouping.
- Visualize content-type balance and age certification distributions.
- Prepare an analysis-ready dataset (`9,868` rows × `22` columns) for downstream reporting.

## Dataset Description

This project uses one Excel dataset (`Dataset/Titles.xlsx`), containing **9,871 rows** and **15 columns** before duplicate removal and feature engineering.

The dataset is loaded using `pd.read_excel('Dataset/Titles.xlsx')`.

| Dataset | Description |
|---------|-------------|
| Titles.xlsx | Contains 9,871 catalog records with `id`, `title`, `type`, `description`, `release_year`, `age_certification`, `runtime`, `genres`, `production_countries`, `seasons`, `imdb_id`, `imdb_score`, `imdb_votes`, `tmdb_popularity`, and `tmdb_score`. |

### Dataset Schema & Missingness

Before cleaning, eight features contained missing values:

- `seasons`: 8,514 missing (86.253%) — structural for movies (`1,357` non-null TV show entries)
- `age_certification`: 6,487 missing (65.718%)
- `tmdb_score`: 2,082 missing (21.092%)
- `imdb_votes`: 1,031 missing (10.445%)
- `imdb_score`: 1,021 missing (10.343%)
- `imdb_id`: 667 missing (6.757%)
- `tmdb_popularity`: 547 missing (5.541%)
- `description`: 119 missing (1.206%)

## Tools & Technologies

- **Python:** Core programming language for data wrangling and EDA.
- **pandas:** Tabular loading, missing-value inspection, deduplication, and median imputation.
- **NumPy:** Numerical operations and array support.
- **Matplotlib & Seaborn:** Visualization libraries for count plots and missingness charts.
- **ast & warnings:** Safe parsing of stringified lists and notebook output hygiene.
- **scipy.stats:** Imported for statistical analysis workflows.
- **Jupyter Notebook:** Interactive execution and documentation environment.
- **GitHub:** Project documentation and portfolio presentation.

## Data Preparation & Transformation

The notebook loads `Titles.xlsx` (`9,871` rows × `15` columns) into `df_raw` and applies a structured wrangling pipeline to produce `df_clean` (`9,868` rows × `22` columns).

The data preparation process focused on:

- **Duplicate Check:** Detected `3` duplicate rows via `df_raw.duplicated().sum()` and removed them using `drop_duplicates()`.
- **Null Profiling:** Computed missing counts and percentages per feature and visualized them with a bar chart.
- **List Parsing:** Converted stringified `genres` and `production_countries` values into Python lists using `ast.literal_eval`.
- **Certification Categorization:** Filled missing `age_certification` values with `'Unrated'` (`age_certification_clean`).
- **Primary Feature Extraction:** Derived `primary_genre` and `primary_country` to prevent overcounting multi-tagged titles.
- **Rating Imputation:** Created `imdb_score_imputed` and `tmdb_score_imputed` using each column's respective median.

## Data Modeling & Feature Groups

After wrangling, records are organized across identifiers, metadata, and engineered analytical columns:

- **Core & Engineered Categorical / Metadata Fields:** `id`, `title`, `type`, `description`, `age_certification`, `age_certification_clean`, `genres`, `genres_list`, `primary_genre`, `production_countries`, `countries_list`, `primary_country`, `imdb_id`.
- **Numerical & Imputed Metrics:** `release_year`, `runtime`, `seasons`, `imdb_score`, `imdb_score_imputed`, `imdb_votes`, `tmdb_popularity`, `tmdb_score`, `tmdb_score_imputed`.

## Key Metrics & Distributions

### Dataset & Cleaning Summary
- **Initial Records:** 9,871 | **Initial Columns:** 15
- **Duplicate Rows Removed:** 3
- **Post-Wrangling Shape:** 9,868 rows × 22 columns
- **Columns with Initial Nulls:** 8 (up to 86.253% in `seasons`)

### Numerical Summary Highlights (Pre-Cleaning Reference)
| Feature | Count | Mean | Median (50%) | Min | Max |
|---------|-------|------|--------------|-----|-----|
| `release_year` | 9,871 | 2001.327 | 2014.000 | 1912 | 2022 |
| `runtime` | 9,871 | 85.973 | 89.000 | 1 | 549 |
| `seasons` | 1,357 | 2.791 | 1.000 | 1 | 51 |
| `imdb_score` | 8,850 | 5.976 | 6.100 | 1.1 | 9.9 |
| `imdb_votes` | 8,840 | 8,533.614 | 462.500 | 5 | 1,133,692 |
| `tmdb_popularity` | 9,324 | 6.910 | 2.536 | 0.000 | 1,437.906 |
| `tmdb_score` | 7,789 | 5.984 | 6.000 | 0.8 | 10.0 |

### Observed Cardinality & Chart Highlights
| Feature / Chart | Observed Breakdown |
|-----------------|-------------------|
| `type` (Chart 1) | Movies: ~86.2% (8,514), TV Shows: ~13.8% (1,357); 2 unique types |
| `age_certification` (Chart 2) | Unrated: ~65.7%, `R`: 1,249, `PG-13`: 588, `PG`: 582, `TV-MA`: 217; 11 unique ratings |
| `genres` / `production_countries` | 2,028 unique genre combinations; 497 unique country combinations |

## Notebook Sections Overview

The Jupyter notebook is structured into sequential EDA and wrangling cells:

1. **Import Libraries & Dataset Loading:** Configures `pandas`/`seaborn` display styles, loads `Titles.xlsx`, and inspects `head()`, `shape`, `info()`, duplicates, and missingness.
2. **Understanding Your Variables:** Lists columns, computes numerical summary statistics (`describe().T`), documents variable definitions, and prints unique value counts.
3. **Data Wrangling:** Deduplicates records, parses list columns, creates `age_certification_clean`, extracts primary genre/country, and imputes IMDb/TMDb scores.
4. **Data Visualization & Storytelling:** Generates Chart 1 (Content Type Distribution) and Chart 2 (Age Certifications) with chart-level rationale, insights, and business impact notes.

## Key Business Insights

- **Movie-Heavy Catalog:** Movies account for roughly **86.2%** of the catalog versus **13.8%** for TV shows, supporting catalog breadth at lower licensing cost but potentially increasing subscriber churn risk compared to multi-season series.
- **Structural & Legacy Nulls:** `seasons` missingness (**86.25%**) reflects movie records, while `age_certification` missingness (**65.72%**) points to legacy/unrated titles that can weaken parental controls and family recommendations.
- **Skewed Engagement:** `imdb_votes` (median `462.5` vs. mean `8,533.6`) and `tmdb_popularity` (max `1,437.906`) show strong long-tail concentration around a small set of breakout titles.
- **Data Hygiene Note:** The notebook calls `pd.read_excel('Dataset/Titles.xlsx')` on a `.xls`-named file; if a standard XLS parser is needed in another environment, switch to `pd.read_excel(...)`.

## Notebook Outputs & Visuals

- Missing-value bar chart (`Percentage of Missing Values by Feature`).
- Inline `pandas` tables (`df_raw.head()`, `df_raw.info()`, `missing_df`, and `df_raw.describe().T`).
- Chart 1 (`Content Type Distribution on Amazon Prime Video`) and Chart 2 (`Distribution of Age Certifications Across Catalog`).

## How to Use This Project

1. Download or clone this repository and place `Titles.xlsx` in the notebook working directory.
2. Open the notebook in **Jupyter Notebook**, **JupyterLab**, or **VS Code** with `pandas`, `numpy`, `matplotlib`, `seaborn`, and `scipy` installed.
3. Verify the file loader (`pd.read_excel('Titles.xlsx')` vs. `pd.read_excel(...)`) matches your local file format.
4. Run all cells top-to-bottom to reproduce the cleaning summary, wrangled DataFrame (`9,868` × `22`), and charts.

## Author

**Kanish Kumar**  
Data Analytics Enthusiast | SQL • Python • Power BI • Excel

## Visualizations

### Data Quality & Missingness
![Missing Values Summary Table](Screenshots/missing-values-summary-table.png)
![Percentage of Missing Values by Feature](Screenshots/missing-values-by-feature.png)

### Catalog & Release Trends
![Distribution of Age Certifications Across Catalog](Screenshots/age-certification-distribution.png)
![Content Release Growth Trend (1980 - 2022)](Screenshots/content-release-growth-trend.png)

### Ratings, Popularity & Genres
![IMDb Rating Score Distribution](Screenshots/imdb-rating-score-distribution.png)
![Correlation: TMDb Popularity vs IMDb Rating Score](Screenshots/tmdb-popularity-vs-imdb-score.png)
![Average IMDb Rating Across Top 10 Genres](Screenshots/top-10-genres-avg-imdb.png)
