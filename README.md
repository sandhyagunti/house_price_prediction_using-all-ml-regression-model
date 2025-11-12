# house_price_prediction_using-all-ml-reression-model

🏠 USA Housing Price Prediction

This project is a Machine Learning Web Application that predicts house prices based on various regional statistics such as average income, house age, number of rooms, and population.
It uses multiple regression models, evaluates their accuracy, and provides a Flask-based frontend for real-time predictions.

🚀 Features

✅ Trains and compares 13 regression models

✅ Automatically evaluates each model (MAE, MSE, R²)

✅ Saves all trained models as .pkl files

✅ Displays model performance results in a table

✅ Flask web app interface for user input and predictions

✅ Select any trained model to get customized predictions

🧠 Machine Learning Models Used
Model Name	Description
LinearRegression	Basic linear regression model
RobustRegression	Robust to outliers (HuberRegressor)
RidgeRegression	L2 regularized regression
LassoRegression	L1 regularized regression
ElasticNet	Combination of L1 and L2 regularization
PolynomialRegression	Polynomial features (degree 4)
SGDRegressor	Stochastic Gradient Descent-based model
ANN	Artificial Neural Network (MLPRegressor)
RandomForest	Ensemble tree-based regression
SVM	Support Vector Regressor
LGBM	Light Gradient Boosting Model
XGBoost	Extreme Gradient Boosting model
KNN	K-Nearest Neighbors Regressor
📁 Project Structure
📦 USA-Housing-Price-Prediction
├── model.py                    # Backend training and model saving script
├── app.py                      # Flask frontend for prediction
├── model_evaluation_results.csv # Model performance results
├── *.pkl                       # Saved trained model files
├── templates/
│   ├── index.html              # Home page with model selection and input form
│   ├── results.html            # Page to display prediction result
│   └── model.html              # Model evaluation results display
├── static/                     # (optional) for CSS or JS files
├── requirements.txt            # Project dependencies
└── README.md                   # Project documentation

⚙️ Installation
1. Clone the Repository
git clone https://github.com/yourusername/usa-housing-price-prediction.git
cd usa-housing-price-prediction

2. Create a Virtual Environment
python -m venv venv
venv\Scripts\activate   # (Windows)
# or
source venv/bin/activate  # (Mac/Linux)

3. Install Required Dependencies
pip install -r requirements.txt


Example requirements.txt:

pandas
numpy
scikit-learn
xgboost
lightgbm
flask

🧩 How to Run the Project
Step 1: Train and Save Models

Run the following command to train and evaluate all models:

python model.py


This will:

Train all 13 models

Evaluate each using MAE, MSE, and R² metrics

Save them as .pkl files

Store evaluation results in model_evaluation_results.csv

Step 2: Start the Flask Web Application
python app.py

Step 3: Open in Browser

Once Flask starts, open:

http://127.0.0.1:5000/

💻 How to Use

Go to the homepage

Choose a model (e.g., RandomForest, XGBoost, etc.)

Enter these inputs:

Avg. Area Income

Avg. Area House Age

Avg. Area Number of Rooms

Avg. Area Number of Bedrooms

Area Population

Click “Predict”

The app will display the predicted house price.

View Model Performance

Visit /results or click the "Model Performance" button.

See MAE, MSE, and R² scores of all trained models.


The dataset used is USA_Housing.csv, containing columns like:

Avg. Area Income
Avg. Area House Age
Avg. Area Number of Rooms
Avg. Area Number of Bedrooms
Area Population
Price
Address


Target variable: Price

Non-numeric column “Address” is removed before training.

💡 Built with Flask, Scikit-learn, LightGBM, and XGBoost

🌟 Acknowledgments

Dataset: USA Housing Dataset

Tools: Scikit-learn, Flask, LightGBM, XGBoost

Inspired by real-world housing price prediction systems
