Intelligent Driving Behavior Classification

A machine learning-based system that classifies driving behavior using real-time vehicle sensor data. This
project leverages a Random Forest classifier to predict the behavior type (e.g., normal, aggressive, cautious)
based on features such as speed, acceleration, brake pressure, steering angle, and proximity.
Dataset
The dataset (intelligent_driving_dataset.csv) should contain the following columns:
- speed: Speed of the vehicle in km/h
- acceleration: Acceleration in m/s²
- brake_pressure: Brake pressure (0 to 1 scale)
- steering_angle: Steering wheel angle in degrees
- proximity: Distance to the nearest obstacle (meters)
- label: Target class indicating driving behavior (e.g., normal, aggressive, cautious)
Features
- Missing value handling
- Train-test data split with stratification
- Random Forest model training and evaluation
- Confusion matrix and classification report visualization
- Feature importance graph
- Live prediction based on user input
Installation & Requirements
pip install pandas scikit-learn matplotlib seaborn
How to Run
1. Make sure your dataset file is named intelligent_driving_dataset.csv and is placed in the same directory as
the script.
2. Run the script:
 python driving_behavior_classifier.py
Intelligent Driving Behavior Classification
3. Follow the prompts to enter new driving data for real-time behavior prediction.
Output
- Training/Test Set Statistics
- Classification Report
- Accuracy Score
- Confusion Matrix
- Feature Importance Bar Plot
- Live Prediction Based on User Input
Example Usage
Speed (km/h): 45
Acceleration (m/s^2): 1.8
Brake pressure (0-1): 0.4
Steering angle (degrees): 10
Proximity to obstacle (meters): 2.5
Predicted Driving Behavior: NORMAL
