# SMS spam classification

[Evaluation notebook](scam_detector.ipynb) · [Original notebook with plots and export code](https://github.com/kalyan-ds/AI-Scam-Message-Detector/blob/5ac45c8112a7f50570b8f321365960410ec3e639/scam_detector.ipynb)

How many spam messages does class weighting catch, and how many legitimate messages does it flag? This project compares two logistic regression models on SMS Spam Collection labels. Spam classification alone cannot establish fraud.

## Held-out results

After normalizing case and whitespace and removing duplicate messages, 5,157 examples remained. A stratified split (seed 42) assigned 4,125 to training and 1,032 to testing. Each pipeline learns its TF-IDF vocabulary and inverse document frequencies exclusively from training messages.

| Class weights | Spam caught / 128 | False alarms / 904 | Spam F1 | Accuracy |
| --- | ---: | ---: | ---: | ---: |
| Uniform | 90 | 0 | 0.826 | 96.3% |
| Balanced | 120 | 8 | 0.938 | 98.4% |

Balancing caught 30 additional spam messages at the cost of eight false alarms. Both models used the default decision rule. These results describe one split. Similar message templates may still appear on both sides.

## Reproduce

From the repository root, run the commands below and execute the notebook in order.

```bash
python -m pip install notebook pandas scikit-learn==1.8.0
jupyter notebook scam_detector.ipynb
```

The notebook reads [spam.csv](spam.csv) using Latin-1 encoding. The confusion matrices use true labels as rows and predictions as columns, ordered ham then spam. Prior plots and serialized models belong to earlier experiments. This evaluation does not overwrite them.
