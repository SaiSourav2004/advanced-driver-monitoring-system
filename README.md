# 🚗 Advanced Driver Monitoring System (ADAS)

> Real-Time Driver Drowsiness, Fatigue, Yawning, Head Pose, Gaze Tracking, and Distraction Monitoring using Computer Vision and MediaPipe.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Landmarker-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 🎯 Project Overview

The **Advanced Driver Monitoring System (ADAS)** is a real-time computer vision application designed to improve road safety by continuously monitoring driver behavior.

Using **MediaPipe Face Landmarker**, **OpenCV**, and facial landmark analysis, the system can detect signs of:

* Driver Drowsiness
* Microsleep Events
* Yawning
* Head Pose Changes
* Gaze Distraction
* Mobile Phone Distraction
* Fatigue Levels

The system provides real-time visual alerts and driver state monitoring to help prevent accidents caused by fatigue and inattentive driving.

---

## ✨ Key Features

### 👁️ Drowsiness Detection

* Eye Aspect Ratio (EAR) based monitoring
* Eye Blink Analysis
* Driver State Classification

  * Normal
  * Drowsy
  * Microsleep

### 😮 Yawning Detection

* Mouth Aspect Ratio (MAR)
* Jaw Open Blendshape Analysis
* Real-Time Yawn Detection
* Yawn Counter

### 🎯 Gaze Tracking

* Forward Gaze Detection
* Left Gaze Detection
* Right Gaze Detection
* Driver Attention Monitoring

### 🧠 Head Pose Estimation

* Head Up Detection
* Head Down Detection
* Head Left Detection
* Head Right Detection
* Head Tilt Detection

### 📊 Fatigue Monitoring

* PERCLOS Calculation
* Fatigue Indicator
* Attention Indicator
* Driver Monitoring Dashboard

### 🚨 Real-Time Alerts

* Drowsiness Warning
* Microsleep Alert
* Yawning Alert
* Phone Distraction Warning
* Attention Monitoring Alerts

---

## 🛠️ Technology Stack

| Technology | Purpose                            |
| ---------- | ---------------------------------- |
| Python     | Core Programming                   |
| OpenCV     | Computer Vision & Image Processing |
| MediaPipe  | Face Landmark Detection            |
| NumPy      | Numerical Computation              |
| Winsound   | Alert System                       |

---

## 📂 Project Structure

```text
advanced-driver-monitoring-system/
│
├── models/
│   └── face_landmarker.task
│
├── assets/
│   ├── yawning_detection.png
│   ├── phone_distraction_warning.png
│   ├── mobile_phone_distraction.png
│   └── microsleep_detection.png
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 📸 Project Screenshots

### 😮 Yawning Detection

![Yawning Detection](assets/yawning_detection.png)

Real-time yawn detection using Mouth Aspect Ratio (MAR) and facial landmark analysis.

---

### 📱 Phone Distraction Warning

![Phone Distraction Warning](assets/phone_distraction_warning.png)

Detects driver distraction when the driver looks away from the road and triggers safety alerts.

---

### 📞 Mobile Phone Distraction Detection

![Mobile Phone Distraction](assets/mobile_phone_distraction.png)

Identifies potential mobile phone usage behavior and warns the driver to stay focused.

---

### 😴 Microsleep Detection

![Microsleep Detection](assets/microsleep_detection.png)

Detects prolonged eye closure and microsleep events using Eye Aspect Ratio (EAR) and fatigue monitoring metrics.

---
## 📊 Results

- Real-time driver monitoring at ~30 FPS
- Accurate drowsiness and microsleep detection
- Real-time gaze and head pose estimation
- Fatigue monitoring using PERCLOS
- Audio-based warning system

---
## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/SaiSourav2004/advanced-driver-monitoring-system.git
cd advanced-driver-monitoring-system
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
python main.py
```

---

## 🔄 System Workflow

```text
Webcam Input
      ↓
Face Detection
      ↓
Facial Landmark Extraction
      ↓
EAR & MAR Computation
      ↓
Head Pose Estimation
      ↓
Gaze Tracking
      ↓
Fatigue Assessment
      ↓
Driver State Classification
      ↓
Real-Time Alerts & Monitoring Dashboard
```

---

## 🚀 Future Improvements

* Mobile Phone Detection using Object Detection Models
* Deep Learning-Based Fatigue Prediction
* Driver Identity Recognition
* Multi-Person Monitoring
* Real-Time Dashboard Analytics
* Cloud-Based Monitoring System
* Deployment as a Desktop Application

---

## 🏆 Project Highlights

- Built using MediaPipe Face Landmarker
- Real-time facial landmark tracking
- Implemented EAR, MAR, and PERCLOS metrics
- Driver state classification system
- End-to-End Computer Vision project

---

## 👨‍💻 Author

### Sai Sourav Panigrahi

Aspiring Data Scientist | Machine Learning Enthusiast | Computer Vision Learner

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

Feedback, suggestions, and contributions are always welcome.
