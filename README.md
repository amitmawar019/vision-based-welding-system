Overview

This project presents a hybrid vision-based robotic welding system designed for real-time weld path detection and tracking.
It integrates multiple computer vision techniques into a sequential pipeline to achieve high accuracy, robustness, and smooth motion control in real workshop environments.

System Architecture

The system follows a 5-stage hybrid pipeline:

HSV Color Thresholding – Detects weld path markers
Morphological Filtering – Removes noise and improves mask quality
Contour Detection & Validation – Identifies valid weld path
Skeletonization – Extracts precise centerline
Kalman Filter Tracking – Ensures smooth and stable motion

Output is sent to a robotic welding system for accurate torch movement.

Technologies Used
Python
OpenCV
NumPy / SciPy
Raspberry Pi (Embedded System)
Kalman Filter (Motion Prediction)
Computer Vision Algorithms
Key Features
 Real-time weld path detection (20–25 FPS)
 Hybrid multi-stage vision pipeline
 Noise reduction using morphological operations
 Accurate centerline extraction (Skeletonization)
 Smooth tracking using Kalman filtering
 Works under varying lighting conditions
 Performance & Results
 Detection Accuracy: 85–91%
 Precision: ±2 mm
 Processing Speed: ~43 ms per frame
 Defect Reduction: 30–50% fewer welding defects
 Stable motion with minimal jitter

 Successfully tested on mild steel, stainless steel, and aluminum.

 Workflow

Camera Input → Image Processing → Path Detection →
Centerline Extraction → Kalman Tracking →
Look-Ahead Buffer → Robotic Arm Movement
