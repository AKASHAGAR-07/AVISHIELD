# AVISHIELD - Detailed System Design & Architecture

This document outlines the technical details and modules that constitute the AVISHIELD AI-powered runway safety monitoring system.

## 1. System Overview

AVISHIELD is divided into four main operational blocks:
1. **Intelligent Vision Module (IVM)**: Captures high-frame-rate feeds of the runway environment.
2. **Edge Processing Module (EPM)**: Performs real-time object detection (birds, aircraft) and computes target trajectories.
3. **Automated Deterrence Module (ADM)**: Triggers directional acoustic/visual deterrents to clear birds safely.
4. **Control Station Integration (CSI)**: Logs events, generates alerts, and displays status on airport operator dashboard.

```
+------------------+       +-------------------+       +----------------------+
|  Runway Camera   | ----> | Edge AI Processor | ----> |  Control Station UI  |
|  (Optical/Thermal|       | (Object Detection |       | (Live Feed & Alerts) |
|   RTSP Streams)  |       |   & Trajectories) |       +----------+-----------+
+------------------+       +---------+---------+                  |
                                     |                            | Override/
                                     v                            v Manual
                           +-------------------+       +----------------------+
                           | Deterrence Driver | <---- | Automated deterrent |
                           | (Relays/Solenoids)|       |   (Acoustic/Siren)   |
                           +-------------------+       +----------------------+
```

## 2. Artificial Intelligence & Computer Vision Subsystem

The vision module uses convolutional neural networks optimized for high-speed tracking:
* **Object Classes**:
  * `Bird` (small, erratic movement, variable speeds).
  * `Aircraft` (large, linear trajectory, predictive descent/ascent rates).
* **AI Model Pipeline**:
  * Input: 1080p RTSP video feed @ 60 FPS.
  * Model: YOLOv8-nano (quantized to INT8 for local edge execution).
  * Tracker: ByteTrack algorithm to ensure identity preservation over sequential frames.

## 3. Deterrence Strategy
* **Humane Acoustic Dispersal**:
  * Triggered ONLY when a `Bird` class bounding box enters the "Runway Safety Envelope" (RSE).
  * Emits high-intensity directional sound (predator calls, frequency sweeps) via solid-state sound boards.
  * Automatically switches frequencies to prevent birds from getting habituated to the sound.
