# FMKKM

Official MATLAB implementation of the NeurIPS'24 paper [**Fair Kernel K-Means: from Single Kernel to Multiple Kernel**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b48bb4ad31718381838f68bf5f0d4ff1-Abstract-Conference.html).

## Overview

Kernel k-means captures nonlinear data structure through kernel similarities, but conventional objectives do not explicitly control how protected groups are represented across clusters. This work introduces a fairness regularizer that encourages the protected-group proportions within each cluster to match those of the full dataset, while retaining the structure of kernel k-means.

The key idea is to encode fairness **in the kernel itself**. Let $G$ be the protected-group indicator matrix and $\lambda$ control the fairness regularization strength. Each base kernel is transformed into a fair kernel:

$$
\widetilde{K}^{(p)}=K^{(p)}+\alpha I-\lambda GG^\top.
$$

The diagonal shift $\alpha I$ ensures a positive semidefinite kernel when $\alpha$ is sufficiently large; the paper uses $\alpha=\lambda\max_j|\mathcal{G}_j|$. This yields **Fair Kernel K-Means (FKKM)** in the single-kernel setting. Applying the same construction to multiple base kernels gives **Fair Multiple Kernel K-Means (FMKKM)**, with the consensus kernel

$$
\widetilde{K}^{*}=\sum_{p=1}^{m}\gamma_p^2\widetilde{K}^{(p)},\qquad\sum_{p=1}^{m}\gamma_p=1,\quad\gamma_p\geq0.
$$

FMKKM jointly learns the kernel weights and discrete cluster assignments by optimizing

$$
\min_{Y\in\mathrm{Ind},\boldsymbol{\gamma}}\mathrm{Tr}\left[\widetilde{K}^{*}\left(I-Y(Y^\top Y)^{-1}Y^\top\right)\right].
$$

Here, $\mathrm{Ind}$ denotes valid one-hot assignments to nonempty clusters. The optimization alternates between discrete assignment updates and kernel-weight updates, directly producing the final partition without a separate discretization stage. The paper also provides a generalization error analysis and a strategy for setting the fairness hyperparameter.

<p align="center">
  <img src="FMKKM_overview.png" width="320" alt="Protected-group distributions without and with fairness regularization on D and S" />
</p>

*Protected-group distributions on D&S, without the fairness regularizer (FMKKM-f) and with it (FMKKM), reproduced from Figure 1 of the paper. The comparison illustrates how fairness regularization changes group representation across clusters.*

## Citation

```bibtex
@inproceedings{zhou2024fair,
  title     = {Fair Kernel K-Means: from Single Kernel to Multiple Kernel},
  author    = {Peng Zhou and Rongwen Li and Liang Du},
  booktitle = {Advances in Neural Information Processing Systems},
  volume    = {37},
  year      = {2024}
}
```
