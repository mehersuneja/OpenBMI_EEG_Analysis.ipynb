# OpenBMI_EEG_Analysis
# P300 Detection on the OpenBMI Speller Dataset

Detecting the P300 brain response in EEG and comparing three classifiers (LDA, linear SVM, xDAWN + LDA) on the OpenBMI ERP/P300 speller data.

Coursework project, Manipal University Jaipur.

## What this project is

In a P300 speller, a person looks at one letter on a 6x6 grid while rows and columns flash. Flashes that touch the letter they are looking at (**targets**, about 1 in 6) produce a small positive voltage about 300 ms later. Other flashes (**non-targets**) do not. The task is to decide, for every flash, whether it is a target.

**Dataset:** OpenBMI ERP/P300 speller data, Lee et al. (2019), *GigaScience*. 54 participants, 2 sessions, 62 EEG channels at 1000 Hz. Only the ERP/P300 part is used (not motor imagery or SSVEP).
Source: <https://gigadb.org/dataset/100542>, paper: <https://pmc.ncbi.nlm.nih.gov/articles/PMC6501944/>

## Repository layout

| `P300_OpenBMI_Project.ipynb` | Original single-participant baseline (participant 1, session 1, LDA, ERP plots) |
| `<preprocessing notebook>.ipynb` | Preprocessing: download, load, filter, epoch, baseline-correct, ERP plots |
| `P300_OpenBMI_Classifiers.ipynb` | Classification and evaluation: LDA, SVM, xDAWN+LDA, multi-participant run |
| `P300_Classifier_Walkthrough.pdf` | Plain-language explanation of every pipeline step |
| `OpenBMI_P300_Project_Review.pdf` | Short review of the work done and results |
| `OpenBMI_P300_Papers_Combined.pdf` | Collected papers, 2024-26 focus plus classics |


## Pipeline

1. **Band-pass filter** 0.5 to 40 Hz (zero-phase, `sosfiltfilt`).
2. **Downsample** 1000 Hz to 100 Hz.
3. **Epoch**: -200 ms to +800 ms around each flash.
4. **Baseline-correct** using the -200 to 0 ms window.
5. **Features**: average each channel in 50 ms steps over 0 to 800 ms (62 x 16 = 992 values per flash).
6. **Train** on the calibration run (`EEG_ERP_train`), **test** on the later online run (`EEG_ERP_test`). The test run is never used for training.

## Methods compared

| Method | Description | Features |
| LDA | Shrinkage LDA, equal class priors | 992 |
| SVM | Linear SVM, balanced class weights | 992 |
| xDAWN + LDA | xDAWN-style spatial filter (4 virtual channels), then shrinkage LDA | 64 |

All methods use the same data, features and train/test split.

## Metrics

Only 1 in 6 flashes is a target, so a model that always says "non-target" scores 83.3% plain accuracy. We therefore report:

- **Balanced accuracy**: average of the target hit rate and the non-target hit rate. Chance = 0.50.
- **AUC**: probability that a random target scores higher than a random non-target. Chance = 0.50.

> An earlier version of this project reported 87.8% plain accuracy for participant 1. That number is mostly the class imbalance. The balanced-accuracy results below are the fair ones.

## Results

Balanced accuracy on the unseen online run, session 1.

 subj          LDA          SVM    xDAWN+LDA   (balanced accuracy)
    1        0.791        0.756        0.804
    2        0.948        0.930        0.982
    3        0.943        0.922        0.962
    4        0.761        0.759        0.796
    5        0.874        0.851        0.883
    6        0.929        0.891        0.966
    7        0.948        0.917        0.980
    8        0.869        0.834        0.862
    9        0.918        0.898        0.954
   10        0.896        0.871        0.899
---------------------------------------------
mean balanced acc: LDA 0.888  SVM 0.863  xDAWN+LDA 0.909
mean AUC         : LDA 0.949  SVM 0.928  xDAWN+LDA 0.957


## Limitations

- Single flashes are classified. Real spellers repeat flashes and combine them, which gives much higher letter accuracy.
- No blink or artifact rejection.
- Session 1 only, and a subset of the 54 participants.
- One model per participant. Cross-participant models were not tested.

## How to run

1. Open <https://colab.research.google.com> and choose **File > Upload notebook**.
2. Upload `P300_OpenBMI_Classifiers.ipynb`.
3. **Runtime > Run all**.


## Reference

Lee, M.-H., Kwon, O.-Y., Kim, Y.-J., et al. (2019). EEG dataset and OpenBMI toolbox for three BCI paradigms: an investigation into BCI illiteracy. *GigaScience*, 8(5), giz002.

OpenBMI dataset, available through GigaDB:
https://gigadb.org/dataset/100542
