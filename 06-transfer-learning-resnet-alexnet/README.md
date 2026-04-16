# Transfer Learning: ResNet50 & AlexNet on Fashion MNIST

Transfer learning with pre-trained ResNet50 and AlexNet architectures fine-tuned on Fashion MNIST.

## Models

| Model | Approach | Test Accuracy |
|-------|----------|---------------|
| ResNet50 | Custom residual blocks (3-2-4-3) | 84.5% |
| AlexNet | Pre-trained feature extraction | See notebook |

## Details

- Data augmentation: rotation (10 deg), horizontal flip, zoom (0.1)
- Loss: SparseCategoricalCrossentropy
- Optimizer: Adam
- Training: 6 epochs

## How to Run

```bash
pip install tensorflow numpy matplotlib
jupyter notebook Transfer_Learning_Fashion_MNIST_by_ResNet_50_v2.ipynb
jupyter notebook Transfer_Learning_Fashion_MNIST_with_AlexNet_v2.ipynb
```
