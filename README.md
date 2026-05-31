# Spotify Song Popularity Audio Feature Analysis

## Overview

This project analyzes how Spotify audio features relate to song popularity. The goal is not to create a guaranteed formula for a hit song, but to identify broader audio patterns that are associated with higher predicted popularity.

The project uses machine learning models to evaluate whether features such as danceability, energy, loudness, tempo, valence, acousticness, and speechiness can help explain variation in Spotify popularity scores.

## Objective

The objective of this project was to use Spotify audio feature data to understand which song characteristics are most associated with popularity and how those findings could support music production or marketing decisions.

## Dataset

The dataset used in this project is the Spotify Tracks Dataset from Kaggle.

Original dataset source:

[Spotify Tracks Dataset on Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset/data)

The dataset contains approximately 114,000 records across 125 genres. It includes track metadata, Spotify popularity scores, and audio feature variables collected through Spotify’s Web API.

## Project Files

- `spotify_popularity_analysis.ipynb`: Main analysis notebook
- `spotify_popularity_final_report.docx`: Final written project report
- `README.md`: Project summary and documentation
- `requirements.txt`: Python package requirements
- `.gitignore`: Files and folders excluded from Git tracking

## Methods Used

- Data cleaning
- Duplicate removal
- Feature selection
- Correlation analysis
- Train and test split
- Dummy Regressor baseline
- Linear Regression baseline
- Random Forest Regression
- Model evaluation with RMSE, MAE, and R-squared
- Feature importance analysis
- Partial Dependence Plots
- 2D interaction plots

## Key Findings

- Simple baseline models performed poorly, suggesting that popularity is not explained well by a simple linear relationship.
- The Random Forest model performed better than the baseline models.
- The final Random Forest model achieved a test R-squared of 0.38, test RMSE of 17.43, and test MAE of 13.88.
- The most important features were acousticness, danceability, valence, tempo, loudness, and speechiness.
- Danceability and loudness showed generally positive relationships with predicted popularity.
- High speechiness and high valence were associated with lower predicted popularity.
- Popularity is influenced by a combination of audio features rather than one single characteristic.

## Tools Used

- Python
- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn

## Key Skills Demonstrated

- Exploratory data analysis
- Data preprocessing
- Regression modeling
- Random Forest modeling
- Model evaluation
- Feature importance interpretation
- Partial Dependence Plot analysis
- Business-focused recommendation writing
- Ethical assessment of model limitations

## Limitations

The model only uses audio features and does not include many important non-audio factors such as artist popularity, playlist placement, marketing, social media exposure, release timing, or label support. Because of this, the model explains only part of the variation in Spotify popularity.

Spotify’s popularity score may also reflect platform-specific algorithmic effects, so the model may partly learn patterns from Spotify’s internal recommendation and popularity systems.

## Future Improvements

- Build separate models by genre
- Add artist-level and playlist-level features
- Test stronger models
- Tune model hyperparameters
