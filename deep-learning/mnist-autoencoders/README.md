# MNIST reconstruction and denoising

Compare dense and convolutional encoders, recover noisy digits and explore the latent space of a variational autoencoder at three different KL weights.

## Results from the original run

The dense model used 32 latent values and reached **0.006399 test MSE**. The convolutional model used 16 and reached **0.006833**. With Gaussian noise at 0.3, denoising raised PSNR from 13.326 to 20.445 dB. Different code sizes complicate a direct architecture comparison.

![Denoising results across noise types and intensities](result.png)

## Run the experiment

Torchvision downloads MNIST. Run the reconstruction models first because later comparisons reuse their trained weights.

From this folder, use a fresh Python 3.11 environment and run the cells in [experiment.ipynb](experiment.ipynb) in order.

```bash
python -m pip install jupyterlab -r requirements.txt
python -m jupyterlab experiment.ipynb
```

[All experiments](../README.md)
