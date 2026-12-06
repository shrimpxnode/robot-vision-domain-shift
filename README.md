# Camera-Induced Domain Shift in Robotic Vision

**RGB-only vs. RGB + synthetic depth training with YOLOv8s**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![YOLOv8](https://img.shields.io/badge/YOLOv8s-6544D5) ![OpenCV](https://img.shields.io/badge/OpenCV-376D57?logo=opencv&logoColor=white) ![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

Research coursework at HSE University, Faculty of Computer Science (2026). This project investigates how camera-dependent image characteristics and different visual representations affect indoor object detection for robotic perception.

## Overview

A robot may observe the same scene through different sensors, lighting conditions and image-processing pipelines. These changes can shift the visual distribution seen by a detector. The practical experiment investigates whether supplementing RGB training images with monocular depth maps improves detection of **ladders, walls and corners**.

<p align="center"><img src="assets/camera_comparison.png" width="420" alt="Side-by-side indoor scene captured using different cameras"></p>
<p align="center"><em>Camera-dependent image appearance — example from the coursework report (Figure 4.2).</em></p>

## Key results

| Reported test metric | RGB only | RGB + depth images |
|---|---:|---:|
| **mAP50** | **0.736** | 0.635 |
| **mAP50-95** | **0.462** | 0.397 |
| Ladder AP50-95 | 0.597 | 0.513 |
| Wall AP50-95 | 0.517 | 0.506 |
| Corner AP50-95 | 0.271 | 0.173 |

![Reported results comparison](assets/metrics_comparison.png)

The RGB-only run achieved higher reported scores, with the largest per-class AP50-95 decrease observed for corners. A plausible explanation is that estimated depth maps introduce a visually distinct representation with fewer RGB texture cues. **This is a descriptive finding:** the two runs used different test sets, and a discrepancy in the historical split counts requires auditing. It is not proof that adding depth intrinsically degrades detection. See [experiment notes](docs/experiment_notes.md).

## Experimental design

```mermaid
flowchart TD
    A[RGB images and YOLO annotations] --> B[RGB split and stem map]
    D[Precomputed monocular depth maps] --> C[Mixed dataset]
    B --> E[RGB-only dataset]
    B --> C
    E --> F[YOLOv8s baseline]
    C --> G[YOLOv8s mixed-input model]
    F --> H[RGB test evaluation]
    G --> I[Mixed test evaluation]
    H --> J[Reported metric comparison]
    I --> J
```

The depth maps are supplied as separate images, not an extra channel, measured RGB-D input or feature-level fusion. The notebook expects precomputed depth maps; the original depth-estimation code was not provided.

### Dataset and annotations

Images were manually annotated using LabelImg. Class indices and bounding-box labels were reviewed and corrected during the project. The split procedure targeted 70/20/10 train/validation/test and reused a filename-stem split map for matched RGB/depth examples.

| Class | ID | RGB train boxes | Mixed train boxes |
|---|---:|---:|---:|
| Ladder | 0 | 151 | 263 |
| Wall | 1 | 137 | 225 |
| Corner | 2 | 108 | 180 |

<p align="center"><img src="assets/label_distribution.png" width="570" alt="RGB label distribution and bounding box statistics"></p>

### Training configuration

| Parameter | Value |
|---|---|
| Model | YOLOv8s, pretrained `yolov8s.pt` |
| Epochs / patience | 150 / 50 |
| Image size | 800 px |
| Batch size | Auto (`-1`) |
| Seed | 42, deterministic mode |
| LR schedule | Cosine |
| Augmentation | HSV, rotation, translation, scale, horizontal flip, mosaic, mixup |

Optional camera simulation (exposure, gamma, noise, blur, JPEG, white balance, downscaling, CLAHE) is implemented but was disabled in the reported runs.

## Training dynamics and error analysis

![Training and validation curves from the report](assets/training_curves.png)

<p align="center"><em>Historical training curves, coursework Figure 4.20.</em></p>

| Precision–recall | F1 vs confidence |
|---|---|
| ![Precision recall curve](assets/precision_recall.png) | ![F1 confidence curve](assets/f1_confidence.png) |

<p align="center"><img src="assets/confusion_matrix.png" width="550" alt="Reported detector confusion matrix"></p>

Corners are the least frequent class in the reported training annotations and represent thin structural boundaries rather than compact objects. Their detection and localization are especially challenging. The historical confusion matrix and class-specific AP values motivate further investigation of missed detections and background confusion.

## Run the notebook

1. Download [the notebook](notebooks/yolov8_rgb_vs_depth.ipynb) and open it in [Google Colab](https://colab.research.google.com/).
2. Select a GPU runtime and prepare the input files according to [dataset setup](data/README.md).
3. Set `BASE` to the input folder and `WORK` to a new output directory.
4. Run the notebook sequentially. Review unmatched depth filenames and the actual split counts before training.
5. Optionally run the final common-RGB-test evaluation for both models.

The portfolio notebook includes reproducibility safeguards added after the original experiment. It has not been retrained. Data, exact split map, depth-generation code and trained weights are not included. Historical results are available in [CSV](results/reported_metrics.csv) and [selected test logs](results/historical_test_output.txt).

## Repository structure

```text
robot-vision-domain-shift/
├── README.md
├── notebooks/
│   └── yolov8_rgb_vs_depth.ipynb
├── assets/                 # Report figures and metric comparison
├── results/                # Historical metrics and test output
├── data/                   # Dataset setup instructions
├── docs/                   # Experiment and reproducibility notes
├── requirements.txt
└── .gitignore
```

## Future work

- Audit scene-level split integrity and evaluate both models on the same held-out RGB data.
- Repeat experiments across seeds and estimate uncertainty.
- Expand the dataset, particularly the corner class.
- Compare real depth sensing and a dedicated RGB-D feature-fusion architecture.

## Academic context

Coursework: *Analysis of a Robot’s Visual Perception of Images Acquired Using Different Types of Cameras*.

Anastasia Bronnikova · HSE University · Faculty of Computer Science · Data Science and Business Analytics · 2026.

Full report and defense slides may be added after checking publication permissions and removing contact details if needed. No dataset or model-weight redistribution rights are asserted here.
