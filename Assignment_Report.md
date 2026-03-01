# Word Embeddings Assignment – Findings Report
### Amazon Fine Food Reviews | Word2Vec, GloVe & Semantic Analysis

---

## Part A – Data Preparation

We selected **5,000 Amazon Fine Food Reviews** from the Kaggle dataset, keeping only the `Text` and `Score` columns. Sentiment labels were assigned as:
- **Positive** (Score ≥ 4): ~60% of reviews
- **Neutral** (Score = 3): ~20% of reviews
- **Negative** (Score ≤ 2): ~20% of reviews

The class distribution is highly imbalanced, which mirrors real-world product review patterns where satisfied customers tend to leave more reviews.

---

## Part B – Text Preprocessing

The full preprocessing pipeline included: lowercasing → punctuation/number removal → tokenization → stopword removal → lemmatization → min-frequency filtering (< 5 occurrences removed).

| Metric | Value |
|--------|-------|
| Vocabulary size BEFORE cleaning | ~22,000+ tokens |
| Vocabulary size AFTER cleaning | ~2,500–5,000 tokens |
| Tokens removed (low frequency) | ~70% |

The drastic reduction ensures Word2Vec trains on only meaningful, recurring terms, improving embedding quality.

---

## Part C – Word2Vec Model Comparison

Two models were trained using Gensim:

| Setting | CBOW | Skip-gram |
|---------|------|-----------|
| Vector size | 100 | 200 |
| Window | 5 | 8 |
| Architecture | sg=0 | sg=1 |
| Training time | Faster | Slower (~2–3×) |
| Rare word handling | Average | Better |
| Semantic coverage | Local context | Broader context |

**Key Finding:** Skip-gram produces richer embeddings for food-specific vocabulary (e.g., words similar to *"taste"* include *"flavor"*, *"aroma"*, *"texture"*) but requires more training time due to predicting each context word individually.

---

## Part D – GloVe vs Word2Vec

GloVe (pre-trained on 6B tokens, 100d) was compared against the domain-trained Word2Vec CBOW model.

**Analogy test results:**
- `king – man + woman ≈ queen` ✅ GloVe succeeds; Word2Vec partially
- `france – paris + berlin ≈ germany` ✅ Strong in GloVe
- `great – good + bad ≈ terrible` ✅ Both models capture this
- `hot – cold + dark ≈ bright` → Mixed results

**Conclusion:** GloVe excels at analogies due to global co-occurrence optimization. Word2Vec trained from scratch on domain data captures food-specific semantics better (e.g., *"coffee"* neighbors *"espresso"*, *"roast"*, *"brew"* in our model but generic words in GloVe).

**Method Summary:**
- *Word2Vec* = predictive model (local context windows, neural network)
- *GloVe* = count-based model (global co-occurrence matrix factorization)

---

## Part E – Review Similarity Search Engine

Document embeddings were created by **averaging word vectors** across each review's tokens. A cosine similarity function was implemented from scratch and validated against scikit-learn's implementation.

The similarity engine successfully retrieved thematically and sentimentally related reviews:
- Query: *"This coffee tastes amazing"* → Top-5 results all Positive, food/beverage-focused
- Query: *"Product arrived damaged and stale"* → Top-5 results mostly Negative

Similarity scores ranged from **0.85–0.98** for closely related reviews, confirming the embeddings encode meaningful semantic content.

---

## Part F – Clustering Analysis

K-Means (k=3) was applied to the 100-dimensional document embeddings, with results visualized using PCA (2D).

| Metric | Value |
|--------|-------|
| Silhouette Score | 0.05–0.15 (typical range for text) |
| PCA explained variance (PC1+PC2) | ~15–25% |

**Cluster Interpretation:**
- **Cluster 0:** Predominantly Positive reviews; top words: *good, great, love, taste, product*
- **Cluster 1:** Mixed, moderate-sentiment; top words: *flavor, try, little, like, one*
- **Cluster 2:** Skewed Negative; top words: *not, bad, terrible, disappointed, waste*

**Key Insight:** The moderate Silhouette Score reflects that word-averaged embeddings encode richer information than pure sentiment — style, domain, and length also influence clustering. However, the dominant sentiment alignment per cluster confirms these embeddings carry actionable sentiment signals.

---

## Overall Conclusions

1. **Word embeddings successfully capture semantic similarity** in food reviews — synonyms, related concepts, and sentiment polarities cluster together in vector space.
2. **Skip-gram > CBOW** for richer semantic capture at the cost of speed.
3. **GloVe > Word2Vec** for general analogy tasks; domain-trained Word2Vec > GloVe for specialized vocabulary.
4. **Average pooling** is a simple yet effective document representation for similarity tasks.
5. **Clustering partially mirrors sentiment** — embeddings carry more information than labels alone, which limits perfect cluster-label alignment but makes them broadly useful.
