# 🚦 Smart Traffic Congestion & Travel Time Prediction

## 📌 Project Overview

This project focuses on analyzing traffic conditions and predicting traffic congestion and travel time using Machine Learning techniques.

The project uses Support Vector Machine (SVM) algorithms to classify traffic conditions as **Congested or Normal** and predict the estimated travel time based on different traffic-related features.

By analyzing traffic patterns, the project aims to provide insights into road congestion and travel time estimation.

## 🎯 Objectives

- Analyze traffic data to understand traffic patterns.
- Classify traffic conditions as Congested or Normal.
- Predict travel time based on traffic-related features.
- Identify how traffic conditions vary with time.
- Apply Machine Learning techniques for traffic analysis and prediction.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 📊 Machine Learning Algorithms

### 1. Support Vector Machine (SVC) – Classification

Used to classify traffic conditions into two categories:

- Congested
- Normal

The model identifies traffic patterns using the selected input features and predicts the corresponding congestion category.

### 2. Support Vector Regression (SVR) – Regression

Used to predict travel time based on traffic-related features.

The model estimates the travel time required to cover a 10 km distance.

## 📂 Dataset Information

**Dataset:** Bangkok Area Traffic Dataset

The dataset contains traffic-related information such as:

- Region
- Time
- Speed
- Free Flow Speed
- Congestion Level (%)
- Travel Time per 10 km (minutes)

Additional features such as Hour and Day were extracted from the Time column to analyze traffic patterns.

## ⚙️ Project Workflow

1. Import the required libraries.
2. Load the traffic dataset.
3. Understand the dataset using basic exploratory data analysis.
4. Handle missing values.
5. Extract Hour and Day from the Time column.
6. Remove unnecessary columns.
7. Select relevant input features.
8. Split the dataset into training and testing sets.
9. Apply StandardScaler for feature scaling.
10. Train the SVC classification model.
11. Evaluate the model using accuracy and confusion matrix.
12. Visualize the classification decision boundary.
13. Train the SVR regression model.
14. Evaluate the regression model using Mean Squared Error (MSE).
15. Predict travel time based on traffic conditions.

## 📈 Model Evaluation

**SVC – Classification**
- Accuracy Score
- Confusion Matrix
- Decision Boundary Visualization

**SVR – Regression**
- Mean Squared Error (MSE)
- Actual vs Predicted Travel Time

## 💡 Key Learnings

- Understanding traffic data and congestion patterns.
- Implementation of SVM for classification and regression.
- Feature engineering using date and time information.
- Importance of feature scaling in SVM.
- Model evaluation and prediction.
- Visualizing classification decision boundaries.



**Suggested GitHub topics:**

`python` `machine-learning` `svm` `traffic-prediction` `scikit-learn` `data-analysis` `svr` `svc`
