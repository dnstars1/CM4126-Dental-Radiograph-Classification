# Dental Radiograph Classification Using Deep Learning

*A Comparative Study of Convolutional Neural Networks, Transfer Learning and Image Enhancement*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dnstars1/CM4126-Dental-Radiograph-Classification/blob/main/Computer_Vision.ipynb)

**Module:** CM4126 — Computer Vision  
**Programme:** BSc (Hons) Computer Science  
**University:** Robert Gordon University  
**Academic year:** 2026/2027  
**Author:** Daria Starinska

## Project overview

This project investigates deep learning methods for classifying regions of interest extracted from annotated dental radiographs. A custom convolutional neural network (CNN) is compared with two pretrained architectures, MobileNetV2 and EfficientNetB0. The experiments investigate the effects of data augmentation, transfer learning, partial fine-tuning and contrast enhancement on classification performance.

## Dataset

The project uses the [Dental Radiography dataset](https://www.kaggle.com/datasets/imtkaggleteam/dental-radiography) from Kaggle. Bounding-box annotations are used to extract regions belonging to four classes:

- Cavity
- Fillings
- Impacted Tooth
- Implant

| Dataset split | Number of cropped images |
|---|---:|
| Training | 8,027 |
| Validation | 780 |
| Test | 473 |
| **Total** | **9,280** |

Source-image separation between splits is verified using filename-derived identifiers. Images are resized to 128 × 128 pixels and normalised. Class weighting is used to address training class imbalance, and macro F1-score is prioritised when comparing configurations.

## Methodology

1. Automatic dataset download, exploratory data analysis and annotation validation.
2. Region extraction, image preprocessing and dataset integrity checks.
3. Development and evaluation of a custom baseline CNN.
4. Transfer learning with ImageNet-pretrained MobileNetV2 and EfficientNetB0.
5. Evaluation of training-only augmentation and partial fine-tuning.
6. Investigation of contrast limited adaptive histogram equalisation (CLAHE).
7. Comparative evaluation on the held-out test dataset.
8. Grad-CAM visualisations of correct predictions and selected misclassifications.

## Experimental results

The following results are from the final comparative evaluation recorded in the project notebook.

| Model | Validation macro F1 | Test accuracy | Test macro F1 |
|---|---:|---:|---:|
| Baseline CNN | 72.52% | 82.88% | 70.93% |
| MobileNetV2 (augmented, fine-tuned) | **88.45%** | 92.60% | 83.97% |
| EfficientNetB0 (fine-tuned) | 87.12% | **93.87%** | **85.28%** |

MobileNetV2 was selected as the primary configuration based on validation macro F1-score. EfficientNetB0 achieved the highest observed test performance, but the original validation-based selection was retained to avoid test-set selection bias.

Both pretrained models improved aggregate performance relative to the baseline. CLAHE reduced validation performance and was excluded from the final selected configurations. Cavity classification remained challenging.

The notebook contains training curves, classification reports, confusion matrices, per-class comparisons and Grad-CAM visualisations.

## Repository contents

- `Computer_Vision.ipynb` — complete experimental notebook, including implementation, analysis and saved results.
- `README.md` — project overview and execution instructions.

## Technologies

- Python
- TensorFlow and Keras
- Google Colab
- KaggleHub
- NumPy and pandas
- OpenCV
- scikit-learn
- Matplotlib

## How to reproduce the experiments

1. Click the **Open in Colab** button at the top of this README.
2. Sign in to Google Colab if prompted.
3. Select **Runtime → Change runtime type** and choose a GPU accelerator if available.
4. Select **Runtime → Run all** to execute the notebook in order.
5. Review the generated metrics, figures and experimental analysis.

The notebook is designed to download the dataset automatically through KaggleHub and generate the classification datasets and model checkpoints in Colab local storage. No access to the author's Google Drive is required.

An internet connection is required for dataset and pretrained-weight downloads. Training may take considerable time, particularly without a GPU. Local runtime files are temporary and are regenerated when the notebook is executed in a fresh session. Optional backup and restoration utilities are provided in the appendix and are not required for the standard workflow.

Random seeds are configured to support reproducibility, although exact numerical results may vary with hardware, software versions and nondeterministic operations.

## Limitations

The dataset is imbalanced, patient-level independence could not be established, and the experiments use a single dataset split and random seed. The system classifies annotated regions rather than automatically detecting abnormalities in complete radiographs. No independent external or clinical validation was performed. This project is intended for academic research and is not a clinical diagnostic tool.

## References and acknowledgement

The dataset is attributed to its original providers through the Kaggle link above. Research references and methodological discussion are included in the notebook.

Generative AI (ChatGPT) was used to assist with code development, debugging, technical explanations and documentation. Experimental results reported here are derived from the recorded notebook outputs.
