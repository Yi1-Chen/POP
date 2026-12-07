# POP: Online Structural Pruning Enables Efficient Inference of Large Foundation Models

[![arXiv](https://img.shields.io/badge/arXiv-2602.06822-b31b1b.svg)](https://arxiv.org/abs/2602.06822)
[![NeurIPS 2026](https://img.shields.io/badge/NeurIPS-2026-4b44ce.svg)](https://neurips.cc/)

Yi Chen<sup>1</sup>, Wonjin Shin<sup>1</sup>, Shuhong Liu<sup>2</sup>, Tho Mai<sup>1</sup>, Jeongmo Lee<sup>1</sup>, Chuanbo Hua<sup>1</sup>, Jun Liu<sup>3</sup>, Kun Wang<sup>1</sup>, Joo-Young Kim<sup>1</sup>

<sup>1</sup>Korea Advanced Institute of Science and Technology (KAIST) &nbsp; <sup>2</sup>The University of Tokyo &nbsp; <sup>3</sup>Tokyo Institute of Technology

> **🚧 Code coming soon.** We are preparing the code for release and will publish it in this repository soon. Watch or star the repository to get notified.

## Overview

Large foundation models (LFMs) achieve strong performance through scaling, yet current structural pruning methods derive fixed pruning decisions during inference, overlooking sparsity patterns that emerge in autoregressive token generation.
We propose **POP** (**P**artition-guided **O**nline **P**runing), an efficient online structural pruning framework that enables context-conditioned dynamic pruning with low, tunable computational overhead.
POP partitions model channels into **retained**, **candidate**, and **pruned** regions, where prefilling defines a batch-shared coarse pruning partition, and decoding generates a per-sample fine-grained mask within the candidate region, avoiding full-channel re-evaluation.
The coarse pruning partition preserves consistently important weights, while the fine-grained masking provides context-conditioned variation during decoding.
Moreover, POP is a lightweight, plug-and-play method that requires no offline calibration, retraining, or learned predictors.
Extensive evaluations across diverse LFMs, including large language models (LLMs), mixture-of-experts models (MoEs), and vision-language models (VLMs), demonstrate that POP achieves competitive accuracy on short-form QA tasks and strong generation performance relative to existing structural pruning baselines, while maintaining efficient inference.

<p align="center">
  <img src="assets/POP_Overview.png" width="100%" alt="POP overview: prefill-stage tri-state partition, decode-stage online pruning, and decode-stage inference in an FFN layer">
</p>

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{chen2026pop,
  title     = {{POP}: Online Structural Pruning Enables Efficient Inference of Large Foundation Models},
  author    = {Chen, Yi and Shin, Wonjin and Liu, Shuhong and Mai, Tho and Lee, Jeongmo and Hua, Chuanbo and Liu, Jun and Wang, Kun and Kim, Joo-Young},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2026}
}
```

## Contact

For questions, please open an issue or contact Yi Chen (chenyi@kaist.ac.kr).
