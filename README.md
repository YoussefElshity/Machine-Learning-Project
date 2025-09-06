# Machine Learning GUI Project

This project is a **Tkinter-based GUI** that allows you to apply and compare different machine learning models (Logistic Regression, KNN, Bagging, Ridge Regression) on customer churn data.  
It demonstrates data preprocessing, model training, evaluation (accuracy, precision, cross-validation), and visualization with learning curves and KNN decision boundaries.

---

## 📂 Project Structure
```
.
├── ML.xlsx                # Dataset (customer churn data)
├── main.py                # Main program (your code)
├── requirements.txt       # Python dependencies
├── the_best_module.sav    # Saved Logistic Regression model
├── README.md              # Project documentation
└── .gitignore             # Git ignore file
```

---

## ⚡ Features
- **Preprocessing**
  - Encodes categorical variables
  - Handles missing values (`TotalCharges`)
- **Models**
  - Logistic Regression
  - K-Nearest Neighbors
  - Bagging (with Decision Trees)
  - Ridge Regression
- **GUI (Tkinter)**
  - Select model from menu
  - Run cross-validation, accuracy, precision
  - Plot graphs (Learning Curve for LR, decision boundaries for KNN)
  - Prediction window for Logistic Regression

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/yourusername/ml-gui-project.git
cd ml-gui-project
```

### 2. Create a virtual environment
```bash
python -m venv venv
# On macOS/Linux
source venv/bin/activate
# On Windows
venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the program
```bash
python main.py
```

---

## 📦 Requirements
The key libraries are pinned in `requirements.txt`. If you need to regenerate:
```bash
pip freeze > requirements.txt
```

> Note: `tkinter` ships with most Python distributions and does **not** need to be installed via pip.

---

## 🖼️ GUI Preview
- **Main Menu:** Select ML model  
- **Sub Menu:** Run accuracy, cross-validation, prediction  
- **Graphs:** Learning curves and decision boundaries  
- **Prediction:** Enter features to get churn prediction  

---

## ✨ Future Improvements
- Add more ML models (SVM, RandomForest, etc.)
- Improve GUI styling with `ttkbootstrap`
- Save predictions and metrics to file
- Add hyperparameter tuning options

---

## 👨‍💻 Author
**Youssef Elshity**
