# Transfer Learning for Blueberry Bush Detection Using YOLOv8

## 1. Project Overview

This project investigates the effectiveness of domain-specific transfer learning for blueberry bush detection using the YOLOv8n object detection model.

The main objective is to determine whether additional pretraining on related agricultural and vegetation datasets can improve detection performance on a target blueberry dataset compared to a baseline model.

The project covers the complete machine learning workflow, including dataset organization, data preprocessing, model training, transfer learning, performance evaluation, visualization, and comparative analysis.

## 2. Research Objective

The main research question is:

**Can intermediate training on related vegetation datasets improve the performance of a YOLOv8 model for blueberry bush detection?**

To investigate this question, four independent experiments were conducted:

- **Baseline:** Direct training on the target blueberry dataset using pretrained YOLOv8n weights.
- **Transfer Learning 1:** Intermediate training on Dataset 1, followed by fine-tuning on Dataset 4.
- **Transfer Learning 2:** Intermediate training on Dataset 2, followed by fine-tuning on Dataset 4.
- **Transfer Learning 3:** Intermediate training on Dataset 3, followed by fine-tuning on Dataset 4.

All four final models were evaluated on the same target test set.

## 3. Datasets

Four datasets were used throughout the project.

| Dataset | Name | Purpose |
|---|---|---|
| Dataset 1 | Vineset | Source dataset |
| Dataset 2 | Forest Dataset | Source dataset |
| Dataset 3 | Humain Lab Vine Trunk Dataset | Source dataset |
| Dataset 4 | Blueberry Dataset | Target dataset |

The first three datasets were used for intermediate training, while the fourth dataset was used for final training, validation, and testing.

All four datasets used in this project are publicly available and can be accessed through the following links:

| Dataset | Source |
|---|---|
| Dataset 1 – Vineset | [Zenodo](https://zenodo.org/records/5362354) |
| Dataset 2 – Forest Dataset | [Zenodo](https://zenodo.org/records/7186052) |
| Dataset 3 – Vine Trunk Dataset | [GitHub – Humain Lab](https://github.com/humain-lab/vine-trunk) |
| Dataset 4 – Blueberry Dataset | [Zenodo](https://zenodo.org/records/7813238) |

## 4. Project Structure

```text
yolov8_blueberry_detection/
│
├── data/
│   ├── dataset1_vineset/
│   ├── dataset2_forest/
│   ├── dataset3_humain_lab/
│   └── dataset4_blueberry/
│
├── notebooks/
│   ├── Datasets_Reorganization.ipynb
│   ├── Main_Dataset_Preprocessing.ipynb
│   ├── Baseline_Model.ipynb
│   ├── Transfer_Learning.ipynb
│   └── Model_evaluation.ipynb
│
├── requirements.txt
├── .gitignore
└── README.md
```


## 5. Project Workflow

### 5.1. Dataset Reorganization

Notebook: `Datasets_Reorganization.ipynb`

The three source datasets are inspected and reorganized into a directory structure compatible with the YOLO framework.


### 5.2. Target Dataset Preprocessing

Notebook: `Main_Dataset_Preprocessing.ipynb`

The target blueberry dataset is prepared for single-class object detection.


### 5.3. Baseline Model

Notebook: `Baseline_Model.ipynb`

The baseline model is initialized using pretrained YOLOv8n weights and trained directly on the target blueberry dataset.

It serves as the reference point for evaluating the effectiveness of intermediate domain-specific training.


### 5.4. Transfer Learning

Notebook: `Transfer_Learning.ipynb`

Three independent transfer learning experiments are conducted using different source datasets.

Each experiment consists of two training stages:

1. Initialize YOLOv8n with pretrained weights and train the model on a selected source dataset.
2. Load the best checkpoint from source training and fine-tune the model on the target blueberry dataset.


### 5.5. Model Evaluation

Notebook: `Model_evaluation.ipynb`

All four models are evaluated on the same held-out target test set, containing 310 images and 764 annotated object instances.

The evaluation is based on the following metrics:

- **Precision:** The proportion of predicted detections that are correct.
- **Recall:** The proportion of ground-truth objects successfully detected.
- **mAP50:** Mean Average Precision at an IoU threshold of 0.50.
- **mAP50-95:** Mean Average Precision averaged across IoU thresholds from 0.50 to 0.95.


## 6. Experimental Results

The following table presents the recorded performance of all four models on the target test set.

| Model | Precision | Recall | mAP50 | mAP50-95 |
|---|---:|---:|---:|---:|
| Baseline | 0.910 | **0.851** | **0.844** | 0.442 |
| Dataset 1 → Dataset 4 | **0.928** | 0.785 | 0.784 | 0.401 |
| Dataset 2 → Dataset 4 | 0.917 | 0.796 | 0.790 | 0.404 |
| Dataset 3 → Dataset 4 | 0.916 | 0.818 | 0.812 | **0.443** |

Bold values indicate the highest recorded performance for each metric.


### Key Findings

- The baseline model achieved the highest Recall and mAP50.
- All three transfer learning models achieved higher Precision than the baseline.
- Intermediate training on Dataset 1 and Dataset 2 resulted in lower mAP scores.
- Dataset 3 achieved the highest mAP50-95, although the improvement over the baseline was marginal.
- Additional domain-specific training did not produce a consistent improvement in overall detection performance.

These results suggest that the effectiveness of transfer learning depends on the characteristics of the source dataset and its relationship to the target domain.


## 7. Technologies and Libraries

- Python
- PyTorch
- Ultralytics YOLOv8
- Pandas
- Matplotlib
- Pillow
- PyYAML
- Pathlib
- Jupyter Notebook
- Git


## 8. Conclusion

This project demonstrates an end-to-end object detection pipeline and a systematic investigation of domain-specific transfer learning using YOLOv8n.

The experimental results indicate that intermediate training on related vegetation datasets does not necessarily improve blueberry bush detection performance.

While some transfer learning models achieved higher Precision, the baseline remained competitive and achieved the highest Recall and mAP50.