# Movie Review Sentiment (AIC354, Assignment 4)

Binary sentiment classification (positive / negative) of English movie reviews.

- **Live demo:** https://movie-review-sentiment-analysis-6dug-8chvvbf4r-mateenwaqar.vercel.app/
- **Dataset:** IMDB Large Movie Review Dataset, Hugging Face `stanfordnlp/imdb` (25,000 train + 25,000 test reviews)
- **Pre-trained transformer:** `distilbert-base-uncased-finetuned-sst-2-english`
- **Classical baselines:** TF-IDF + Logistic Regression, Linear SVM, Naive Bayes, Decision Tree, Random Forest
- **Evaluation:** official train-test split (25k / 25k)

## Results (IMDB test set, 25,000 reviews)

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.9006 | 0.8969 | 0.9052 | 0.9011 |
| Linear SVM | 0.8935 | 0.8943 | 0.8925 | 0.8934 |
| DistilBERT (pre-trained) | 0.8907 | 0.9146 | 0.8619 | 0.8875 |
| Naive Bayes | 0.8688 | 0.8776 | 0.8571 | 0.8672 |
| Random Forest | 0.8486 | 0.8559 | 0.8384 | 0.8470 |
| Decision Tree | 0.7072 | 0.7076 | 0.7063 | 0.7069 |

**Discussion**
- Logistic Regression with TF-IDF scored best overall (F1 0.9011), followed closely by Linear SVM. Linear models work well on high-dimensional sparse text features.
- The pre-trained DistilBERT reached 0.8907 accuracy without any training on IMDB. It has the highest precision (0.9146) but lower recall (0.8619), so it misses more positive reviews. A likely reason is that it was fine-tuned on short SST-2 sentences and truncates IMDB reviews at 512 tokens.
- Decision Tree was the weakest (F1 0.7069); Random Forest improved on it by averaging many trees.

## Structure
- `index.html`: web app, runs the transformer in the browser (transformers.js)
- `notebook/Sentiment_IMDB.ipynb`: dataset, training, evaluation, comparison
- `vercel.json`: Vercel config
