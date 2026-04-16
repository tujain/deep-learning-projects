# Deep Learning Projects

A collection of deep learning projects covering neural network fundamentals, computer vision, NLP, LLM fine-tuning, time series forecasting, and MLOps.

## Projects

### Foundations
| Project | Description | Stack |
|---------|-------------|-------|
| [01 - MLP Regression & Classification](01-mlp-regression-classification/) | Multi-Layer Perceptron for tabular regression and classification | scikit-learn |
| [02 - PyTorch Regression](02-pytorch-regression/) | Housing price prediction with custom PyTorch network | PyTorch |

### Computer Vision
| Project | Description | Stack |
|---------|-------------|-------|
| [04 - Fashion MNIST (TensorFlow)](04-fashion-mnist-tensorflow/) | Image classification with BatchNormalization | TensorFlow/Keras |
| [05 - Fashion MNIST (PyTorch)](05-fashion-mnist-pytorch/) | Image classification achieving 87.63% accuracy | PyTorch |
| [06 - Transfer Learning](06-transfer-learning-resnet-alexnet/) | ResNet50 and AlexNet fine-tuned on Fashion MNIST | TensorFlow |
| [07 - Face Detection](07-face-detection-mtcnn-facenet/) | Face detection and recognition with MTCNN + FaceNet | PyTorch, facenet-pytorch |

### NLP & Large Language Models
| Project | Description | Stack |
|---------|-------------|-------|
| [08 - Mistral-7B Generation](08-mistral-7b-text-generation/) | Text generation with beam search and nucleus sampling | HuggingFace Transformers |
| [09 - QLoRA Fine-tuning](09-qlora-finetuning/) | Memory-efficient fine-tuning of OPT-6.7B (0.126% trainable params) | PEFT, bitsandbytes |
| [13 - MLflow Text Classification](13-mlflow-text-classification/) | IMDb sentiment classification with experiment tracking | BERT-tiny, MLflow |
| [14 - LLM Evaluation](14-llm-evaluation-mlflow/) | LLM evaluation framework with built-in and GenAI-judged metrics | MLflow, HuggingFace |

### Time Series & Forecasting
| Project | Description | Stack |
|---------|-------------|-------|
| [10 - Stock Prediction (Prophet)](10-stock-prediction-prophet/) | Multi-ticker forecasting with seasonality decomposition | Facebook Prophet |
| [11 - Stock Prediction (LSTM)](11-stock-prediction-lstm/) | Multi-day price prediction with stacked LSTMs | TensorFlow/Keras |

## Setup

Each project has its own README with specific setup instructions. General requirements:

```bash
pip install torch torchvision tensorflow transformers numpy pandas matplotlib
```

For LLM projects (08, 09, 14), a GPU with 8-16GB+ VRAM is recommended.
