# CIFAR-10 Image Classification: MLP, CNN, Regularisation, Width and Depth

PUSL3123 AI and Machine Learning, Assessment 1 (Set Exercises), NSBM Green University.

This repository holds our group's experiments on the CIFAR-10 dataset. We start with a multilayer perceptron (MLP), move to a convolutional neural network (CNN), reduce overfitting with dropout and data augmentation, and finally study how network width and depth change accuracy. Every notebook runs on its own in Google Colab.

## Notebooks

| Notebook | What it does |
|---|---|
| `00_dataset_and_methodology.ipynb` | Dataset checks (class balance, quality, near-duplicates), stratified split, normalisation, augmentation preview |
| `01_exercise1_mlp.ipynb` | Exercise 1: MLP baseline |
| `02_exercise2_cnn.ipynb` | Exercise 2: CNN and comparison with the MLP |
| `03_exercise3_regularisation.ipynb` | Exercise 3: dropout, data augmentation and a combined run |
| `04_exercise4_width_depth.ipynb` | Exercise 4: effect of width and depth |
| `05_push_to_github.ipynb` | Helper to save results and push to this repository |

## Setup and methodology

- **Data:** CIFAR-10, 60,000 colour images of 32x32 pixels in 10 balanced classes. The official 50,000 training images are split into 45,000 for training and 5,000 for validation (stratified, seed 42). The 10,000 test images are used only for final evaluation.
- **Pre-processing:** pixels scaled to [0, 1] and normalised per channel using training-split statistics only.
- **Augmentation (Exercise 3 only):** random horizontal flip (p = 0.5), rotation up to 10 degrees, translation up to 10%, applied to training images only.
- **Training:** PyTorch, Adam optimiser, learning rate 0.001, batch size 128, 30 epochs, cross-entropy loss, seed 42. The checkpoint with the lowest validation loss is kept.

## Models

| Model | Architecture | Parameters |
|---|---|---|
| MLP | 3072 -> 512 -> 256 -> 10, ReLU | 1,707,274 |
| Baseline CNN | Conv(3,32) - ReLU - Pool - Conv(32,64) - ReLU - Pool - Linear(4096,10) | 60,362 |

## Results

**Exercise 1 and 2: MLP against CNN (best-validation weights, test set)**

| Model | Parameters | Test accuracy | Test loss |
|---|---|---|---|
| MLP | 1,707,274 | 52.4% | 1.386 |
| CNN | 60,362 | 71.0% | 0.863 |

**Exercise 3: reducing overfitting (final weights, epoch 30)**

| Model | Train acc. | Test acc. | Gap (points) | Test loss |
|---|---|---|---|---|
| Baseline CNN | 94.8% | 69.2% | 25.6 | 1.501 |
| Dropout (p = 0.5) | 85.4% | 75.5% | 9.9 | 0.725 |
| Augmentation | 79.2% | 76.1% | 3.2 | 0.702 |
| Combined (extra) | 76.9% | 74.9% | 2.0 | 0.729 |

**Exercise 4: width and depth (validation set)**

| Group | Setting | Parameters | Best val acc. |
|---|---|---|---|
| Width | (16, 32) | 25,578 | 69.9% |
| Width | (32, 64) | 60,362 | 71.3% |
| Width | (64, 128) | 157,578 | 72.1% |
| Depth | 1 conv layer | 82,826 | 65.4% |
| Depth | 2 conv layers | 60,362 | 71.3% |
| Depth | 3 conv layers | 113,738 | 73.8% |
| Depth | 4 conv layers | 245,962 | 74.5% |

Each configuration was trained once with a single seed, so differences below about one point should not be treated as reliable.

## How to run

1. Open a notebook in Google Colab (Runtime > Change runtime type > T4 GPU).
2. Run the first setup cell. It mounts Google Drive and creates the folder `CIFAR10_Coursework` for results, checkpoints and figures.
3. Run the remaining cells in order. Results are saved as JSON and CSV files and figures in the `results` folder.
4. If Drive is read-only for your account, set `PROJECT_DIR = Path("/content/project")` in the setup cell and copy the `results` folder to Drive afterwards.

Set `CIFAR_QUICK=1` for a short test run before the full 30-epoch run.

## Repository layout

```
notebooks/    the six notebooks above
results/      JSON, CSV and figures from the full runs
README.md     this file
```
