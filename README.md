# Wine Quality Prediction

A Machine Learning project for predicting wine quality using multiple classification algorithms.  
The project analyzes wine datasets and compares the performance of different machine learning models for wine quality prediction.

---

# Features

- Wine quality prediction using Machine Learning
- Multiple classification algorithms implemented
- Data preprocessing and cleaning
- Model training and evaluation
- Accuracy comparison between models
- Jupyter Notebook implementation
- Research papers and references included

---

# Machine Learning Algorithms Used

- Decision Tree Classifier
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

---

# Tech Stack

## Language
- Python

## Libraries Used
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Jupyter Notebook

---

# Dataset

The project uses the **Wine Quality Dataset** for training and testing machine learning models.

Dataset includes features such as:

- Fixed acidity
- Volatile acidity
- Citric acid
- Residual sugar
- Chlorides
- Free sulfur dioxide
- Total sulfur dioxide
- Density
- pH
- Sulphates
- Alcohol

Target:
- Wine Quality Score


# Project Structure

wine-quality-pred/
│
├── archive/
├── DecisionTreeClassifier.ipynb
├── KNeighborsClassifier.ipynb
├── NaiveBayes.ipynb
├── RandomForestAlgo.ipynb
├── SupportVectorMachine.ipynb
├── XGBoost.ipynb
├── research papers (.pdf)
└── README.md

## Installation

1. Clone the repository
git clone https://github.com/omar2301433/wine_quality_prediction.git

3. Navigate to project folder
cd wine_quality_prediction

5. Create Virtual Environment (Optional)

python -m venv venv
venv\Scripts\activate
source venv/bin/activate

7. Install Required Libraries
pip install pandas numpy matplotlib scikit-learn xgboost notebook

## How to Run

Start Jupyter Notebook
jupyter notebook

After Jupyter opens in your browser:

Open any notebook file:
DecisionTreeClassifier.ipynb
KNeighborsClassifier.ipynb
NaiveBayes.ipynb
RandomForestAlgo.ipynb
SupportVectorMachine.ipynb
XGBoost.ipynb
Run all cells using:
Shift + Enter

The models are evaluated using:

Accuracy Score
Confusion Matrix
Classification Report
