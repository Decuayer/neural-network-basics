# Neural Network Basics

> **Archived learning project.** This repository is kept as a record and is not developed further.

A two-layer neural network written with NumPy only, including the backward pass, and trained on MNIST and CIFAR-10. PyTorch's `torchvision` is used only to download CIFAR-10.

## Contents

| File | Purpose |
| --- | --- |
| `neural_network.py` | Linear, ReLU and softmax layers, cross-entropy loss and the network class |
| `neural_network.ipynb` | The same classes, trained on MNIST for 20 epochs |
| `neural_network_cifar10.ipynb` | Imports `neural_network.py` and trains on grayscale CIFAR-10 for 500 epochs |

The network is `input → linear → ReLU → linear → ReLU → softmax`, with He initialization and mini-batch gradient descent (batch size 64, learning rate 0.1).

## Results

| Data set | Hidden units | Test accuracy |
| --- | --- | --- |
| MNIST | 10 | 94.06% |
| CIFAR-10, grayscale | 256 | 35.68% |

These are the outputs saved in the notebooks. The MNIST notebook sets no random seed, so results differ between runs: a new run on 28 December 2026 reached 86.04%. The CIFAR-10 training was not repeated in full.

## Getting started

```bash
git clone https://github.com/Decuayer/neural-network-basics.git
cd neural-network-basics
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

- **CIFAR-10** is downloaded by the notebook into `data/`.
- **MNIST** is not downloaded. Get the files from [Kaggle](https://www.kaggle.com/datasets/hojjatk/mnist-dataset) and unpack them into `dataset/`, so that for example `dataset/train-images-idx3-ubyte/train-images-idx3-ubyte` exists.

## Known limitations

- A ReLU is applied to the output layer before the softmax. Output units can stop learning, which is a likely reason for the spread between runs.
- The CIFAR-10 network overfits: in the last ten epochs the training accuracy varies between 72% and 93%, but the test accuracy is 35.68%.
- The softmax does not guard against overflow for large inputs.
- There are no automated tests.

## Sources and license

The author's own work is under the [MIT License](LICENSE). It does not cover:

- **MNIST reader:** the `MnistDataloader` class and the image preview come from the Kaggle notebook [Read MNIST Dataset](https://www.kaggle.com/code/hojjatk/read-mnist-dataset) by Hojjat Khodabakhsh.
- **MNIST:** Y. LeCun, C. Cortes and C. J. C. Burges, *The MNIST database of handwritten digits*.
- **CIFAR-10:** A. Krizhevsky, [*Learning Multiple Layers of Features from Tiny Images*](https://www.cs.toronto.edu/~kriz/cifar.html), 2009.

The data sets are not included in this repository.
