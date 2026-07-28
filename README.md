Level 2 - Task 1 - Predicting House Prices with Linear Regression
Objective

Built and evaluated a linear regression model that predicts house prices based on features such as area income, house age, number of rooms, and population — developing end-to-end skills from data exploration through model evaluation.

Tools Used

Python, pandas, numpy, matplotlib, seaborn, scikit-learn (LinearRegression)

Steps Performed
Loaded and inspected the USA Housing dataset (5000 rows, no missing values)
Explored the distribution of house prices
Dropped the non-numeric Address column
Built a correlation heatmap to identify which features relate most to price
Split data into 80% training / 20% testing sets
Trained a Linear Regression model
Evaluated the model using RMSE and R² score
Visualised Actual vs Predicted prices
Analysed feature coefficients to understand each feature's impact
Outcome
R² Score: 0.918 — the model explains ~92% of the variation in house prices
RMSE: ~$100,444
Avg. Area Income showed the strongest correlation with price (0.64), making it the most important predictor of house value
Number of Bedrooms had the weakest relationship with price
The Actual vs Predicted plot confirmed the model generalises well, with most predictions closely following the ideal prediction line
Business Takeaway

For pricing or investment decisions, area income level is the single strongest signal of expected house value in this dataset.

How to Run
Install required libraries: pip install pandas numpy matplotlib seaborn scikit-learn
Place housing.csv (USA Housing dataset from Kaggle) in the same folder
Run all cells in Maham_L2Task1.ipynb
Dataset

Download the "USA Housing" dataset from Kaggle: https://www.kaggle.com/datasets/vedavyasv/usa-housing Place it as housing.csv in this folder before running the notebook.