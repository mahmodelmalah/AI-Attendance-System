<div align="center">

# 👁️ AI Attendance System

### Real-Time Face Recognition with YOLOv8

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?style=for-the-badge&logo=yolo&logoColor=black)](https://ultralytics.com)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

*Real-time automated attendance system using YOLOv8 for accurate face detection and recognition in classroom environments.*

</div>

---

## 📋 Overview

An automated attendance tracking system that uses **YOLOv8** for real-time face detection and recognition. Designed for classroom environments where traditional roll-call methods are time-consuming and error-prone.

## ✨ Features

- 🎯 **YOLOv8 Detection** — State-of-the-art face detection with high accuracy
- ⚡ **Real-Time Processing** — Live camera feed processing for instant recognition
- 👥 **Multi-Face Recognition** — Simultaneously detect and identify multiple students
- 📊 **Attendance Logging** — Automatic CSV/database attendance records with timestamps
- 🔧 **Custom Data Augmentation** — Enhanced training data for robust edge deployment
- 📈 **Performance Tuning** — Hyperparameter optimization for deployment scenarios

## 🏗️ Architecture

```mermaid
graph LR
    A[📹 Camera Feed] --> B[🔍 YOLOv8<br/>Face Detection]
    B --> C[✂️ Face Cropping<br/>& Alignment]
    C --> D[🧠 Face<br/>Recognition]
    D --> E[👤 Identity<br/>Matching]
    E --> F[📋 Attendance<br/>Database]
    F --> G[📊 Reports &<br/>Analytics]
```

## 🗂️ Project Structure

```
AI-Attendance-System/
├── src/
│   ├── detection/
│   │   ├── yolo_detector.py       # YOLOv8 face detection
│   │   └── face_aligner.py        # Face alignment preprocessing
│   ├── recognition/
│   │   ├── face_encoder.py        # Face feature extraction
│   │   ├── matcher.py             # Identity matching
│   │   └── database.py            # Face database management
│   ├── attendance/
│   │   ├── tracker.py             # Attendance tracking logic
│   │   └── reporter.py            # Report generation
│   └── utils/
│       ├── augmentation.py        # Custom data augmentation
│       └── config.py              # Configuration settings
├── data/
│   ├── faces/                     # Enrolled face images
│   └── augmented/                 # Augmented training data
├── models/                        # Trained model weights
├── notebooks/
│   ├── training.ipynb
│   └── evaluation.ipynb
├── attendance_logs/               # Generated attendance records
├── requirements.txt
├── LICENSE
└── README.md
```

## 🚀 Quick Start

```bash
git clone https://github.com/mahmodelmalah/AI-Attendance-System.git
cd AI-Attendance-System
pip install -r requirements.txt

# Enroll faces
python src/recognition/database.py --enroll --input data/faces/

# Run attendance system
python src/main.py --camera 0
```

## 📬 Contact

**Mahmoud Elmalah** — [mahmodcool5@gmail.com](mailto:mahmodcool5@gmail.com)

## 📝 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
