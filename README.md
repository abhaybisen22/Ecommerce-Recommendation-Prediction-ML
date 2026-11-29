# Ecommerce-Recommendation-Prediction-ML
Excited to share my second task from my Data Analytics Internship, focused on building and evaluating classification models to predict customer product recommendations.

# 🤖 E-Commerce Predictive Analysis using Machine Learning

## 1. Project Title / Headline
**🤖 Customer Behavior & Outcome Prediction: E-Commerce ML Pipeline**  
An end-to-end supervised Machine Learning classification pipeline designed to clean, select high-impact features, and predict customer outcomes on a 28,000+ row E-Commerce dataset.

---

## 2. Short Description / Purpose
This project builds and compares two classification models—**Logistic Regression** and **Random Forest**—to accurately predict target outcomes from structured E-Commerce behavioral and transactional data. It incorporates automated preprocessing, statistical feature selection, and visual model evaluation to ensure reliable predictive performance.

---

## 3. Tech Stack
The Machine Learning workflow was developed using the following tools and libraries:
* 🐍 **Python 3** – Core programming language.
* 🐼 **Pandas & NumPy** – Data cleaning, missing value handling, and numerical transformations.
* 🧠 **Scikit-Learn (`sklearn`)** – Feature selection (`SelectKBest`, `chi2`), train-test splitting, Logistic Regression, Random Forest Classifier, and evaluation metrics.
* 📊 **Matplotlib & Seaborn** – Visualization of Confusion Matrices and Feature Importance plots.
* 📓 **Jupyter Notebook** – Reproducible workflow documentation (`.ipynb`).

---

## 4. Data Source
* **Dataset:** E-Commerce Customer Dataset (`28,000+ rows`)
* **Structure:** Tabular dataset containing customer demographic attributes, interaction metrics, ratings, and binary target labels for supervised classification.

---

## 5. Features / Highlights

### • Business Problem
E-Commerce businesses collect large volumes of customer interaction data, yet identifying which key attributes actually drive customer decisions—and accurately predicting those decisions—remains challenging without automated predictive modeling.

### • Goal of the Project
* Clean raw E-Commerce records and encode categorical variables for ML readiness.
* Eliminate noisy attributes using statistical feature selection (`SelectKBest`).
* Train, benchmark, and evaluate multiple classification algorithms using accuracy and confusion matrices.

### • Walkthrough of Key Workflow Steps
1. **Data Preprocessing & Encoding:** Handled missing values and converted categorical features into machine-readable numerical formats.
2. **Feature Selection (`SelectKBest`):** Used Chi-Square statistical testing to retain the top most influential predictors, reducing dimensionality and preventing overfitting.
3. **Model Training & Comparison:**
   * **Logistic Regression:** Built a fast, interpretable baseline linear classifier.
   * **Random Forest Classifier:** Built an ensemble tree-based classifier to capture non-linear feature relationships.
4. **Model Evaluation:** Evaluated both models using **Accuracy Score**, **Classification Report**, and **Confusion Matrix Heatmaps**.

### • Business Impact & Insights
* **Targeted Decision Making:** High-accuracy predictions enable E-Commerce teams to proactively identify customer preferences and optimize marketing or product placement.
* **Feature Transparency:** Statistical feature selection highlights the exact drivers behind customer outcomes, avoiding black-box guesswork.

---

## 6. Screenshots / Evaluation Plots
<img width="892" height="617" alt="confusion matrix" src="https://github.com/user-attachments/assets/f3c9b0f6-b452-4c61-a6f1-9ed28bb7083f" />


Author

Abhay bisen 

B. tech computer science and engineering 
