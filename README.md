# Edge AI-Based Autonomous Cargo Rover

![Project Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%205-A22846?logo=raspberrypi&logoColor=white)

## Overview

The Edge AI-Based Autonomous Cargo Rover is an embedded
intelligence and robotics project aimed at developing an
autonomous cargo transportation system capable of adapting
to different terrain conditions.

The rover combines computer vision, deep learning, embedded
systems and sensor-based navigation to make intelligent
decisions directly on an edge computing device without
requiring continuous cloud connectivity.

The project is currently under active development as a
final-year Electronics and Telecommunication Engineering
project at PVG's College of Engineering and Technology, Pune.

## Project Objectives

- Develop an autonomous cargo transportation rover.
- Classify different terrain surfaces using computer vision.
- Perform local AI inference on a Raspberry Pi.
- Adapt rover movement according to terrain conditions.
- Integrate sensor-based obstacle detection and avoidance.
- Monitor cargo weight using a load cell.
- Reduce dependency on cloud-based computation.

## System Architecture

The following diagram represents the proposed complete system.

```mermaid
flowchart TD
    A[Camera] --> B[Image Preprocessing]
    B --> C[TensorFlow Lite Model]
    C --> D[Terrain Classification]
    D --> E[Decision and Control System]
    F[Ultrasonic Sensors] --> E
    G[Load Cell] --> E
    E --> H[Motor Driver]
    H --> I[Rover Movement]
```

The camera-based terrain classification subsystem has been
demonstrated. Sensor integration and autonomous motion
control are planned for subsequent development phases.

## Terrain Classification

The current machine learning model is designed to recognize
four terrain categories:

- Asphalt
- Grass
- Gravel
- Mulch

These terrain categories represent different surface
conditions that can influence traction, movement stability
and navigation decisions.

## Dataset

The model uses a processed subset of the Robot Unstructured
Ground Driving (RUGD) dataset.

RUGD provides outdoor images with pixel-level semantic
annotations for visual perception and robotic navigation
in unstructured environments.

### Dataset Distribution

| Terrain | Training | Validation | Testing | Total |
|---------|---------:|-----------:|--------:|------:|
| Asphalt | 82 | 42 | 47 | 171 |
| Grass | 350 | 75 | 75 | 500 |
| Gravel | 350 | 75 | 75 | 500 |
| Mulch | 350 | 75 | 75 | 500 |
| **Total** | **1132** | **267** | **272** | **1671** |

### Dataset Specifications

| Parameter | Value |
|-----------|-------|
| Total processed images | 1,671 |
| Number of classes | 4 |
| Image resolution | 224 x 224 |
| Color format | RGB |
| Minimum terrain purity | 70% |
| Dataset splitting | Sequence-separated |

## Data Preprocessing

The original RUGD dataset contains images and corresponding
semantic segmentation masks.

A custom preprocessing approach was used to convert the
segmentation dataset into a terrain classification dataset.

The preprocessing pipeline consists of:

1. Loading the original RGB images and segmentation masks.
2. Extracting the lower-central region of interest (ROI).
3. Identifying terrain pixels using annotation color values.
4. Calculating the dominant terrain percentage within the ROI.
5. Selecting samples with at least 70% terrain purity.
6. Resizing the selected image regions to 224 x 224 pixels.
7. Organizing images according to their terrain labels.
8. Creating sequence-separated training, validation and
   testing datasets.

Sequence-based splitting was used to reduce data leakage
between training and evaluation sets.

Class weighting was applied during training to address
the limited availability of asphalt samples.

## Machine Learning Model

The terrain classification model was developed using
TensorFlow and Keras in Google Colab.

### Model Development Pipeline

```mermaid
flowchart TD
    A[RUGD Dataset] --> B[ROI Extraction]
    B --> C[Terrain Purity Filtering]
    C --> D[Processed Dataset]
    D --> E[Model Training]
    E --> F[Keras Model]
    F --> G[TensorFlow Lite Conversion]
    G --> H[Raspberry Pi Deployment]
```

| Parameter | Specification |
|-----------|---------------|
| Framework | TensorFlow / Keras |
| Training environment | Google Colab |
| Input resolution | 224 x 224 x 3 |
| Output classes | 4 |
| Model deployment format | TensorFlow Lite |
| Edge device | Raspberry Pi 5 |
| TFLite model size | Approximately 8.50 MiB |

## Edge AI Deployment

The trained Keras model was converted into TensorFlow Lite
format for deployment on the Raspberry Pi 5.

An initial conversion produced invalid numerical outputs.
The model was subsequently re-exported and validated
against the original Keras model.

The corrected TensorFlow Lite model was successfully used
for live terrain classification on the Raspberry Pi.

### Inference Pipeline

1. Acquire an image frame from the camera stream.
2. Preprocess the captured image.
3. Pass the processed input to the TensorFlow Lite model.
4. Obtain terrain classification probabilities.
5. Select the predicted terrain category.
6. Display the classification output.

The initial demonstration uses a live network camera stream.
Direct camera and rover hardware integration will be
implemented in subsequent phases.

## Hardware Components

| Component | Purpose |
|-----------|---------|
| Raspberry Pi 5 (8 GB) | Edge AI inference and processing |
| Camera | Terrain image acquisition |
| Ultrasonic sensors | Obstacle detection |
| Load cell | Cargo weight measurement |
| Motor driver | Motor control |
| DC motors | Rover movement |
| Rover chassis | Mechanical structure |

The Raspberry Pi inference subsystem has been demonstrated.
The remaining rover hardware is part of the proposed system.

## Software and Technologies

- Python
- TensorFlow
- Keras
- TensorFlow Lite
- OpenCV
- NumPy
- Google Colab
- Linux
- Raspberry Pi
- Computer Vision
- Embedded Systems
- Edge AI

## Repository Structure

```text
edge-ai-autonomous-cargo-rover/
|
|-- preprocessing/
|   |-- preprocessing_config.json
|
|-- training/
|   |-- Train_Terrain_Model.ipynb
|
|-- models/
|   |-- terrain_model.keras
|   |-- terrain_model_fixed.tflite
|   |-- labels.json
|
|-- deployment/
|   |-- live_inference.py
|
|-- docs/
|
|-- .gitignore
|-- README.md
```

The repository structure will expand as additional hardware,
software and evaluation components are developed.

## Project Status

### Phase 1 - Dataset and Model Development

- [x] Terrain dataset selection
- [x] ROI extraction and preprocessing
- [x] Terrain purity filtering
- [x] Dataset preparation
- [x] Model training
- [x] TensorFlow Lite conversion

### Phase 2 - Edge AI Deployment

- [x] Raspberry Pi environment setup
- [x] TensorFlow Lite inference
- [x] Live terrain classification demonstration
- [ ] Detailed model performance evaluation
- [ ] Inference latency and FPS benchmarking
- [ ] Direct camera integration

### Phase 3 - Hardware Integration

- [ ] Rover chassis assembly
- [ ] Motor control integration
- [ ] Ultrasonic sensor integration
- [ ] Load cell integration

### Phase 4 - Autonomous Navigation

- [ ] Terrain-adaptive movement control
- [ ] Obstacle avoidance
- [ ] Autonomous cargo transportation
- [ ] Real-world system testing

## Results and Evaluation

The terrain classification prototype has been successfully
demonstrated on the Raspberry Pi 5.

Detailed evaluation results will be added after systematic
testing, including:

- Training and validation accuracy
- Training and validation loss
- Confusion matrix
- Precision, recall and F1-score
- Terrain-wise classification performance
- Inference latency
- Frames per second (FPS)
- Real-world terrain testing

## Current Limitations

- Limited availability of asphalt training samples.
- Performance under varying lighting and weather conditions
  requires further evaluation.
- Terrain classification is currently limited to four classes.
- Autonomous movement and sensor integration are not yet
  completed.
- End-to-end rover performance has not yet been validated.

## Future Scope

- Real-time terrain-adaptive speed control.
- Sensor fusion for improved navigation decisions.
- Autonomous obstacle avoidance.
- Model optimization for faster edge inference.
- Expansion of supported terrain categories.
- Integration of cargo weight into movement decisions.
- Real-world autonomous cargo transportation testing.

## Dataset Reference

Wigness, M., Eum, S., Rogers, J. G., Han, D., and Kwon, H.

*A RUGD Dataset for Autonomous Navigation and Visual
Perception in Unstructured Outdoor Environments.*

IEEE/RSJ International Conference on Intelligent Robots
and Systems (IROS), 2019.

- Dataset: http://rugd.vision/
- Research paper: https://doi.org/10.1109/IROS40897.2019.8968283

## Project Information

- **Project Type:** Final-Year Engineering Project
- **Domain:** Embedded Systems, Edge AI and Robotics
- **Institution:** PVG's College of Engineering and Technology, Pune
- **Department:** Electronics and Telecommunication Engineering
- **Status:** Active Development

---

This repository documents the complete development journey
of the autonomous cargo rover, from dataset preparation
and machine learning experimentation to embedded deployment
and autonomous hardware integration.
