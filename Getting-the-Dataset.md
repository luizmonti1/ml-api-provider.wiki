# 📥 Getting the Dataset

This guide shows you how to download, extract, and structure the Human Activity Recognition (HAR) dataset so that your pipeline can run without errors.

We use the public [UCI HAR Dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones) — originally collected from smartphone accelerometer and gyroscope sensors.

---

## 📦 Download Instructions

1. **Visit the dataset page**:
   [UCI HAR Dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)

2. **Download ZIP**:
   - File name: `UCI HAR Dataset.zip`

3. **Extract it to the `external_data/` folder** of the project root:

```bash
external_data/UCI HAR Dataset/
├── activity_labels.txt
├── features.txt
├── train/
├── test/
└── ...
```

> ✅ Tip: Keep the folder name unchanged (`UCI HAR Dataset`) — the pipeline relies on this path.

---

## 🔄 Importing the Dataset

Once extracted, run the import script to convert the raw text files into a single structured `.parquet` file:

```bash
python scripts/import_har_data.py
```

This will:
- Load training and test sets
- Merge subject/activity/feature columns
- Apply activity label names
- Save the final result to:

```
data/raw/har_merged.parquet
```

---

## 📁 Folder Structure After Import

```
project-root/
├── external_data/
│   └── UCI HAR Dataset/
├── data/
│   └── raw/
│       └── har_merged.parquet
```

This file is now ready for:
- Training
- Prediction
- Evaluation

---

## 🧪 Verifying the Import

To check that the dataset was imported correctly:

```python
import pandas as pd
pd.read_parquet("data/raw/har_merged.parquet").sample(5)
```

You should see a few rows with columns like:
- `subject`
- `activity`
- `activity_name`
- and 561 sensor feature columns (e.g., `tBodyAcc-mean()-X`)

---

## 🧭 Next Step

Ready to train your model? Head over to:
[🧠 Training the Model](./Training-the-Model)