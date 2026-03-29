# IPL Score Prediction Report

## Project Overview
This project predicts the final score of an IPL innings using match-state information from the middle overs. The goal is to estimate the final total from features such as current score, wickets fallen, run rate, balls remaining, and recent scoring pattern.

The main deliverables for this task are:
- Jupyter notebook: [IPL_Prediction.ipynb](/d:/Digitivity%20Task/IPL_Prediction.ipynb)
- Clean dataset: [data/cleaned_data.csv](/d:/Digitivity%20Task/data/cleaned_data.csv)
- Model output: generated in the notebook after model training
- Explanation: included in this report and inside the notebook comments/visualizations

## Objective
The objective is to build a model that can predict the final innings score during an IPL match and explain the result in a simple, understandable way.

## Data Sources
The notebook uses two IPL datasets:
- `data/matches.csv`
- `data/deliveries.csv`

These are merged to create a ball-by-ball match-state dataset for prediction.

## Workflow
### 1. Data Loading
The notebook starts by loading the match-level and delivery-level datasets using Pandas.

Purpose:
- understand the available columns
- inspect data size
- check the structure before preprocessing

### 2. Data Merging
The `deliveries` dataset is merged with the `matches` dataset using `match_id`.

Purpose:
- combine ball-by-ball events with match context
- make team and result information available in one table

### 3. Data Cleaning
The following cleaning steps are applied:
- rows with missing `winner` or `result` are removed
- irrelevant columns such as umpire names and city are dropped
- old franchise names are standardized
- rain-affected matches are removed using `dl_applied == 0`
- deliveries from the first five overs are excluded

Purpose:
- remove noisy or incomplete records
- make team names consistent
- focus the model on realistic mid-innings prediction

The cleaned dataset is exported here:
- [cleaned_data.csv](/d:/Digitivity%20Task/data/cleaned_data.csv)

## Feature Engineering
To make the prediction model more meaningful, the notebook creates match-state features:
- `current_score`: cumulative runs at the current ball
- `overs_completed`: overs completed in decimal format
- `wickets_fallen`: wickets lost so far
- `run_rate`: scoring speed at the current point
- `balls_remaining`: balls left in the innings
- `runs_last_5_overs`: recent scoring momentum
- `final_score`: target variable to predict

Purpose:
- transform raw ball-by-ball data into predictive features
- represent momentum, pressure, and scoring context

## Exploratory Data Analysis
The notebook performs simple exploratory analysis before modeling.

It highlights:
- teams with stronger average first-innings scores
- how wicket loss affects expected final score
- which match-state variables are most related to the final total

This helps justify why the chosen features are useful.

## Visualizations
The notebook includes clear visualizations designed for both technical and non-technical reviewers.

### 1. Correlation Heatmap
Title:
- `How Match Situation Factors Relate to Final Score`
![alt text](image.png)

What it shows:
- the relationship between match-state variables and final score
- stronger positive values suggest a stronger direct relationship

Why it matters:
- helps explain which features are worth using in the model

### 2. Top 8 Teams by Average First-Innings Score
Title:
- `Top 8 Teams by Average First-Innings Score`
![alt text](image-1.png)

What it shows:
- which teams tend to post stronger first-innings totals on average

Why it matters:
- provides a cricket-specific context for scoring strength

### 3. Wickets vs Expected Final Score
Title:
- `How Losing Wickets Affects the Expected Final Score`
![alt text](image-2.png)

What it shows:
- average final score as wickets fall

Why it matters:
- makes it visually clear that losing wickets usually lowers the likely final total

### 4. Model Comparison Charts
Title:
- `Which Model Predicts IPL Scores Better?`
![alt text](image-3.png)

What it shows:
- `R2 Score`: higher is better
- `RMSE`: lower is better

Why it matters:
- allows an easy comparison between the two selected models
- helps justify the final model choice using test-set performance

### 5. Feature Impact Chart
Title:
- `What Influences the Prediction Most?`
![alt text](image-4.png)

What it shows:
- the relative importance of each feature in the selected model

Why it matters:
- explains which match conditions most influence the predicted score
- the chart uses non-negative impact values so it is easier for non-technical viewers to interpret

## Modeling Approach
Two models are trained and compared:
- `Linear Regression`
- `Random Forest Regressor`

Why these two:
- `Linear Regression` is simple, fast, and easy to explain
- `Random Forest` is more flexible and can capture non-linear patterns

The notebook:
- encodes categorical team names using `LabelEncoder`
- splits the data into train and test sets
- trains both models
- evaluates each model using `RMSE` and `R2`
- automatically selects the better model based on test accuracy

## Model Evaluation
The notebook uses two evaluation metrics:

### RMSE
Root Mean Squared Error

Meaning:
- measures how far predictions are from actual scores on average
- lower RMSE is better

### R2 Score
Coefficient of determination

Meaning:
- measures how well the model explains the variation in final scores
- higher R2 is better

The exact output values are displayed directly in the notebook when the model training cell is run.

## Model Selection
The final model is selected automatically after comparing both models on unseen test data.

Selection rule:
- higher `R2`
- if needed, lower `RMSE`

This makes the workflow objective and reproducible.

## Prediction Example
The notebook includes a sample prediction scenario:
- batting team: Mumbai Indians
- bowling team: Chennai Super Kings
- overs completed: 15
- current score: 110
- wickets fallen: 3
- balls remaining: 30
- runs in last 5 overs: 50

The selected model predicts the expected final score for that match state.

## Conclusion
This project builds an IPL final-score prediction pipeline from raw ball-by-ball data through cleaning, feature engineering, model training, comparison, visualization, and prediction.
