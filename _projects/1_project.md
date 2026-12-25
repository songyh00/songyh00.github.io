---
layout: page
title: Risk-Priority Selective Pose Estimation for On-Device Patrol UAVs
description: Real-time risk-aware inference scheduling and human action recognition on NVIDIA Jetson Orin Nano
img: assets/img/projects/uav/flight_test.png
importance: 1
category: work
---

### Overview
Designed and implemented an onboard perception and flight-test platform for autonomous public-safety patrol drones, addressing the computational bottleneck of top-down multi-person pose estimation on embedded hardware.

### Hardware & System Stack
<div class="row align-items-start mt-2 mb-3">
  <div class="col-md-7">
    <ul>
      <li><strong>Airframe &amp; Flight Controller:</strong> QUAD Q650-V1 (650mm quadcopter) with Pixhawk 6X (PX4 Offboard control)</li>
      <li><strong>Companion Computer &amp; Sensors:</strong> NVIDIA Jetson Orin Nano 8GB, Intel RealSense D455 (RGB-D), Livox MID-360 (3D LiDAR), Optical Flow &amp; Rangefinder</li>
      <li><strong>Software &amp; Deployment:</strong> Python, C++, PyTorch, ONNX Runtime (CUDA EP), TensorRT, ROS 2, CVAT</li>
    </ul>
  </div>
  <div class="col-md-5 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/uav/flight_test.png" class="img-fluid rounded z-depth-1" zoomable=true alt="QUAD Q650-V1 outdoor flight test" caption="PX4 Offboard flight validation (click to zoom)." %}
  </div>
</div>

### Vision AI Pipeline
1. **Detection & Motion-Compensated Tracking:** Fine-tuned `YOLO26n` + `TrackTrack` with Shared Global Motion Compensation (`sparseOptFlow`), reducing ID switches from **974 → 77** and tracking latency from **133.89 ms → 45.56 ms**.
2. **Box Posture Model (BPM):** Lightweight `MobileNetV3-Small (0.75x)` trained with Hard Negative mining to extract standing/sitting/lying cues for all tracked persons.
3. **Risk-Priority Scheduler (RPS):** Allocates top-down pose estimation budget ($K$ persons/frame) based on risk score rise ($\Delta v_i$), bounding-box aspect-ratio change ($r_i$), waiting time ($w_i$), and crowd density ($m_i$).
4. **Skeleton-Based Decision:** `RTMPose-s` → `ST-GCN++` (16-frame normalized keypoint sequence) with camera-compensated motion veto.

<details class="mt-2 mb-3">
  <summary style="cursor: pointer;">Interim pipeline diagram (Korean labels; English redraw planned)</summary>
  <div class="mt-2" style="max-width: 640px;">
    {% include figure.liquid path="assets/img/projects/uav/pipeline_flow_kr.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Interim vision AI pipeline flow diagram" %}
  </div>
</details>

### Quantitative Results (NVIDIA Jetson Orin Nano 8GB)
Evaluated at 1280×720 resolution (ONNX Runtime FP32).

| Condition | Pose Calls | Events Found | Recall (%) | False LY | Jetson FPS (39 / 7 ppl) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **E1: Full Pose** | 53,261 | 5 / 8 | 71.3 | 84 | 2.07 / 5.55 |
| **E2: RPS (Ours)** | **14,040 (-73.6%)** | **5 / 8** | **70.5** | **42 (-50%)** | **4.21 / 5.75 (~2.03x)** |
| **E3: Round-Robin** | 14,040 | 5 / 8 | 71.3 | 79 | 5.95 / 7.41 |
| **E4: BPM Only** | 0 | 4 / 8 | 32.7 | 194 | 5.60 / 8.35 |

- **Crowded Multi-Stream Benchmark (138 people/frame, 15 events, $K=1$):** Round-Robin missed all events (0/15), whereas RPS detected 3–5 events per run, cutting median time-to-first-pose from **32 → 16 frames** and median revisit interval for lying persons from **332 → 57 frames**.
- **Outdoor Flight Verification:** Conducted 8 PX4 Offboard flight missions (ascent, 5m/10m hover, lateral shift, return, and landing) with onboard RGB logging and ULog telemetry analysis.

<div class="row mt-3 mb-2">
  <div class="col-sm-6">
    {% include figure.liquid path="assets/img/projects/uav/hardware_topdown.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Onboard hardware integration top-down view" caption="Top-down hardware integration (interim)." %}
  </div>
  <div class="col-sm-6 mt-3 mt-sm-0">
    {% include figure.liquid path="assets/img/projects/uav/flight_test.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Outdoor patrol UAV hover test" caption="Outdoor flight validation." %}
  </div>
</div>

### Next Research Direction
- **Active Vision (Re-observation):** Autonomous viewpoint adjustment and hovering re-verification when targets are occluded or lying vertically along the camera axis.
- **3D Perception & SLAM:** Integrating RealSense D455 and Livox MID-360 for GNSS-denied navigation and obstacle avoidance.
