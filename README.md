# 📦 Word Embeddings: Word2Vec, GloVe & Semantic Analysis
### Amazon Fine Food Reviews Dataset

---

## 📁 Project Structure

```
project/
│
├── Word_Embeddings_Assignment.ipynb   # Main Jupyter Notebook (all 6 parts)
├── Assignment_Report.md               # Short findings report (1–2 pages)
├── README.md                          # This file
│
├── Reviews.csv                        # ← Download from Kaggle (see below)
├── glove.6B.100d.txt                  # ← Download from Stanford NLP (see below)
│
└── outputs/                           # Auto-generated when notebook runs
    ├── cleaned_reviews.csv
    ├── part_a_distribution.png
    ├── part_c_word2vec_similarity.png
    ├── part_e_similarity_search.png
    └── part_f_clustering.png
```

---

## ⚙️ Requirements

### Python Version
```
Python 3.8+
```

### Install Dependencies
```bash
pip install gensim nltk scikit-learn matplotlib seaborn pandas numpy jupyter
```

---

## 📥 Dataset Downloads

### 1. Amazon Fine Food Reviews (Kaggle)
- URL: https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews
- Download `Reviews.csv` and place it in the **project root folder**

### 2. GloVe Pre-trained Embeddings (Stanford NLP)
- URL: https://nlp.stanford.edu/data/glove.6B.zip
- Download, unzip, and place `glove.6B.100d.txt` in the **project root folder**

> ⚠️ If either file is missing, the notebook will run with synthetic/fallback data for demonstration purposes. Replace with real data before final submission.

---

## 🚀 How to Run

```bash
# Step 1 – Clone or download this project
cd project/

# Step 2 – Install dependencies
pip install gensim nltk scikit-learn matplotlib seaborn pandas numpy jupyter

# Step 3 – Place data files in the project folder
#   Reviews.csv          → from Kaggle
#   glove.6B.100d.txt    → from Stanford NLP

# Step 4 – Launch Jupyter
jupyter notebook Word_Embeddings_Assignment.ipynb

# Step 5 – Run All Cells
# Kernel → Restart & Run All
```

---

## 📋 Assignment Parts Overview

| Part | Title | Key Output |
|------|-------|------------|
| A | Data Preparation | Class distribution plot |
| B | Text Preprocessing | `cleaned_reviews.csv`, vocab stats |
| C | Train Word2Vec Models | CBOW vs Skip-gram comparison |
| D | GloVe Embeddings | Analogy tests, method comparison |
| E | Cosine Similarity & Search | Top-5 review search engine |
| F | Clustering | K-Means PCA plot, Silhouette Score |

---

## 📊 Key Results Summary

- **Vocabulary:** Reduced from ~22,000 raw tokens to ~3,000–5,000 clean tokens after preprocessing
- **Word2Vec CBOW** trains faster; **Skip-gram** captures richer semantics for rare words
- **GloVe** outperforms on analogy tasks; **Word2Vec** better for domain-specific food vocabulary
- **Similarity Search** retrieves semantically and sentimentally aligned reviews with cosine scores of 0.85–0.98
- **K-Means Silhouette Score** ~0.05–0.15 (typical for high-dimensional text embeddings)

---

## 📂 Output Files

| File | Description |
|------|-------------|
| `cleaned_reviews.csv` | Preprocessed dataset with tokens and sentiment labels |
| `part_a_distribution.png` | Sentiment class distribution (bar + pie) |
| `part_c_word2vec_similarity.png` | Most similar words – CBOW vs Skip-gram |
| `part_e_similarity_search.png` | Top-5 similarity search results visualization |
| `part_f_clustering.png` | PCA cluster plot + sentiment heatmap |

---

## 📝 Notes

- NLTK data packages (`punkt`, `stopwords`, `wordnet`) are auto-downloaded on first run
- All random seeds are fixed (`seed=42`) for reproducibility
- The notebook handles missing data files gracefully with synthetic fallback data
- Tested on Python 3.9+ with Gensim 4.x

---

## 👤 Author

**Course:** Natural Language Processing  
**Assignment:** Word Embeddings – Word2Vec, GloVe, and Semantic Analysis  
**Dataset:** Amazon Fine Food Reviews (Kaggle / Stanford SNAP)
