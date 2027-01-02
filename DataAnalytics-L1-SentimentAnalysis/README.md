# Sentiment Analysis

**Oasis Infobyte · Data Analytics Internship · Task 4 (Level 1)**

Multiclass sentiment classification of financial news sentences (`positive` / `neutral` / `negative`) using NLP and machine learning on the Financial PhraseBank dataset.

## Dataset
- **Source:** Financial PhraseBank (Malo et al., 2014), Hugging Face `takala/financial_phrasebank`
- **Configuration used:** `sentences_50agree` (4,846 sentences; 4,836 after cleaning)
- **License:** CC BY-NC-SA 3.0 (non-commercial use; attribution required)

## Project Structure
```text
DataAnalytics-L1-SentimentAnalysis/
├── data/
│   ├── raw/                  # downloaded from Hugging Face (not committed)
│   └── processed/            # cleaned + preprocessed CSV (not committed)
├── notebooks/
│   └── DataAnalytics-L1-SentimentAnalysis.ipynb
├── outputs/
│   ├── figures/
│   └── model_results/
├── README.md
└── requirements.txt
```

> `data/` is excluded from version control: the notebook regenerates it from Hugging Face, and the dataset license does not allow redistribution.

## Method
1. Data understanding and quality checks (nulls, duplicates, conflicting labels).
2. Cleaning: removed 6 exact duplicates and 4 rows with conflicting labels → 4,836 rows.
3. Preprocessing: lowercase, contraction expansion, punctuation/digit removal, tokenisation, stopword removal (negations preserved), lemmatisation.
4. Feature extraction: TF-IDF (`ngram_range=(1, 2)`, `min_df=2`, `sublinear_tf=True`) fitted inside a scikit-learn `Pipeline` on training data only.
5. Stratified 80/20 train/test split (`random_state=42`).
6. Models: `DummyClassifier (most_frequent)`, `MultinomialNB`, `LogisticRegression (class_weight="balanced")`.

## Results
| Model | Accuracy | Precision (macro) | Recall (macro) | Macro F1 | Negative F1 |
|---|---:|---:|---:|---:|---:|
| Dummy (`most_frequent`) | 0.5940 | 0.1980 | 0.3333 | 0.2484 | 0.00 |
| Multinomial Naive Bayes | 0.7045 | 0.7737 | 0.5180 | 0.5484 | 0.36 |
| **Logistic Regression (balanced)** | **0.7521** | 0.7027 | **0.7167** | **0.7088** | **0.66** |

Best model: **Logistic Regression (balanced)** — macro F1 **0.7088**, negative-class recall **0.70** (F1 **0.66**).

## Key Insights
- The dataset is imbalanced (`neutral` 59.4%, `positive` 28.1%, `negative` 12.5%; 4.8x neutral/negative ratio), so macro F1 and per-class recall are reported alongside accuracy.
- Most errors occur on the `neutral ↔ positive` boundary (153 test-set cases).
- Stripping numeric values affects sentences whose polarity depends on magnitudes or comparisons with expectations.

## Limitations & Future Work
- **Geographic bias:** Financial PhraseBank focuses on Finnish listed companies (`finnish`, `finland`, `oyj`).
- **Next steps:** test domain-specific embeddings (e.g., FinBERT), retain numeric magnitudes as features, and run a robustness check on `sentences_allagree`.

## Reproducibility
Open the notebook in Google Colab, mount Google Drive, and run all cells. A `HF_TOKEN` environment variable is optional (avoids Hugging Face rate limits).

## Author
Ignacio David Stocco · Data Analytics Track · Oasis Infobyte
