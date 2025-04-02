# 🌐 API Reference

Welcome to the engine room. This is where the Human Activity Recognition API goes live — giving you real-time classification of motion data straight from smartphone sensors.

FastAPI powers the backend, and your trained model handles the intelligence. Just send your data, and the system will tell you what the person is doing — walking, sitting, standing, or dancing in place (okay, maybe not yet 😄).

---

## 🔌 Local Endpoint

```
http://localhost:8000
```

Fire up the API locally:

```bash
uvicorn api.main:app --reload
```

You’ll get automatic docs at:

- `/docs` (Swagger UI)
- `/redoc` (ReDoc UI)

---

## 🎯 POST `/har/predict`

### 📌 What does it do?

It takes in a list of sensor readings (**561 features per sample**), runs them through your trained model, and returns human-readable predictions.

---

### 📨 Request

- **Method**: `POST`
- **Content-Type**: `application/json`
- **Body (JSON)**:

```json
{
  "samples": [
    [0.279, -0.019, -0.110, 0.955, 0.923, 0.896, 0.345],
    [0.265, -0.013, -0.108, 0.944, 0.921, 0.908, 0.331]
  ]
}
```

- You can send one or many samples.
- Each vector **must match** the training shape exactly (561 values).

---

### 📬 Response

- **Status**: `200 OK`
- **Content-Type**: `application/json`
- **Body**:

```json
{
  "predictions": [
    "WALKING",
    "STANDING"
  ]
}
```

Fast. Clean. Accurate. Just how we like it.

---

## ⚠️ What Could Go Wrong?

| Error Code | Meaning                | Cause                             |
|------------|------------------------|------------------------------------|
| `422`      | Unprocessable Entity   | Invalid JSON or shape mismatch     |
| `500`      | Internal Server Error  | Model file not found or broken     |

---

## 🧪 Test It with `curl`

```bash
curl -X POST http://localhost:8000/har/predict \
  -H "Content-Type: application/json" \
  -d "{\"samples\": [[0.279, -0.019, -0.110, ..., 0.345]]}"
```

Don’t want to curl? Use Postman or just visit `/docs` when the server is running.

---

## 🛠 Internals

This endpoint uses:

- `FastAPI` to serve requests
- `pydantic` for validation
- `joblib` to load your trained model
- Checks `model.feature_names_in_` to validate the input format

---

## 📁 Related Files

- `api/main.py` — FastAPI app definition
- `data/models/` — Trained models and label encoders
- `requirements.txt` — Includes `fastapi`, `uvicorn`, `pydantic`

---

## ➡️ What’s Next?

Want to classify an entire dataset or run batch jobs?

Jump to: [🔁 Batch Prediction →](./Batch-Prediction)
```
