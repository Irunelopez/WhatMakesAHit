# Song Popularity: What Does a Song Need to Be a Hit?

Visual analytics project exploring which factors drive a song's popularity on Spotify. We train a machine learning model to predict whether a song will be a hit and use explainable AI (SHAP) to understand its predictions. The results are presented in an interactive Streamlit app.

Final project for the Visual Analytics course at Universitat Pompeu Fabra (UPF), 2025–2026.

## Questions

- Which audio features are linked to popularity, and does this change by genre?
- For a given song, what explains its predicted chance of being a hit?

## Dataset

[Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) (Kaggle): 114,000 tracks across 114 genres, with popularity scores and audio features.

## Project components

- Exploratory data analysis
- Hit / non-hit classification model
- Explainability with SHAP
- Streamlit web app

## How to run

```bash
pip install -r requirements.txt
streamlit run app/Welcome.py
```

## Authors

- Irune López González
- Ana Clara Ferraz Martires
