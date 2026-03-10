# 🎬 Anime Rating Predictor

A machine learning script that predicts the overall user rating of an anime based on its core characteristics. 

## 📖 Overview
Ever wonder what makes a top-tier anime? Is it the studio (MAPPA vs. Mushi Production), the genre, or the themes? This repository contains a Python pipeline that pulls an anime dataset from Hugging Face and trains a model to predict an anime's final rating based on 10 distinct features. 

## ✨ Features
* **Automated Data Loading:** Fetches the anime dataset directly from Hugging Face.
* **CatBoost Regression:** Utilizes a `CatBoostRegressor` to natively handle categorical text features like `Main_Studio`, `Genre`, and `Protagonist_Ethnicity` without manual encoding.
* **Smart Imputation:** Automatically fills missing ratings with the dataset's average rating before training.
* **Feature Importance Visualization:** Generates a `matplotlib` plot to reveal which factors actually carry the most weight when determining a show's rating.

## 🛠️ Tech Stack
* **Python**
* **Pandas** (Data manipulation and CSV I/O)
* **Scikit-learn** (Train/test splitting)
* **CatBoost** (Gradient boosting regression model)
* **Matplotlib** (Data visualization)

## 🚀 Usage

1. Clone this repository to your local machine.
2. Install the required dependencies:
   ```bash
   pip install pandas scikit-learn catboost matplotlib
   ```
3. Run the script. The model will:
   * Ingest the CSV data (with robust error handling!).
   * Impute any missing data.
   * Train on an 80/20 train-test split over 1000 iterations.
   * Output the predicted ratings array for the test set.
   * Display a feature importance graph.

## 📊 Model Inputs
The model trains on the following features to make its predictions:
`Genre`, `Subgenres`, `Setting`, `Protagonist_Demographics`, `Protagonist_Gender`, `Protagonist_Ethnicity`, `Main_Studio`, `Theme1`, `Theme2`, and `Number_of_Episodes`.
