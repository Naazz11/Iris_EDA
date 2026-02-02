# 🌼 Iris Flower Classification – Machine Learning

## 📌 Project Overview
This project predicts the species of Iris flowers using Machine Learning classification algorithms. It demonstrates the full ML workflow from data preprocessing to model evaluation.

The models classify flowers into:
- Setosa
- Versicolor
- Virginica

---

## 📊 Dataset
- Source: Scikit-learn built-in Iris dataset  
- Samples: 150  
- Features:
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width
- Target: Flower species (Setosa, Versicolor, Virginica)

---

## ⚙️ Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  

---

## 🔄 Machine Learning Workflow
1. Load dataset from Scikit-learn  
2. Check dataset & visualize features  
3. Train-test split (80% train, 20% test)  
4. Feature scaling using StandardScaler  
5. Train multiple models:
   - Logistic Regression
   - K-Nearest Neighbors (KNN)
   - Decision Tree
   - Random Forest  
6. Evaluate models using:
   - Accuracy
   - Confusion Matrix
   - Classification Report

---

## 📈 Model Performance Example

| Model | Accuracy |
|-------|---------|
| Logistic Regression | ~96% |
| KNN | ~96% |
| Decision Tree | ~97% |
| Random Forest | ~97% |

Random Forest usually gives the best performance due to ensemble learning.

---

## 📉 Visualizations
- Pairplot to see relationships between features  
- Heatmap to show feature correlations  

---

## 🚀 How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn

📌 **Key Learning Outcomes**

Understanding supervised ML classification
Feature scaling & preprocessing
Model comparison
Confusion matrix & classification report interpretation
Data visualization techniques

**👩‍💻 Author**

Faryal Naz
Computer Science Graduate | Aspiring Data Scientist
python iris_classification.py
