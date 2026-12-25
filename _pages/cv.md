---
layout: cv
permalink: /cv/
title: CV
nav: true
nav_order: 5
# cv_pdf: /assets/pdf/cv.pdf # assets/pdf/에 실제 CV PDF를 올린 뒤 주석 해제하세요
cv_format: rendercv # options: rendercv, jsonresume
description: Curriculum Vitae of Yuhyeon Song — Undergraduate Researcher at Physical AI Lab, SKU.
toc:
  sidebar: left
---

cv:
  name: Yuhyeon Song
  label: Undergraduate Researcher · Physical AI Lab, SKU
  email: syh4779@sungkyul.ac.kr
  location: Anyang, Gyeonggi-do, South Korea
  image: ""
  summary: >
    Undergraduate researcher in Computer Engineering at SKU (Physical AI Lab), focusing on on-device real-time computer vision, UAV perception, active vision, 3D vision/SLAM, and Physical AI.

  social_networks:
    - network: GitHub
      username: songyh00

  sections:
    Education:
      - institution: Sungkyul University (SKU)
        location: Anyang, Gyeonggi-do, South Korea
        area: Computer Engineering (Transfer Student)
        studyType: B.S. (Expected)
        start_date: 2026-03
        end_date: 2028-02
        highlights:
          - Undergraduate Researcher at Physical AI Lab (Mar 2026 – Present)
          - Focusing on Computer Vision, On-Device AI, Autonomous Robotics, and 3D Perception

      - institution: Daelim University College
        location: Anyang, Gyeonggi-do, South Korea
        area: Computer Information
        studyType: A.S. (Associate Degree)
        start_date: 2021-03
        end_date: 2026-02
        highlights:
          - Completed foundational coursework in programming, computer architecture, operating systems, and software engineering

    Experience:
      - company: Physical AI Lab, SKU
        position: Undergraduate Researcher
        location: Anyang, Gyeonggi-do, South Korea
        start_date: 2026-03
        end_date: present
        summary: Research on real-time onboard computer vision and autonomous flight systems for public-safety patrol UAVs.
        highlights:
          - Designed an end-to-end onboard perception pipeline (YOLO26n, TrackTrack with Shared-GMC, MobileNetV3-Small BPM, Risk-Priority Scheduler, RTMPose-s, ST-GCN++) on NVIDIA Jetson Orin Nano 8GB.
          - Reduced top-down pose estimation calls by 73.6% and doubled Jetson throughput (~2.03x FPS) while preserving emergency event detection recall.
          - Built and flight-tested QUAD Q650-V1 / Pixhawk 6X (PX4 Offboard) UAV platforms equipped with Intel RealSense D455 and Livox MID-360 LiDAR.
          - Currently investigating occlusion-aware active vision (autonomous viewpoint adjustment and re-observation) and 3D LiDAR/RGB-D perception.

    Publications:
      - title: "Lying Persons First: Risk-Priority Selective Pose Estimation for Patrol Drone Videos"
        authors:
          - Sang Woo Youn*
          - Yu Hyeon Song*
          - Seong Uk Kim*
          - Hyun Seong Kang*
          - Kyoung Ok Yang†
        publisher: Korea Robotics Society Annual Conference (KRoC) 2027 (*Co-first author, †Corresponding author, Under Review)
        releaseDate: 2027

    Projects:
      - name: Risk-Priority Selective Pose Estimation for On-Device Patrol UAVs
        summary: Real-time risk-aware inference scheduling and human action recognition pipeline deployed on NVIDIA Jetson Orin Nano.
        highlights:
          - Reduced multi-object tracking ID switches (974 → 77) and latency (133.89 ms → 45.56 ms) via Shared Global Motion Compensation.
          - Cut false lying detections by 50% (84 → 42) and accelerated median time-to-first-pose from 32 to 16 frames in 138-person crowded multi-stream benchmarks.
          - Validated autonomous flight scenarios (5m/10m hover, lateral shift, return) with PX4 Offboard control and ULog telemetry analysis.
        start_date: 2026-03
        end_date: present

      - name: ME:ETA — AI-Assisted Group Meeting Place Recommendation App
        summary: Collaborative team software project for group location recommendation.
        highlights:
          - Designed and implemented the AI recommendation module for selecting optimal meeting venues based on group member locations and preferences.
        start_date: 2026
        end_date: present

    Skills:
      - name: Programming Languages
        keywords: "Python, C++"
      - name: AI & Computer Vision
        keywords: "PyTorch, ONNX Runtime, TensorRT, OpenCV, YOLO, RTMPose, ST-GCN++"
      - name: Robotics & Embedded Systems
        keywords: "ROS 2, NVIDIA Jetson Orin Nano, CUDA, PX4 / Pixhawk, RealSense RGB-D, Livox 3D LiDAR"
      - name: Tools & Environments
        keywords: "Linux, Git / GitHub, CVAT"

    Interests:
      - name: Research Areas
        keywords: "Computer Vision, On-Device & Real-Time AI, Physical AI, Active Vision, 3D Vision & SLAM, Autonomous Driving & Robotics"
