# Predicting High Audience Ratings for Movies Before Release

BAN 6003: Data Management and Analytics Integration - Final Project (Option 1: Movies)
Henry Ha - Fall 2026

## Business question

A streaming platform's content acquisition and marketing teams want to know which movies audiences are likely to rate highly. Using only information available around a movie's release (release year, runtime, budget, primary genre and language), can we classify whether a movie will receive a high average user rating (at least 3.75 stars from at least 20 ratings)?

## Data

Course-curated subset of *The Movies Dataset* (TMDB movie metadata) and the linked MovieLens user ratings, in `data/`:

| File | One row represents | Key |
|---|---|---|
| `movies_metadata.csv` | One movie | `movieId` (also `tmdbId`) |
| `ratings.csv` | One user's rating of one movie | `userId` + `movieId` |
| `links.csv` | One MovieLens–IMDb–TMDB ID mapping | `movieId` |
| `credits_curated.csv` | Director and top cast of one movie | `tmdbId` |
| `keywords_curated.csv` | Curated keywords of one movie | `tmdbId` |

See `data/README.md` for join guidance.

## How to run

1. Install packages: `python -m pip install -r requirements.txt`
2. Open `notebooks/movies_project_starter.ipynb` and choose **Restart & Run All**.
3. The notebook saves `outputs/movies_final_abt.csv`, `outputs/movies_data_dictionary.csv` and the model results in `outputs/`.

The PostgreSQL (Neon) steps use a private connection string in `.env`, which is not committed. Without `.env`, the notebook displays the saved query results from `outputs/sql_results/` instead, so it still runs from top to bottom.

## Files

- `notebooks/movies_project_starter.ipynb` - final report notebook
- `outputs/movies_final_abt.csv` - final ABT (one row per movie; 9,082 rows, 31 columns)
- `outputs/movies_data_dictionary.csv` - one row per ABT column
- `outputs/movies_model_metrics.csv` - test-set metrics for the baseline and logistic regression models
- `outputs/movies_model_confusion_matrix.csv` - confusion matrices for the same models
- `outputs/sql_results/` - saved PostgreSQL validation results
- `reports/movies_project_starter.html` - optional HTML copy of the notebook
