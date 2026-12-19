# Sentiment classification with attention

Compare a logistic regression baseline with a bidirectional LSTM, an attention-based GRU and a text CNN on [Sentiment140](https://www.kaggle.com/datasets/kazanova/sentiment140). The notebook explores Word2Vec and Twitter GloVe embeddings, then combines model probabilities.

## Results from the original run

On the 15,000-row validation split, soft voting reached **79.34% accuracy** and **0.7956 F1**, compared with **0.7901 F1** for the GRU. These validation results informed model selection. A separate test evaluation is needed to estimate generalization.

![GRU attention weights for a mixed review](result.png)

## Run the experiment

KaggleHub downloads the CSV and Gensim downloads `glove-twitter-100`. Allow extra memory for the vectors. The final Gradio demo is optional and disabled by default.

From this folder, use a fresh Python 3.11 environment and run the cells in [experiment.ipynb](experiment.ipynb) in order.

```bash
python -m pip install jupyterlab -r requirements.txt
python -m jupyterlab experiment.ipynb
```

[All experiments](../README.md)
