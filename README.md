# Fair Kernel K-Means: from Single Kernel to Multiple Kernel

This is the official MATLAB implementation of the NeurIPS'24 paper titled [**"Fair Kernel K-Means: from Single Kernel to Multiple Kernel"**](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b48bb4ad31718381838f68bf5f0d4ff1-Abstract-Conference.html).

## Overview

Kernel k-means can capture nonlinear data structure, but conventional methods may overlook fairness across protected groups. This work introduces a fairness regularization term that integrates into kernel k-means and extends naturally to multiple kernels. The framework includes:

- **FKKM:** Fair Kernel K-Means for clustering with a single kernel.
- **FMKKM:** Fair Multiple Kernel K-Means, which jointly learns kernel weights and cluster assignments.

The paper also provides a generalization error analysis and a strategy for selecting the fairness hyperparameter.

## Installation

You can download the code by:

```bash
git clone https://github.com/rongwenli/NeurIPS24-FMKKM.git
cd NeurIPS24-FMKKM
```

The implementation requires **MATLAB**, the **Statistics and Machine Learning Toolbox** (`kmeans`), and the **Deep Learning Toolbox** (`ind2vec` and `vec2ind`).

## Running

Open MATLAB and set the repository root as the current folder. Run either of the following demos:

```matlab
% Fair Multiple Kernel K-Means
run_FMKKM

% Fair Kernel K-Means
run_FKKM
```

Both demos use the included `jaffe_expression_213n_676d_10c_7g_uni_12k_.mat` dataset. To use another dataset, change `data_name` in the corresponding script and make the `.mat` file available on the MATLAB path. The data should contain:

- `Ks`: an `N x N x M` array of kernel matrices.
- `y`: ground-truth cluster labels for evaluation.
- `g`: protected-group labels.

The single-kernel demo uses `Ks(:,:,7)` by default; change this index when selecting another kernel. Both scripts display `result` in the order **ACC, NMI, Balance, MNCE**.

## Citation

You can cite our work by:

```bibtex
@inproceedings{zhou2024fair,
  title     = {Fair Kernel K-Means: from Single Kernel to Multiple Kernel},
  author    = {Peng Zhou and Rongwen Li and Liang Du},
  booktitle = {Advances in Neural Information Processing Systems},
  volume    = {37},
  year      = {2024}
}
```
