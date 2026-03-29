# IPL Match Score Prediction

This project predicts the final score of IPL cricket matches based on mid-match data using machine learning models.

## Dataset
The dataset is sourced from Kaggle's IPL Complete Dataset, containing match-level information and ball-by-ball deliveries.

## Models Used
- Linear Regression (baseline)
- Random Forest
- Gradient Boosting (best performer)

## How to Run
1. Ensure Python and required libraries are installed.
2. Run the Jupyter notebook `IPL_Prediction.ipynb` from top to bottom.
3. The notebook will load data, clean it, engineer features, train models, and make predictions.

## Best Result
Gradient Boosting model achieved the highest accuracy with R² of approximately 0.85 and RMSE around 15 runs.