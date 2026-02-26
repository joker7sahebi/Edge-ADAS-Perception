# 🚗 Edge-ADAS-Perception: Lightweight AI Pipeline for Autonomous Driving

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green)
![YOLOv8](https://img.shields.io/badge/YOLO-v8-yellow)
![Status](https://img.shields.io/badge/Status-Active_Development-brightgreen)

## 📌 Project Vision
This repository demonstrates a **Proof of Concept (PoC)** for a lightweight Advanced Driver Assistance System (ADAS) perception pipeline. The primary goal is to process raw dashcam/front-facing camera video feeds to perform simultaneous **Object Detection** and **Lane Tracking**, architected specifically with Edge AI hardware constraints in mind.

While this initial prototype is developed in **Python/PyTorch** for rapid R&D and logic validation, the architecture is designed to be easily portable to **C++ / TensorRT / OpenVINO** for real-time production deployment on embedded systems (e.g., NVIDIA Jetson, NXP, automotive ECUs).

## ✨ Current Features (MVP)
- **Real-time Object Detection:** Identifies vehicles, pedestrians, and traffic signs using the highly optimized YOLOv8-nano model.
- **Robust Lane Detection:** Utilizes classical Computer Vision techniques (Gaussian Blur, Canny Edge Detection, ROI Masking, and Hough Transform) to detect drivable paths regardless of lighting conditions.
- **Unified Perception Output:** Seamlessly blends deep learning bounding boxes with geometric lane lines into a single output stream.

## ⚙️ System Architecture
```text
[Raw Video Feed] 
       │
       ├──► Branch 1: Deep Learning (YOLOv8n) ──────►[Bounding Boxes & Classes]
       │
       └──► Branch 2: DSP / Classic CV ─────────────►[Lane Line Coordinates]
                                                           │
[Final Blended Frame] ◄────────────────────────────────────┘
```

## 🚀 How to Run (Prototyping Environment)

**1. Clone the repository:**
```bash
git clone https://github.com/joker7sahebi/Edge-ADAS-Perception.git
cd Edge-ADAS-Perception
```

**2. Install dependencies:**
```bash
pip install -r requirements.txt
```

**3. Run the pipeline:**
```bash
python src/main.py --input data/sample.mp4 --output results/output.mp4
```

## 🗺️ Roadmap (Upcoming Features)
As an Agile project, I am actively adding the following modules to demonstrate full-stack Edge AI capabilities:

- [ ] **Phase 1:** Add Distance Estimation (Monocular depth logic for Forward Collision Warning).
- [ ] **Phase 2:** Implement Object Tracking (DeepSORT / ByteTrack) to assign consistent IDs to vehicles.
- [ ] **Phase 3:** Create a **C++ port** using OpenCV C++ API and OpenVINO for maximum FPS on edge devices.
- [ ] **Phase 4:** Dockerize the environment for seamless cross-platform deployment.

---
*Designed and Developed by **Kazem Sahebi** - Lead Computer Vision & AI Engineer based in Muscat, Oman.*
