<picture>
  <source media="(max-width: 650px)" srcset="assets/research-mobile.svg">
  <img width="100%" src="assets/research.svg" alt="Mudasir Hussain Bhat — PhD Researcher in Artificial Intelligence, Computer Vision and Industrial Intelligence">
</picture>

<p align="center">
  <a href="https://listenmudasir.github.io/"><strong>Academic&nbsp;homepage</strong></a>&nbsp; · &nbsp;<a href="https://dblp.org/pid/415/5997.html">DBLP</a>&nbsp; · &nbsp;<a href="https://orcid.org/0009-0004-9464-0064">ORCID</a>
  &emsp;
  <a href="publications.bib">BibTeX</a>&nbsp; · &nbsp;<a href="mailto:listenmudasir@gmail.com">Email</a>&nbsp; · &nbsp;<a href="https://linkedin.com/in/mudasir-hussain-bhat">LinkedIn</a>
</p>

I’m **Mudasir Hussain Bhat**, a PhD student in Computer Science and Information Engineering at **National Taipei University**, Taiwan. I’m a research assistant in the [Intelligent Multimedia Systems Lab](https://imslab.csie.ntpu.edu.tw/), advised by [Prof. Daw-Tung Lin](https://www.csie.ntpu.edu.tw/~dalton/).

My research focuses on **temporal reasoning in vision–language models**. In long videos, the clearest evidence of an action can appear after it ends. I study how models can use persistent changes in a scene to identify the action and recover its start time. My earlier work explored [multi-camera tracking](https://imslab.csie.ntpu.edu.tw/index.php/member) and pedestrian attribute recognition.

## Selected publications

**[TRACE-VL: Change-Aware Vision–Language Modeling for Illegal Waste Dumping Detection and Onset Estimation](https://listenmudasir.github.io/#publications)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
*IEEE/CVF Winter Conference on Applications of Computer Vision* · **WACV 2027** · Accepted

We compare SigLIP 2 embeddings at two time scales and use text descriptions to distinguish activities with similar motion but different outcomes, such as depositing waste and collecting it.

<details>
<summary>Video examples and evaluation</summary>

[![Four video sequences showing a dumping event at 34 seconds, litter collection, a bin being emptied, and previously discarded items.](https://listenmudasir.github.io/images/pubs/tracevl.jpg)](https://listenmudasir.github.io/images/pubs/tracevl.jpg)

In (a), the release begins at 34 s. The frame at 45 s confirms that the bag stayed behind. In (d), the waste was present when the recording began.

On MIVIA-IWDD, video-level detection F1 was 0.788 on the 100-video validation set and 0.405 on the private test set. This gap motivates further work on generalization across scenes.

</details>

**[Boundary-Sensitive Start-Time Estimation with Onset-centric Temporal Detection for Illegal Waste Dumping in Surveillance Video](https://doi.org/10.1109/WACVW68408.2026.00072)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
*WasteVision Workshop* · **WACV 2026** · pp. 637–644

We combine motion cues from VideoMAE features with changes in scene state, then aggregate onset estimates across clips to produce one timestamp.

<details>
<summary>Model architecture and evaluation</summary>

[![VideoMAE encodes multiple clips. Motion features, scene transitions and release cues inform the final onset estimate.](https://listenmudasir.github.io/images/pubs/onset-wacvw26.jpg)](https://listenmudasir.github.io/images/pubs/onset-wacvw26.jpg)

On the IWDD 2026 private test set, the model scored 0.42 F1 for detection and 0.79 D<sub>norm</sub> for localization.

</details>

**[A Region-Aware Multi-modal Framework for Pedestrian Attribute Recognition via CLIP and Graph Neural Networks](https://doi.org/10.1007/978-3-032-04968-1_4)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
*Computer Analysis of Images and Patterns* · **CAIP 2025** · LNCS 15621, pp. 39–52 · [Project](https://github.com/listenmudasir/PAR-2025)

We match full-body and lower-body views to 160 text prompts with CLIP. A graph attention network uses the resulting similarity scores to model dependencies between attributes.

<details>
<summary>Model architecture and evaluation</summary>

[![CLIP embeds two views of a pedestrian and 160 attribute prompts. Their similarity scores feed a graph classifier.](https://listenmudasir.github.io/images/pubs/par-caip25.jpg)](https://listenmudasir.github.io/images/pubs/par-caip25.jpg)

The model achieved 69.8% mean accuracy on the PAR 2025 private test set.

</details>

## Industrial intelligence

As a computer vision intern at the **Industrial Technology Research Institute (ITRI)** in Taiwan, I work on automated optical inspection.

- **[Filter Annotation Refiner](https://github.com/listenmudasir/filter-annotation-refiner)** converts bounding boxes into segmentation masks with SAM 3 and flags uncertain annotations for review.
- **[Filter Inspection](https://github.com/listenmudasir/filter-inspection)** integrates a WideResNet backbone and feature pyramid network with [Robert Lee’s camera interface](https://github.com/RobertLee0522/NIRcam-first) to segment surface defects on water filter cartridges.
- **[Awesome Open Source AOI](https://github.com/listenmudasir/Awesome-OpenSource-AOI)** is an independent directory I curate of third-party inspection tools, with licensing notes and a HALCON capability map.

## Research and teaching resources

- **[CNN Foundations Lab](https://listenmudasir.github.io/cnn-foundations-lab/)** lets students trace a handwritten character through a CNN, inspect activations and compare models trained on different data. [Source and benchmarks](https://github.com/listenmudasir/cnn-foundations-lab)
- **[Temporal leakage in video datasets](https://github.com/listenmudasir/temporal-leakage-aware-data-splitting)** explains how to split sequential images without letting adjacent frames inflate test scores.
