# CCSFEN1L SOFTWARE ENGINEERING

**Proposed Thesis:** Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision

This repository holds Team EarlyOut's laboratory work, proposal artifacts, and proof-of-concept spike for **CCSFEN1L Software Engineering (2nd Term, A.Y. 2026-2027).**

## Repository Development
> The repository is currently used primarily for documentation, proposal development, and laboratory activities.
Python environment setup, dependency installation, and automated test commands will be added once the proof-of-concept implementation and its dependencies are established.

# Team EarlyOut

| MEMBER | ROLE | BACKUP |
|--------|-------|-------|
| Ija Iriel Tarun | Project Lead (Scrum Master) & QA | Zet Emerson |
| Zet Emerson Kagahastian | Technical Lead (Architect) | Rovee Supena |
| Rovee Supena | Research Lead & Data Lead | Zet Emerson |

# GETTING STARTED
```
git clone https://github.com/AyedyaAyriel/Team-EarlyOut-CCSFEN1L-Software-Engineering.git
cd Team-EarlyOut-CCSFEN1L-Software-Engineering

```

# REPOSITORY LAYOUT

```
Team-EarlyOut-CCSFEN1L-Software-Engineering/
│
├── README.md
├── CHARTER.md
├── TOPIC.md
│
├── docs/
│   ├── proposals/
│   │   ├── Helmet-Detection-Proposal.txt
│   │   └── Crowd-Density-Proposal.txt
│   │
│   ├── requirements/
│   ├── architecture/
│   └── testing/
│
└── labs/
```

# DIRECTORY DESCRIPTION
| DIR / FILE | DESCRIPTION |
|------------|-------------|
| README.md | Main repository documentation and project overview. |
| CHARTER.md | Team structure, responsibilities, and working agreements. |
| TOPIC.md | Overview and justification of the selected thesis topic. |
| docs/proposals/ | Contains the team's proposed thesis topics. |
| docs/requirements/ | Contains system requirements, user stories, and specifications. |
| docs/architecture/ | Contains architecture diagrams, design decisions, and technical documentation. |
| docs/testing/ | Contains test plans, test cases, and evaluation results. |
| labs/ | Contains laboratory exercises, activities, and their corresponding outputs. |

## THESIS PROPOSALS
The team is currently considering two potential research projects:

### 1. Motorcycle Helmet Violation Detection and License Plate Recognition Using YOLOv8 and OCR
This proposed project explores the use of computer vision to identify motorcycle riders who are not wearing helmets and recognize their license plate numbers. The system will investigate YOLOv8 for object detection and Optical Character Recognition (OCR) for extracting license plate information.

**Main research focus:**
- Motorcycle and helmet detection.
- Identification of helmet violations.
- License plate recognition using OCR.
- Evaluation of detection accuracy and processing speed.

**Proposal file:** `docs/proposals/Helmet-Detection-Proposal.txt`

---

### 2. Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision
This proposed project explores the use of computer vision to estimate the number of people in high-traffic university hallways and canteens, particularly during peak hours, campus events, and emergencies such as natural disasters. The system will investigate CSRNet for crowd density estimation and compare its performance with simpler object-detection-based counting methods. To address data privacy and consent concerns, the system will apply real-time face blurring to ensure individuals are counted without being identified.

**Main research focus:**
- Privacy-preserving crowd image collection (with automated face blurring) and annotation.
- People counting and density estimation using CSRNet.
- Comparison of different counting approaches.
- Crowd limit monitoring and real-time overcrowding alert generation.
- Evaluation of counting accuracy and processing speed.

**Potential To-Do's (Under Consideration):**
- Compute and recommend safe, fast alternative routes to split and disperse foot traffic when emergency overcrowding is detected.
- Automatically notify or contact emergency services as quickly as possible during critical emergency events.
- Provide actionable crowd-containment guidance to help users and staff manage bottlenecks during emergencies.
- Design a clear, user-friendly interface so users can easily understand alerts and follow routing instructions without confusion.

**Proposal file:** `docs/proposals/Crowd-Density-Proposal.txt`

---

*The final research topic will be determined after the team evaluates both proposals.*

# LABORATORY ACTIVITIES
This section tracks the team's laboratory exercises and deliverables throughout the course.

| LAB | PARADIGM | FOLDER | STATUS |
|------|----|-----------|----------|
| TO BE UPDATED | To be determined | To be added | Pending |

_Laboratory entries will be updated as activities are assigned, completed, and reviewed._

# PROOF OF CONCEPT
The team plans to develop a proof of concept (POC) to demonstrate the feasibility of the selected research topic.
The POC will serve as an initial implementation used to test the proposed technologies, evaluate their capabilities, and identify possible technical limitations.

Depending on the selected topic, the POC may include:
- A basic computer vision model.
- Initial dataset preparation and testing.
- Object detection or crowd counting experiments.
- Preliminary performance evaluation.
- A simple demonstration of the proposed system.

The scope and implementation details will be finalized after the thesis topic has been selected.
