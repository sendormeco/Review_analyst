# Sentiment Analysis on IMDb Reviews

Binary sentiment classification of movie reviews using TF-IDF and Logistic Regression.

## Dataset
IMDb Movie Reviews (50,000 samples, balanced positive/negative).

## Approach
- Text preprocessing with TF-IDF (unigrams + bigrams)
- Logistic Regression classifier
- Train/test split (80/20)
- Pipeline to prevent data leakage

## Results
- Accuracy: 0.91
- F1-score: 0.91