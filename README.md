# Movie Recommendation System

## Project Overview

This project implements a Movie Recommendation System using the MovieLens 100K dataset.

The goal is to recommend movies to users based on their previous ratings and preferences using different collaborative filtering and matrix factorization approaches.

## Dataset

**MovieLens 100K Dataset**

- 100,000 movie ratings.
- 943 users.
- 1,682 movies.
- Ratings range from 1 to 5.

The dataset contains user ratings and movie information.

## Recommendation Techniques

Three recommendation approaches were implemented:

### 1. User-Based Collaborative Filtering
- Uses cosine similarity to identify users with similar preferences.
- Generates recommendations based on ratings from similar users.

### 2. Item-Based Collaborative Filtering
- Uses cosine similarity between movies.
- Recommends movies based on similarities between items.

### 3. Matrix Factorization (SVD)
- Uses Truncated Singular Value Decomposition (TruncatedSVD).
- Learns latent user and movie representations.
- Predicts user ratings to generate recommendations.

## Project Workflow

1. Data loading and exploration.
2. Data preprocessing.
3. Splitting the data into training, validation, and test sets (60/20/20).
4. Building recommendation models.
5. Generating Top-5 movie recommendations.
6. Hyperparameter tuning.
7. Model evaluation using Precision@5.

Movies with ratings of 4 or higher are considered relevant.

## Evaluation Results

### Validation Set — Mean Precision@5

| Model | Mean Precision@5 |
|---|---:|
| SVD | 0.1643 |
| User-Based Collaborative Filtering | 0.1209 |
| Item-Based Collaborative Filtering | 0.0004 |

SVD achieved the highest validation score among the three implemented approaches.

### Test Set

The SVD model achieved a Test Precision@5 of **0.1664**.

Note: The test-set evaluation was performed for SVD only.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/sr153084/movie-recommendation-system.git
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

3. Download the MovieLens 100K dataset from [GroupLens](https://grouplens.org/datasets/movielens/100k/).

4. Extract the dataset and make sure the `ml-100k` folder is available.

5. Open the notebook in Google Colab or Jupyter Notebook.

6. Update the dataset paths if necessary, then run the notebook cells.

## Limitations & Future Improvements

- The SVD model treats missing ratings as zeros, which may affect recommendation quality.
- The Item-Based model achieved very low precision in the current implementation.
- Only SVD was evaluated on the test set.
- Future improvements include handling missing ratings more effectively, improving Item-Based scoring, evaluating all models on the same test set, and experimenting with additional metrics such as Recall@K and NDCG@K.
