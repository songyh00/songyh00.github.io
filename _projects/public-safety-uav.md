---
layout: page
title: Risk-Priority Selective Pose Estimation for Patrol UAVs
description: On-device perception and scheduling pipeline on NVIDIA Jetson Orin Nano 8GB
img: assets/img/projects/uav/flight_test.png
importance: 1
category: work
related_publications: false
---

Collaborative lab project at **Physical AI Lab, SKU** (KRoC 2027 under review, co-first author: **Yu Hyeon Song**).

## Field Flight & Hardware Setup

<div class="row mt-3">
  <div class="col-sm-7 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/uav/flight_test.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Outdoor QUAD Q650-V1 flight validation" caption="Outdoor flight validation of the QUAD Q650-V1 patrol UAV (PX4 Offboard)." %}
  </div>
  <div class="col-sm-5 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/projects/uav/hardware_topdown.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Onboard compute and sensor integration" caption="Top-down view of onboard hardware integration (to be replaced with labeled callout diagram)." %}
  </div>
</div>

## Vision Pipeline Flow (Interim Diagram)

{% include figure.liquid path="assets/img/projects/uav/pipeline_flow_kr.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Risk-priority selective pose estimation pipeline" caption="Interim pipeline flow diagram (Korean labels; English redraw planned)." %}

## Key Observations (Jetson Orin Nano 8GB)

- **Pose call reduction:** Reduced top-down pose estimation calls by **73.6%** via selective scheduling.
- **Throughput by scene:** **2.07 → 4.21 FPS** on the 39-person scene; **5.55 → 5.75 FPS** on the 7-person scene.
- **Accuracy trade-off:** Main evaluation table accuracy moved from **71.3% to 70.5%**.
