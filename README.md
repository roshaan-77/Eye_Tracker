# 👁️ Eye_Tracker

<div align="center">

### AI-powered real-time eye tracking and hands-free cursor control system using computer vision and webcam calibration.

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?style=for-the-badge&logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Tracking-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

<br>

<img src="assets/demo.gif" width="850"/>

</div>

---

## 📌 Overview

Eye_Tracker is an AI-powered real-time gaze tracking and hands-free cursor control system developed to create a more accessible computer interaction experience using only a standard webcam.

The project was built with the goal of helping upper-limb amputees interact with computers through eye movement without requiring expensive eye-tracking hardware. Using computer vision, facial landmark detection, and gaze mapping, the system predicts screen coordinates in real time and converts them into cursor movement.

---

## ✨ Features

- 👁️ Real-time eye gaze tracking
- 🖱️ Hands-free cursor movement
- 🎯 Fullscreen calibration system
- 📷 Webcam-only setup
- ⚡ Lightweight real-time processing
- 🧠 MediaPipe facial landmark detection
- 📌 Adaptive gaze prediction
- ♿ Accessibility-focused interaction
- 🔄 Real-time gaze-to-screen mapping

---

## 🏗️ System Architecture

```text
Webcam Feed
     ↓
Face Detection
     ↓
Eye Landmark Extraction
     ↓
Feature Vector Generation
     ↓
Calibration Engine
     ↓
Gaze Prediction
     ↓
Cursor Controller
```
---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Core Development |
| OpenCV | Computer Vision Processing |
| MediaPipe | Facial Landmark Detection |
| NumPy | Numerical Computation |
| PyAutoGUI | Cursor Automation |
| Scikit-learn | Calibration Mapping |

---

## ⚙️ How It Works

1. The calibration module displays points across the screen.
2. Eye landmark coordinates are extracted using MediaPipe.
3. A mapping model learns the relationship between gaze direction and screen coordinates.
4. Live webcam frames are processed in real time.
5. Predicted gaze coordinates are converted into cursor movement.

---

## 🚀 Installation

```bash
git clone https://github.com/roshaan-77/Eye_Tracker.git

cd Eye_Tracker

pip install -r requirements.txt
```

---

## ▶️ Usage

Run the calibration module:

```bash
python calibrate.py
```

Start real-time tracking:

```bash
python track.py
```

---

## 🧩 Technical Challenges

- Cursor jitter stabilization
- Calibration consistency
- Varying lighting conditions
- Edge-screen prediction instability
- Real-time processing optimization
- Head movement compensation

---

## 🚀 Future Improvements

- Blink-to-click interaction
- Deep learning gaze estimation
- Multi-monitor support
- Enhanced smoothing algorithms
- Mobile device integration
- Head pose correction

---

## 📂 Project Structure

```text
Eye_Tracker/
│
├── assets/
│   ├── demo.gif
│   ├── calibration.png
│   ├── tracking.png
│   └── architecture.png
│
├── src/
│
├── requirements.txt
├── calibrate.py
├── track.py
└── README.md
```

---

<div align="center">

### ⭐ If you found this project interesting, consider giving it a star!

</div>
