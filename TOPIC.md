| TOPICS | PARADIGM | LAB | IMPACT | FEASIBILITY | STATUS |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision** | Public Safety / Deep Learning (Computer Vision) | `--` | 2/5 | 5/5 | **Selected** |
| **Motorcycle Helmet Violation Detection and License Plate Recognition Using YOLOv8 and OCR** | Traffic Enforcement / Object Detection & OCR | `--` | 3/5 | 4/5 | Evaluated (Not Selected) |

---

## 1. Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision *(Selected Thesis Topic)*

* **Idea:** A real-time computer vision and crowd management system powered by **CSRNet (Congested Scene Recognition Network)** that generates pixel-level density maps to count people in crowded university hallways and canteens, triggers automated overcrowding alerts, and assists with emergency crowd dispersal, while applying real-time face blurring to protect individual privacy.
* **Problem it addresses:** High foot traffic in enclosed university hallways and canteens creates severe bottlenecks during peak class transitions, campus events, and emergencies (such as fires, earthquakes, or medical incidents). Existing campus CCTV setups only record passive video footage; they cannot automatically measure crowd buildup, warn staff before dangerous congestion occurs, or guide people toward safer, less crowded exits during an emergency.
* **Closest existing work:**
  * *Bounding-box object detectors (e.g., YOLO, Faster R-CNN):* Effective in sparse scenes, but accuracy degrades heavily in dense crowds due to severe person-to-person occlusion and overlapping heads.
  * *CSRNet (Li et al., CVPR):* Uses a VGG-16 front-end with dilated convolutional layers in the back-end to estimate continuous crowd density maps in heavily congested scenes without relying on individual bounding-box detection.
* **Data needed:**
  * Public benchmark datasets for pre-training and baseline validation (e.g., **ShanghaiTech Part A & Part B**, **UCF-QNRF**, or **Mall Dataset**).
  * Custom campus video/image frames captured from university hallways and canteens across varying occupancy levels (low, moderate, and peak congestion), annotated with head-center point coordinates and processed through an automated face-blurring pipeline prior to dataset storage.
* **Compute needed:** Python, PyTorch (CSRNet architecture), OpenCV (video stream processing & real-time face blurring), NumPy/SciPy (Gaussian kernel density map generation), and Google Colab GPU / local CUDA-enabled GPU for model training and FPS benchmarking.
* **Biggest risk:**
  * *Privacy and ethical consent:* Capturing footage of students and staff raises data privacy concerns. **Mitigation:** Implement automated real-time face detection and Gaussian blurring on all incoming frames so no personally identifiable facial features are stored, logged, or displayed strictly limiting the system to anonymous headcount and spatial density estimation.
  * *Lighting and camera-angle variance:* Changes in indoor canteen lighting and camera elevation can skew density predictions. **Mitigation:** Apply data augmentation (brightness/contrast jitter, perspective scaling) and fine-tune on multi-angle campus footage.
* **Team interest:** 2/5 | **Feasibility:** 5/5
* **Proposal File:** `docs/proposals/Crowd-Density-Proposal.txt`

---

## 2. Motorcycle Helmet Violation Detection and License Plate Recognition Using YOLOv8 and OCR *(Alternative Proposal)*

* **Idea:** An automated traffic monitoring pipeline combining **YOLOv8** for real-time motorcycle and rider helmet detection with **Optical Character Recognition (OCR)** (such as PaddleOCR or EasyOCR) to extract license plate numbers from unhelmeted riders.
* **Problem it addresses:** Manual enforcement of motorcycle helmet laws by campus security or traffic enforcers is inconsistent, labor-intensive, and prone to human oversight during rush hours.
* **Closest existing work:** Standard automated number plate recognition (ANPR) systems and multi-stage YOLO + CRNN/Tesseract violation detection pipelines deployed on public roadways.
* **Data needed:** Annotated roadway and campus-gate images/videos containing motorcycles, riders with and without helmets, and clearly visible license plates under varying speeds and lighting conditions.
* **Compute needed:** Python, Ultralytics YOLOv8, OpenCV, PaddleOCR/EasyOCR, and Google Colab GPU for training custom detection weights.
* **Biggest risk:** Motion blur and low camera resolution on fast-moving motorcycles, which frequently causes OCR character misreads on small or angled license plates, alongside limited campus-specific traffic volume compared to public highways.
* **Team interest:** 3/5 | **Feasibility:** 4/5
* **Proposal File:** `docs/proposals/Helmet-Detection-Proposal.txt`

---

## 3. Defense Justification: Why CSRNet Crowd Density Estimation Was Selected

When evaluated side-by-side against the helmet violation proposal, **Real-Time Crowd Density Estimation** provides stronger academic rigor, direct campus utility, and clearer software engineering scope:

1. **Higher Computer Vision Complexity & Benchmarking Value:** Helmet detection relies on standard bounding-box classification, whereas CSRNet solves a harder regression problem (mapping dense crowds with heavy occlusion into continuous density maps). This enables rigorous empirical comparison between density-map regression (CSRNet) and detection-based counting baselines (e.g., YOLO) using standard metrics (**MAE** – Mean Absolute Error, **MSE** – Mean Squared Error, and **FPS** – Frames Per Second).
2. **Immediate Real-World Campus Safety Impact:** Overcrowding in hallways and canteens affects the entire student body daily and directly addresses emergency preparedness during natural disasters or evacuations, an urgent institutional priority highlighted during advisor consultation.
3. **Clear Software Engineering System Expansion:** Beyond raw model inference, the problem naturally extends into a complete software system featuring threshold alerting, multi-zone capacity tracking, emergency notification triggers, and safe route recommendations.

---

## 4. Planned System Architecture & Future Scope

To ensure the system functions as an end-to-end safety tool rather than a standalone counting script, the architecture is structured into four modules:

1. **Privacy-Preserving Ingestion Layer:** Reads live camera feeds and immediately applies real-time face blurring before frame processing or visualization.
2. **CSRNet Inference & Density Engine:** Computes real-time headcounts and spatial heatmaps per monitored zone (e.g., *Main Canteen*, *North Hallway*).
3. **Overcrowding Alert & Emergency Trigger Module:** Compares live density against predefined zone capacity limits; triggers visual/audio dashboard warnings and prepares rapid emergency alerts when critical thresholds are breached.
4. **Crowd Dispersal & Safe Routing *(Under Development / Potential To-Do's)*:**
   * Compute and recommend safer, faster alternative pathways to split and redirect foot traffic away from congested zones during emergencies.
   * Provide clear, step-by-step crowd containment and evacuation guidance through a user-friendly interface for campus marshals and students.

---

## 5. Proof of Concept (POC) Plan

The team will build an initial Proof of Concept to validate technical feasibility prior to full system development:

* **Milestone 1 – Privacy Filter Verification:** Demonstrate real-time face blurring on sample hallway/canteen video clips with minimal latency overhead.
* **Milestone 2 – Baseline vs. CSRNet Benchmark:** Evaluate a pretrained/fine-tuned CSRNet model against a standard object-detection counter on test crowd images, documenting MAE, MSE, and inference speed (FPS).
* **Milestone 3 – Live Threshold Alert Demo:** Run a working prototype on recorded high-density video that updates live headcounts, renders a density heatmap, and triggers an overcrowding alert when a simulated capacity limit is exceeded.
