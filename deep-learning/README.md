# Deep learning experiments

Five coursework projects exploring computer vision, language modeling and customer segmentation. Each folder includes a notebook, dependencies and a figure from the original run.

| Project | Recorded result |
|---|---|
| [CIFAR-10 image classification](cifar10/) | 92.93% test accuracy |
| [Sentiment classification with attention](sentiment140/) | 0.7956 validation F1 |
| [Character generation with LSTM and GRU](character-generation/) | 4.913 validation perplexity |
| [Customer segmentation with a self-organizing map](customer-segmentation/) | 8,950 customers mapped |
| [MNIST reconstruction and denoising](mnist-autoencoders/) | 7.119 dB PSNR gain at Gaussian noise level 0.3 |

Scores and plots come from the original training runs. The cleaned notebooks have not been retrained. Dependencies are unpinned. Use separate environments and a GPU for the neural networks. Datasets and checkpoints are excluded.
