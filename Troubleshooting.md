# 🛠 Troubleshooting

Even well-structured pipelines hit a few bumps. This page captures the most common issues you might encounter while running or modifying the Human Activity Recognition system — and how to fix them.

---

## 🧭 Setup Issues

### ❌ `ImportError: No module named 'fastapi'`
Make sure your environment is active:
```bash
source .venv/bin/activate  # or .venv\Scripts\activate on Windows
```
Then install dependencies:
```bash
pip install -r requirements.txt
```

### ❌ `pyarrow` or `fastparquet` missing
Parquet support requires one of these libraries:
```bash
pip install pyarrow
# or
pip install fastparquet
```

---

## 🧪 Data Issues

### ❌ `FileNotFoundError: har_merged.parquet`
You need to run the import step:
```bash
python scripts/import_har_data.py
```
This generates the merged HAR dataset used by all other components.

### ❌ `ValueError: Number of features does not match`
This typically means you sent an incorrect sample shape to the model (e.g., 500 values instead of 561).
- Double check your input length
- Use `.shape` in Python or Postman JSON templates to verify

---

## 📦 Model Issues

### ❌ `joblib.load(...) FileNotFoundError`
Make sure you trained the model first:
```bash
python scripts/train_har_model.py
```
That will generate files under:
```
data/models/model_har_<timestamp>.pkl
```

### ❌ `y contains previously unseen labels`
This happens when the label encoder doesn't match your current dataset.
- Ensure consistent use of `LabelEncoder`
- If in doubt, retrain model and regenerate both `.pkl` files

---

## 🌐 API Issues

### ❌ `422 Unprocessable Entity`
Likely causes:
- Invalid JSON body
- Wrong key (`sample` instead of `samples`)
- Missing required values

Double-check the request format:
```json
{
  "samples": [
    [0.123, 0.456, ..., 0.999]
  ]
}
```

### ❌ `500 Internal Server Error`
Usually means:
- Model files are missing
- Input shape check failed
- Server crashed while parsing request

Inspect the server logs for details:
```bash
uvicorn api.main:app --reload
```

---

## ✅ Still Stuck?

Sometimes the easiest fix is to:
1. Delete `data/models/` and re-run training
2. Rerun all steps from scratch:
   - `import_har_data.py`
   - `train_har_model.py`
   - `analyze_har.py`

Or open an issue in the GitHub repo — we’ll help you sort it out.


➡️ Done troubleshooting? Return to [Home](./Home) or explore [API Reference](./API-Reference) again.