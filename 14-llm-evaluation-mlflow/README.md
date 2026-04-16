# LLM Evaluation Framework with MLflow

Evaluation framework for HuggingFace LLMs using MLflow's evaluate() with built-in and custom GenAI-judged metrics.

## Setup

| Component | Value |
|-----------|-------|
| Model | facebook/opt-1.3b |
| Eval Dataset | tatsu-lab/alpaca (52K samples) |
| Framework | HuggingFace + MLflow |

## Metrics

### Built-in
| Metric | Result |
|--------|--------|
| Toxicity (RoBERTa) | 0.00021 (very low) |
| Flesch-Kincaid Grade | 7.6 |
| ARI Grade Level | 6.1 |

### Custom GenAI-Judged (GPT-4)
- Answer correctness (factual accuracy)
- Answer quality (fluency, clarity, conciseness) scored 1-5

## How to Run

```bash
pip install transformers mlflow evaluate torch
jupyter notebook huggingface_evaluation_V8_3.ipynb
```
