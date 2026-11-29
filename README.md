# Movie Review Sentiment (AIC354, Assignment 4)

Binary sentiment classification (positive / negative) of English movie reviews.

- **Dataset:** IMDB Large Movie Review Dataset, Hugging Face `stanfordnlp/imdb` (25,000 train + 25,000 test reviews)
- **Pre-trained transformer:** `distilbert-base-uncased-finetuned-sst-2-english`
- **Classical baselines:** TF-IDF features + Logistic Regression, Linear SVM, Naive Bayes, Decision Tree, Random Forest
- **Evaluation:** train-test split (the official 25k/25k split)
- **Live demo:**(https://movie-review-sentiment-analysis-6dug-8chvvbf4r-mateenwaqar.vercel.app/)  (replace after deploying)

## Structure
```
index.html                      web app (runs the transformer in the browser with transformers.js)
vercel.json                     Vercel config
notebook/Sentiment_IMDB.ipynb   dataset download, training, evaluation, comparison
requirements.txt                Python packages for the notebook
```

## Results
Run the notebook on Google Colab (GPU runtime) and paste the comparison table here.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| (fill from notebook) | | | | |

## Deploy
1. Push this folder to a GitHub repository.
2. On vercel.com choose **Add New, Project**, import the repository, keep Framework Preset as **Other**, and click **Deploy**.
3. Copy the live link into the first cell of the notebook and into this README.
