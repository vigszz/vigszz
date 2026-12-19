# CIFAR-10 image classification

How much does averaging three classifiers improve image recognition? A baseline CNN and Mini-VGG train on 45,000 images with 5,000 held out for validation. A pretrained ResNet-18 adds a third view of each image.

## Results from the original run

On 10,000 test images, ResNet-18 scored **90.87%**. Averaging probabilities reached **92.26%**, and test-time augmentation raised that to **92.93%**. The final step classified 67 more images correctly and requires additional inference passes.

![Confusion matrix for the validation-selected CNN](result.png)

## Run the experiment

Torchvision downloads CIFAR-10 and ImageNet weights. Checkpoints go to `CIFAR10_results/`.

From this folder, use a fresh Python 3.11 environment and run the cells in [experiment.ipynb](experiment.ipynb) in order.

```bash
python -m pip install jupyterlab -r requirements.txt
python -m jupyterlab experiment.ipynb
```

[All experiments](../README.md)
