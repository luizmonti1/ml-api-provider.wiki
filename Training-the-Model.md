# 🧠 Training the Model

This guide walks you through how to train a machine learning model on the Human Activity Recognition dataset and save the trained artifacts for later use.

If you haven’t already imported the dataset, start with:
[📥 Getting the Dataset](./Getting-the-Dataset)

---

## 🚀 Quick Start

Run the training script:

```bash
python scripts/train_har_model.py
```

This will:
- Load the `har_merged.parquet` dataset
- Encode activity labels
- Train a `RandomForestClassifier`
- Evaluate its performance
- Save the trained model and label encoder

---

## 🧠 Model Details

We use a Random Forest with 100 estimators (trees), trained on:
- **Features**: 561 motion signals (accelerometer + gyroscope)
- **Target**: Activity label (e.g. "WALKING", "STANDING")

Split:
- 80% training
- 20% testing

Performance is printed to terminal via a classification report (precision, recall, F1-score).

---

## 💾 Output Artifacts

You’ll find two files saved in:

```
data/models/
├── model_har_<timestamp>.pkl
├── labels_har_<timestamp>.pkl
```

- `model_har_*.pkl`: Trained Random Forest model
- `labels_har_*.pkl`: `LabelEncoder` to convert activities to/from numbers

These files are essential for:
- Making predictions
- Serving the model via API
- Reproducing results

---

## 🛠 Code Reference (train_har_model.py)

Main components:
- `load_data()` – loads and validates input
- `prepare_data()` – feature/label extraction + label encoding
- `train_model()` – fits a `RandomForestClassifier`
- `save_model()` – persists the model and encoder

---

## ✅ What’s Next?

Once trained, test your model or run predictions:
- [📊 Performance Analysis](./Performance-Analysis)
- [🌐 API Reference](./API-Reference)