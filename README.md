📺 Netflix Clone – Data Analysis & Recommendation System

An end-to-end exploratory data analysis (EDA) and content-based recommendation project inspired by Netflix.
This project analyzes Netflix content data to uncover viewing trends and build a simple recommendation logic based on genre preferences.

📌 Project Objective

To analyze Netflix’s catalog and:

Understand content distribution across movies and TV shows

Identify popular genres, ratings, and countries

Analyze watch time and content growth trends

Build a genre-based recommendation system similar to Netflix

📂 Dataset

Source: Kaggle – Netflix Movies and TV Shows

Link: https://www.kaggle.com/datasets/shivamb/netflix-shows

File: netflix_titles.csv

Dataset Contains:

Title, type (Movie / TV Show)

Genre (listed_in)

Country

Rating

Duration

Release year

Cast & director information

🛠 Tech Stack

Python

Pandas & NumPy

Matplotlib & Seaborn

SQL-style queries using Pandas

🔍 Key Analysis Performed
📊 Exploratory Data Analysis (EDA)

Movies vs TV Shows distribution

Top genres on Netflix

Country-wise content availability

Rating distribution

Year-wise content growth

🧮 SQL-Style Analysis (Using Pandas)

Top 10 countries by content count

Most common ratings

Genre popularity ranking

Release year trend analysis

⏱ Watch Time Analysis

Extracted and analyzed movie durations

Identified common runtime patterns

Visualized distribution of movie lengths

🤖 Recommendation System

A content-based recommendation system that:

Takes a genre as input

Recommends top Netflix titles matching the genre

Mimics a simplified Netflix discovery feature

Example:

recommend_by_genre("Drama")

📈 Key Insights

Netflix hosts more Movies than TV Shows

Drama, International, and Comedy are the most common genres

Content production increased rapidly after 2015

Simple genre-based recommendations are effective for content discovery

🚀 How to Run the Project

Open the notebook in Kaggle or Jupyter Notebook

Ensure the dataset path is correct:

/kaggle/input/netflix-shows/netflix_titles.csv


Run all cells sequentially

📌 Future Improvements

Implement TF-IDF + Cosine Similarity recommender

Add user-watch history simulation

Convert analysis to pure SQL queries

Deploy as a Streamlit web app

👤 Author

Chandan NG
data science undergrad 
Aspiring Data Scientist AI|ML

⭐ If You Like This Project

Feel free to ⭐ star the repository or fork it for learning purposes.
