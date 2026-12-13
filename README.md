# EHCube4P

**Learning Protein Activity Landscapes Through Weighted Hypercube Graph Convolutional Networks**

EHCube4P is a graph-based machine learning framework for estimating protein activity across combinatorial sequence spaces from incomplete experimental measurements. This repository contains the Jupyter notebooks, experimental data files, numerical results and figures associated with the manuscript by Muhammad Daud, Philippe Charton, Cedric Damour, David Medina, Jingbo Wang and Frederic Cadet (manuscript in preparation for journal submission).

## Overview

The framework represents each binary genotype as a vertex of a hypercube, with edges connecting genotypes that differ at exactly one mutation site. EHCube4P combines weighted graph convolution, a nonlinear multilayer perceptron readout and graph-based smoothness regularization. The edge weights depend on the number of shared substitutions relative to the wild-type reference. Only genotype features are used as model inputs; no additional protein structural descriptors are required.

The experiments use tobacco 5-epi-aristolochene synthase (TEAS), with nine binary mutation positions, 512 possible genotypes, 419 experimentally characterized genotypes and 93 unlabelled genotypes. The same historical partition of 287 training and 132 test genotypes is used across all four product-specific activity landscapes: 4-EE, 5-EA, PSD and MP. Each product abundance is modelled separately.

Two evaluation protocols are distinguished:

- **Protocol A — Surrogate reconstruction:** wavelet preprocessing is applied to all measured activity values before partitioning. This assesses reconstruction of a predefined surrogate landscape, not independent prediction of withheld experimental measurements.
- **Protocol B — Experimental prediction:** the data are partitioned first; models are fitted using raw training measurements or, in the preprocessing assessment, training-only wavelet targets. Evaluation uses the original experimental test measurements. Hyperparameter selection for the final predictive benchmark uses training-set cross-validation only.

## Repository contents

| Notebook | Experiment | Manuscript reference |
| --- | --- | --- |
| [01_Surrogate_prediction.ipynb](01_Surrogate_prediction.ipynb) | Surrogate reconstruction and data preparation | Section 3.1, Figure 4; Supplementary S1 |
| [02_architectural_ablation.ipynb](02_architectural_ablation.ipynb) | Eight architectures, five seeds (40 fits) | Section 3.2, Table 2; Supplementary S3 |
| [03_wavelet_preprocessing.ipynb](03_wavelet_preprocessing.ipynb) | Raw versus training-only wavelet targets (80 fits) | Section 3.3, Figure 5; Supplementary S4 |
| [04_classical_surrogate_benchmark.ipynb](04_classical_surrogate_benchmark.ipynb) | Eight conventional regression configurations on surrogate targets | Supplementary S5.2 |
| [05_classical_raw_benchmark.ipynb](05_classical_raw_benchmark.ipynb) | Eight conventional regression configurations on raw targets | Section 3.4, Table 3; Supplementary S5.3 |
| [06_ehcube_raw_cv.ipynb](06_ehcube_raw_cv.ipynb) | EHCube4P raw-target grid search and final refits (200 fits) | Section 3.4, Table 3; Supplementary S5.3 |

- `data/`: original assay CSV and data exports.
- `results/`: numerical outputs, organized by experiment.
- `figures/`: generated reconstruction, ablation and preprocessing figures.
- `requirements.txt`: recorded Python package requirements.

## Installation

Python 3.11 is recommended, consistent with the original experimental environment. The neural-network experiments use PyTorch and PyTorch Geometric; the conventional benchmarks use scikit-learn and XGBoost. Wavelet preprocessing uses PyWavelets. The original PyTorch configuration uses CPU execution.

Clone the repository and create an isolated environment (Linux, macOS or WSL):

```bash
git clone https://github.com/daud-19/EHCube4P.git
cd EHCube4P
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For native Windows PowerShell, use `py -3.11 -m venv .venv` and `.\.venv\Scripts\Activate.ps1` instead of the environment creation and activation commands above.

Open the repository in VS Code with the Python and Jupyter extensions, or launch Jupyter with `python -m jupyter lab`. Select the `.venv` kernel. Run notebooks with the repository root as the working directory.

The pinned requirements reflect the recorded environment and include platform-specific dependencies. Installation on a clean environment and portability across operating systems have not yet been fully verified.

## Reproducing the experiments

1. Run notebook 01 using `data/data_omaille_SESQ_v4.csv`. Set `ACTIVITY` to `"4-EE"`, `"5-EA"`, `"PSD"` or `"MP"` and restart the kernel before running all cells for each channel. This notebook generates `train_data.xlsx` and `test_data.xlsx` in the repository root.
2. Run notebook 02 for the architectural ablation on the 4-EE surrogate landscape. Keep `DATA_SOURCE = "raw_csv"` to reconstruct the surrogate from the assay CSV, or select `"saved_workbooks"` to reuse the root-level workbooks.
3. Run notebook 03 for the preprocessing assessment across all four channels. Use either input option as above; the training-only wavelet targets are constructed from raw training measurements. Historical reference results, where present, are for verification only.
4. Run notebook 04 using the root-level `train_data.xlsx` and `test_data.xlsx` workbooks.
5. Run notebook 05 using `train_raw.xlsx` and `test_raw.xlsx` in the repository root. If these are absent, the notebook constructs them from the surrogate workbooks without transforming the raw activity values.
6. Run notebook 06 after notebook 05 to perform the final EHCube4P hyperparameter search and five-seed refitting, and compare against the conventional models selected by training CV MSE.

Do not change the historical genotype membership or workbook row order. The surrogate workbooks follow Gray-code ordering, whereas the raw workbooks preserve the original graph-node insertion order. These orderings affect shuffled cross-validation fold membership.

Random seed 40 defines the historical partition. Five-fold cross-validation uses seed 42; repeated neural-network experiments use initialization seeds 42–46. Neural-network fits use 501 epochs. The full suite involves hundreds of model fits, so execution time depends on the hardware and software environment.

## Outputs

Notebooks save predictions, cross-validation results, performance summaries and figures in the corresponding experiment subdirectories under `results/` and `figures/`. The primary benchmarking metrics are R², RMSE and MAE (where reported); errors are expressed in percentage points of product abundance. Repeated EHCube4P results are summarized using mean and standard deviation across training seeds on the fixed genotype partition.

Preserve a copy of the committed results before rerunning the notebooks, as execution may overwrite files. Small numerical differences can arise from software versions and numerical computation. Full end-to-end reproduction of the cleaned notebooks remains to be verified.

## Data provenance

The experimental activity measurements originate from:

O’Maille, P. E., et al. (2008). Quantitative exploration of the catalytic landscape separating divergent plant sesquiterpene synthases. *Nature Chemical Biology*, 4, 617–623. https://doi.org/10.1038/nchembio.113

The four measured outputs are the relative abundances of 4-epi-eremophilene (4-EE), 5-epi-aristolochene (5-EA), premnaspirodiene (PSD) and other minor products (MP). The original experimental publication should be cited when using these data. Dataset redistribution and reuse are subject to the applicable original data rights; the software licence does not grant rights to third-party data.

## Citation

If using EHCube4P, please cite the associated manuscript:

Daud, M., Charton, P., Damour, C., Medina, D., Wang, J., and Cadet, F. *EHCube4P: Learning Protein Activity Landscapes Through Weighted Hypercube Graph Convolutional Networks*. Manuscript in preparation for journal submission.

## License

The source code is provided under the [MIT License](LICENSE). Third-party data are subject to their respective terms.
