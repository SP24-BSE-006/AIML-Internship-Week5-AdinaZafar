# Week 5 — Supervised Learning: Classification

**Student:** Adina Zafar | SP24-BSE-006
**Internship:** AI/ML Internship Program — Week 5 of 8
**Instructor:** Zain Ul Abideen

**Dataset**
Titanic — Machine Learning from Disaster
Source: Kaggle | 891 rows, 12 columns | Target: Survived (0/1)

**What I did this week**
trained 4 classification models on the Titanic dataset and compared them using F1, AUC, confusion matrices, ROC/PR curves, and 5-fold stratified CV. also did threshold tuning, learning curves, and saved the best model as a sklearn Pipeline.

**4 Models Trained**
| Model | Test F1 | ROC-AUC |
|---|---|---|
| Logistic Regression | 0.7538 | 0.8448 |
| Random Forest (Tuned) | 0.7287 | 0.8350 |
| KNN (K=3) | 0.7111 | 0.8226 |
| Decision Tree (depth=6) | 0.6610 | 0.7757 |

best model: **Logistic Regression** — highest test F1 and AUC. Random Forest had better CV F1 (0.7643) but lost on the actual test set.

**5 Key Findings**
1. Logistic Regression beat Random Forest on the test set — the simplest model won because the survival signal (Sex, Pclass) is largely linear
2. first Decision Tree split was on Sex — matches the historical "women and children first" policy, model picked that up purely from data
3. K=1 for KNN gave perfect train accuracy and collapsed on test — most visual overfitting example of the week
4. PR curves separated models more clearly than ROC — ROC was misleading because the large non-survivor pool inflated FPR
5. FamilySize and IsAlone both showed up in RF feature importances — engineered features contributed real signal

**Tools**
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Joblib

**Dashboard Preview**
![Dashboard](week5_dashboard.png)
