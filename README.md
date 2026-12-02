# VisualSort AI — Model Training

A six-class waste image classifier built with PyTorch and MobileNetV2 transfer learning.

[Full-stack inference application](https://github.com/ulugbek-lab/VisualSortAi-Application) · [Training notebook](VisualSortAi.ipynb) · [Developer portfolio](https://chris-portfolio-iota.vercel.app)

## Dataset

Saved notebook outputs report 4,000 discovered images, split randomly into 3,200 training and 800 validation images (80/20).

| Class ID | Class | Images |
| --- | --- | ---: |
| 0 | Paper/cardboard | 1,000 |
| 1 | Glass | 500 |
| 2 | Metal | 500 |
| 3 | Plastic | 500 |
| 4 | Organic | 500 |
| 5 | Textile | 1,000 |

The notebook merges paper into paper-cardboard and clothes/shoes into textile. Counts are discovered image files, not a verified count of unique or decodable images.

## Model and training

| Parameter | Configuration |
| --- | --- |
| Architecture | MobileNetV2, ImageNet1K V1 pretrained weights |
| Classifier | 1,280 features → 6 logits |
| Input | RGB, 224 × 224, ImageNet normalization |
| Optimizer | Adam, learning rate 0.001 |
| Loss | CrossEntropyLoss |
| Batch size | 32 |
| Epochs | 10 configured |
| Fine-tuning | All model parameters |
| Checkpoint selection | Best validation accuracy |
| Export | PyTorch state dictionary |

```mermaid
flowchart LR
  A[Waste images] --> B[Class mapping and 80/20 split]
  B --> C[Resize and normalize]
  C --> D[Pretrained MobileNetV2]
  D --> E[Six-class classifier]
  E --> F[Validation and best checkpoint]
  F --> G[FastAPI inference application]
```

## Run the notebook

Open [VisualSortAi.ipynb](VisualSortAi.ipynb) in Google Colab. The notebook uses Google Drive for the dataset and Colab file uploads for inference. Core dependencies are PyTorch, TorchVision, Pillow, NumPy and Matplotlib; the original exact training environment was not recorded.

Mount your own Drive and change DATASET_PATH to an authorized local copy of the dataset. The expected layout is:

```text
waste_dataset/
  glass/
    default/
    real_world/
  plastic/
    default/
    real_world/
  clothes/
  shoes/
  organic/
  paper-cardboard/
  paper/
  metal/
```

Each source category uses the same default/real_world subfolder convention. The dataset is not provided by this repository; its original source and redistribution license have not been established here.

Run the data preparation, model setup and training cells in order. Training may download the ImageNet initialization weights. The best validation checkpoint is saved to /content/visualsort_ai.pth. To use it in the companion application, place the trusted state dictionary beside app.py, preserving the exact six-class order above.

## Evaluation evidence and limitations

The saved notebook outputs establish dataset counts, split sizes, batch shape and one inference example (organic, 99.03% confidence). This confidence is not model accuracy. The training loop is present but its epoch outputs are absent, so completed epoch count, best validation accuracy, per-class metrics and independent test performance cannot be verified from this notebook.

The original random split has no fixed seed or stratification; no independent test split or augmentation is recorded. Corrupted-image handling substitutes the next sample recursively, which can bias evaluation. These are limitations to address in future training experiments, not changes to the historical results.

The companion application's preprocessing and class ordering match this notebook. Exact checkpoint provenance has not been independently verified.

## Scope

This is an image classification project, not multi-object detection or a certified recycling decision system. The companion application provides image upload/camera capture, predictions and browser-local history and analytics.
