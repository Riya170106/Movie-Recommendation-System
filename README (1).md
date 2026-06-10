# 🎬 Movie Recommender System

This is a simple Movie Recommender System built using Python and Streamlit. It suggests movies based on similarity scores.

## 🚀 Features

* Select a movie from dropdown
* Get top 5 similar movie recommendations
* Shows movie posters

## 📁 Files in Project

* `app.py` → Main Streamlit app
* `movie_dict.pkl` → Movie data
* `similarity.pkl` → Similarity matrix
* `tmdb_5000_movies.csv` → Dataset
* `tmdb_5000_credits.csv` → Dataset

## ⚙️ Installation

1. Clone the repository:

```
git clone <your-repo-link>
cd MovieRec
```

2. Install dependencies:

```
pip install -r requirements.txt
```

## ▶️ Run the App

```
streamlit run app.py
```

## 🧠 How it Works

* Uses cosine similarity to find similar movies
* Preprocessed data stored in `.pkl` files
* Fetches movie posters using TMDB API

## 📌 Requirements

* Python 3.x
* Streamlit
* Pandas
* Pickle

## 👨‍💻 Author

Girish Mishra
