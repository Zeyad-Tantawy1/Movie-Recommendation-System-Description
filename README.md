# 🎬 Movie Recommendation System — Item-Based Collaborative Filtering

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Recommends movies a user has not seen yet, based on how similar movies were rated by everyone else (MovieLens 100K: 100,000 ratings from 943 users on 1,682 movies).

## 📊 Results

* **MAE 0.81** on held-out ratings (1–5 star scale).
* Generates a personalised top-N list for any user from their past ratings.

## ⚙️ How it works

1. Load ratings (`u.data`), movies (`u.item`) and users (`u.user`), explore rating distributions.
2. Build the user × movie rating matrix, train/test split.
3. Compute **cosine similarity** between movies.
4. Predict a user's rating for a movie as the similarity-weighted average of their ratings on similar movies.
5. Evaluate with MAE and recommend the highest predicted unseen movies.

## 📁 Data

Download [MovieLens 100K](https://grouplens.org/datasets/movielens/100k/) and extract it to `data/ml-100k/`.

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook "Task-5.ipynb"
```

---

Built by **Zeyad Tantawy** as part of the Elevvo Machine Learning internship (Task 5) · [LinkedIn](https://www.linkedin.com/in/zeyad-tantawy-6a5859314/) · [GitHub](https://github.com/Zeyad-Tantawy1)
