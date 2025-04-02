# 🔁 Batch Prediction

Ever wanted to classify **entire datasets** in one go? This guide shows you how to send large sets of sensor samples through your trained model and export the predictions — perfect for offline analysis or automation workflows.

---

## 📂 Input File Format

Batch inputs should come as `.parquet` or `.csv` files and must match the trained model's feature structure (561 features, no labels).

### Example: `batch_samples.parquet`
Each row is a sample (same format as in training):

| 0      | 1      | 2      | ... | 560    |
|--------|--------|--------|-----|--------|
| 0.279  | -0.019 | -0.110 | ... | 0.345  |
| 0.265  | -0.013 | -0.108 | ... | 0.331  |


---

## ⚙️ Script-Based Prediction

Use the included script to run batch predictions:

```bash
python scripts/predict_har.py --input path/to/batch_samples.parquet
```

### 🔧 Options
- `--input`: Path to input `.parquet` or `.csv` file
- `--output`: Optional path to save results (`.csv`)

Example:
```bash
python scripts/predict_har.py \
  --input data/external/batch_samples.parquet \
  --output data/reports/batch_predictions.csv
```


---

## 📤 Output Format

The script will append predictions as a new column:

| 0      | 1      | ... | 560    | prediction       |
|--------|--------|-----|--------|------------------|
| 0.279  | -0.019 | ... | 0.345  | WALKING          |
| 0.265  | -0.013 | ... | 0.331  | WALKING_UPSTAIRS |

---

## 📁 Related Files
- `scripts/predict_har.py` — Batch prediction logic
- `data/models/` — Saved `.pkl` model + encoder
- `data/external/` — (Optional) Store incoming files
- `data/reports/` — Output batch prediction results

---

## ✅ Pro Tip
Use this to:
- Evaluate full datasets
- Process user-uploaded files
- Plug into data pipelines (Airflow, cron jobs, etc.)

Want an API version of batch inference too? Let’s build it!

---

## ➡️ Next Step
Check out how this integrates with model evaluation: [📊 Performance Analysis](./Performance-Analysis)