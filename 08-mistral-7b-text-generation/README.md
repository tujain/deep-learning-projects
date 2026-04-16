# Mistral-7B Text Generation

Exploring text generation capabilities of the Mistral-7B model (7 billion parameters) via HuggingFace Transformers. Experimented with different decoding strategies including beam search, top-k, and nucleus sampling.

## Configuration

| Parameter | Value |
|-----------|-------|
| Model | mistralai/Mistral-7B-v0.1 |
| Max New Tokens | 100 |
| Num Beams | 2 |
| Top-k | 2 |
| Top-p | 0.8 |
| Sampling | Enabled |

## How to Run

Requires GPU with 16GB+ VRAM.

```bash
pip install transformers torch accelerate
jupyter notebook mistral_7b_text_generation.ipynb
```
