# QLoRA Fine-tuning of OPT-6.7B

Memory-efficient fine-tuning of a 6.7B parameter language model using QLoRA (Quantized Low-Rank Adaptation). The goal was to understand how LoRA adapters enable fine-tuning massive models on consumer hardware by training only 0.126% of total parameters.

## Approach

| Parameter | Value |
|-----------|-------|
| Base Model | facebook/opt-6.7b |
| Quantization | 8-bit (~13GB -> ~7GB VRAM) |
| LoRA Rank (r) | 16 |
| LoRA Alpha | 32 |
| Target Modules | q_proj, v_proj |
| Dropout | 0.05 |
| Trainable Params | 8.4M (0.126% of 6.67B) |

## Training

- Dataset: English quotes (HuggingFace)
- Batch size: 4, gradient accumulation: 4
- Max steps: 150, learning rate: 2e-4
- Warmup: 75 steps

## How to Run

Requires GPU with 8GB+ VRAM (8-bit quantization).

```bash
pip install transformers peft bitsandbytes datasets trl
jupyter notebook qlora_finetuning_opt6b.ipynb
```
