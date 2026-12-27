# MMCP

Multimodal Continual Learning for Remote Sensing Image Panoptic Interpretation

## Requirements
The model is build upon MMDetection please install and build MMDetection first.
- Python >= 3.8
- PyTorch >= 1.10
- torchvision
- mmdet
- mmcv / mmcv-full
- numpy
- opencv-python
- tqdm


## Data
Download the required datasets from their official sources. Organize the datasets as follows:
```
data/
├── dataset_name/
│   ├── train/
│   ├── val/
│   └── test/
```
The model supports FineGrip, SegMunich and ISPRS dataset.

## Inference

> bash tools/test.sh configs/config.py work_dirs/checkpoint.pth --show-dir output

## License
This project is released under the MIT License.
