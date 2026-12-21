<picture>
  <source media="(max-width: 650px) and (prefers-reduced-motion: reduce)" srcset="assets/research-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/research.svg">
  <source media="(max-width: 650px)" srcset="assets/research-mobile-motion.svg">
  <img width="100%" src="assets/research-motion.svg" alt="Mudasir Hussain Bhat — PhD Researcher in Artificial Intelligence, Computer Vision and Industrial Intelligence">
</picture>

<p align="center">
  <a href="https://listenmudasir.github.io/"><strong>Academic&nbsp;homepage</strong></a>&nbsp; · &nbsp;<a href="https://dblp.org/pid/415/5997.html">DBLP</a>&nbsp; · &nbsp;<a href="https://orcid.org/0009-0004-9464-0064">ORCID</a>
  &emsp;
  <a href="publications.bib">BibTeX</a>&nbsp; · &nbsp;<a href="mailto:listenmudasir@gmail.com">Email</a>&nbsp; · &nbsp;<a href="https://linkedin.com/in/mudasir-hussain-bhat">LinkedIn</a>
</p>

I’m **Mudasir Hussain Bhat**, an AI researcher and PhD student in Computer Science and Information Engineering at **National Taipei University**, Taiwan. I work with [Prof. Daw-Tung Lin](https://www.csie.ntpu.edu.tw/~dalton/) as a research assistant in the [Intelligent Multimedia Systems Lab](https://imslab.csie.ntpu.edu.tw/).

My research spans **computer vision, multimodal learning, and industrial AI**. I study how models learn from images and language. A recurring question in my work is which visual cues remain reliable when the viewpoint, image quality, or environment changes.

I explored this question in my [master’s thesis on multi-camera tracking](https://listenmudasir.github.io/#projects). Alongside my PhD, I work on automated optical inspection as a computer vision intern at Taiwan’s **Industrial Technology Research Institute (ITRI)**.

## Research and open source

**Multimodal learning** · I combine visual features with language and graph models to reason about relationships between [pedestrian attributes](https://github.com/listenmudasir/PAR-2025). In my work on event localization, I use changes in a scene to distinguish actions that look similar but have different outcomes.

**Computational imaging** · I explore how to recover fine detail from degraded images, particularly for under-display cameras. My projects include [frequency-aware attention for image restoration](https://github.com/listenmudasir/Image-Denosing-) and a [reproducible image degradation pipeline](https://github.com/listenmudasir/Noise-Simulation).

**Industrial machine vision** · I build tools for [segmentation mask refinement](https://github.com/listenmudasir/filter-annotation-refiner) and [surface defect inspection](https://github.com/listenmudasir/filter-inspection). The inspection system uses [Robert Lee’s camera interface](https://github.com/RobertLee0522/NIRcam-first). I also curate an [independent guide to open-source inspection tools](https://github.com/listenmudasir/Awesome-OpenSource-AOI).

## Selected publications

**[TRACE-VL: Change-Aware Vision–Language Modeling for Illegal Waste Dumping Detection and Onset Estimation](https://listenmudasir.github.io/#publications)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
*IEEE/CVF Winter Conference on Applications of Computer Vision* · **WACV 2027** · Accepted

<details>
<summary>Video examples and evaluation</summary>

We compare SigLIP 2 embeddings at two time scales and use text descriptions to distinguish activities with similar motion but different outcomes, such as depositing waste and collecting it.

[![Four video sequences showing a dumping event at 34 seconds, litter collection, a bin being emptied, and previously discarded items.](https://listenmudasir.github.io/images/pubs/tracevl.jpg)](https://listenmudasir.github.io/images/pubs/tracevl.jpg)

In (a), the release begins at 34 s. The frame at 45 s confirms that the bag stayed behind. In (d), the waste was present when the recording began.

On MIVIA-IWDD, video-level detection F1 was 0.788 on the 100-video validation set and 0.405 on the private test set. This gap motivates further work on generalization across scenes.

</details>

**[Boundary-Sensitive Start-Time Estimation with Onset-centric Temporal Detection for Illegal Waste Dumping in Surveillance Video](https://doi.org/10.1109/WACVW68408.2026.00072)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
*WasteVision Workshop* · **WACV 2026** · pp. 637–644

<details>
<summary>Model architecture and evaluation</summary>

We combine motion cues from VideoMAE features with changes in scene state, then aggregate onset estimates across clips to produce one timestamp.

[![VideoMAE encodes multiple clips. Motion features, scene transitions and release cues inform the final onset estimate.](https://listenmudasir.github.io/images/pubs/onset-wacvw26.jpg)](https://listenmudasir.github.io/images/pubs/onset-wacvw26.jpg)

On the IWDD 2026 private test set, the model scored 0.42 F1 for detection and 0.79 D<sub>norm</sub> for localization.

</details>

**[A Region-Aware Multi-modal Framework for Pedestrian Attribute Recognition via CLIP and Graph Neural Networks](https://doi.org/10.1007/978-3-032-04968-1_4)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
*Computer Analysis of Images and Patterns* · **CAIP 2025** · LNCS 15621, pp. 39–52 · [Project](https://github.com/listenmudasir/PAR-2025)

<details>
<summary>Model architecture and evaluation</summary>

We match full-body and lower-body views to 160 text prompts with CLIP. A graph attention network uses the resulting similarity scores to model dependencies between attributes.

[![CLIP embeds two views of a pedestrian and 160 attribute prompts. Their similarity scores feed a graph classifier.](https://listenmudasir.github.io/images/pubs/par-caip25.jpg)](https://listenmudasir.github.io/images/pubs/par-caip25.jpg)

The model achieved 69.8% mean accuracy on the PAR 2025 private test set.

</details>

## Teaching and evaluation

I was a teaching assistant for *Artificial Neural Networks and Deep Learning* at National Taipei University. I also develop interactive lessons and reproducible experiments for students of machine learning.

- [CNN Foundations Lab](https://listenmudasir.github.io/cnn-foundations-lab/) — Draw a character, inspect the network’s activations, and compare models trained on different data. [Code and benchmarks](https://github.com/listenmudasir/cnn-foundations-lab)
- [Data splitting for computer vision](https://github.com/listenmudasir/temporal-leakage-aware-data-splitting) — Reproduce an experiment in which a classifier achieves perfect accuracy on synthetic data with random labels, then see what changes when entire objects are held out.
