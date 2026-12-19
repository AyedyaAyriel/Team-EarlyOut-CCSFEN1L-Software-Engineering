## Lab 03: Deep learning and computer vision (2026-12-19)


**IDEA:** Test whether a transfer-learned image classifier relies on background shortcuts instead of the object, and whether training with background-randomized augmentation makes it more robust when labeled data is scarce.

**PROBLEM ADDRESSES**: Small teams (for example farmers, clinics, or local schools) often have only a few hundred labeled images, so they fine-tune a pretrained model, and it can look accurate on validation (ours reached 0.891 macro F1 with 900 training images) while failing when the background changes. In our error analysis, an airplane on a blue sky was predicted as "ship", which suggests the model used the background. The gap is that nobody checks for this before deploying.

**CLOSEST EXISTING WORK**: (1) Yosinski et al., "How transferable are features in deep neural networks?" (2014), on which layers transfer well. (2) Sagawa et al., "Distributionally Robust Neural Networks" (2020), which uses the Waterbirds dataset to study background shortcuts.

**DATA NEEDED**: CIFAR-10 (60,000 images, 32x32, free for research use, cite Krizhevsky 2009), which we already used as a 1,200-image subset. Later we would add a dataset with known backgrounds such as Waterbirds, or our own photos. Check each license before use.
Compute needed: Colab with a free GPU. Our CPU run took about 20 minutes for the transfer model and 33 minutes for the scratch model (8 epochs each), which is too slow for many experiments.

**BIGGEST RISK**: CIFAR-10 has no background masks and the images are tiny and blurry, so we may not be able to prove that the background caused the errors, and the results may not carry over to real, higher-resolution photos.

**Team interest (1-5): 4**    **Feasibility (1-5): 4**
