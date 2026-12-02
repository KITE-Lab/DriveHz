<h1 align="center">
  <img src="assets/drivehz-logo.png" width="480" alt="DriveHz">
</h1>

**More Camera Frames, Better Driving? Within-Scene Information Scaling in Autonomous Driving**

Yumao Liu<sup>1,∗</sup>, Rui Qian<sup>2,∗</sup>, Qiang Huang<sup>2</sup>, Jiahao Wei<sup>2</sup>, Tao Liu<sup>1</sup>, Xiangyu Li<sup>1</sup>, Ke Ma<sup>1,✉</sup>

<sup>1</sup> The Hong Kong University of Science and Technology (Guangzhou) · <sup>2</sup> Fudan University<br>
<sup>∗</sup> Equal contribution · <sup>✉</sup> Corresponding author: [Ke Ma](mailto:kema@hkust-gz.edu.cn)

[![arXiv 2605.10388v2](https://img.shields.io/badge/arXiv-2605.10388v2-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2605.10388v2) [![Paper PDF](https://img.shields.io/badge/Paper-PDF-455A64?style=flat-square)](https://arxiv.org/pdf/2605.10388v2) [![Hugging Face checkpoints](https://img.shields.io/badge/Hugging%20Face-Checkpoints-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints)

**🛠️ Code coming soon.**

## 🔍 Overview

DriveHz studies how camera-frame sampling within the same driving scenes affects trajectory prediction. Across the evaluated settings, wider E2EDriver models favor denser sampling, and adding noise shifts the preferred rate lower.

![Overview of within-scene information scaling. Sparse sampling can miss driving-relevant information. Denser sampling exposes more of the scene and increases driving-irrelevant exposure. The model predicts that the preferred sampling frequency rises with capacity.](assets/within-scene-information-scaling.png)

## 🤗 Model checkpoints

The NAVSIM checkpoints are available on Hugging Face. Each link opens the files for that training setting.

| Model | Hugging Face checkpoints by training frequency |
|---|---|
| AutoVLA (answer-only SFT) | [2 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/AutoVLA/2hz-25epochs-step80700) · [10 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/AutoVLA/10hz-5epochs-step69480) |
| DriveVLA-W0 (Emu3Pi0) | [2 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/DriveVLA-W0/2hz-4epochs-step4092) · [2 Hz (longer training)](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/DriveVLA-W0/2hz-matched-step17604) · [10 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/DriveVLA-W0/10hz-4epochs-step17604) |
| DriveJEPA | [2 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/DriveJEPA/2hz-20epochs-step53200) · [4 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/DriveJEPA/4hz-20epochs-step92520-best-epdms) · [10 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/DriveJEPA/10hz-20epochs-step228680) |
| Original E2EDriver | [2 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/E2EDriver/2hz-10epochs-step16140) · [8 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/E2EDriver/8hz-10epochs-step56150-best-epdms) · [10 Hz](https://huggingface.co/MxN0620/NAVSIM-Frequency-Checkpoints/tree/main/E2EDriver/10hz-10epochs-step69480) |

## 📊 Results

### Trajectory error across sampling frequencies

![Average displacement error by training sampling frequency for AutoVLA and Tiny-SSR on Waymo, nuScenes, and PAVE.](assets/frequency-response-curves.png)

AutoVLA benefits from denser sampling on Waymo, nuScenes, and PAVE, while Tiny-SSR achieves low trajectory error at sparse sampling rates.

### Longer training on sparse data

Table 5 of the paper compares 2 Hz and 10 Hz training on NAVTEST, with longer training for the 2 Hz setting. Higher EPDMS is better.

| Model | Epochs at 2 Hz / 10 Hz | EPDMS at 2 Hz (%) | EPDMS at 10 Hz (%) |
|---|---:|---:|---:|
| AutoVLA (answer-only SFT) | 25 / 5 | 77.881 | **81.135** |
| DriveVLA-W0 (Emu3Pi0) | 20 / 4 | 86.787 | **87.366** |

Longer 2 Hz training narrows the EPDMS gap for DriveVLA-W0. AutoVLA retains a larger gain at 10 Hz.

## 📚 Citation

```bibtex
@misc{liu2026drivehz,
  title         = {More Camera Frames, Better Driving? Within-Scene Information Scaling in Autonomous Driving},
  author        = {Liu, Yumao and Qian, Rui and Huang, Qiang and Wei, Jiahao and Liu, Tao and Li, Xiangyu and Ma, Ke},
  year          = {2026},
  eprint        = {2605.10388},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2605.10388v2}
}
```
