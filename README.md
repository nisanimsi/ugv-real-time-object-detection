# UGV Real-Time Object Detection

UGV Real-Time Object Detection is a computer vision project focused on detecting person, vehicle, and obstacle classes from outdoor video and RTSP camera streams. The project includes dataset preparation, CVAT-based annotation, YOLO model training, evaluation, real-time inference, and failure case analysis. It is designed as a practical AI perception pipeline for autonomous systems and UGV-related applications.

## Overview

This project focuses on building a real-time object detection pipeline for Unmanned Ground Vehicle (UGV) perception using outdoor camera data. The goal is to detect key object classes such as **person**, **vehicle**, and **obstacle** from video or RTSP camera streams.

The project combines dataset preparation, annotation, model training, evaluation, and real-time inference into a complete computer vision workflow. It is designed as a research-oriented engineering project for autonomous systems, defense industry applications, and real-world AI perception systems.

## Motivation

Reliable visual perception is an important component of autonomous and semi-autonomous ground vehicles. In outdoor environments, object detection models can be affected by lighting conditions, camera angle, motion blur, distance, occlusion, and dataset quality.

This project aims to explore how a YOLO-based object detection model can be trained and evaluated for UGV perception scenarios using real-world camera data.

## Target Classes

The detection task is simplified into three main classes:

* `person`
* `vehicle`
* `obstacle`

These classes are selected to support a practical UGV perception scenario where the system needs to identify humans, vehicles, and potentially blocking objects in the environment.

## Project Pipeline

The project follows this workflow:

1. Collect outdoor video data from camera sources
2. Extract frames from video files or RTSP streams
3. Annotate images using CVAT
4. Export annotations in YOLO format
5. Train a YOLO-based object detection model
6. Evaluate the model using detection metrics
7. Run inference on images, videos, or live RTSP streams
8. Analyze failure cases and improve the dataset

## Technologies Used

* Python
* OpenCV
* YOLO
* CVAT
* PyTorch
* Ultralytics
* Linux
* Git
* RTSP camera streams
* Dataset annotation and evaluation tools

## Dataset

The dataset consists of outdoor images extracted from video recordings and camera streams. The data includes different environmental conditions such as varying distances, object sizes, camera angles, and lighting conditions.

Annotations are created using CVAT and exported in YOLO detection format.

Expected dataset structure:

```text
dataset/
├── images/
│   ├── train/
│   └── val/
├── labels/
│   ├── train/
│   └── val/
└── data.yaml
```

## Model Training

The project uses a YOLO-based object detection model as the baseline. The model is trained on annotated outdoor images with the selected three-class setup.

Example training command:

```bash
yolo detect train data=data.yaml model=yolov8n.pt epochs=50 imgsz=640
```

The model can be improved by increasing dataset diversity, adding more annotated images, balancing class distribution, and testing different model sizes.

## Evaluation Metrics

The model is evaluated using the following metrics:

* Precision
* Recall
* F1-score
* mAP50
* mAP50-95
* FPS
* Inference latency
* False positive analysis
* False negative analysis

These metrics help measure both detection accuracy and real-time usability.

## Real-Time Inference

The trained model can be tested on:

* image folders
* video files
* webcam input
* RTSP camera streams

Example inference command:

```bash
yolo detect predict model=best.pt source=video.mp4 conf=0.4
```

For RTSP streams:

```bash
yolo detect predict model=best.pt source=rtsp://camera-address conf=0.4
```

## Failure Case Analysis

A key part of this project is analyzing where and why the model fails. Common failure cases may include:

* small or distant objects
* low-light conditions
* occluded pedestrians or vehicles
* similar-looking background objects
* motion blur
* camera angle differences
* insufficient dataset diversity

Failure analysis is used to guide the next dataset collection and annotation steps.


## Future Work

Planned improvements include:

* collecting more outdoor UGV-like camera data
* improving annotation consistency
* adding negative examples
* comparing different YOLO model sizes
* testing ONNX export for edge deployment
* measuring FPS and latency on different hardware
* analyzing domain shift between phone camera and industrial RTSP camera data
* creating a live demo interface

## Project Goals

The main goals of this project are:

* to build a complete computer vision pipeline for UGV perception
* to gain practical experience in object detection and dataset preparation
* to evaluate model performance under real-world outdoor conditions
* to create a strong portfolio project for computer vision, autonomous systems, and AI-focused graduate applications

## Disclaimer

This project is developed for educational and research purposes. It is not intended for direct deployment in safety-critical autonomous systems without further testing, validation, and engineering review.
