# Mudasir Hussain Bhat

[Homepage](https://listenmudasir.github.io/) · [DBLP](https://dblp.org/pid/415/5997.html) · [ORCID](https://orcid.org/0009-0004-9464-0064) · [BibTeX](publications.bib) · [Email](mailto:listenmudasir@gmail.com) · [LinkedIn](https://linkedin.com/in/mudasir-hussain-bhat)

I’m a PhD student in Computer Science and Information Engineering at **National Taipei University**, Taiwan. I work as a research assistant in the [Intelligent Multimedia Systems Lab](https://imslab.csie.ntpu.edu.tw/), advised by [Prof. Daw-Tung Lin](https://www.csie.ntpu.edu.tw/~dalton/).

My research spans [multi-camera tracking](https://imslab.csie.ntpu.edu.tw/index.php/member), pedestrian attribute recognition and video understanding. I now study **temporal localization in untrimmed video**. How can a vision–language model pinpoint the start of an event when the clearest evidence appears after the action ends?

## Selected publications

**[TRACE-VL: Change-Aware Vision–Language Modeling for Illegal Waste Dumping Detection and Onset Estimation](https://listenmudasir.github.io/#publications)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
IEEE/CVF Winter Conference on Applications of Computer Vision · **WACV 2027** · Accepted

We measure persistent changes in a scene by comparing SigLIP 2 embeddings before and after each candidate onset. TRACE-VL models these changes at two time scales and uses text descriptions of visually similar activities to distinguish dumping from waste collection.

[![Four video sequences showing a dumping event at 34 seconds, litter collection, a bin being emptied, and previously discarded items.](https://listenmudasir.github.io/images/pubs/tracevl.jpg)](https://listenmudasir.github.io/images/pubs/tracevl.jpg)

*In (a), the target is the release at 34 s. The frame at 45 s confirms that the bag stayed behind. In (d), waste is visible throughout the clip, but no disposal event occurs.*

---

**[Boundary-Sensitive Start-Time Estimation with Onset-centric Temporal Detection for Illegal Waste Dumping in Surveillance Video](https://doi.org/10.1109/WACVW68408.2026.00072)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
WasteVision Workshop at **WACV 2026** · pp. 637–644 · [Architecture](https://listenmudasir.github.io/images/pubs/onset-wacvw26.jpg)

We combine motion cues from VideoMAE features with changes in scene state. The model estimates an onset time for each clip, then combines predictions across clips by voting.

---

**[A Region-Aware Multi-modal Framework for Pedestrian Attribute Recognition via CLIP and Graph Neural Networks](https://doi.org/10.1007/978-3-032-04968-1_4)**<br>
**Mudasir Hussain Bhat**, Daw-Tung Lin<br>
**CAIP 2025** · Springer LNCS 15621, pp. 39–52 · [Architecture](https://listenmudasir.github.io/images/pubs/par-caip25.jpg) · [Project overview](https://github.com/listenmudasir/PAR-2025)

We use CLIP to compare full-body and lower-body crops with 160 attribute prompts. A graph attention network learns dependencies among the attributes from these similarity scores.

<details>
<summary>Benchmark results and limitations</summary>

- **TRACE-VL** · On MIVIA-IWDD, video-level detection F1 was 0.788 on the 100-video validation set and 0.405 on the private test set. Generalization to unfamiliar scenes remains an open problem.
- **WasteVision** · On the IWDD 2026 private test set, the model scored 0.42 F1 for detection and 0.79 D<sub>norm</sub> for onset localization.
- **Pedestrian attributes** · Mean accuracy was 69.8% on the PAR 2025 contest’s private test set.

</details>

## Research resources

- [Temporal leakage in video datasets](https://github.com/listenmudasir/temporal-leakage-aware-data-splitting) · How to design train, validation and test splits when adjacent frames share the same objects and backgrounds.
- [CNN Foundations Lab](https://listenmudasir.github.io/cnn-foundations-lab/) · An interactive teaching tool for tracing activations and gradients through a convolutional network. [Source](https://github.com/listenmudasir/cnn-foundations-lab)

## Applied computer vision

I’m a computer vision intern at the **Industrial Technology Research Institute (ITRI)** in Taiwan. My industrial inspection projects include [generating segmentation masks from bounding boxes](https://github.com/listenmudasir/filter-annotation-refiner) and [segmenting surface defects on filter cartridges](https://github.com/listenmudasir/filter-inspection). I also curate [Awesome Open Source AOI](https://github.com/listenmudasir/Awesome-OpenSource-AOI), a directory of third-party inspection tools.
