# Deep Learning for Bacteriocin Classification (BacLABNet)

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logoColor=white&logo=python)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logoColor=white&logo=pytorch)](https://pytorch.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logoColor=white&logo=scikitlearn)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logoColor=white&logo=pandas)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logoColor=white&logo=numpy)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logoColor=white)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=flat&logoColor=white)](https://seaborn.pydata.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=flat&logoColor=white&logo=jupyter)](https://jupyter.org/)

Reproduction and improvement of a deep learning pipeline that classifies bacteriocin protein sequences as produced by Lactic Acid Bacteria (**BacLAB**) or by other organisms (**Non-BacLAB**), using k-mer features combined with learned sequence embeddings.

This repository builds on, and reproduces, the original BacLABNet research:

> González LL et al. (2025). *Deep learning neural network development for the classification of bacteriocin sequences produced by lactic acid bacteria.* (see `Base-Paper.pdf` in this repo)

## Contents

| File | Description |
|---|---|
| `Base_Paper_Implementation.ipynb` | Reproduction of the original BacLABNet workflow |
| `Base_Paper_Improvement.ipynb` | Enhanced version with modern training techniques |
| `Base-Paper.pdf` | Original reference paper |
| `Improvements-ResearchPaper.pdf` | Write-up of the improvements made in this repo |
| `data_BacLAB_and_nonBacLAB (1).csv` | Sequence dataset used for training/evaluation |
| `LR .xlsx` | Learning-rate experiment log |

## Problem

Classify protein sequences into:

- **BacLAB (1)** — bacteriocins produced by Lactic Acid Bacteria
- **Non-BacLAB (0)** — bacteriocins from other organisms

Dataset: ~25k BacLAB and ~25k Non-BacLAB sequences from UniProt, length 50–2000 amino acids.

## How It Works

```mermaid
flowchart LR
    A[Protein sequences\n50-2000 aa] --> B[k-mer extraction\n3, 5, 7, 15, 20]
    B --> C[Top-100 frequent\nk-mers -> binary vector]
    A --> D[Pretrained GRU\nembedding model, 128-D]
    C --> E[Concatenate features]
    D --> E
    E --> F[Deep Neural Network]
    F --> G[K-fold cross-validation]
    G --> H[Metrics: Accuracy, Precision,\nRecall, F1, Loss]
```

### Base paper implementation

- k-mer extraction at sizes 3, 5, 7, 15, 20
- Top-100 frequent k-mers encoded as binary feature vectors
- Pretrained GRU embedding model (128-D) over raw sequence
- Concatenated k-mer + embedding features fed into a DNN
- 30-fold cross-validation
- **Best result:** 91.47% accuracy using the 5-mer + 7-mer + embedding combination

### Improvements

| Technique | Purpose |
|---|---|
| Train-only TF-IDF k-mer extraction | Prevents data leakage from test folds, improves generalization |
| Mixup data augmentation | Smooths decision boundaries, reduces overfitting |
| Class-balanced focal loss | Handles class imbalance, focuses training on hard samples |
| Ensemble neural networks | Averages multiple DNN outputs for higher stability/accuracy |

Also adds stratified k-fold splitting, weighted sampling, and feature scaling (PCA/StandardScaler) on top of the base pipeline.

## Tech Stack

- Python, PyTorch (`torch`, `torch.nn`, `torch.nn.functional`)
- scikit-learn (`KFold`, `StratifiedKFold`, `PCA`, `StandardScaler`, classification metrics)
- pandas, NumPy
- matplotlib, seaborn (visualization)

## Usage

Both notebooks are self-contained (written for Google Colab — `Base_Paper_Improvement.ipynb` mounts Google Drive for data access). To run locally:

```bash
pip install torch scikit-learn pandas numpy matplotlib seaborn
jupyter notebook Base_Paper_Implementation.ipynb
```

Then run `Base_Paper_Improvement.ipynb` for the enhanced pipeline, pointing the data-loading cell at `data_BacLAB_and_nonBacLAB (1).csv`.

## License

Not formally licensed — the author has noted this work is open for academic and research use. No `LICENSE` file is present in this repository.
