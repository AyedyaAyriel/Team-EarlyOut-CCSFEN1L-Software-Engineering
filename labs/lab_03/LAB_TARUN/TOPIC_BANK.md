## Lab 03: Deep learning and computer vision (2026-12-19)

**IDEA:** Apply transfer learning and spatial density estimation to build a privacy-preserving, real-time crowd density monitoring system for university hallways and canteens (using CSRNet with face blurring, density heatmaps, and overcrowding alerts), while auditing models against background shortcuts and low-resolution artifacts.

**PROBLEM ADDRESSES:** University hallways and canteens experience congestion spikes that are hard to track consistently, and naive classifiers fine-tuned on small or low-resolution datasets can look strong in validation (our ResNet-18 transfer-learning run reached 0.891 macro F1 vs. 0.643 from scratch on 900 training images) yet fail under domain shifts or background shortcuts, such as an `airplane` on a blue sky being predicted as `ship`. The gap is deploying vision models without checking shortcut reliance, resolution limits, or privacy safeguards.

**CLOSEST EXISTING WORK:** (1) Yosinski et al., "How transferable are features in deep neural networks?" (2014), on layer-wise transferability. (2) Li, Zhang, and Chen, "CSRNet: Dilated Convolutional Neural Networks for Understanding the Highly Congested Scenes" (2018), for congested crowd density maps; alongside Sagawa et al. (2020) on spurious background correlations.

**DATA NEEDED:** Custom/approved hallway and canteen image/video sequences with point or density annotations (plus consent/anonymization controls), paired initially with the CIFAR-10 subset (1,200 images across 3 classes, 32x32, research use, Krizhevsky 2009) used for the Lab 03 baseline. Verify institutional ethics and dataset licenses before collection.

**COMPUTE NEEDED:** Colab GPU or local CUDA-enabled GPU for training and real-time inference. Our CPU baseline took 1,173 s for transfer learning and 1,981 s for training from scratch (8 epochs each), which is impractical for iterative thesis experiments.

**BIGGEST RISK:** Domain shift, occlusion, and lighting/camera-angle changes between training scenes and live hallways/canteens, compounded by low-resolution inputs and lack of ground-truth shortcut labels, which can degrade count accuracy or cause false overcrowding alerts.

**Team interest (1-5): 5**    **Feasibility (1-5): 4**