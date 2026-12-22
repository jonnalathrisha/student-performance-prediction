# Student Performance Prediction

A Django web application that predicts a student's academic performance as **Poor**, **Fair** or **Good** using machine learning. When the prediction is poor, it shows an alert to focus and work hard.

![Prediction screen](screenshots/prediction.png)

## What it does

- **User login** to reach the application
- **Load & Process Dataset** — loads the student dataset and shows its values in the browser
- **Train ML Algorithms** — trains and compares KNN, Random Forest, SVM, Gradient Boosting, Logistic Regression and XGBoost on accuracy, precision, recall and F-score, shown as a table and a graph
- **Predict Performance** — enter a student's academic details (study time, absences, period scores and more) to get a prediction
- **Graph Analysis** — pie chart of overall performance across all students

![Training results](screenshots/training-results.png)

## Built with

Python, Django, scikit-learn, XGBoost, pandas, NumPy, Matplotlib and Seaborn.

## How to run

1. Install Python 3.7.
2. Install the packages: `pip install -r requirements.txt`
3. Start the server: `python manage.py runserver` (on Windows you can double-click `run.bat`).
4. Open http://127.0.0.1:8000/index.html in your browser.
5. Click **User Login** and sign in with the demo login `admin` / `admin`.
6. Load the dataset from the `Dataset` folder, then train the algorithms and try a prediction.

## Author

Thrisha Jonnala
