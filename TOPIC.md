| TOPICS | PARADIGM | LAB | IMPACT | FEASIBILITY | STATUS |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision** | Public Safety / Deep Learning (Computer Vision) | `--` | 5/5 | 5/5 | **Selected** |
| **Motorcycle Helmet Violation Detection and License Plate Recognition Using YOLOv8 and OCR** | Traffic Enforcement / Object Detection & OCR | `--` | 2/5 | 4/5 | Evaluated (Not Selected) |
| **DocuTrack NU: Web-Based School Document Request and Tracking System** | Web Programming / Information Systems (PHP & MySQL) | `--` | 3/5 | 0/5 | Not Evaluated (Completed Prior Course Project) |
---

## 1. Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision *(Selected Thesis Topic)*

- **Idea:** A real-time computer vision and crowd management system powered by **CSRNet (Congested Scene Recognition Network)** that generates pixel-level density maps to count people in high-traffic university hallways and canteens, triggers automated overcrowding alerts, and assists with emergency crowd dispersal and containment, while applying real-time face blurring before frame analysis to protect individual privacy.
- **Problem it addresses:** High foot traffic in enclosed university hallways and canteens creates severe bottlenecks during peak class transitions, campus events, and emergencies (such as fires, earthquakes, or natural disasters). Passive CCTV recordings alone cannot quantify crowd buildup in real time, warn staff before dangerous congestion occurs, split crowds across safer/faster routes, or guide users on how to contain congestion during emergencies.
- **Closest existing work:**
  - *Bounding-box object detectors (e.g., YOLO, Faster R-CNN):* Perform well in sparse scenes, but accuracy degrades significantly in dense crowds due to severe person-to-person occlusion and overlapping heads.
  - *CSRNet (Li et al., CVPR):* Uses a VGG-16 front-end with dilated convolutional layers in the back-end to estimate continuous crowd density maps in congested scenes without relying on individual bounding-box detection.
- **Data needed:**
  - Public benchmark datasets for pre-training, ablation, and baseline validation (e.g., **ShanghaiTech Part A & Part B**, **UCF-QNRF**, or **Mall Dataset**).
  - Custom campus video frames and images captured from university hallways and canteens across varying occupancy levels (low, moderate, and peak congestion), annotated with head-center point coordinates and passed through automated real-time face blurring so individuals are counted rather than identified.
- **Compute needed:** Python, PyTorch (CSRNet architecture), OpenCV (video stream capture, frame preprocessing, and real-time face blurring), NumPy/SciPy (Gaussian kernel ground-truth density map generation), routing/graph logic (e.g., shortest/safest path calculation), and Google Colab GPU or a local CUDA-enabled GPU for training, evaluation, and FPS benchmarking.
- **Biggest risk:**
  - *Privacy and individual consent:* Recording people in university hallways and canteens raises data privacy and consent concerns. **Mitigation:** Apply automated real-time face detection and blurring on frames so the system counts people and estimates spatial density without identifying individuals or storing facial identities.
  - *Lighting, occlusion, and camera-angle variance:* Changes in canteen/hallway lighting, camera elevation, and crowd surges can affect count accuracy or real-time speed. **Mitigation:** Use data augmentation (brightness/contrast variation, scale jitter), benchmark against detection baselines, and tune frame sampling/resolution for real-time responsiveness.
  - *Emergency routing and alert reliability:* Incorrect route suggestions or delayed emergency notifications during high-stress events could worsen bottlenecks. **Mitigation:** Clearly scope routing, emergency notification triggers, and user-friendly containment guidance as structured modules tested against simulated congestion scenarios, with human/marshal oversight.
* **Team interest:** 5/5 | **Feasibility:** 5/5
* **Proposal File:** `docs/proposals/Crowd-Density-Proposal.txt`

---

## 2. Motorcycle Helmet Violation Detection and License Plate Recognition Using YOLOv8 and OCR *(Alternative Proposal)*

- **Idea:** An automated traffic monitoring pipeline combining **YOLOv8** for real-time motorcycle and rider helmet detection with **Optical Character Recognition (OCR)** (such as PaddleOCR or EasyOCR) to extract license plate numbers from unhelmeted riders.
- **Problem it addresses:** Manual enforcement of motorcycle helmet laws by campus security or traffic enforcers is inconsistent, labor-intensive, and prone to human oversight during rush hours.
- **Closest existing work:** Automated number plate recognition (ANPR) systems and multi-stage YOLO + OCR violation detection pipelines deployed on public roadways.
- **Data needed:** Annotated roadway and campus-gate images/videos containing motorcycles, riders with and without helmets, and clearly visible license plates under varying speeds and lighting conditions.
- **Compute needed:** Python, Ultralytics YOLOv8, OpenCV, PaddleOCR/EasyOCR, and Google Colab GPU for training and testing detection/OCR models.
- **Biggest risk:** Motion blur and low camera resolution on moving motorcycles, which frequently causes OCR character misreads on small or angled license plates, alongside limited campus-specific traffic volume compared to public highways.
- **Team interest:** 2/5 | **Feasibility:** 4/5
- **Proposal File:** `docs/proposals/Helmet-Detection-Proposal.txt`

---

## 3. DocuTrack NU: Web-Based School Document Request and Tracking System *(Prior Team Project Reference)*

- **Idea:** A full-stack web application built for **National University-Laguna** that allows current students, graduates, and alumni to submit online requests for academic documents (such as Certificates of Enrollment, Good Moral Character, and Transcript of Records), preview fees and processing times, and monitor progress via unique tracking numbers, paired with a role-based Registrar Dashboard for verification, status updates, and pickup scheduling.
- **Problem it addresses:** Manual school document requests require physical queuing, provide limited visibility into processing progress or fees beforehand, and complicate registrar workflows when separating standard student requests from alumni requests requiring identity verification.
- **Closest existing work:** University registrar portals, online ticketing trackers, and standard CRUD-based document management systems.
- **Data needed:** Relational records covering requester profiles (student/alumni classification, student numbers, graduation details), document types and fee schedules, request status logs, and hashed registrar administrator credentials.
- **Compute needed:** Standard web development stack **HTML5**, **CSS3 (Flexbox/Grid/Bootstrap)**, **JavaScript** (client-side validation, dynamic table filtering, and dashboard charts), **PHP** (server-side validation, session authentication, and PDO/SQL CRUD transactions), and a **MySQL** relational database (`requests`, `request_history`, and `admin_users`).
- **Biggest risk:** Maintaining status-history consistency across separate student and alumni verification workflows, plus operational limitations such as lack of automated university-record verification, online payment processing, or automated email/SMS notifications.
- **Team interest:** 2/5 | **Feasibility:** 0/5
- **Reference Documentation:** `WP_BSCS241A_GroupDocuTrackers_DocuTrackNU_Documentation_2.pdf` *(Completed Web Programming Final Project)*

---

## 4. Defense Justification: Why CSRNet Crowd Density Estimation Was Selected

When evaluated alongside the alternative proposals and prior team work, **Real-Time Crowd Density Estimation** provides stronger thesis-level research rigor, direct campus safety utility, and deeper technical scope:

1. **Higher Computer Vision Complexity & Benchmarking Value:** Unlike standard CRUD web systems (`DocuTrack NU`) or bounding-box classification (`Helmet Detection`), CSRNet tackles continuous density-map regression in heavily occluded crowds, allowing direct experimental comparison between CSRNet density estimation and object-detection counting baselines using **MAE** (Mean Absolute Error), **MSE** (Mean Squared Error), and **FPS** (Frames Per Second).

2. **Immediate Real-World Campus Safety & Emergency Value:** Overcrowding in university hallways and canteens occurs regularly and becomes critical during events or natural disasters, directly supporting safer, faster routing, crowd splitting, emergency alerts, and containment guidance.

3. **Clear Software Engineering & Usability Scope:** Beyond model inference, the project supports modular engineering, combining privacy blurring, threshold alerts, crowd distribution across routes, rapid emergency notifications, and an intuitive, easy-to-follow user interface.

---

## 5. Planned System Architecture & Future Scope

To ensure the system works as a practical safety tool rather than a standalone counting script, the architecture is planned around these core capabilities:

1. **Privacy-Preserving Video & Face-Blurring Stage:** Processes incoming video frames and applies face blurring so the system counts people without identifying individuals, addressing consent and privacy concerns.

2. **CSRNet Crowd Density & Counting Engine:** Estimates crowd density maps and headcounts across monitored university hallways and canteens, comparing performance against simpler object-detection counting approaches.

3. **Overcrowding Detection & Emergency Response:** Monitors crowd limits, triggers alerts when overcrowding occurs, supports rapid emergency service notification during critical emergencies, and guides users on how to contain overcrowding.

4. **Crowd Splitting, Safe Routing & Usable Interface *(To-Do's Under Development)*:**
   - Determine safer and faster routes when emergency overcrowding is detected and split/distribute crowd flow across alternative paths to reduce bottlenecks.
   - Present clear, non-confusing visual alerts, containment steps, and route guidance so users and responders can act quickly.

---

## 6. Proof of Concept (POC) Plan

The team will build a Proof of Concept (POC) to test feasibility, evaluate model behavior, and identify limitations before full implementation:

- **Milestone 1 – Privacy Blurring & Dataset Prep:** Verify automated face blurring on sample hallway/canteen footage and prepare initial annotated crowd test samples.
- **Milestone 2 – CSRNet vs. Object-Detection Counting Experiment:** Run a baseline CSRNet prototype alongside a simpler detection-based counter, recording **MAE**, **MSE**, and **FPS** to compare accuracy and speed.
- **Milestone 3 – Alert, Routing & Interface Prototype:** Demonstrate crowd threshold alerts, sample safe-route splitting logic, and a clear, user-friendly interface on test scenarios.
