# Character generation with LSTM and GRU

Predict the next character from 100-character windows of dramatic dialogue. The last tenth of the corpus is reserved for validation. Experiments vary the context length and sampling temperature.

## Results from the original run

The LSTM achieved **4.913 validation perplexity** at epoch 10. The GRU reached **5.060** at epoch 22. Lower perplexity indicates better next-character predictions, though it does not measure narrative coherence.

![Training and validation curves for both recurrent networks](result.png)

## Run the experiment

Place your own `First Citizen.docx` beside the notebook or supply a UTF-8 `corpus.txt` with at least 10,000 characters. The original document is unavailable. A replacement corpus will change the scores and generated dialogue.

From this folder, use a fresh Python 3.11 environment and run the cells in [experiment.ipynb](experiment.ipynb) in order.

```bash
python -m pip install jupyterlab -r requirements.txt
python -m jupyterlab experiment.ipynb
```

[All experiments](../README.md)
