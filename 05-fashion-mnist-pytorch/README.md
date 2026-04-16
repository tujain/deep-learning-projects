# Fashion MNIST Classification (PyTorch)

PyTorch neural network for Fashion MNIST classification achieving 87.63% test accuracy.

## Architecture

```
Linear(784 -> 128) -> GeLU -> MaxPool1d -> Linear(128 -> 64) -> GeLU -> MaxPool1d -> Linear(64 -> 10) -> LogSoftmax
```

## Results

| Metric | Value |
|--------|-------|
| Test Accuracy | 87.63% |
| Final Training Loss | 0.198 |
| Epochs | 15 |
| Optimizer | Adam (lr=0.001) |

## How to Run

```bash
pip install torch torchvision numpy matplotlib
jupyter notebook "Fashion_MNIST_with_PyTorch_extended_v3.ipynb"
```
