# EEG Motor Imagery Classification with EEGNet

**Team Pyroptosis — Youssef Elshamy, Machi Merkle, Rachel Punter**

## Overview

This project investigates four-class motor imagery classification using EEGNet and the BNCI2014_001 dataset (BCI Competition IV Dataset 2a). The first milestone focuses on within-subject, cross-session generalization for Subject 1, with separate recording sessions for development and testing.

## Dataset and preprocessing

The original EEG recordings are retrieved through MOABB. The dataset contains nine subjects and four motor imagery classes: left hand, right hand, feet, and tongue.

The preprocessing pipeline includes:

- 50 Hz notch filtering.
- Independent component analysis (ICA) for removal of EOG-related components, fitted per recording.
- Four-second motor imagery epochs with 22 EEG channels.
- Resampling to 120 Hz (480 samples per epoch).
- Rejection of epochs exceeding a 150 µV peak-to-peak threshold.
- Preservation of subject, session, run, and class metadata.

## Evaluation methodology

For Subject 1, the first five runs of the training session are used for training and the final run for validation. The entire second session is reserved for testing. Channel-wise normalization statistics are calculated exclusively from the training split. EEGNet configurations are compared using validation performance, with early stopping and a fixed random seed of 42.

## Recorded results

| Model | Test accuracy | Macro-F1 |
| --- | ---: | ---: |
| Majority-class baseline | 25.09% | 0.1003 |
| EEGNet | 78.05% | 0.7782 |

EEGNet has 2,388 trainable parameters in the recorded experiment. These results are from the saved notebook outputs for a single subject, not a cross-subject benchmark. The updated execution workflow has not yet been independently rerun; results may vary with dependency versions and hardware.

## Repository structure

```text
01_exploration.ipynb     # Dataset exploration
02_preprocessing.ipynb  # EEG preprocessing and data export
03_Model.ipynb          # Training, model selection, and evaluation
requirements.txt        # Python dependencies
```

## Reproducing the experiment

Clone the repository and run the following from its root directory:

```bash
python -m venv .venv
```

Activate the environment (Windows PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

On Linux/macOS:

```bash
source .venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```

A GPU is recommended but not required.

### Option A: Local preprocessing (recommended; no token required)

1. Run `01_exploration.ipynb` if you want to inspect the dataset.
2. Run `02_preprocessing.ipynb` to download and preprocess the original recordings.
3. The notebook creates the `processed/` directory and a `bnci_preprocessed.zip` archive.
4. In `03_Model.ipynb`, set `DATA_SOURCE = "local"` and run the cells sequentially.

The model uses existing files in `processed/`, or extracts `bnci_preprocessed.zip` if those files are absent. If using separate Colab runtimes, transfer the ZIP to the model notebook's working directory first.

### Option B: Hugging Face (authorized users only)

If you have access to the private preprocessed dataset repository, set `DATA_SOURCE = "huggingface"` in `03_Model.ipynb`. Configure `HF_TOKEN` as an environment variable or Colab Secret using your own authorized read token. Never commit tokens to the repository.

## Reproducibility and limitations

The model uses a fixed random seed and deterministic cuDNN settings. Dependency versions and hardware can still influence the numerical results. The current milestone evaluates one subject across sessions; cross-subject generalization remains future work.

## Dataset and model references

- [BNCI2014_001 — MOABB documentation](https://moabb.neurotechx.com/docs/generated/moabb.datasets.BNCI2014_001.html)
- Lawhern et al. (2018), *EEGNet: A Compact Convolutional Neural Network for EEG-based Brain-Computer Interfaces*. [DOI](https://doi.org/10.1088/1741-2552/aace8c)

Raw and processed datasets are not distributed in this repository. Consult the original dataset's terms of use before redistributing data.
