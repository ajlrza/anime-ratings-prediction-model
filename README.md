# Anime Rating Predictor
A Python script that uses CatBoost to predict user ratings for anime based on metadata like studio, genre, and episode count.

## Overview
This project pulls an anime dataset from Hugging Face and trains a regression model to estimate a show's final score. Because most of the inputs are categorical text, it uses CatBoost to handle them directly without needing manual one-hot encoding.

## What it does
* **Data Loading:** Downloads the dataset directly from Hugging Face and handles basic file-reading errors.
* **Preprocessing:** Fills in missing target ratings using the dataset's mean score.
* **Model Training:** Trains a `CatBoostRegressor` using an 80/20 train-test split for 1,000 iterations.
* **Evaluation & Plotting:** Outputs predicted scores for the test set and generates a `matplotlib` bar chart showing which features had the biggest impact on the predictions.

## Requirements
* Python 3.x
* `pandas`
* `scikit-learn`
* `catboost`
* `matplotlib`

## Setup & Usage
1. Clone the repo:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Install the dependencies:
   ```bash
   pip install pandas scikit-learn catboost matplotlib
   ```
3. Run the script:
   ```bash
   python main.py
   ```
   *(Note: Update `main.py` above to match your actual filename.)*

## Features Used
The model trains on these 10 columns from the dataset:
* `Genre` & `Subgenres`
* `Theme1` & `Theme2`
* `Main_Studio`
* `Setting`
* `Number_of_Episodes`
* `Protagonist_Demographics`
* `Protagonist_Gender`
* `Protagonist_Ethnicity`
