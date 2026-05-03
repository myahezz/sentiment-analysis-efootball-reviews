# 🚀 Sentiment Analysis of eFootball 2025 Reviews (NLP Project)

## 📌 Project Overview

This project focuses on building an **end-to-end Natural Language Processing (NLP) pipeline** to analyze user sentiment from **15,000 Google Play Store reviews** of _eFootball 2025_.

The goal is to:

- Understand user feedback at scale
- Automatically classify sentiment (Positive, Neutral, Negative)
- Compare multiple ML & DL approaches for performance benchmarking

---

## 🎯 Key Highlights

- 🔍 Scraped **15K real-world user reviews**
- 🧹 Built full **text preprocessing pipeline (Indonesian language)**
- ⚖️ Handled class imbalance using **SMOTE**
- 🤖 Compared **3 models (SVM, Logistic Regression, LSTM)**
- 🧠 Achieved **97.1% accuracy with LSTM**
- 📊 Produced interpretable evaluation metrics

---

## 🧠 Problem Statement

User reviews are abundant but unstructured. Manually analyzing them is inefficient.

**Challenge:**
How to automatically classify sentiment from noisy, informal Indonesian text?

**Solution:**
Build a scalable NLP pipeline using traditional ML and deep learning approaches.

---

## 🏗️ End-to-End Pipeline

### 1. Data Collection

- Source: Google Play Store
- Method: `google-play-scraper`
- Volume: **15,000 reviews**

---

### 2. Data Preprocessing

Key steps:

- Lowercasing
- Remove URL, punctuation, numbers
- Stopword removal (Indonesian)
- Text normalization
- Whitespace cleaning

---

### 3. Automatic Labeling

- Tool: `TextBlob`
- Output classes:
  - Positive
  - Neutral
  - Negative

> ⚠️ Note: TextBlob is English-based → potential limitation for Indonesian context.

---

### 4. Feature Engineering

| Method       | Model Used          |
| ------------ | ------------------- |
| TF-IDF       | SVM                 |
| Word2Vec     | Logistic Regression |
| Tokenization | LSTM                |

---

### 5. Handling Imbalance

Applied:

- **SMOTE (Synthetic Minority Over-sampling Technique)**

---

## 🤖 Models & Performance

### 🔹 1. Support Vector Machine (SVM)

- Feature: TF-IDF
- Kernel: Linear

**Accuracy:** `95.7%`

---

### 🔹 2. Logistic Regression

- Feature: Word2Vec

| Version | Accuracy |
| ------- | -------- |
| Default | 79%      |
| Tuned   | 85%      |

---

### 🔹 3. LSTM (Deep Learning Model)

Architecture:

- Embedding Layer
- LSTM (128 units)
- Dropout (0.3)
- Dense Softmax

**Accuracy:** ⭐ **97.1% (Best Model)**

---

## 📊 Model Comparison

| Model               | Accuracy  | Notes                  |
| ------------------- | --------- | ---------------------- |
| SVM                 | 95.7%     | Strong baseline        |
| Logistic Regression | 85%       | Sensitive to embedding |
| LSTM                | **97.1%** | Best performance       |

---

## 📈 Business / Practical Impact

This system can be used to:

- Monitor user satisfaction automatically
- Detect negative feedback trends early
- Support product improvement decisions
- Build dashboards for sentiment analytics

---

## 🛠️ Tech Stack

**Programming:**

- Python 3.12

**Libraries:**

- Pandas, NumPy
- Scikit-learn
- TensorFlow / Keras
- Gensim (Word2Vec)
- NLTK & Sastrawi
- TextBlob
- Imbalanced-learn (SMOTE)

---

## 📁 Project Structure

```
📦 sentiment-analysis-efootball
 ┣ 📜 scraping_data.ipynb
 ┣ 📜 modeling_sentiment.ipynb
 ┣ 📜 ulasan_efootball2025_full.csv
 ┣ 📜 README.md
 ┗ 📜 requirements.txt (optional)
```

---

## ⚙️ Installation & Usage

### 1. Clone Repository

```bash
git clone https://github.com/your-username/sentiment-analysis-efootball.git
cd sentiment-analysis-efootball
```

### 2. Install Dependencies

```bash
pip install pandas numpy scikit-learn nltk sastrawi tensorflow gensim imbalanced-learn textblob google-play-scraper
```

### 3. Run Notebook

- `scraping_data.ipynb`
- `modeling_sentiment.ipynb`

---

## ⚠️ Limitations

- TextBlob is not optimized for Bahasa Indonesia
- No manual labeling (fully automated labeling)
- Context understanding still limited (sarcasm, slang)

---

## 🚀 Future Improvements

- 🔥 Use **IndoBERT / Transformer models**
- 🧠 Manual labeling for higher accuracy
- 📊 Build interactive dashboard (Streamlit)
- 🌐 Deploy as API (FastAPI / Flask)
- 📱 Real-time sentiment monitoring system

---

## 💡 What Makes This Project Strong

- Real-world dataset (not synthetic)
- Multiple model comparison
- End-to-end pipeline (scraping → modeling)
- Handles class imbalance properly
- Combines ML + Deep Learning

---

## 👨‍💻 Author

* **Nama**      : Wildan Septian
* **GitHub**    : [myahezz](https://github.com/myahezz)
* **LinkedIn**  : [wildanseptian](https://www.linkedin.com/in/wildanseptian)
* **Instagram** : [myahezzz](https://www.instagram.com/myahezzz/)

---

## ⭐ If You Find This Useful

Give this repo a star ⭐ and feel free to connect!
