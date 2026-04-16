# MLflow Text Classification with Experiment Tracking

Sentiment classification on IMDb reviews using BERT-tiny with full MLflow experiment tracking, model registration, and checkpointing.

## Stack

| Component | Tool |
|-----------|------|
| Model | prajjwal1/bert-tiny |
| Framework | PyTorch Lightning Flash |
| Tracking | MLflow (auto-logging) |
| Dataset | IMDb movie reviews (positive/negative) |
| Strategy | Freeze base, train classifier head |

## Features

- Automatic MLflow experiment tracking and run comparison
- Model registration and versioning
- Checkpoint saving and inference pipeline

## How to Run

```bash
pip install lightning-flash[text] mlflow
jupyter notebook mlflow_text_classification.ipynb
```
