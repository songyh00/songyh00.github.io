---
layout: page
title: Risk-Priority Selective Pose Estimation for On-Device Patrol UAVs
description: On-device risk-aware inference scheduling and human action recognition on NVIDIA Jetson Orin Nano
img: assets/img/projects/uav/flight_test.png
importance: 1
category: work
---

### Overview
A lab team project on onboard perception for autonomous public-safety patrol drones, addressing the computational bottleneck of top-down multi-person pose estimation on embedded hardware.

### My Role
- Led person detection, multi-object tracking, and 2D pose estimation (RTMPose-s).
- Integrated all modules, deployed the pipeline on Jetson Orin Nano, and ran the on-device experiments.
- Teammates developed the box posture model, risk-priority scheduler, skeleton-based action recognition, and flight-control code.

### Hardware & System Stack
- **Airframe & Flight Controller:** QUAD Q650-V1 (650mm quadcopter) with Pixhawk 6X (PX4 Offboard control)
- **Companion Computer & Sensors:** NVIDIA Jetson Orin Nano 8GB, Intel RealSense D455 (RGB-D), Livox MID-360 (3D LiDAR), Optical Flow & Rangefinder
- **Software & Deployment:** Python, C++, PyTorch, ONNX Runtime (CUDA EP), TensorRT, ROS 2, CVAT

<div class="row justify-content-center mt-2 mb-3">
  <div class="col-md-6 mx-auto" style="max-width: 380px;">
    {% include figure.liquid path="assets/img/projects/uav/hardware_topdown.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Onboard hardware integration top-down view" caption="Image source: QUAD." %}
  </div>
  <div class="col-md-6 mx-auto mt-3 mt-md-0" style="max-width: 380px;">
    {% include figure.liquid path="assets/img/projects/uav/flight_test.png" class="img-fluid rounded z-depth-1" zoomable=true alt="QUAD Q650-V1 outdoor flight test" caption="PX4 Offboard flight validation." %}
  </div>
</div>

### Vision AI Pipeline
1. **Detection & Motion-Compensated Tracking:** Fine-tuned `YOLO26n` + `TrackTrack` with Shared Global Motion Compensation (`sparseOptFlow`), reducing ID switches from **974 → 77** and tracking latency from **133.89 ms → 45.56 ms**.
2. **Box Posture Model (BPM):** Lightweight `MobileNetV3-Small (0.75x)` trained with Hard Negative mining to extract standing/sitting/lying cues for all tracked persons.
3. **Risk-Priority Scheduler (RPS):** Allocates top-down pose estimation budget ($K$ persons/frame) based on risk score rise ($\Delta v_i$), bounding-box aspect-ratio change ($r_i$), waiting time ($w_i$), and crowd density ($m_i$).
4. **Skeleton-Based Decision:** `RTMPose-s` → `ST-GCN++` (16-frame normalized keypoint sequence) with camera-compensated motion veto.

<div class="mt-2 mb-3 mx-auto" style="max-width: 640px;">
  {% include figure.liquid path="assets/img/projects/uav/pipeline_flow_kr.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Interim vision AI pipeline flow diagram" caption="Vision AI pipeline flow." %}
</div>

### Quantitative Results (NVIDIA Jetson Orin Nano 8GB)
Evaluated at 1280×720 resolution (ONNX Runtime FP32).

| Condition | Pose Calls | Events Found | Recall (%) | False LY | Jetson FPS (39 / 7 ppl) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **E1: Full Pose** | 53,261 | 5 / 8 | 71.3 | 84 | 2.07 / 5.55 |
| **E2: RPS (Ours)** | **14,040 (-73.6%)** | **5 / 8** | **70.5** | **42 (-50%)** | **4.21 (~2.03x) / 5.75** |
| **E3: Round-Robin** | 14,040 | 5 / 8 | 71.3 | 79 | 5.95 / 7.41 |
| **E4: BPM Only** | 0 | 4 / 8 | 32.7 | 194 | 5.60 / 8.35 |

- **RPS vs. Round-Robin:** While Round-Robin has higher raw FPS and slightly higher recall on the main split, RPS reduces false lying detections (**79 → 42**) and enables event detection in crowded 138-person multi-stream runs (**0/15 → 3–5 events/run**).
- **Crowded Multi-Stream Benchmark (138 people/frame, 15 events, $K=1$):** Compared with Round-Robin, cut median time-to-first-pose from **32 → 16 frames** and median revisit interval for lying persons from **332 → 57 frames**.
- **Outdoor Flight Verification:** Conducted 8 PX4 Offboard flight missions (ascent, 5m/10m hover, lateral shift, return, and landing) with onboard RGB logging and ULog telemetry analysis.

### Next Research Direction
- **Active Vision (Re-observation):** Autonomous viewpoint adjustment and hovering re-verification when targets are occluded or lying vertically along the camera axis.
- **3D Perception & SLAM:** Integrating RealSense D455 and Livox MID-360 for GNSS-denied navigation and obstacle avoidance.
