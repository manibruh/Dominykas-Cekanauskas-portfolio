# Spotify Data Analysis project

Exploratory data analysis of the [Spotify Top 50 Tracks of 2020](https://www.kaggle.com/atillacolak/top-50-spotify-tracks-2020) dataset from Kaggle, done in Python with pandas.
 
Each row is one track from the 2020 top 50 list, described by its artist, album, genre and Spotify audio features (energy, danceability, loudness, tempo and more).

## What the notebook covers
 
1. **Data preparation:** missing values, duplicate rows and columns, outlier detection (IQR method)
2. **Exploratory analysis:**
   - Dataset overview (observations, categorical and numeric features)
   - Most popular artists, albums and genres
   - Danceability and loudness questions (interactive menu)
   - Longest and shortest tracks
   - Correlations between audio features
   - Danceability, loudness and acousticness compared across genres
3. **Conclusions**
4. **Suggestions for further analysis**

## Requirements

- Python 3
- Jupyter or VS Code with the Jupyter extension

## How to run
 
1. Open `spotify_data_analysis_project.ipynb`.
2. Run the first cell to download and load the data or run all cells at once
3. After running the first cell, later cells can run individually.

*Note: When the notebook reaches section **2.3**, it asks you to pick a question by typing a number from 1 to 4.*

The dataset is downloaded with `kagglehub` and cached on your computer, so later runs don't download it again.

## Data source
 
Dataset by [atillacolak](https://www.kaggle.com/atillacolak/top-50-spotify-tracks-2020) on Kaggle.