# MLP Regression & Classification

Exploring Multi-Layer Perceptron architectures for both regression and classification tasks. Built to understand how depth, width, and activation functions affect MLP performance on tabular data.

## Tasks

| Task | Dataset | Architecture | Result |
|------|---------|-------------|--------|
| Regression | California Housing | MLP (64-64-64), ReLU | R² evaluated |
| Classification | Iris | MLP (256-128-64-32), ReLU | 100% test accuracy |

## Key Takeaways

- Deeper networks don't always help on small tabular datasets — the regression model needed better feature scaling
- Classification converged fast on Iris due to linearly separable classes
- Confusion matrix visualization helped identify per-class performance

## Stack

Python, scikit-learn, NumPy, Matplotlib

## How to Run

```bash
pip install scikit-learn numpy matplotlib
jupyter notebook MLP_Template.ipynb
```
