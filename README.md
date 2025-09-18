# Mood-Based Music Recommender (Starter)

This project predicts a song's **mood** (e.g., *happy* vs *sad*) from Spotify audio features like `danceability`, `energy`, and `valence` using a simple machine learning model.

## Quick Start (Colab)
1. Open Google Colab → New Notebook.
2. Upload this project's **`mood_recommender.ipynb`** to Colab (or open it from your GitHub once you create a repo).
3. Get a Spotify songs CSV from Kaggle (search for *"Spotify tracks dataset"*), download it, then upload it in Colab.
4. In the notebook, set the `csv_path` to your file name and run cells top to bottom.

## What You'll Learn
- Loading real-world data with **pandas**
- Training a basic classifier with **scikit-learn**
- Evaluating accuracy and making predictions
- (Optional) Saving a trained model

## Files
- `mood_recommender.ipynb` — The main Colab-ready notebook
- `.gitignore` — Keeps junk files out of your repo
- `requirements.txt` — Libraries used

## Dataset
Use any Spotify dataset that includes **`danceability`**, **`energy`**, and **`valence`** (many Kaggle datasets have these columns). If your CSV has different column names, just update the notebook's `feature_cols`.

## How to Talk About This Project (README Points)
- **Problem:** "Predict song mood from audio features."
- **Approach:** "RandomForestClassifier on danceability/energy/valence."
- **Results:** "Print test accuracy, try a few custom predictions."
- **Next Steps:** "Try more features, more classes (e.g., chill, hype), or a small web app (Streamlit)."

## Credits
- Built by **You**
- Data from **Kaggle Spotify datasets**
