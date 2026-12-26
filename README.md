# Baseline-Preserving-Residual-Attention-SCA

Code, configurations, ablation results, and 100-permutation Guessing Entropy (GE) evaluations for:
**"A Baseline-Preserving Residual Attention Architecture for Trace-Efficient Deep Learning Side-Channel Analysis"** (ASCADv1 fixed-key).

## Contents
- `configs/`: Experiment configuration JSON files (hyperparameters, architecture notes).
- `results/`: Ablation and key-rank evaluation CSV tables.
- `figures/`: Guessing entropy curves and ablation plots.

## 100-Permutation Guessing Entropy Summary (ASCADv1 Fixed-Key, Target Byte 2)
| Model | Total Params | Trainable Params | First Mean GE=0 | GE@200 | GE@500 | GE@1000 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| EXP_01 (CNN Baseline) | 66,652,544 | 66,652,544 | > 1000 traces | 5.47 ± 8.53 | 1.52 ± 3.78 | 0.09 ± 0.35 |
| EXP_06 (Residual Attention) | 66,653,057 | 513 | > 1000 traces | 5.90 ± 8.79 | 1.73 ± 4.02 | 0.12 ± 0.45 |
| Zaid-CNN (35 epochs) | 16,960 | 16,960 | 700 traces | 1.59 ± 4.38 | 0.10 ± 0.52 | 0.00 ± 0.00 |

## Large Files
Trained models (`.keras` / `.h5`) and `ASCAD.h5` exceed GitHub's file size limit and are excluded from this repository.
