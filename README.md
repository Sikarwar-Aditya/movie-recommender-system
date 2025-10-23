# Movie Recommender System

This project is a content-based movie recommender system built using Python and Scikit-learn. It suggests a list of similar movies based on a user's selection, using the [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-5000-movie-dataset).

The core of the system is a web application (built with Streamlit) that allows you to select a movie, and it will recommend the top 5 most similar movies.

## 🛠️ How it Works: Methodology

The recommendation logic is **content-based**, meaning it recommends movies based on their shared attributes rather than on other users' ratings.

1.  **Data Preprocessing:** Key features from the dataset are combined into a single text "tag" for each movie. These features include:
    * `genres`
    * `keywords`
    * `overview`
    * `cast` (top 3 actors)
    * `crew` (director)

2.  **Text Vectorization:** This combined "tag" for all movies is converted into a numerical matrix using `CountVectorizer`. Each movie is now represented as a vector in a high-dimensional space.

3.  **Cosine Similarity:** The cosine similarity is calculated between all movie vectors. This creates a similarity matrix where a score closer to 1.0 indicates a higher similarity in content.

4.  **Recommendation:** When a user selects a movie, the system finds that movie's vector, retrieves its similarity scores against all other movies, and returns the movies with the highest scores.

