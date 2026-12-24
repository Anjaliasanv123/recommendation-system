# Movie Recommendation System

Enter a movie name and get 5 similar movies.

## Approach
Item-based collaborative filtering on the MovieLens small dataset.
Movies with at least 50 ratings are kept, ratings are centred by each
user's average, and cosine similarity finds similar movies.

## How to run
Download ml-latest-small from GroupLens, upload `movies.csv` and
`ratings.csv` to Colab, and run `recommendation.ipynb`.

## Limitations
- Movies with fewer than 50 ratings are not recommended
- Cannot personalise for a new user

## Sample output
Input: Toy Story

| Recommended movie | Similarity |
|---|---|
| Toy Story 2 (1999) | 0.293 |
| Aladdin (1992) | 0.261 |
| Toy Story 3 (2010) | 0.246 |
| Wallace & Gromit: The Wrong Trousers (1993) | 0.211 |
| Incredibles, The (2004) | 0.198 |
