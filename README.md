# NEU-DET Steel Surface Defect Classification

**ConvNeXt-Small with 5-Fold CV + TTA**

Steel surface defect classification on the NEU-DET (Northeastern University Surface Defect) dataset. Uses ConvNeXt-Small pretrained backbone with 5-fold cross-validation, CutMix/MixUp augmentation, and 10-view Test-Time Augmentation for robust classification of 6 defect types.

---

## Architecture

- **Backbone:** ConvNeXt-Small (pretrained on ImageNet)
- **Head:** Fine-tuned classification head
- **Validation:** 5-Fold Stratified Cross-Validation

## Features

| Component | Details |
|-----------|---------|
| Augmentation | CutMix (alpha=1.0), MixUp (alpha=0.4) |
| Transforms | RandomResizedCrop, ColorJitter |
| Test-Time Augmentation | 10-view TTA |
| LR Schedule | Cosine Annealing |

## Dataset

**NEU-DET** — Northeastern University Surface Defect Dataset

6 defect classes:
- `crazing`
- `inclusion`
- `patches`
- `pitted_surface`
- `rolled-in_scale`
- `scratches`

## Results

> **Note:** Model is currently running on Kaggle. Results will be updated upon completion.

## Kaggle Notebook

[neu-det-convnext-defect-classification](https://www.kaggle.com/code/akobirmusaev/neu-det-convnext-defect-classification)
