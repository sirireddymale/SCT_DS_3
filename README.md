# Task 3: Bank Marketing — Decision Tree Classifier

## 📌 Overview
This project is **Task 3** of my Data Science Virtual Internship. The goal was to build a decision tree classifier predicting whether a customer will subscribe to a term deposit, based on demographic and behavioral data — using the Bank Marketing dataset from the UCI Machine Learning Repository.

## 📊 Charts

### Decision Tree (top 3 levels)
![Decision Tree](chart1_decision_tree.png)

### Confusion Matrix
![Confusion Matrix](chart2_confusion_matrix.png)

### Feature Importance
![Feature Importance](chart3_feature_importance.png)

## 🛠️ Tools Used
- Python (pandas, scikit-learn, matplotlib, seaborn)
- Jupyter Notebook

## 🔍 Data Cleaning & Preprocessing
- Dropped `duration` — data leakage, since call duration is only known **after** the call happens
- Encoded target `y` (yes/no → 1/0)
- Label-encoded 10 categorical features (job, marital, education, contact, month, etc.)
- No missing values needed handling (dataset used "unknown" as its own category)

## 🤖 Model
- **Algorithm**: Decision Tree Classifier (scikit-learn)
- **Train/test split**: 80/20, stratified
- **max_depth**: 5 (kept shallow for interpretability, reduces overfitting)
- **class_weight**: `balanced` (compensates for 88.7% "no" / 11.3% "yes" imbalance)

## 📈 Results
| Metric | Score |
|---|---|
| Accuracy | 86.9% |
| Precision (Yes) | 44% |
| Recall (Yes) | 60% |
| F1 Score (Yes) | 0.51 |

**Note on accuracy**: because the dataset is imbalanced (only 11.3% "yes"), accuracy alone is misleading — a model that always predicts "no" would already score ~88%. **Recall** on the "Yes" class (60%) is the more meaningful metric, since it measures how many real subscribers the model successfully identifies.

## 💡 Key Findings
- **`nr.employed`** (number of employees, a macroeconomic indicator) was by far the strongest predictor (69% importance)
- **`cons.conf.idx`** (consumer confidence index) and **`cons.price.idx`** were the next most important features
- Broader economic conditions influenced subscription likelihood more than most individual demographic factors like age or job type

## 📁 Files in this Repo
| File | Description |
|------|-------------|
| `Bank_Marketing_Decision_Tree.ipynb` | Full notebook: cleaning, model training, evaluation, visualizations |
| `bank_cleaned.csv` | Cleaned & encoded dataset |
| `chart1_decision_tree.png` | Visualized decision tree |
| `chart2_confusion_matrix.png` | Model confusion matrix |
| `chart3_feature_importance.png` | Feature importance ranking |
| `README.md` | Project documentation (this file) |

## 🎯 Task Requirement
> Build a decision tree classifier to predict whether a customer will purchase a product or service based on their demographic and behavioral data. Use a dataset such as the Bank Marketing dataset from the UCI Machine Learning Repository.

---
🔗 Part of my Data Science Virtual Internship series.
