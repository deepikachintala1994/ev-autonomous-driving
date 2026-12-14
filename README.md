# EV Autonomous Driving Computer Vision

**Project Status:** Planned

## Project Overview

An end-to-end, production-style computer vision and machine learning perception system designed for electric vehicle and autonomous driving research.

The project combines camera-based object detection, drivable-area segmentation, multi-object tracking, vehicle telemetry processing, collision-risk scoring and automated MLOps workflows.

The architecture is inspired by publicly documented autonomous vehicle perception and data-engine patterns.

## Technologies

### Programming and Data Processing

- Python
- NumPy
- Pandas
- OpenCV
- PyArrow
- Parquet
- TFRecords

### Machine Learning and Computer Vision

- TensorFlow
- Keras
- MobileNetV3
- XGBoost
- Scikit-learn

### Data Engineering and Storage

- Apache Kafka
- SeaweedFS (S3-compatible object storage)
- Apache Airflow

### MLOps and Deployment

- MLflow
- FastAPI
- SQLite
- Docker Compose
- Prometheus
- Grafana
- GitHub Actions
- Pytest
- Ruff

## Dataset

BDD100K Autonomous Driving Dataset

- 100,000-image dataset
- Vehicle and pedestrian annotations
- Traffic sign annotations
- Traffic light annotations
- Weather conditions
- Time-of-day information
- Bounding-box labels

The initial resource-efficient training configuration targets a 20,000-image subset with 320-pixel model inputs.

Simulated vehicle telemetry includes:

- Vehicle speed
- Battery state of charge
- IMU measurements

## Machine Learning and Computer Vision Algorithms

### Feature Extraction

- Convolutional Neural Networks
- MobileNetV3
- ImageNet Transfer Learning

### Object Detection

- CenterNet-style Anchor-Free Detection
- Heatmap Prediction
- Bounding Box Size Regression
- Focal Loss
- Non-Maximum Suppression

### Image Segmentation

- U-Net / FPN-style Decoder
- Dice Loss
- Cross-Entropy Loss

### Multi-Object Tracking

- Kalman Filter
- Hungarian Assignment Algorithm
- Intersection over Union Matching

### Collision-Risk Scoring

- XGBoost Gradient Boosting
- Time-to-Collision Features

### Telemetry Anomaly Detection

- Isolation Forest

### Drift Detection

- Population Stability Index (PSI)
- Kolmogorov-Smirnov Test

## Project Objectives

- Process autonomous driving camera frames
- Simulate and ingest vehicle telemetry
- Implement Kafka-based streaming pipelines
- Validate incoming camera and telemetry events
- Store images and processed data in an S3-compatible data lake
- Generate TensorFlow training records
- Implement a shared multi-task vision backbone
- Detect vehicles, pedestrians, traffic signs and traffic lights
- Perform drivable-area segmentation
- Track objects across consecutive frames
- Develop collision-risk scoring
- Detect vehicle telemetry anomalies
- Evaluate model performance across weather and lighting conditions
- Automate model training and retraining
- Track experiments and model versions
- Implement model promotion quality gates
- Deploy computer vision inference endpoints
- Monitor inference latency, throughput and drift

## Project Architecture

### Data Ingestion Pipeline

BDD100K Camera Frames and Simulated Telemetry
→ Apache Kafka
→ Stream Consumer
→ Event Validation
→ SeaweedFS Data Lake
→ Parquet and Raw Data Storage

Kafka topics:

- ev.camera.frames
- ev.telemetry

The claim-check pattern will be used to keep image files in object storage while Kafka carries event metadata and storage references.

### Computer Vision Training Pipeline

SeaweedFS Data Lake
→ Data Validation
→ TFRecord Generation
→ Image Preprocessing and Augmentation
→ MobileNetV3 Shared Backbone
→ Object Detection and Segmentation Heads
→ Model Evaluation
→ MLflow Model Registry
→ Model Promotion Gate

### Inference Pipeline

Camera Frame
→ FastAPI Inference Service
→ Object Detection
→ Kalman Filter
→ Hungarian Matching
→ Multi-Object Tracking

XGBoost will support collision-risk scoring using time-to-collision features.

## ML Pipeline Orchestration

Apache Airflow will orchestrate:

- Data validation
- Dataset preparation
- TFRecord generation
- Model training
- Model evaluation
- Model registration
- Model promotion
- Scheduled retraining
- Drift-triggered retraining

## Model Promotion Strategy

A candidate model will be promoted only when:

- Detection mAP is not worse than the existing model
- p95 inference latency is at or below 300 milliseconds

If the candidate fails the quality or latency gate, the existing model will be retained.

## Model Evaluation Metrics

- Detection mAP@0.5
- Drivable-Area Mean IoU
- Inference Latency (p95)
- Frames Per Second
- Kafka Throughput
- Pipeline Success Rate
- Performance Across Weather Conditions
- Performance Across Day and Night Conditions

## Deployment and Monitoring

- FastAPI for computer vision inference
- MLflow for experiment tracking and model versioning
- Docker Compose for local infrastructure
- Prometheus for application and model metrics
- Grafana for monitoring dashboards
- GitHub Actions for continuous integration

## Monitoring Objectives

- Inference latency
- Frames per second
- Data drift
- Prediction drift
- Vehicle telemetry anomalies
- Model quality
- Pipeline execution reliability

Drift alerts will support automated model retraining workflows.

## Implementation Roadmap

### Phase 1 - Architecture and Infrastructure

- Local Windows and WSL2 environment
- Kafka infrastructure
- SeaweedFS object storage
- MLflow configuration
- Dataset acquisition
- Project configuration

### Phase 2 - Computer Vision and Machine Learning

- Kafka producers and consumers
- Dataset preprocessing
- TFRecord generation
- Multi-task model training
- Object detection
- Drivable-area segmentation
- Multi-object tracking
- Collision-risk scoring
- Model evaluation

### Phase 3 - MLOps and Deployment

- Airflow DAGs
- Model promotion gates
- FastAPI inference
- Prometheus metrics
- Grafana dashboards
- Drift detection
- Automated retraining
- CI/CD workflows

## Implementation Status

Project implementation is planned.

Source code, trained models, evaluation reports, architecture diagrams, pipeline configurations and monitoring dashboards will be added progressively.

Performance targets are design objectives. Actual results will be reported after testing.

## Disclaimer

This project is intended for computer vision research and educational purposes.

It is not a safety-certified autonomous driving system and is not intended for controlling real vehicles.
