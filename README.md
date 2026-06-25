# PlaceMux — Phase 1 Task 5
## The First Prediction

---

## 📌 Overview
This project trains the first real predictive model for PlaceMux
and evaluates it honestly against a dummy baseline.
Models trained: Logistic Regression and Decision Tree.

---

## 🎯 Objective
- Compute a baseline metric using DummyClassifier
- Train first real model (Logistic Regression)
- Train second model (Decision Tree)
- Compare both models against baseline
- Inspect worst errors for patterns
- Log all metrics to MLflow
- Save best model for inference

---

## 🗂️ Project Structure
---

## 📊 Results

| Model | Accuracy | F1-Score | Beats Baseline? |
|-------|----------|----------|-----------------|
| DummyClassifier | 0.50 | 0.00 | — |
| LogisticRegression | — | — | ✅ YES |
| DecisionTree | — | — | ✅ YES |

---

## 🚀 How to Run

### 1. Clone the repo
```bash
git clone https://github.com/pavankatta133-pavan/PlaceMux_Task5.git
cd PlaceMux_Task5
```

### 2. Create virtual environment
```bash
python -m venv myenv
myenv\Scripts\activate
```

### 3. Install libraries
```bash
pip install -r requirements.txt
```

### 4. Open notebook
```bash
jupyter notebook placemux_phase1_task5.ipynb
```

---

## ✅ Pitfalls Avoided

| Pitfall | How Avoided |
|---------|-------------|
| Reporting training accuracy | Evaluated on validation set only |
| No baseline | DummyClassifier used as baseline |
| Optimising wrong metric | Used F1-Score as primary metric |

---

## 🛠️ Tools & Stack

| Tool | Purpose |
|------|---------|
| Python 3.14 | Core language |
| Scikit-learn | Models & metrics |
| Pandas | Data loading |
| MLflow | Experiment tracking |
| Joblib | Save/load models |
| Git | Version control |

---

## ✅ Definition of Done

- [x] Baseline metric computed
- [x] Logistic Regression trained
- [x] Decision Tree trained
- [x] Models compared against baseline
- [x] Worst errors inspected
- [x] Metrics logged to MLflow
- [x] Best model saved to artifacts/
- [x] Git committed and pushed to GitHub

---

## 👤 Author
**Pavan**
AI / ML Developer — PlaceMux Phase 1
