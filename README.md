<div align="center">

# MERID-GS

### Light 'em Up: Enabling Few-Shot Low-Light 3D Gaussian Splatting<br>with Multi-Scale Explicit Retinex Illumination Decoupling

YuHao Yin · Zongji Wang · Yuanben Zhang · Biqing Li · Jiesong Bai · Junyi Liu

[![arXiv](https://img.shields.io/badge/arXiv-2604.24053-B31B1B.svg)](https://arxiv.org/abs/2604.24053)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF-red.svg)](https://arxiv.org/pdf/2604.24053)
[![LLD Dataset](https://img.shields.io/badge/LLD-Dataset_Download-2EA44F.svg)](https://pan.baidu.com/s/1zBYgVNacGywsLdhSpfo3nw?pwd=95tn)

</div>

> **Version notice:** The paper linked here is an earlier version of this work. For the latest version, please refer to **FOVEA (Pattern Recognition resubmission)**.

## Introduction

Official repository for [MERID-GS](https://arxiv.org/abs/2604.24053), a framework for few-shot low-light 360° novel view synthesis with 3D Gaussian Splatting.

Training code and pretrained models are not yet published in this repository.

## LLD Dataset

LLD is a real-captured **360° low-light multi-view dataset** with paired **low-light, normal-light, and overexposed images**, together with camera parameters and COLMAP sparse reconstructions.

- **6 scenes:** `bear`, `bench`, `bike`, `chair`, `rock`, and `shrub`, with 136–213 viewpoints per scene.
- **Scene roles:** `bench` is used for base training; the other five scenes are used for evaluation in the paper.
- **Image resolution:** the downloadable images are **504 × 378**, downsampled from 4032 × 3024 captures.

### Download

| Dataset | Download | Extraction code / 提取码 |
| :--- | :--- | :---: |
| **LLD.zip** | **[Baidu Netdisk / 百度网盘](https://pan.baidu.com/s/1zBYgVNacGywsLdhSpfo3nw?pwd=95tn)** | **`95tn`** |

### Data Structure

Each scene follows the structure below:

```text
LLD/<scene>/
├── images/                   # Full image collection
│   ├── low/
│   ├── high/                 # Normal-light references
│   └── overexposed/
├── base_train/               # Prepared paired enhancement data
│   ├── train/{input,gt}/
│   └── test/{input,gt}/
├── low/                      # Prepared scene-level subsets
├── high/
├── overexposed/
├── transforms_train.json
├── transforms_test.json
├── transforms_val.json
├── colmap_sparse/0/
├── colmap_text/
└── evaluation/
```

Match exposure pairs by filename. Paths in `transforms_*.json` are relative to the scene directory. For the packaged split, follow the JSON manifests; `transforms_val.json` is a subset of the test views.

## Citation

If you use MERID-GS or LLD in your research, please cite:

```bibtex
@misc{yin2026lightemup,
  title         = {Light 'em Up: Enabling Few-Shot Low-Light 3D Gaussian Splatting with Multi-Scale Explicit Retinex Illumination Decoupling},
  author        = {YuHao Yin and Zongji Wang and Yuanben Zhang and Biqing Li and Jiesong Bai and Junyi Liu},
  year          = {2026},
  eprint        = {2604.24053},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  doi           = {10.48550/arXiv.2604.24053},
  url           = {https://arxiv.org/abs/2604.24053}
}
```

## License


The repository is distributed under the [MIT License](https://github.com/YhuoyuH/MERID-GS/blob/main/LICENSE).
