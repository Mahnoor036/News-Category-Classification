# News Category Classification and Word Cloud Visualization

This project is a **text classification and visualization tool** that:

- Loads text data from a ZIP archive containing a CSV file.
- Automatically detects the text and label columns (or creates dummy labels if not found).
- Preprocesses text (lowercasing, punctuation removal, stopword removal, lemmatization).
- Trains a **Logistic Regression** classifier using **TF-IDF** features.
- Evaluates model performance with accuracy, classification report, and confusion matrix.
- Generates **word clouds** for each category or the full dataset.

---

## ✨ Features

- **Automatic column detection**: Identifies likely text and label columns.
- **Preprocessing pipeline**:
  - Lowercasing
  - Removing non-alphabetic characters
  - Removing stopwords
  - Lemmatization
- **Model training & evaluation** with scikit-learn.
- **Visualization**:
  - Confusion matrix heatmap
  - Word clouds per category or for the full dataset

---

## ⚙ Requirements

### 📌 Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud
```

### 📌 Download NLTK resources (first-time setup):
```python
import nltk
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('omw-1.4')
```

---

## 🚀 Usage

### 1️⃣ Place your data
- Prepare a ZIP file containing at least one `.csv` file.
- The CSV must contain at least one column with text data.
- Optionally, include a label column (numeric or categorical).

### 📌 Set the ZIP file path in the script:
```python
zip_path = '/content/test.csv.zip'
```

### 2️⃣ Run the script:
```bash
python main.py
```

---

## 📊 Outputs

- Prints dataset info and detected columns.
- Shows model accuracy and classification metrics.
- Displays a confusion matrix heatmap.
- Generates word clouds for each category.

---

## 📝 Example

**Sample output after running the script:**
```
Processing file: /content/test.csv.zip
Using 'text_column' as text column
Using 'label_column' as label column
Model Performance:
Accuracy: 0.8945
...
```

**Visualizations generated:**
- Confusion matrix
- Word clouds per category

---

## 💡 Notes

- If your dataset has **only one category**, the script will skip classification and display a single word cloud for all text.
- If no label column is found, the script assigns a dummy label `"unknown"`.
- Works with both categorical and numeric labels.

---

## 📄 License
This project is licensed under the MIT License.
