# LABORATORY ACTIVITIES
This section tracks the team's laboratory exercises and deliverables throughout the course.

| LAB | PARADIGM | FOLDER | STATUS |
|------|----|-----------|----------|
| TO BE UPDATED | To be determined | To be added | Pending |

_Laboratory entries will be updated as activities are assigned, completed, and reviewed._

# SELECTED THESIS TOPIC

## Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision

**Status:** Selected & Approved for Initial Prototyping  
**Proposal Document:** `docs/proposals/Crowd-Density-Proposal.txt`  
**Alternative Considered:** *Motorcycle Helmet Violation Detection and License Plate Recognition Using YOLOv8 and OCR* (`docs/proposals/Helmet-Detection-Proposal.txt`)

---

## 1. Overview: What We Are Building
High foot traffic in university hallways and canteens frequently leads to severe congestion during peak class transitions, campus events, and emergencies such as fires or natural disasters. 

This project proposes a **real-time crowd density estimation and emergency crowd management system** tailored for high-density campus environments. Using live video feeds, the system estimates headcounts, detects dangerous overcrowding thresholds, and assists campus personnel and students with real-time alerts and safe dispersal guidance—while strictly preserving individual privacy.

---

## 2. System Methodology: How It Works
To achieve accurate crowd analysis without compromising student privacy or real-time performance, the system follows a four-stage pipeline:

1. **Privacy-First Video Preprocessing:** Live video frames undergo automated real-time face detection and Gaussian blurring before analysis. Because the system's sole purpose is crowd counting and spatial flow analysis—not facial recognition—no personally identifiable facial data is stored or displayed.
2. **Density Map Generation (CSRNet):** Instead of traditional bounding-box object detectors (which struggle when people overlap in dense crowds), the system uses **CSRNet (Congested Scene Recognition Network)** to generate pixel-level crowd density maps and accurate headcounts.
3. **Threshold Monitoring & Overcrowding Alerts:** Each monitored hallway or canteen zone is assigned a safe capacity threshold. When estimated density exceeds safe limits, the system triggers immediate overcrowding alerts.
4. **Emergency Response & Crowd Guidance *(Planned Core Features)*:**
   - **Dynamic Safe Routing:** Computes and recommends faster, less congested alternative pathways to split and disperse foot traffic when emergency overcrowding is detected.
   - **Automated Emergency Dispatch:** Sends rapid notifications to campus security or emergency services during critical circumstances.
   - **Actionable Containment Guidance:** Displays clear, user-friendly visual instructions to help staff and students manage bottlenecks safely without confusion.

---

## 3. Topic Justification
After evaluating both thesis proposals (`Crowd-Density-Proposal.txt` and `Helmet-Detection-Proposal.txt`), the team selected **Real-Time Crowd Density Estimation** for the following reasons:

* **Direct Campus Impact & Safety Value:** Overcrowding in enclosed hallways and canteens presents an immediate, recurring safety hazard for students and faculty, especially during natural disasters or emergency evacuations.
* **Technical Depth in Computer Vision:** Unlike standard bounding-box detection (such as YOLOv8 for helmets and plates), density estimation using CSRNet addresses the harder computer vision challenge of severe occlusion in tightly packed crowds, allowing meaningful benchmarking against simpler detection-based baselines.
* **Feasible Data Collection with Ethical Safeguards:** Campus hallways and canteens provide accessible real-world testing environments, while real-time face blurring directly resolves privacy and consent concerns.

---

## 4. Proof of Concept (POC) Scope
Before full-scale deployment, the team will build a Proof of Concept (POC) to validate technical feasibility and identify system limitations. The POC will cover:

* **Privacy Pipeline Prototype:** Implementing real-time face blurring on sample hallway and canteen footage.
* **CSRNet Baseline & Comparison:** Training/testing CSRNet on annotated crowd datasets and benchmarking its counting accuracy (MAE/MSE) and frame rate (FPS) against standard object-detection counting methods.
* **Threshold Alert Simulation:** Demonstrating real-time density counting and automated overcrowding alerts on recorded video feeds.
* **UI & Routing Wireframes:** Designing an intuitive interface prototype for displaying density levels, overcrowding warnings, and suggested dispersal routes.
