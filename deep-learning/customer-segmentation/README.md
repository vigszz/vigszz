# Customer segmentation with a self-organizing map

Map [credit card usage](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata) onto a 10 × 10 grid, then cluster the learned weights with K-means and examine purchase and cash advance patterns.

## Results from the original run

All **8,950 customers** mapped to the grid. A low purchase frequency and zero cash advance transactions flagged 384 customers for review. This rule has no observed churn labels. Sample quantization error rose from 0.2558 to 0.2948, so map quality warrants further tuning.

![Customer assignments on the clustered map](result.png)

## Run the experiment

KaggleHub downloads the dataset. The final cell writes a local PDF summary. Treat cluster names as interpretations specific to this run.

From this folder, use a fresh Python 3.11 environment and run the cells in [experiment.ipynb](experiment.ipynb) in order.

```bash
python -m pip install jupyterlab -r requirements.txt
python -m jupyterlab experiment.ipynb
```

[All experiments](../README.md)
