# CCSFEN1L SOFTWARE ENGINEERING

**Proposed Thesis:** *Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision*

This repository holds Team EarlyOut's laboratory work, proposal artifacts, and proof-of-concept spike for **CCSFEN1L Software Engineering (2nd Term, A.Y. 2026-2027).**

# Team EarlyOut

| MEMBER | ROLE | BACKUP |
|--------|-------|-------|
| Ija Iriel Tarun | Project Lead (Scrum Master) & QA | Zet Emerson |
| Zet Emerson Kagahastian | Technical Lead (Architect) | Rovee Supena |
| Rovee Supena | Research Lead & Data Lead | Zet Emerson |

## Team Responsibilities
All members are expected to participate in discussions, contribute to deliverables, review one another's work, and communicate project concerns.

- **Project Lead (Scrum Master)**: Coordinates team activities, monitors project progress, manages tasks, and ensures that deliverables meet the required standards.
- **Technical Lead (Architect)**: Oversees technical decisions, system architecture, technology selection, and implementation standards.
- **Research Lead & Data Lead**: Handles research documentation, dataset collection, data preparation, literature review, and evaluation of research findings.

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

**1. Motorcycle Helmet Violation Detection and License Plate Recognition Using YOLOv8 and OCR**
This proposed project explores the use of computer vision to identify motorcycle riders who are not wearing helmets and recognize their license plate numbers.

*The system will investigate YOLOv8 for object detection and Optical Character Recognition (OCR) for extracting license plate information.*

### Main research focus:

- Motorcycle and helmet detection.
- Identification of helmet violations.
- License plate recognition using OCR.
- Evaluation of detection accuracy and processing speed.

**Proposal file:** docs/proposals/Helmet-Detection-Proposal.txt

**2. Real-Time Crowd Density Estimation in University Hallways and Canteens Using CSRNet and Computer Vision**
This proposed project explores the use of computer vision to estimate the number of people in university hallways and canteens.

*The system will investigate CSRNet for crowd density estimation and compare its performance with simpler object-detection-based counting methods.*

### Main research focus:

- Crowd image collection and annotation.
- People counting and density estimation.
- Comparison of different counting approaches.
- Crowd limit monitoring and alert generation.
- Evaluation of counting accuracy and processing speed.


### To do's (for now)
- Make our project create safe and fast routes if our project detects emergency overcrowdment.

- Make our project automatically call emergency services when our project detects emergency circumstances as fast as possible.

- Make our project guide users on how to contain overcrowdment when emergency arises.

- Make our project user friendly so that other users will not be confused on how our project works.


**Proposal file:** docs/proposals/Crowd-Density-Proposal.txt

*The final research topic will be determined after the team evaluates both proposals.*

# GETTING STARTED
```
git clone https://github.com/AyedyaAyriel/Team-EarlyOut-CCSFEN1L-Software-Engineering.git
cd Team-EarlyOut-CCSFEN1L-Software-Engineering

```

## Repository Development
The repository is currently used primarily for documentation, proposal development, and laboratory activities.
Python environment setup, dependency installation, and automated test commands will be added once the proof-of-concept implementation and its dependencies are established.

# HOW WE WORK
Team EarlyOut follows a collaborative development approach based on Software Engineering principles.
Our working agreements include:
- **Task Assignment:** Tasks are distributed according to each member's responsibilities and current workload.
- **Version Control:** Git and GitHub are used to manage files, track changes, and maintain project history.
- **Communication:** Members coordinate through group discussions and provide updates about assigned tasks.
- **Documentation:** Research findings, design decisions, and project progress are documented in the repository.
- **Code Review:** Changes to the project should be reviewed by another team member before being integrated into the main branch.
- **Quality Assurance:** Project outputs are checked for correctness, completeness, and compliance with project requirements.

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

# USE OF AI TOOLS
AI-assisted tools may be used during the development of this project to support research, brainstorming, documentation, debugging, and understanding technical concepts.

The team will use AI tools responsibly by:

- Reviewing and verifying AI-generated information.
- Understanding the code and documentation produced with AI assistance.
- Avoiding the submission of unverified AI-generated results as actual experimental findings.
- Maintaining transparency regarding AI assistance when required.
- Ensuring that final project decisions and deliverables are reviewed and understood by the team.

AI tools will serve as development and learning assistants rather than replacements for the team's own research, analysis, and implementation.