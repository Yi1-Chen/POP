# POP: Online Structural Pruning Enables Efficient Inference of Large Foundation Models

![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-4b44ce.svg) [![arXiv](https://img.shields.io/badge/arXiv-2602.06822-b31b1b.svg)](https://arxiv.org/abs/2602.06822)

Yi Chen<sup>1</sup>, Wonjin Shin<sup>1</sup>, Shuhong Liu<sup>2</sup>, Tho Mai<sup>1</sup>, Jeongmo Lee<sup>1</sup>, Chuanbo Hua<sup>1</sup>, Jun Liu<sup>3</sup>, Kun Wang<sup>1</sup>, Joo-Young Kim<sup>1</sup>

<sup>1</sup>Korea Advanced Institute of Science and Technology (KAIST) &nbsp; <sup>2</sup>The University of Tokyo &nbsp; <sup>3</sup>Tokyo Institute of Technology

> **🚧 Code coming soon.** Watch or star this repository to get notified. Questions? Open an issue or email chenyi@kaist.ac.kr.

## Overview

**POP** (**P**artition-guided **O**nline **P**runing) adapts structural pruning to the context during decoding.
At prefill, it splits FFN channels into **retained**, **candidate** and **pruned** regions; at every decoding step, it re-selects only the candidates.
It is plug-and-play: no offline calibration, retraining or learned predictors.

<p align="center">
  <img src="assets/POP_Overview.png" width="100%" alt="POP overview">
</p>

## Results

Average accuracy (%) on 7 QA and 5 generation tasks under 20% and 40% pruning ratios (PR); darker cells rank higher. PP = Probe Pruning (underlined averages exclude Qwen3, not applicable).

<p align="center">
  <img src="assets/POP_Results.png" width="100%" alt="Average QA and generation accuracy of structural pruning methods on Llama2, Llama3.1 and Qwen3 at 20% and 40% pruning ratios">
</p>

**Inference latency on Llama2-7B (left).** Lat. = latency, Spd. = speedup over the dense model; PP = Probe Pruning. POP prunes FFNs only, so attention latency is unchanged.

<p align="center">
  <img src="assets/POP_Latency_Ablation.png" width="100%" alt="Left: attention, FFN and end-to-end latency of POP and Probe Pruning on Llama2-7B. Right: accuracy and FFN FLOPs overhead of POP versus reusing the prefill mask and re-scoring all channels">
</p>

**Accuracy vs. overhead at 20% PR (right).** Mean accuracy over 5 generation tasks. Var. (1): reuse the prefill mask; Var. (2): re-score all channels every step; Overhead = extra FFN FLOPs (%).

## Citation

```bibtex
@inproceedings{chen2026pop,
  title     = {{POP}: Online Structural Pruning Enables Efficient Inference of Large Foundation Models},
  author    = {Chen, Yi and Shin, Wonjin and Liu, Shuhong and Mai, Tho and Lee, Jeongmo and Hua, Chuanbo and Liu, Jun and Wang, Kun and Kim, Joo-Young},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2026}
}
```
