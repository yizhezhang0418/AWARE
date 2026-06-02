<div align="center">

<h1>AWARE</h1>

<h3>
Adaptive Whole-body Active Rotating Control for Enhanced LiDAR-Inertial Odometry under Human-in-the-Loop Interaction
</h3>

<p>
<b>
Yizhe Zhang,
Jianping Li<sup>†</sup>,
Liangliang Yin,
Zhen Dong,
and Bisheng Yang
</b>
</p>

<p>
<sup>†</sup>Corresponding Author
</p>

<p>
<a href="https://arxiv.org/pdf/2604.10598">
<img src="https://img.shields.io/badge/arXiv-2604.10598-red">
</a>

<a href="https://yizhezhang0418.github.io/aware.github.io/">
<img src="https://img.shields.io/badge/Project_Page-blue">
</a>

<a href="https://www.youtube.com/watch?v=ooFIhkARfns">
<img src="https://img.shields.io/badge/Video-YouTube-red">
</a>

<a href="#">
<img src="https://img.shields.io/badge/Code-Coming_Soon-lightgrey">
</a>
</p>

</div>

---

## 💡 News

* **[2026.04.12]** AWARE is available on arXiv.
* **[2026.04.12]** Project page and video are released.
* **[2026.xx.xx]** Paper submitted for peer review.
* **[After Acceptance]** Source code, configuration files, and documentation will be released.

---

## 📜 Introduction

**AWARE** (**A**daptive **W**hole-body **A**ctive **R**otating Control for **E**nhanced LiDAR-Inertial Odometry) is a perception-aware UAV control framework designed to improve localization robustness during human-in-the-loop operation.

Unlike conventional approaches that passively rely on the current LiDAR field-of-view, AWARE actively exploits UAV yaw motion to expand sensing coverage and improve the observability of LiDAR-inertial odometry. By integrating an observability-aware model predictive controller with adaptive online weight adjustment, AWARE enables the UAV to autonomously perform informative rotations while preserving pilot intention and flight stability.

The proposed framework significantly enhances localization performance in geometrically degraded and feature-sparse environments without requiring additional sensing hardware. Extensive simulation and real-world experiments demonstrate its effectiveness across diverse scenarios.

> Click the image below to watch the video.

[![video](assets/fig1.png)](https://www.youtube.com/watch?v=ooFIhkARfns)

<p align="center">
Fig.1. Overview of the proposed AWARE framework.
</p>

---

## 📝 TODO

- [x] Release arXiv paper
- [x] Release project page
- [x] Release video
- [ ] Release source code

---

## 🚧 Code Coming Soon

The complete implementation will be released after paper acceptance.

---

## 📄 Citation

If you find our work useful in your research, please consider citing:

```bibtex
@article{zhang2026aware,
  title={AWARE: Adaptive Whole-body Active Rotating Control for Enhanced LiDAR-Inertial Odometry under Human-in-the-Loop Interaction},
  author={Zhang, Yizhe and Li, Jianping and Yin, Liangliang and Dong, Zhen and Yang, Bisheng},
  journal={arXiv preprint arXiv:2604.10598},
  year={2026}
}
```

---

## 🤝 Acknowledgements

We sincerely thank the authors of the following open-source projects that inspired and supported this work:

- MARSIM  
  A lightweight point-realistic simulator for LiDAR-based UAVs.

- AEOS  
  An active perception framework inspiring observability-aware planning and control.

- Fast-LIO2  
  A fast and robust LiDAR-inertial odometry framework.

---

## ⭐ Star History

If you find this project useful, please consider giving it a star ⭐.
