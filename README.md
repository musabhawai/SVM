# SVM
## 📌 Overview
This repository contains two small projects demonstrating the use of *Support Vector Machines (SVM)* for classification tasks:
1. *Predicting Network Ad Purchase* – Classifying whether a user will purchase a product from an online ad, using feature scaling with StandardScaler.
2. *Predicting Flower Species (Iris Dataset)* – Classifying flower species based on petal and sepal measurements from the famous Iris dataset.

## 📖 About SVM
Support Vector Machine (SVM) is a *supervised learning algorithm* used for classification and regression.  
It works by finding the optimal *hyperplane* that separates data points of different classes with the *maximum margin*.  
Key concepts include:
- *Support Vectors*: Data points closest to the hyperplane  
- *Margin*: Distance between the hyperplane and the nearest data points  
- *Kernels*: Transform data into higher dimensions for non-linear classification  

## 🛠 Technologies Used
- Python 
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

## 📂 Projects Included
### 1️⃣ Predicting Network Ad Purchase
- *Goal*: Predict if a user will purchase a product after viewing an online ad.
- *Process*:
  - Load dataset
  - Scale features using *StandardScaler*
  - Train SVM classifier
  - Evaluate accuracy

### 2️⃣ Predicting Flower Species (Iris Dataset)
- *Goal: Classify iris flowers into species (*Setosa, Versicolor, Virginica).
- *Process*:
  - Load the Iris dataset
  - Train SVM classifier
  - Predict species based on sepal/petal measurements
  - Evaluate accuracy
