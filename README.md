<div align="center">

<img src="./assets/leukoframe-banner.svg" alt="LeukoFrame: Blood cell image analysis for leukemia research" width="100%">

<br><br>

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](./cnmc2019_eda.ipynb)
[![Dataset](https://img.shields.io/badge/Kaggle-C--NMC%202019-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/andrewmvd/leukemia-classification)
![Status](https://img.shields.io/badge/Status-EDA%20complete-671D42)

[Open notebook](./cnmc2019_eda.ipynb) · [Findings](#findings) · [Dataset](#dataset) · [Run locally](#run-locally) · [Roadmap](#roadmap)

</div>

## Overview

**LeukoFrame** explores a question: **What should we know about a leukemia microscopy dataset before training a model?**

The first notebook analyzes the three labelled training folds of **C-NMC 2019**, comparing images labelled **B-cell acute lymphoblastic leukemia (B-ALL)** with images labelled **Normal**. It covers class balance, image quality, exact-file duplication, and brightness. The challenge validation and test data are not included in this analysis.

[**Open the completed analysis notebook →**](./cnmc2019_eda.ipynb)

## How the analysis works

1. **Inventory the images.** Scan the three training folds, use the source folders to assign labels, and build an image-level table in Pandas.
2. **Check image quality.** Decode each file with Pillow, log any unreadable files, record its dimensions, and use NumPy to calculate mean grayscale brightness.
3. **Identify exact duplicates.** Hash the original file bytes with SHA-256 and check whether identical files carry conflicting labels. Keep the raw counts for the class-balance chart and retain one copy per hash for the brightness comparison.
4. **Visualize and interpret.** Use Matplotlib and Seaborn to compare class counts by fold and brightness distributions by class.

## Findings

| Check | Result |
| :--- | :--- |
| Training images | **10,661** across three folds |
| Class balance | **7,272 B-ALL (68.2%)** and **3,389 Normal (31.8%)**. B-ALL is the majority in every fold. |
| Readability and dimensions | **0 unreadable files**. Every image measures **450 × 450 px**. |
| Exact duplicates | **104 extra byte-identical copies** and **0** duplicate groups with conflicting labels. |
| Brightness comparison | **10,557 files** after removing extra copies from this comparison. B-ALL images generally had higher mean grayscale brightness, but the distributions overlapped. |

**Interpretation.** These are image counts, not patient counts or estimates of disease prevalence. Readable files can still be blurry or poorly stained, and exact hashes do not catch near-duplicates. Brightness can vary with staining, lighting, and image processing. This notebook does not establish a diagnostic signal or evaluate a classifier.

## Dataset

- **Download:** [Leukemia Classification on Kaggle](https://www.kaggle.com/datasets/andrewmvd/leukemia-classification)
- **Documentation:** [C-NMC 2019 at The Cancer Imaging Archive](https://www.cancerimagingarchive.net/collection/c-nmc-2019/)
- **Citation:** Mourya, S., Kant, S., Kumar, P., Gupta, A., & Gupta, R. (2019). *ALL Challenge dataset of ISBI 2019 (C-NMC 2019)* (Version 1) [Dataset]. The Cancer Imaging Archive. [DOI: 10.7937/tcia.2019.dc64i46r](https://doi.org/10.7937/tcia.2019.dc64i46r)

Raw microscopy images are not bundled with the repository. Review the original release terms before redistributing any images. The banner is an illustration, not a dataset image.

## Run locally

**Tools:** Python, JupyterLab, Pandas, NumPy, Pillow, Matplotlib, and Seaborn. No GPU is needed.

1. Download and extract the Kaggle archive. Copy only `fold_0`, `fold_1`, and `fold_2` from `C-NMC_Leukemia/training_data/` into the repo’s `data/cnmc_2019/` directory. Each fold should directly contain its `all/` and `hem/` subfolders.
2. Open PowerShell in the repository root and run:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install jupyterlab ipykernel pandas numpy pillow matplotlib seaborn
.\.venv\Scripts\python.exe -m jupyter lab
```

3. Open `cnmc2019_eda.ipynb` and choose **Kernel → Restart Kernel and Run All Cells…**. In VS Code, open the same notebook and select the repo’s `.venv` as the kernel.

### Repository layout

```text
leukoframe/
├── assets/
│   └── leukoframe-banner.svg
├── cnmc2019_eda.ipynb
├── README.md
├── .gitignore
└── data/                        # Local only; ignored by Git
    └── cnmc_2019/
        ├── fold_0/              # Contains all/ and hem/
        ├── fold_1/
        └── fold_2/
```

## Roadmap

| Phase | Deliverable |
| :--- | :--- |
| **01 · Explore** | **Complete.** Document class balance, image quality, duplicates, and brightness. |
| **02 · Establish a baseline** | Verify subject IDs in the downloaded files, keep each subject in only one split, and compare a simple baseline with a small image model. |
| **03 · Analyze errors** | Report per-class recall and inspect false negatives, image quality, and uncertain predictions. |
| **04 · Test generalization** | Evaluate on a compatible external B-ALL dataset if one is available, and document differences in how the images were collected. |

## Intended use

LeukoFrame is an educational research project. The current notebook does not distinguish AML from ALL and is not intended for diagnosis, treatment advice, or clinical decisions.