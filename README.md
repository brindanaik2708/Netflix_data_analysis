# Netflix Data Analysis

Exploratory data analysis and machine learning on the Netflix titles dataset from Kaggle. Built as a data science project using Python — covers everything from data cleaning to regression modelling.

## What this project does

Takes the raw Netflix titles dataset (8000+ titles) and works through a full data analysis pipeline:

- Cleans and transforms messy raw data (missing values, date parsing, regex on titles)
- Aggregates and explores trends — content by country, genre, year, rating
- Visualises patterns using matplotlib and seaborn
- Checks statistical properties — skewness, kurtosis, outliers, normality
- Builds a regression model to predict movie duration from available features

## Dataset

**Netflix Movies and TV Shows** — [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

| Property | Value |
|----------|-------|
| File | `netflix_titles.csv` |
| Rows | ~8,800 titles |
| Columns | 12 (show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description) |

## What's covered in the notebook

**Data Loading & Understanding**
- Shape, dtypes, null counts, descriptive stats

**Data Transformation**
- Regex cleaning on title column
- Filled missing values (director → "Unknown", cast → "Not Available" etc.)
- Parsed `date_added` to datetime, extracted `year_added` and `month_added`
- Extracted numeric duration with regex
- Used HOF (map, filter, reduce) on movie durations
- Downcasted numeric columns to save memory

**Data Aggregation**
- Content count by type, country, year
- Average movie duration per rating
- Top 10 most prolific directors
- Top 5 longest movies, short movies below average duration

**EDA (Exploratory Data Analysis)**
- Mean, median, mode, range of movie duration
- Skewness and kurtosis — normality check
- Correlation matrix across numeric columns
- IQR-based outlier detection

**Visualisations**
- Content type distribution (countplot)
- Movie duration histogram + KDE
- Ratings distribution
- Scatter — release year vs duration
- Boxplot — duration outliers
- Pairplot (multivariate)
- Pie chart — movies vs TV shows split
- Violin plot — duration spread
- Correlation heatmap
- Top 10 countries by content
- Top 15 genres (exploded multi-genre column)
- Content added per year — line chart
- Monthly content addition heatmap
- Normal PDF overlay + Q-Q plot for normality check

**Modelling**
- Label encoding of categorical features
- Simple linear regression — release year vs duration
- Multi-feature regression model


## Stack

| Library | Use |
|---------|-----|
| pandas | data loading, cleaning, aggregation |
| numpy | numerical operations |
| matplotlib | base plotting |
| seaborn | statistical visualisations |
| scipy | normality tests, probability plots |
| sklearn | regression modelling, label encoding |
| re | regex for data cleaning |

## How to run

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
jupyter notebook Netflix_Data_Analysis_final.ipynb
```
