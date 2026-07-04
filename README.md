# AI-Powered Deepfake Detection System

A digital forensics-oriented deepfake detection system built with a risk-first mindset — prioritizing minimal false negatives over raw accuracy.

## Overview

This project builds an image classification system to detect deepfake content, framed around a cybersecurity threat model: **false negatives (deepfakes classified as real) carry greater real-world risk than false positives**, so model design decisions were made accordingly throughout the pipeline.

## Approach

### Model Architecture
- Backbone: **EfficientNetV2S** (transfer learning)
- Two-phase training: frozen backbone → gradual fine-tuning of deeper layers, to avoid destroying pretrained weights early in training

### Risk-Based Loss Design
Focal Loss was used with an adjusted alpha (0.75) to penalize false negatives more heavily — reflecting the asymmetric cost of missed detections in a security context, where letting a deepfake through is worse than flagging a real image for review.

### Forensic Analysis Techniques
- **FFT (Fast Fourier Transform)** frequency-domain analysis to detect GAN generation artifacts not visible to the naked eye
- **Grad-CAM** visualization used as an explainability / audit trail layer, supporting investigative use cases — inspired by real-world incidents such as the KnowBe4 deepfake hiring case

## Evaluation

- **Metrics:** ROC-AUC, PR-AUC, Confusion Matrix, prediction probability distribution
- **Threshold optimization:** tuned via F1-score with false negative minimization as the priority, given the security context

## Tech Stack

Python · PyTorch · EfficientNetV2S · Grad-CAM · OpenCV · NumPy

## Limitations & Future Work

- Trained and evaluated on a single dataset; cross-dataset generalization not yet tested
- No live inference demo included in current version — planned as a Streamlit app
- Alpha value in focal loss was tuned manually rather than via systematic search

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook deepfake_detection.ipynb
```

> **Note:** Package versions in `requirements.txt` are currently unpinned and being re-verified; exact versions will be added soon.

## Team

Group project for **IF640 - AI for Cybersecurity**, Universitas Multimedia Nusantara (Feb 2026 – May 2026)

Contributors: Ahmed, Axell, Geoffrey, Irsal, Moze, Naufal

### Author's Contribution

Led model training end-to-end, from initial setup through final evaluation. As part of a broader group effort, the team also explored a complementary approach using video-based deepfake datasets with the same EfficientNetV2 architecture family (not included in this repository). This was my first machine learning project applied specifically within a cybersecurity context, and a valuable introduction to blue team thinking — particularly the trade-off between false negatives and false positives when designing a detection system.