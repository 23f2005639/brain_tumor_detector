---
license: MIT
language: en
library_name: pytorch
tags:
- unet
- segmentation
- medical-imaging
- brain-tumor
- pytorch
- segmentation-models-pytorch
---

# Brain Tumor Segmentation Model (U-Net)

This is a U-Net model trained to perform semantic segmentation on brain MRI scans to identify tumor regions.

This model was trained as part of a deep learning project, demonstrating the use of transfer learning (ResNet34 backbone) and modern libraries like PyTorch and `segmentation-models-pytorch`.



## Model Architecture

* **Model:** U-Net
* **Backbone:** ResNet34 (pre-trained on ImageNet)
* **Framework:** PyTorch
* **Library:** `segmentation-models-pytorch`
* **Loss Function:** Dice Loss

## Tranning data

This model was trained on the LGG MRI Segmentation Dataset on Kaggle (https://www.kaggle.com/code/dinaghettas/brain-tumor-segmentation).


