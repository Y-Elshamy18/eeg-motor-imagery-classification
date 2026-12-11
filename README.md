# EEG Motor Imagery Classification with EEGNet (MS1 & MS2)

**Contributors:** Youssef Elshamy, Machi Merkle, Rachel Punter

## Overview

This research project evaluates EEGNet for four-class motor imagery classification (left hand, right hand, both feet, and tongue) using BNCI2014_001 / BCI Competition IV Dataset 2a. It progresses from within-subject classification across recording sessions to classification of participants not seen during training.

- **Milestone 1 (MS1):** Subject 1, within-subject, cross-session evaluation.
- **Milestone 2 (MS2):** Nine-fold cross-subject evaluation with separate training, validation, and test participants.

MS2 asks whether neural patterns learned from some participants transfer to unseen individuals, and how consistently they do so.

## Repository contents

| File | Purpose |
|---|---|
| `01_exploration.ipynb` | Explore the dataset and EEG recordings |
| `02_preprocessing.ipynb` | Fetch/preprocess recordings and export processed data |
| `03_Model.ipynb` | MS1 model development and within-subject evaluation |
| `04_LOSO.ipynb` | MS2 cross-subject evaluation and additional experiments |
| `requirements.txt` *(if present on your branch)* | Install project-specific Python dependencies |

## Reproduce locally: from raw data to results

These instructions use local files for model training and do not require a Hugging Face account or token. Obtaining the original BNCI2014_001 dataset through MOABB or its authorized source may require an internet connection during the initial download.

### 1. Clone the correct branch

```powershell
git clone https://github.com/Y-Elshamy18/eeg-motor-imagery-classification.git
cd eeg-motor-imagery-classification
```

### 2. Create and activate a Python environment

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

On macOS/Linux, activate using `source .venv/bin/activate` instead.

If the cloned branch includes a complete `requirements.txt`, install it:

```powershell
python -m pip install -r requirements.txt
python -m pip install jupyterlab
```

If no `requirements.txt` is provided, install the packages used by the notebooks:

```powershell
python -m pip install jupyterlab numpy pandas matplotlib scipy scikit-learn torch braindecode moabb mne huggingface_hub
```

`huggingface_hub` is imported by `04_LOSO.ipynb` even in local mode, but **local mode does not request a token or download data from Hugging Face**. A CUDA GPU is helpful for MS2's many training runs, but it is not mandatory.

### 3. Start Jupyter and explore the dataset

```powershell
jupyter lab
```

Open `01_exploration.ipynb`. Run its cells in order to inspect the original BNCI2014_001 recordings. This notebook is exploratory; it is not essential if you only want to train on prepared data.

### 4. Generate the processed data locally

Open `02_preprocessing.ipynb` and run the preprocessing pipeline from top to bottom, using the raw BNCI2014_001 recordings accessed through MOABB or their authorized distribution. Check the notebook's local output path and set it to a writable location on your computer if necessary.

The preprocessing pipeline includes:

1. A 50 Hz notch filter.
2. ICA-based artifact removal, fitted separately to each recording.
3. Four-second cue-aligned epochs from 22 EEG channels.
4. Resampling to 120 Hz, resulting in 22 × 480 samples per epoch.
5. Rejection of epochs exceeding a 150 microV peak-to-peak threshold.
6. Preservation of subject, session, run, and class metadata.

The reported preprocessing run retained **5,146 epochs** after rejecting 38 of 5,184 epochs.

For MS2, make sure preprocessing produces or you otherwise provide these two files:

```text
bnci_ica_notch50_120hz.npz
bnci_metadata.csv
```

The NPZ must contain arrays `X` and `y`, and the metadata CSV must contain matching participant and label information. If `02_preprocessing.ipynb` writes these files into a different folder (or ZIP), move/copy them into the layout below or update the notebook paths accordingly. The exact local output configuration of `02_preprocessing.ipynb` should be checked against the version on the cloned branch.

Recommended project layout:

```text
Pyroptosis/
├── 01_exploration.ipynb
├── 02_preprocessing.ipynb
├── 03_Model.ipynb
├── 04_LOSO.ipynb
└── data/
    └── processed/
        ├── bnci_ica_notch50_120hz.npz
        └── bnci_metadata.csv
```

**Data is not included in this repository.** Cloning the code does not download the prepared dataset.

### 5. Run MS1 (within-subject, cross-session)

Open `03_Model.ipynb`. Select its **local** data source and point it to the processed output generated in step 4, using the settings provided in that notebook. Run its cells sequentially to reproduce the Subject 1 experiment:

- First five runs of Session 1: training.
- Sixth run of Session 1: validation.
- Entire Session 2: held-out test.
- Normalization fitted only on training data; checkpoints chosen using validation results.

**Reported MS1 results:** 78.05% test accuracy and 0.7782 macro-F1, versus 25.09% majority-class baseline accuracy.

*Note*: The exact local data-setting names in `03_Model.ipynb` have not been independently checked here. Confirm its path configuration rather than copying the MS2 setting blindly.

### 6. Run MS2 (nine-fold cross-subject classification)

Open `04_LOSO.ipynb`. In its data-loading cell near the top, **change the default Hugging Face setting** to the local path:

```python
DATA_SOURCE = "local"
LOCAL_DATA_DIR = Path("data/processed")
```

Or, if you have a local archive containing the two required files:

```python
DATA_SOURCE = "local_zip"
LOCAL_ZIP_PATH = Path("bnci_preprocessed.zip")
```

Keep the ZIP in the project root (or supply its actual path). In `local_zip` mode, the notebook extracts data under `data/processed/`. It searches recursively for the two specified filenames and expects **exactly one** of each; remove duplicate copies if its file check fails.

To reproduce *only the final MS2 evaluation*, run:

- **Code cells 1–8 after the initial package-install cell:** imports, data loading, checks, subject-disjoint folds, training-only normalization, model definitions and evaluation utilities. In Jupyter, identify them by their comments/headings rather than relying solely on numbered cell positions.
- **The cell headed `#selected EEGNet configuration for final LOSO evaluation`.** This sets the final model and training hyperparameters.
- **The cell headed `#run the experiment`**, with `FOLDS_TO_RUN = list(folds)` for all nine folds, followed by the summary/results cells.

The intervening hyperparameter sweeps and ShallowFBCSPNet experiments are optional if your purpose is to reproduce the final metrics; running the entire notebook from top to bottom will also run those experiments and take substantially longer.

The final MS2 evaluation uses 9 folds × 3 random seeds (42, 123, 456) = 27 runs. Each fold uses seven training subjects, one validation subject, and one held-out test subject, with no subject overlap. The notebook saves run results, summary CSVs, and checkpoints under `loso_results/`.

**Reported MS2 results:** 56.40% mean test accuracy and 53.87% mean macro-F1, compared with a 24.85% majority-class accuracy baseline.

### 7. Check reproducibility

Verify that:

- Data loading finds exactly one expected NPZ and metadata CSV.
- Input arrays have 22 channels × 480 time points and matching labels/metadata.
- All nine participants appear and no training, validation, or test subjects overlap within a fold.
- The full MS2 run produces 27 test evaluations.
- Selection and early stopping use validation loss, not test-set accuracy.

MS2 includes a small-batch overfitting diagnostic, reproducibility checks, confusion matrices, and results summaries. Exact rerun metrics can differ with dependency versions, hardware and nondeterministic operations. The MS2 report records Python 3.14.6, PyTorch 2.14.1 (CUDA 12.6), Braindecode 2.1.0, and an NVIDIA GTX 1650.

## Evaluation and results

| Metric | MS1: Subject 1, held-out session | MS2: nine unseen test subjects |
|---|---:|---:|
| **Test accuracy** | **78.05%** | **56.40%** (mean) |
| **Test macro-F1** | **0.7782** | **0.5387** (mean) |
| **Majority-class baseline accuracy** | **25.09%** | **24.85%** |

The MS1 and MS2 results evaluate different generalization settings. MS1 tests a different session from a participant included during training; MS2 holds out the participant altogether. The lower MS2 score is not a like-for-like regression.

### What was observed in MS2

- Mean test accuracy varied strongly between participants: 77.84% for Subject 3, compared with 39.24% for Subject 5 and 41.18% for Subject 6.
- The between-subject accuracy standard deviation was 12.40 percentage points, while the variation between three overall seed-specific accuracy averages was 0.89 percentage points.
- For a selected run (Fold 1, seed 42), a confusion matrix showed substantial confusion between imagined tongue and feet movements; this single-run matrix is not an aggregate over all folds.
- Exploratory comparisons included hyperparameters, frequency-band filtering, filter banks, and **ShallowFBCSPNet**. Those alternatives did not consistently outperform the selected EEGNet configuration on held-out validation data.

## Methodological safeguards and limitations

- Subject-disjoint training, validation, and test splits for MS2.
- Training-only normalization to avoid leakage from held-out participants.
- ICA fitted independently to recordings without class labels; this is offline evaluation, not a live/online BCI validation.
- Three fixed MS2 seeds, validation-based model selection, saved configurations and checkpoints.
- A one-batch overfitting test reached 100% training accuracy on 16 examples, providing an implementation check—not evidence of generalization.
- Results are based on nine available participants; transfer performance is variable and may not extrapolate to other populations or EEG datasets.

## Future research

The next questions focus on why performance transfers between some participants but not others:

- **Cross-subject EEG alignment** to reduce distribution differences between recordings.
- **Subject-balanced training** to mitigate participant-level imbalance.
- Analysis of weaker-performing participants, particularly Subjects 5 and 6, for possible differences in signal quality, EEG distributions and motor imagery patterns.
- Continued **subject-disjoint evaluation across multiple seeds** to assess genuine generalization gains.

These are *proposed directions*, not completed experiments.

## Data availability and references

The prepared data used in the experiments are held in a private Hugging Face dataset repository and are not publicly downloadable without authorization. Local reproduction is intended to work by regenerating the preprocessed files from the original BNCI2014_001 source data, or by supplying an authorized local copy of the preprocessed data. Do not commit access tokens or data files to the public repository. Respect the original dataset's terms of use.

- [BNCI2014_001 — MOABB documentation](https://moabb.neurotechx.com/docs/generated/moabb.datasets.BNCI2014_001.html)
- Lawhern et al. (2018), *EEGNet: A Compact Convolutional Neural Network for EEG-based Brain–Computer Interfaces*. [DOI](https://doi.org/10.1088/1741-2552/aace8c)
- Schirrmeister et al. (2017), *Deep Learning with Convolutional Neural Networks for EEG Decoding and Visualization*.

Reproducibility status: The MS2 local-loading settings and final-evaluation cell sequence have been checked against the supplied `04_LOSO.ipynb`. A completely fresh end-to-end rerun of all four notebooks has not been performed; in particular, inspect the current preprocessing and MS1 notebooks' path settings before relying on the workflow unchanged.
