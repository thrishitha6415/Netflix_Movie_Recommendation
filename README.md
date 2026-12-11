# Netflix Movie Recommendation System (SVD)

## Contents
- `notebooks/Netflix_Recommendation_SVD.ipynb`: end-to-end notebook for parsing, EDA, SVD, evaluation and recommendations.
- `requirements.txt`: Python dependencies.
- `data/README.txt`: where to place the supplied datasets.
- `outputs/`: generated automatically when the notebook runs.

## Dataset setup
1. Extract `combined_data_1.txt.zip`.
2. Copy `combined_data_1.txt` into `data/`.
3. Copy `movies.csv` into `data/`.
4. Open the notebook and run all cells.

## Important metadata limitation
The supplied `movies.csv` contains `movieId`, `title`, and `genres`, but its IDs are not verified to match Netflix Prize IDs. The notebook does not join these files. It returns recommendations as Netflix movie IDs and analyzes the metadata genres separately. Do not report MovieLens metadata as Netflix genre analysis.

## Method
- Parse movie-header lines ending in `:`.
- Parse subsequent `UserID,Rating,Date` rows.
- Reservoir-sample ratings for memory-safe EDA/modeling.
- Train Surprise SVD collaborative filtering.
- Evaluate with RMSE and MAE.
- Recommend unseen movie IDs for a selected user.

## Run
Install dependencies with:
`pip install -r requirements.txt`

Then open:
`jupyter notebook notebooks/Netflix_Recommendation_SVD.ipynb`

The notebook also includes a `%pip install scikit-surprise` cell.
