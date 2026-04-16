# Fashion MNIST Classification (TensorFlow)

TensorFlow/Keras implementation for Fashion MNIST image classification with BatchNormalization.

## Architecture

```
Flatten(28x28) -> BatchNorm -> Dense(300) -> BatchNorm -> Dense(100) -> BatchNorm -> Dense(10)
```

## Details

| Parameter | Value |
|-----------|-------|
| Dataset | Fashion MNIST (60K train, 10K test) |
| Classes | 10 (T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, Ankle boot) |
| Optimizer | SGD |
| Framework | TensorFlow / Keras |

## How to Run

```bash
pip install tensorflow numpy matplotlib
jupyter notebook TF_classification_with_fashion_mnist_modified.ipynb
```
