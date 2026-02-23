# 🔍 Malicious URL Classifier
### Cyber Carnival 2026 Hackathon

A machine learning project that classifies URLs into four categories — **Benign, Phishing, Defacement, and Malware** — using handcrafted URL features and ensemble models, with SMOTE balancing to handle class imbalance.

---

## 📁 Project Structure

```
malicious-url-classifier/
│
├── malicious_phish.csv                   # Dataset
├── malicious_url_classifier_smote.ipynb  # Main notebook
├── requirements.txt                      # All dependencies
├── best_model.pkl                        # Saved best model (generated after training)
├── label_encoder.pkl                     # Saved label encoder (generated after training)
├── results_visualization.png            # Output charts (generated after training)
├── results_summary.txt                  # Output summary report (generated after training)
└── README.md                            # This file
```

---

## 🧠 Classes

| Class | Description |
|-------|-------------|
| `benign` | Safe, legitimate websites |
| `phishing` | Fake sites designed to steal credentials |
| `defacement` | Hacked/defaced websites |
| `malware` | Sites distributing malicious software |

---

## ⚙️ Features Used

- URL length, hostname length, path length
- Character counts — dots, hyphens, slashes, `@`, `?`, `=`, `%`
- Suspicious pattern flags — IP address, HTTPS, double slash, hex encoding
- Subdomain count
- Suspicious keyword detection — `login`, `secure`, `bank`, `verify`, `paypal`, etc.
- Digit, letter, and special character ratios

---

## 🔄 Workflow

```
Load Data → Feature Engineering → Encode Labels
    → Train/Test Split → SMOTE Balancing
        → Train Models → Save Best Model (.pkl)
            → Evaluate → Visualize → Predict URLs
```

---

## 🤖 Models Trained

| Model | Notes |
|-------|-------|
| Random Forest | Best performer in most cases |
| Gradient Boosting | Strong with imbalanced data |
| Logistic Regression | Baseline model |

---

## ⚖️ Class Imbalance — SMOTE

The dataset is heavily skewed toward benign URLs. To fix this, **SMOTE (Synthetic Minority Oversampling Technique)** is applied only on the training set to generate synthetic samples for minority classes.

> ✅ Test set always uses original data — no synthetic samples leak into evaluation.

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/malicious-url-classifier.git
cd malicious-url-classifier
```

---

### 2. (Recommended) Create a virtual environment

**Windows**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac / Linux**
```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3. Install all dependencies
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn imbalanced-learn joblib
```

---

### 4. Install Jupyter (if not already installed)

```bash
pip install notebook
```

Or use JupyterLab:
```bash
pip install jupyterlab
```

---

### 5. Add the dataset

Download `malicious_phish.csv` from [Kaggle](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset) and place it in the root project folder.

```
malicious-url-classifier/
└── malicious_phish.csv   ← place here
```

---

### 6. Launch Jupyter and run the notebook

```bash
jupyter notebook
```

Then open `malicious_url_classifier_smote.ipynb` and run all cells top to bottom.

---

### 7. Predict a URL (after training)

Run the **last cell** in the notebook. It loads `best_model.pkl` automatically and prompts you to enter any URL:

```
Enter a URL to classify (or "quit" to exit): paypal-secure-login.com/verify

  URL    : paypal-secure-login.com/verify
  Result : PHISHING

  Class Probabilities:
    benign       : 0.0312  
    defacement   : 0.0104  
    malware      : 0.0203  
    phishing     : 0.9381  ████████████████████████████
```

---

### 8. Reuse saved model (skip retraining)

After the first run, `best_model.pkl` and `label_encoder.pkl` are saved. You can load them directly anytime:

```python
import joblib
import pandas as pd

model = joblib.load('best_model.pkl')
le    = joblib.load('label_encoder.pkl')

# predict
features = extract_features('some-url.com')
df_input = pd.DataFrame([features])
pred = model.predict(df_input)[0]
print(le.inverse_transform([pred])[0])
```

---

## 📊 Output Files

| File | Description |
|------|-------------|
| `best_model.pkl` | Trained best model ready for reuse |
| `label_encoder.pkl` | Label encoder for class mapping |
| `results_visualization.png` | 6-panel chart — distributions, confusion matrix, F1 scores, feature importances |
| `results_summary.txt` | Full classification report and model comparison |

---

## 🧪 Sample Test URLs

| URL | Expected Class |
|-----|---------------|
| `google.com` | benign |
| `github.com` | benign |
| `paypal-secure-login.com/verify` | phishing |
| `secure-banking-update.net/login/confirm` | phishing |
| `free-download-crack-software.com/setup.exe` | malware |
| `keygen-generator-free.net/patch.exe` | malware |
| `hacked-by-anonymous.org` | defacement |
| `defaced-by-lulzsec.net` | defacement |

---

## 📦 Requirements

All dependencies are listed in `requirements.txt`:

```
pandas
numpy
scikit-learn
matplotlib
seaborn
imbalanced-learn
joblib
```

Install with:
```bash
pip install -r requirements.txt
```

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---------|-----|
| `ModuleNotFoundError: sklearn` | Run `pip install scikit-learn` |
| `ModuleNotFoundError: imblearn` | Run `pip install imbalanced-learn` |
| `UnicodeEncodeError` when saving txt | Already fixed — file opens with `encoding='utf-8'` |
| Pylance shows sklearn import error in VS Code | Press `Ctrl+Shift+P` → Python: Select Interpreter → pick correct Python |
| `fatal: not a git repository` | Run `git init` inside your project folder first |
| Model predicting mostly benign | SMOTE is applied — retrain if issue persists |

---

## ⚠️ Disclaimer

This project is built for educational purposes as part of a hackathon. The test URLs used are fabricated patterns and should **not** be visited in a browser.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
