# Face Detection & Classification Pipeline

End-to-end face recognition pipeline using MTCNN for detection and FaceNet/InceptionResNet for feature extraction.

## Pipeline

```
Image -> MTCNN Face Detection -> Crop & Preprocess -> InceptionResnetV1 (VGGFace2) -> Embeddings -> Classification
```

## Components

| Component | Model | Purpose |
|-----------|-------|---------|
| Detection | MTCNN | Multi-task cascaded face detection |
| Embeddings | InceptionResnetV1 | 512-dim face feature vectors |
| Pre-training | VGGFace2 | Face recognition backbone |

## Notebooks

- `Face_Detection_and_Classification_Pipeline_v2.ipynb` — full pipeline
- `face_tracking_v2.ipynb` — real-time face tracking
- `infer_v2.ipynb` — inference on new images

## How to Run

```bash
pip install facenet-pytorch torchvision pillow matplotlib
jupyter notebook Face_Detection_and_Classification_Pipeline_v2.ipynb
```
