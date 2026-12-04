# Dominykas Čekanauskas — Data Analytics Portfolio

### 1. [Adventure Works – Operations Dashboard (Power BI)](./Adventure%20Works%20-%20Operations%20Dashboard%20in%20Power%20BI%2C%20with%20presentation%20and%20analysis)
An end-to-end operations analysis of the AdventureWorks Cycles dataset, including:
- Star schema data model
- DAX measures for YoY growth using time intelligence functions
- Interactive dashboard: Top N filters, inventory stock-level slicers, conditional formatting
- Business diagnosis of inventory and channel allocation issues, including a demand forecasting model using seasonality indices and a proposed tiered offline/online inventory framework
- Presentation summarizing findings and recommendations

**Files:** `.pbix` dashboard file, presentation/analysis writeup, screenshots

### 2. [SQL Code Examples](./SQL%20code%20examples)
A collection of SQL queries demonstrating progressively advanced techniques:
- Basic querying and aggregation
- Window functions (e.g. ranking, running totals)
- CTEs (Common Table Expressions) for structuring multi-step logic
- Subqueries

**Files:** `.sql` scripts, output screenshots

### 3. [Fast Food Marketing Campaign A/B Test](./AB%20testing%20example%20-%20Fast%20Food%20Marketing%20Campaign)

A statistical comparison of three promotions for a new menu item across 137 stores, to decide which one to roll out chain-wide, including:

- Aggregation of weekly sales to one row per store, so observations are independent
- Pairwise Welch's t-tests implemented entirely in SQL, with 99% confidence intervals
- 99% confidence threshold to control false-positive risk across three comparisons
- Finding: Promotion 1 significantly outperforms Promotion 2 (+$10.8K per store per week); Promotion 1 vs 3 is inconclusive
- Full report and presentation with a rollout recommendation

**Files:** `.sql` scripts, charts, report and presentation links

### 4. [Spotify Top 50 Tracks of 2020 – Exploratory Analysis (Python)](./Python%20example%20-%20Spotify%20Top%2050%20Analysis)

An exploratory analysis of Kaggle's Spotify Top 50 Tracks of 2020 dataset (50 tracks with artist, album, genre and Spotify audio features), done in pandas. Includes:

- Data cleaning: missing values, duplicate rows and columns, and outlier detection with the IQR rule (outliers flagged but kept, since the values are real)
- Feature profiling: observations, numeric vs categorical features
- Popularity questions by artist, album and genre, with ties handled explicitly, plus longest and shortest tracks
- Interactive question menu filtering tracks by danceability and loudness thresholds
- Correlation analysis of audio features, with a plain-language strength label for each pair
- Genre comparison of danceability, loudness and acousticness in a styled table
- Conclusions with dataset limitations and suggested next steps (streams, chart rank, a non-chart baseline)
- Finding: energy and loudness are strongly positively correlated (r = 0.79); Pop is the most common genre (14 tracks); Hip-Hop/Rap is the most danceable of the four genres compared

**Files:** `.ipynb` notebook, README with setup instructions (dataset downloads automatically with `kagglehub`)

## Well-known Tools & Skills
`SQL (GoogleSQL / BigQuery)` · `Power BI` · `DAX` · `Google Sheets` · `Python (pandas, NumPy)`

---
*This portfolio is a work in progress and will be updated as I complete new projects.*
