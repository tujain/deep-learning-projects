# PyTorch Regression Template

Housing price prediction using a PyTorch sequential neural network with batch processing and model checkpointing.

## Architecture

```
Linear(8 -> 24) -> ReLU -> Linear(24 -> 12) -> ReLU -> Linear(12 -> 6) -> ReLU -> Linear(6 -> 1)
```

## Details

| Parameter | Value |
|-----------|-------|
| Dataset | California Housing |
| Optimizer | Adam (lr=0.0001) |
| Loss | MSELoss |
| Epochs | 100 |
| Batch Size | 10 |

## How to Run

```bash
pip install torch numpy pandas matplotlib
python PyTorch-regression-template.py
```
