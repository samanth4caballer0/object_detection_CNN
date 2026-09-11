# Object Detection with a Custom CNN

A from-scratch CNN for object detection (joint **classification and bounding-box regression**) trained on a synthetic dataset and benchmarked against a fine-tuned YOLO baseline.

## What it does

- Generates a **synthetic dataset** of images with known object classes and bounding boxes
- Trains a **custom CNN** (built and trained in PyTorch) with two heads: one for class prediction, one for bounding-box coordinates
- Evaluates with standard detection metrics (**mAP, IoU, F1**)
- Benchmarks the custom model against a **fine-tuned YOLO** to compare a purpose-built small network against a pretrained detector

## Stack

Python · PyTorch · Weights & Biases (WandB) · NumPy · Matplotlib

## Notes

Single-notebook project with dataset generation, model, training loop, and evaluation.
