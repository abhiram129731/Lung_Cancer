# 🫁 Lung Cancer Prediction System (Machine Learning)

## 📌 Overview

This project is a Machine Learning-based system that predicts the likelihood of lung cancer based on user health data and symptoms. It uses a classification model trained on a survey dataset to assist in early detection and risk analysis.

---

## 🚀 Features

* Predicts lung cancer risk (High / Low)
* Displays probability score for better interpretation
* Data preprocessing and feature encoding
* Model training using Logistic Regression
* Visualization using Matplotlib (graphs & analysis)
* Simple and extendable for web deployment (Flask)

---

## 🧠 Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn (Logistic Regression)
* Matplotlib
* Jupyter Notebook / VS Code

---

## 📊 Dataset

* Lung Cancer Survey Dataset
* Features include:

  * Age, Gender
  * Smoking habits
  * Anxiety, Fatigue, Alcohol consumption
  * Breathing issues, Chest pain, etc.

---

## ⚙️ How It Works

1. Data cleaning and preprocessing
2. Encoding categorical values (YES/NO → 1/0)
3. Splitting dataset into training and testing sets
4. Training Logistic Regression model
5. Predicting lung cancer risk based on input features
6. Evaluating model using accuracy and confusion matrix

---

## 📈 Model Performance

* Accuracy: ~96%
* Includes confusion matrix for evaluation
* Handles imbalanced data using class weighting

---

## 🧪 Sample Prediction

* Input: Patient symptoms and details
* Output:

  * Cancer Probability (%)
  * Risk Level (High / Medium / Low)

---

## 🔮 Future Improvements

* Web application using Flask/Django
* Integration with real medical datasets
* Deep Learning models for improved accuracy
* PDF report generation
* UI/UX enhancements

---

## 📂 Project Structure

```
├── Lung_Cancer_Detection.py
├── survey_lung_cancer
└── README.md
```

---

## 👨‍💻 Author

* Abhiram

---

## ⭐ Note

This project is for educational purposes only and should not be used as a substitute for professional medical advice.
