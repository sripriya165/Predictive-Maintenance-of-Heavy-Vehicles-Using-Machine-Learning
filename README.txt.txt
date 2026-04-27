Predictive Maintenance for Heavy Vehicles

Description:
This project is a web-based application that predicts machine failure using sensor data. It uses a trained machine learning model and provides explanations using LIME (Explainable AI). The application is built using Flask and includes user authentication features.

Features:
Predicts machine failure (Failure / No Failure)
Displays confidence score
Provides explanation using LIME
User signup and login system
SQLite database integration
Web interface using Flask

Project Structure:
Dataset/ : Contains dataset files
Models/ : Trained model and LIME data
templates/ : HTML files for UI
static/ : CSS, JS, images
testcases/ : Sample test inputs
app.py : Main Flask application
data.py : Data processing scripts
Notebook.ipynb : Model training and analysis
signup.db : SQLite database
README.txt : Project documentation

Technologies Used:
Python
Flask
Pandas, NumPy
Scikit-learn
LIME
SQLite
HTML, CSS

How to Run:
Install dependencies:  pip install flask pandas numpy scikit-learn lime joblib
Navigate to the project folder
Run the application: python app.py
Open browser and go to: http://127.0.0.1:5000/

How It Works:
User enters sensor values
Data is sent to the ML model
Model predicts failure or no failure
Confidence score is displayed
LIME generates explanation for prediction

Future Improvements:
Improve UI design
Add real-time sensor data
Deploy on cloud
Use advanced ML models
