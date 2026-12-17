<img src="./assets/profile.svg" width="100%" alt="Mudasir Hussain Bhat • Computer vision, video understanding and industrial inspection">

<p align="center">
  <a href="https://listenmudasir.github.io/"><strong>Academic homepage</strong></a> &nbsp; · &nbsp;
  <a href="https://listenmudasir.github.io/#publications">Publications</a> &nbsp; · &nbsp;
  <a href="https://linkedin.com/in/mudasir-hussain-bhat">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:listenmudasir@gmail.com">Email</a>
</p>

I’m **Mudasir Hussain Bhat**, a PhD student in Computer Science and Information Engineering at **National Taipei University**, Taiwan. I work as a research assistant in Prof. Daw-Tung Lin’s Intelligent Multimedia Systems Lab and as a computer vision intern at the **Industrial Technology Research Institute (ITRI)**.

I build vision–language models that pinpoint when events begin in long, untrimmed videos. My industrial vision projects cover GigE camera acquisition and pixel-level defect inspection.

## Research

**[TRACE-VL](https://listenmudasir.github.io/#publications) · Accepted at WACV 2027**

A person sets down a bag. Did they leave it behind or pick it back up? We compare the scene before and after the action to identify changes that persist. TRACE-VL combines SigLIP 2 features at two time scales with text-initialized queries to detect illegal dumping and estimate when it began.

**[Boundary-sensitive start-time estimation](https://doi.org/10.1109/WACVW68408.2026.00072) · WACV Workshops 2026, WasteVision**

We combined VideoMAE features, motion cues and changes in scene state to localize short dumping events in untrimmed footage. On the IWDD 2026 private test set, we measured **D<sub>norm</sub> = 0.79** for onset localization and **F1 = 0.42** for detection.

**[Region-aware pedestrian attribute recognition](https://doi.org/10.1007/978-3-032-04968-1_4) · CAIP 2025 · [Project](https://github.com/listenmudasir/PAR-2025)**

We matched full-body and lower-body views against 160 text prompts using CLIP ViT-B/32. A graph attention network modeled relationships between attributes, achieving **69.8% mean accuracy** on the contest’s private test set.

## Industrial machine vision

| Project | How it works |
| --- | --- |
| [Filter Annotation Refiner](https://github.com/listenmudasir/filter-annotation-refiner) | Converts YOLO boxes into polygon masks with SAM 3. A review queue surfaces uncertain masks alongside the source images. |
| [Filter Inspection](https://github.com/listenmudasir/filter-inspection) | Uses WideResNet-50-2 and a feature pyramid network to segment surface defects on water filter cartridges. I integrated the model with [Robert Lee’s camera interface](https://github.com/RobertLee0522/NIRcam-first). |
| [GigE Vision Monitor](https://github.com/listenmudasir/Poe-single-camera) | Streams camera frames through Aravis and GenICam. The PyQt interface tracks foreground coverage and logs changes over time. |
| [Awesome Open Source AOI](https://github.com/listenmudasir/Awesome-OpenSource-AOI) | A directory I curate of 55 third-party projects for automated optical inspection, with licensing notes and a HALCON capability map. |

## Interactive lab and guides

- **[Try CNN Foundations Lab](https://listenmudasir.github.io/cnn-foundations-lab/)** — Draw a character and follow its activations through convolution, pooling and classification in your browser. [Source](https://github.com/listenmudasir/cnn-foundations-lab)
- **[Avoid temporal leakage](https://github.com/listenmudasir/temporal-leakage-aware-data-splitting)** — Learn how to keep adjacent frames and repeated views of the same object from leaking across training and test sets.

<details>
<summary><strong>Technical background and earlier work</strong></summary>

- **Tools** · Python, C++, PyTorch, TensorFlow, OpenCV, Detectron2, MMDetection and FastReID.
- **Multi-camera tracking** · My master’s thesis at NTPU explored tracklet refinement and clustering for cross-camera identity association. I competed in the 2024 AI City Challenge, Track 1.
- **Computational imaging** · I worked on gaze estimation with under-display cameras using SCUNet, MobileViT and geometric modeling. My [noise simulator](https://github.com/listenmudasir/Noise-Simulation) creates paired images for restoration experiments.
- **Teaching** · Teaching assistant for Artificial Neural Networks and Deep Learning at NTPU.
- **Scholarships** · EECS Graduate Scholarship at NTPU and the AICTE PMSSS Undergraduate Merit Scholarship in India.

</details>
