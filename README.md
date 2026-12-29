# Movie Box Office Revenue Prediction

## Project Overview
This project analyzes the relationship between movie production budgets and box office revenue using Machine Learning.

A Linear Regression model is developed to understand how production budgets relate to movie revenue and to estimate revenue for a hypothetical movie.

## Objectives
- Analyze movie production budget and revenue data.
- Perform data cleaning and preprocessing.
- Visualize the relationship between budget and revenue.
- Build a Linear Regression model.
- Evaluate model performance using regression metrics.
- Understand why production budget alone cannot fully explain movie success.

## Dataset
- **Source:** TMDB Box Office Prediction Dataset (Kaggle)
- **File:** train.csv
- **Features used:** Budget
- **Target variable:** Revenue

**Dataset limitation:** The dataset contains movie production budget, not separate marketing expenditure. Therefore, this project uses production budget as the predictor and does not directly measure marketing spend.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Algorithm
**Linear Regression**

The model is trained using production budget as the input feature and movie revenue as the target variable.

## Model Evaluation
The model is evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Key Findings
The analysis explores the correlation between production budget and box office revenue.

Production budget can help explain some variation in revenue, but it is not sufficient to predict movie success on its own. Factors such as storyline, cast, genre, audience response, competition and marketing may also influence box office performance.

## Project Structure
```text
movie-box-office-revenue-prediction/
│
├── Movie_Box_Office_Revenue_Prediction.ipynb
└── README.md
```

## Future Improvements
- Include additional movie features such as genre, popularity and ratings.
- Compare multiple regression algorithms.
- Improve prediction accuracy through feature engineering.
- Use a dataset containing actual marketing expenditure for direct marketing impact analysis.

## Conclusion
This project demonstrates a basic Machine Learning workflow for analyzing movie production budgets and predicting box office revenue using Linear Regression.
