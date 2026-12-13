# Movie Recommendation System

## Project Overview
The Movie Recommendation System is a machine learning project that recommends movies based on user preferences and movie genres.

It uses Content-Based Filtering and Cosine Similarity to identify movies similar to a selected movie. It also includes a Popularity-Based Recommendation System and optional Item-Based Collaborative Filtering.

## Objective
The main objective is to build a recommendation system that suggests the top 5 movies similar to a movie selected by the user.

## Dataset
This project uses the MovieLens Latest Small dataset.

- movies.csv – Contains movie IDs, titles, and genres.
- ratings.csv – Contains user IDs, movie IDs, ratings, and timestamps.

Dataset source: GroupLens Research, University of Minnesota.

Dataset: https://grouplens.org/datasets/movielens/

Refer to the dataset's accompanying terms and license information for usage conditions.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Recommendation Techniques

### 1. Content-Based Filtering
Recommends movies based on their genres.

### 2. Cosine Similarity
Measures similarity between movie genre vectors and identifies the most similar movies.

### 3. Popularity-Based Recommendation
Ranks movies using average ratings and a minimum rating count of 50.

### 4. Item-Based Collaborative Filtering
Uses user rating patterns to identify movies that receive similar ratings.

## Project Workflow
1. Load movies.csv and ratings.csv.
2. Explore and preprocess the datasets.
3. Convert movie genres into numerical vectors.
4. Calculate cosine similarity.
5. Create a recommend(title, n=5) function.
6. Build a popularity-based recommendation baseline.
7. Implement optional item-based collaborative filtering.
8. Test the recommendation system with three movies.
9. Analyze the recommendation results.

## Cold-Start Problem
The cold-start problem occurs when a new movie or user has insufficient information for recommendations.

For a new movie, the system may not have enough ratings or genre information. For a new user, there may be no previous ratings to understand their preferences. Content-based recommendations can help when movie genre information is available, while popularity-based recommendations provide a general starting point.

## Results
The system generates five similar movie recommendations using content-based filtering. It also displays popular movies based on average ratings and compares recommendations using collaborative filtering.

## Conclusion
This project demonstrates how recommendation systems can be developed using Python and machine learning techniques. It combines content-based filtering, cosine similarity, popularity-based recommendations, and collaborative filtering to explore different ways of recommending movies.

## Author
Yarraguntla Yogeswari