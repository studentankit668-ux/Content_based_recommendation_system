
# Content Based Movie Recommendation System

A movie recommendation system built using Python and Machine Learning techniques. The system recommends movies based on content similarity using movie metadata such as genres, keywords, cast, director, and overview.

##Features

- Content-Based Recommendation
- Movie Similarity Search
- CountVectorizer for Feature Extraction
- Cosine Similarity for Recommendation
- Movie Metadata Analysis

##Dataset

The dataset contains movie information such as:

- Title
- Genres
- Keywords
- Cast
- Director
- Overview

Total Movies: 4803+

##Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- NLTK

##Project Workflow

1. Data Collection
2. Data Cleaning
3. Feature Engineering
4. Tag Creation
5. Text Vectorization
6. Cosine Similarity Calculation
7. Movie Recommendation

##How It Works

- Movie features are combined into a single tag column.
- CountVectorizer converts text into numerical vectors.
- Cosine Similarity calculates similarity between movies.
- The system returns the most similar movies.

##Example

Input:

Batman Begins

Output:

- The Dark Knight
- The Dark Knight Rises
- Batman
- Batman Forever
- Batman & Robin


##Author

Ankit

##code 

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/studentankit668-ux/Content_based_recommendation_system/blob/main/content_based_recommendation.ipynb)
