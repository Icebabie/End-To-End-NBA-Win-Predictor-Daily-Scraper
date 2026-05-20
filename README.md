# NBA Game Predictor

A local machine learning project that predicts the probability of the home team winning NBA games using historical game statistics and feature engineering.

Workflow:

- data collection
- preprocessing
- feature engineering
- model training
- evaluation
- Streamlit prediction app

## Project Goals

The goal is to predict NBA game outcomes using classification models trained on historical NBA data stored in local CSV files.

The project explores:

- sports analytics
- predictive modeling
- feature engineering
- probability calibration
- Streamlit deployment

## Features

- NBA game outcome prediction
- rolling statistical feature engineering
- win streak analysis
- head-to-head matchup features
- probability calibration
- Streamlit web application
- XGBoost and LightGBM models
- local CSV-based data flow

## Technologies Used

Machine Learning

- XGBoost
- LightGBM
- Scikit-learn

Data Processing

- Pandas
- NumPy

Visualization & Analysis

- Matplotlib
- Jupyter Notebooks

Web Scraping

- Selenium
- BeautifulSoup

Deployment

- Streamlit

Development Tools

- Python
- VS Code
- GitHub

## Project Structure

- `notebooks/` - Jupyter notebooks for experimentation and analysis
- `src/` - Core Python functions and utilities
- `data/` - Dataset storage
- `models/` - Saved trained model files
- `requirements.txt.main` - Environment dependencies
- `README.md` - Project documentation

## Dataset

Historical NBA game data is collected from:

- Kaggle NBA datasets
- NBA official statistics website

Main datasets include:

- game statistics
- team performance data
- player information
- standings and rankings

## Local Workflow

1. Refresh local game data from the source notebooks.
2. Run feature engineering on the CSV data in `data/`.
3. Train or evaluate models using the processed local datasets.
4. Launch the Streamlit app against the files stored in the repository.

## Modeling

The project uses:

- XGBoost
- LightGBM

Models are trained to predict the probability of a home team victory.

Scikit-learn’s `CalibratedClassifierCV` is used to improve probability estimates and produce more reliable predictions.

## Evaluation Metrics

Primary evaluation metrics:

- Accuracy
- AUC Score

The current model performs above a simple baseline strategy such as always predicting the home team to win.

## Streamlit App

The app reads engineered CSV data from `data/` and loads the trained model from `models/` to:

- view daily NBA matchups
- predict game outcomes
- see win probabilities for home teams

Run locally with:

```bash
streamlit run src/streamlit_app.py
```

## Installation

```bash
git clone YOUR_GITHUB_LINK_HERE
cd nba-prediction-main
python -m venv venv
```

Activate the environment:

Windows:

```bash
venv\\Scripts\\activate
```

Mac/Linux:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt.main
```

## Usage

Train the model by running the notebooks or Python scripts to:

- preprocess data
- engineer features
- train models
- save trained model files

Launch the Streamlit app with:

```bash
streamlit run src/streamlit_app.py
```

## Acknowledgements

- Original NBA data sourced from: https://www.nba.com/stats/teams/boxscores
- Kaggle
- NBA official statistics website

Special thanks to the open-source Python and machine learning communities for providing the tools used in this project.
