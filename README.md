# AVISHIELD

![AVISHIELD Banner](assets/banner.png)

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Institution: Dr. N.G.P IT](https://img.shields.io/badge/Institution-Dr._N.G.P_IT-emerald.svg)](#institution)
[![Project Stage](https://img.shields.io/badge/Stage-Research_%26_System_Design-yellow.svg)](#project-status)
[![Domain](https://img.shields.io/badge/Domain-AI_%26_Airport_Safety-blueviolet.svg)](#executive-summary)
[![Tech Stack](https://img.shields.io/badge/Tech-Computer_Vision_%7C_Edge-crimson.svg)](#technology-stack)

**"Eyes on the Runway, Safety in the Air"**

A professional GitHub repository for an ongoing AI and Airport Safety innovation project designed to detect runway intrusions and mitigate bird-strike hazards.

---
**[Research Showcase]** &bull; **[System Design Phase]** &bull; **[Smart Airport Tech]** &bull; **[Safety Engineering]**
</div>

## 📌 Table of Contents
1. [Executive Summary](#-executive-summary)
2. [Problem Statement](#-problem-statement)
3. [Objectives](#-objectives)
4. [Proposed Methodology](#-proposed-methodology)
5. [System Architecture](#-system-architecture)
6. [Technology Stack](#-technology-stack)
7. [Applications](#-applications)
8. [Future Development Roadmap](#-future-development-roadmap)
9. [Repository Structure](#-repository-structure)
10. [Mentor & Team Section](#-mentor--team-section)
11. [Research Disclaimer & IP Notice](#-research-disclaimer--intellectual-property-notice)
12. [MIT License](#-license)

---

## 📖 Executive Summary
**AVISHIELD** is an intelligent, real-time runway monitoring and safety automation system. Focused on resolving the long-standing industry challenges of bird strikes and blind-spot runway supervision, AVISHIELD blends state-of-the-art Computer Vision with Edge Computing. The system continuously tracks aircraft movements during landing and arrival while scanning the flight corridor for avian threats. Once an intrusion is detected, it automatically triggers directional acoustic deterrents to safely disperse birds, logging all parameters to a central airport dashboard. 

---

## ⚠️ Problem Statement
Airports face significant safety challenges due to wildlife hazards and complex runway tracking:
* **Bird Strike Danger**: Bird strikes cost the aviation industry over $1.2B annually. A single bird strike in a critical engine can lead to total engine failure, flight cancellations, and safety emergencies.
* **Lack of Integration**: Existing bird dispersal methods are manual, slow, and completely isolated from active aircraft tracking systems.
* **Low Visibility Monitoring**: Airport control towers struggle with runway visual checks during high-traffic schedules or low-visibility weather (fog, heavy rain).
* **High Operator Overhead**: Runway staff must split focus between tracking landing gears, searching runway surfaces, and managing wildlife.

---

## 🎯 Objectives
* **Unified Runway Safety**: Build an integrated safety system that monitors aircraft coordinates while simultaneously safeguarding runways from bird-related risks.
* **Automated Object Detection**: Implement low-latency computer vision models to identify and track planes and birds in the same optical field.
* **Humane & Directed Deterrence**: Deploy non-hazardous directional sound dispersion to clear birds out of dangerous areas without harming wildlife.
* **Real-time Operator Dashboards**: Provide air traffic controllers with immediate alerts, visual evidence logs, and automated incident reporting.

---

## ⚙️ Proposed Methodology
AVISHIELD establishes an automated loops system divided into core stages:

```
[HD Camera Feed] ➔ [Edge AI Object Detection] ➔ [Trajectory & Threat Assessment] ➔ [Deterrent Trigger / Logs]
```

1. **AI-Powered Vision**: Continuous RTSP streams capture the runway safety zone in high-frame rates.
2. **Real-time Bird Detection**: Deep Learning models classify objects and construct localized bounding boxes around flying animals.
3. **Aircraft Movement Tracking**: Visual trackers analyze plane speed and positioning during final descent, landing, and taxiing.
4. **Automated Deterrence**: If a bird crosses into a zone with an approaching aircraft, the system activates directional acoustic scare-sound transmitters.
5. **Event Logging**: Coordinates, video snippets, and weather data are instantly logged to a central database.
6. **Automated Reporting**: Daily logs of runway safety violations and bird activity levels are compiled and emailed to operations leads.

---

## 📐 System Architecture
The system consists of local edge nodes placed along the runway that report back to the Central Airport Control Station.

```
       +------------------+         +------------------+
       | Runway IP Camera |         | Thermal Camera   |
       +--------+---------+         +--------+---------+
                |                            |
                +-------------+--------------+
                              | RTSP Stream
                              v
                   +---------------------+
                   | Edge AI System      |
                   | (YOLO + ByteTrack)  |
                   +----------+----------+
                              | TCP/IP Alert
                              v
                +-----------------------------+
                | Central Airport Control St. |
                | Dashboard Interface         |
                +-------------+---------------+
                              |
                     +--------+--------+
                     v                 v
          +-------------------+   +--------------------+
          | Speaker Deterrent |   | Event Logging DB   |
          | (Acoustic Relays) |   | (Automated Reports)|
          +-------------------+   +--------------------+
```

For more detailed block diagrams and waveform processing details, please check the [System Design Document](docs/Documentation/SystemDesign.md).

---

## 🛠️ Technology Stack

<div align="left">

* **Core Domains**: 
  ![Artificial Intelligence](https://img.shields.io/badge/Artificial_Intelligence-02A8F3?style=flat-square&logo=brainz&logoColor=white)
  ![Computer Vision](https://img.shields.io/badge/Computer_Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
* **Embedded & Edge Computing**: 
  ![Nvidia Jetson](https://img.shields.io/badge/Nvidia_Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white)
  ![Edge Computing](https://img.shields.io/badge/Edge_Computing-0052FF?style=flat-square&logo=google-cloud&logoColor=white)
* **Programming & Models**: 
  ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
  ![YOLOv8](https://img.shields.io/badge/YOLOv8-YOLO-green.svg)
* **Deployment & Systems**: 
  ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=white)
  ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 💡 Applications
* **Runway Safety**: Real-time intrusion detection prevents landing hazards.
* **Bird Strike Prevention**: Early detection of bird flight lines ensures pilots are warned in advance.
* **Airport Monitoring**: Automates visual verification of runway occupancy.
* **Smart Airport Operations**: Feeds live occupancy and tracking metrics straight into automated traffic routing systems.

---

## 🗺️ Future Development Roadmap

### Phase 1: Simulation & Concept Formulation (Current)
* [x] Draft patent architecture and system workflow configurations.
* [x] Define object classes and train initial models on custom bird datasets.
* [x] Formulate edge system specifications.

### Phase 2: Lab Prototyping
* [ ] Develop I/O controllers to connect the camera feed with acoustic relay modules.
* [ ] Integrate camera arrays with edge computers (Jetson) to measure frames per second (FPS).
* [ ] Code the central console dashboard interface.

### Phase 3: Field Trials & Validation
* [ ] Install prototype cameras at regional airports for environmental evaluations.
* [ ] Calibrate acoustic dispersal ranges under different wind and rain settings.
* [ ] Collect statistical data for civil aviation authorities.

---

## 📂 Repository Structure
```
AVISHIELD/
│
├── README.md                      # Primary project guide
├── LICENSE                        # MIT License document
├── src/                           # Code for detection models and trackers
│   └── README.md
├── hardware/                      # Camera systems and edge mount hardware setup
│   └── README.md
├── research/                      # Mathematics, mathematical modeling, and paper drafts
│   └── README.md
├── assets/                        # Design icons and branding assets
│   ├── README.md
│   └── banner.png                 # Main repository header banner
└── docs/                          # Project libraries and documentations
    ├── AVISHIELD_AIRPORT.pdf      # Detailed project document
    └── Documentation/
        └── SystemDesign.md        # Technical architecture blueprints
```

---

## 👥 Mentor & Team Section

### Project Developers
* **Akash V** - *Deep Learning & Integration* - [GitHub Profile](https://github.com/AKASHAGAR-07)
* **J.K. Dakshata** - *Research & Sensor Coordination* - [GitHub Profile](https://github.com/dakshata-jk)
* **Devanand N** - *Embedded Edge Systems* - [GitHub Profile](https://github.com/devanand-n)
* **Christina Joyce J** - *Biomedical Design & Safety Analysis* - [GitHub Profile](https://github.com/christina-joyce)
* **Gokul Midhun M.N.** - *Firmware & Mechanical Engineering* - [GitHub Profile](https://github.com/gokul-midhun)

### Project Mentor
* **Dr. K. Sakthisudhan** - *Professor & Mentor* - [GitHub Profile](https://github.com/sakthisudhan-k)

### Institution
* **Dr. N.G.P Institute of Technology**
  * Department of Electronics and Communication Engineering (ECE)
  * Kalapatti Road, Coimbatore - 641048, Tamil Nadu, India.
  * Web: [Dr. N.G.P IT Institutional Site](http://www.drngpit.ac.in)

---

## 📢 Research Disclaimer & Intellectual Property Notice
> [!IMPORTANT]
> **Research Status**: AVISHIELD is an ongoing innovation project under active design and formulation. Mathematical equations, architectures, and theoretical designs presented are the property of the inventors.
>
> **Intellectual Property**: The hardware diagrams, sensor arrays, and algorithms related to AVISHIELD are subject to patent filings. Contact the authors or the Technology Transfer Office at Dr. N.G.P Institute of Technology for licensing or integration requests.

---

## 📄 License
This repository is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details. 
*Note: The MIT license covers the code, blueprints, and designs in this repository. All physical inventions are subject to patent filings.*

---

### 🏷️ GitHub Topics
`airport-safety` • `computer-vision` • `artificial-intelligence` • `edge-computing` • `yolov8` • `bytetrack` • `embedded-systems` • `smart-airports` • `wildlife-deterrence` • `runway-monitoring`
