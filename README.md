# 🍷 Wine Quality Prediction using Neural Networks

## 📌 Project Overview
This project builds a **binary classification model** to predict whether a wine is **good quality or not**, using physicochemical properties from **both red and white wine datasets**.  
A neural network model is trained after performing **EDA, feature engineering, scaling, and regularization**.

---

## 🎯 Problem Statement
The objective is to predict wine quality based on chemical attributes such as acidity, sugar, pH, alcohol, etc.

- **Good Wine:** Quality ≥ 7  
- **Bad Wine:** Quality < 7  

This problem is formulated as a **binary classification task**.

---

## 📊 Dataset
The dataset is sourced from the **UCI Machine Learning Repository** and consists of two CSV files:

- `winequality-red.csv`
- `winequality-white.csv`

### Features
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
- Wine type (red / white)  

### Target Variable
- `quality_label`
  - `1` → Good quality wine (quality ≥ 7)
  - `0` → Not good quality wine (quality < 7)

---

## 🧠 Approach & Methodology
1. Loaded and combined red and white wine datasets  
2. Performed **Exploratory Data Analysis (EDA)**  
3. Converted wine quality into a **binary target variable**  
4. Encoded wine type and scaled numerical features  
5. Split data into training and testing sets  
6. Built a **Neural Network using TensorFlow / Keras**  
7. Applied **Dropout and Early Stopping** to prevent overfitting  
8. Evaluated the model using standard classification metrics  

---

## 🏗️ Model Architecture
- Input Layer → Physicochemical features + wine type  
- Hidden Layer 1 → 64 neurons (ReLU)  
- Dropout → 0.3  
- Hidden Layer 2 → 32 neurons (ReLU)  
- Dropout → 0.2  
- Output Layer → 1 neuron (Sigmoid)  

**Loss Function:** Binary Cross-Entropy  
**Optimizer:** Adam  

---

## 📈 Evaluation Metrics
The model performance was evaluated using:
- Accuracy  
- Confusion Matrix  
- Precision  
- Recall  
- F1-Score  

---

## ✅ Results
- The neural network achieved **stable performance** on the test dataset.  
- Regularization techniques reduced overfitting.  
- Including wine type (red/white) improved predictive performance.  

> *Exact metrics may vary due to random initialization.*

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- TensorFlow / Keras  
- Matplotlib, Seaborn  

---

## 📁 Project Structure
```text
wine-quality-prediction/
│
├── winequality-red.csv
├── winequality-white.csv
├── wine_quality_nn.ipynb
└── README.md
