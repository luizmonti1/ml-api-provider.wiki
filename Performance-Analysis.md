
# 📊 Performance Analysis

This page presents the evaluation results of the trained Human Activity Recognition (HAR) model.

After training the model on the UCI HAR dataset, we analyzed its accuracy and class-wise performance using a test set (30% of the original data).

---

## ✅ Accuracy Overview

The model achieved an impressive overall accuracy of **98.74%** on the test set.

| Metric         | Score   |
|----------------|---------|
| Precision      | 98.74%  |
| Recall         | 98.74%  |
| F1-Score       | 98.74%  |
| Total Samples  | 3,090   |

---

## 🔎 Classification Report

Each row below represents one of the six human activities. The model consistently achieves high scores across all metrics:

```
LAYING               precision=1.0000    recall=1.0000    f1=1.0000
SITTING              precision=0.9794    recall=0.9831    f1=0.9813
STANDING             precision=0.9859    recall=0.9808    f1=0.9833
WALKING              precision=0.9942    recall=0.9865    f1=0.9903
WALKING_DOWNSTAIRS   precision=0.9880    recall=0.9787    f1=0.9833
WALKING_UPSTAIRS     precision=0.9746    recall=0.9935    f1=0.9840
```

Full text version saved at:  
📄 `data/reports/classification_report.txt`

---

## 🌀 Confusion Matrix

Each cell shows the number of test samples where the actual activity (rows) was predicted as another activity (columns).

![Confusion Matrix](../data/reports/confusion_matrix.png)

Key observations:
- **Perfect precision** on `LAYING` (583/583)
- Slight confusion between `SITTING` and `STANDING` (expected due to static similarity)
- Strong separation across all motion-based activities like `WALKING` and `WALKING_UPSTAIRS`

---

## 📁 Output Files

These files are automatically generated when you run:

```bash
python scripts/analyze_har.py
```

- ✅ `data/reports/classification_report.txt` – full precision/recall/f1 table
- ✅ `data/reports/confusion_matrix.png` – heatmap visualization of model behavior

---

## 💡 Final Thoughts

With such strong performance metrics, this HAR classifier is well-suited for real-time classification tasks — like mobile health monitoring, fitness apps, or behavior analysis.

Want to retrain or fine-tune it? Just rerun the training pipeline.  
Need to interpret deeper? Dive into the `.txt` reports and tweak the confusion matrix styles as needed.

Next up: [🌐 API Reference →](./API-Reference)
