# SMS spam classification

[Open the notebook](scam_detector.ipynb) · [Example prediction](prediction_example.png) · [Confusion matrix](confusion_matrix.png) · [ROC curve](roc_curve.png)

This project compares logistic regression models for classifying SMS messages as **ham** or **spam**. A spam label does not establish whether a message is fraudulent.

## Experiment

The SMS Spam Collection contains 5,572 messages, including 747 spam messages. The notebook cleans the text, constructs TF-IDF features from individual words and word pairs, and compares standard and class-weighted logistic regression.

## Results and limitations

The last classification report in the notebook covers 1,115 messages, including 150 spam messages.

| Spam precision | Spam recall | Spam F1 |
| --- | --- | --- |
| 0.93 | 0.90 | 0.92 |

**Evaluation caveat** — The notebook fits TF-IDF before splitting the messages. This lets the test messages influence vocabulary and term weights. Treat the scores as exploratory. The saved plots precede the final class-weighted fit and should be interpreted separately.

For a cleaner comparison, split the raw messages first, fit a scikit-learn pipeline on the training messages only, then evaluate both models on the same untouched test set. Regenerate the plots for the selected model.

## Run locally

Place the SMS Spam Collection file named `spam.csv` beside the notebook. The first cell reads Latin-1 text from columns `v1` and `v2`.

```bash
python -m pip install notebook pandas numpy scikit-learn matplotlib joblib
jupyter notebook scam_detector.ipynb
```

Run the cells in order in a fresh working directory. The export cells write `spam_detector_model.pkl` and `tfidf_vectorizer.pkl` more than once. Keep each model paired with its fitted vectorizer.
