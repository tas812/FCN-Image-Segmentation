# FCN Image Segmentation

A PyTorch project that trains and compares fully convolutional networks for pixel-level segmentation of the [Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/). The implementation covers baseline architecture, loss functions, learning-rate schedules, and deep supervision.

The notebook predicts three classes:

| Class | Label |
| --- | ---: |
| Pet | 0 |
| Background | 1 |
| Boundary | 2 |

The original trimap labels `1`, `2`, and `3` are remapped to `0`, `1`, and `2`.

![Training and validation curves](report_assets/all_training_validation_curves.png)

## Project contents

| File | Description |
| --- | --- |
| [`UPDATE3.ipynb`](UPDATE3.ipynb) | Complete data preparation, training, evaluation, and report-generation workflow |
| [`REPORT.md`](REPORT.md) | Experimental findings, result tables, curves, and qualitative examples |
| [`report_assets/`](report_assets/) | Generated training curves and qualitative test predictions |

## Model

The baseline is a U-Net-style fully convolutional encoder-decoder:

- Three encoder stages: 32, 64, and 128 channels
- 256-channel bottleneck
- Transposed-convolution upsampling
- Encoder skip connections
- Three-class `1 x 1` final prediction head
- No fully connected (`nn.Linear`) layers
- Output shape: `[batch_size, 3, 128, 128]`

Task 4 adds auxiliary prediction heads to decoder stages `d3` and `d2`. These heads use the same loss as the final head and are trained with:

```text
L_total = L_final + lambda_d3 * L_d3 + lambda_d2 * L_d2
```

## Experiments

All runs use a seed of `42`, a batch size of `16`, Adam, and 20 epochs. The official dataset split is divided into 1,600 training images and 400 validation images, with a separate 2,000-image test set.

### Task 1: Baseline

The baseline FCN was trained with cross-entropy loss.

### Task 2: Loss functions

Four loss configurations were compared with identical model initialization, data splits, and training settings:

| Configuration | Test mIoU | Pet IoU | Background IoU | Boundary IoU | Pixel accuracy |
| --- | ---:| ---:| ---:| ---:| ---:|
| Cross-entropy | 0.6809 | 0.7550 | 0.8605 | 0.4271 | 0.8705 |
| Weighted cross-entropy | 0.6893 | 0.7474 | 0.8538 | 0.4666 | 0.8639 |
| Dice | 0.6973 | 0.7658 | 0.8686 | 0.4574 | 0.8775 |
| Cross-entropy + Dice | **0.6988** | 0.7626 | 0.8671 | 0.4668 | 0.8765 |

Cross-entropy + Dice was selected for the learning-rate experiments based on validation mIoU.

### Task 3: Learning rate

The selected loss was tested with fixed learning rates and cosine annealing:

| Configuration | Test mIoU |
| --- | ---:|
| `0.01`, fixed | 0.6511 |
| `0.001`, fixed | 0.6988 |
| `0.0001`, fixed | 0.6547 |
| `0.001`, cosine decay | **0.7052** |

An initial learning rate of `0.001` with cosine decay was selected for Task 4.

### Task 4: Deep supervision

Auxiliary losses were added to the decoder stages:

| Auxiliary weights (`d3`, `d2`) | Test mIoU | Pet IoU | Background IoU | Boundary IoU | Pixel accuracy |
| --- | ---:| ---:| ---:| ---:| ---:|
| `(0, 0)` final head only | 0.7052 | 0.7717 | 0.8726 | 0.4712 | 0.8797 |
| `(0.5, 0.5)` equal weights | 0.7096 | 0.7764 | 0.8759 | 0.4765 | 0.8826 |
| `(0.75, 0.25)` decreasing weights | **0.7117** | 0.7794 | 0.8768 | 0.4790 | 0.8838 |

The decreasing-weight configuration achieved the strongest validation and test performance.

## Best configuration

| Setting | Value |
| --- | --- |
| Loss | Cross-entropy + Dice |
| Initial learning rate | `0.001` |
| Schedule | Cosine annealing |
| Auxiliary weights | `d3 = 0.75`, `d2 = 0.25` |
| Epochs | 20 |
| Best validation mIoU | 0.7046 |
| Test mIoU | **0.7117** |
| Test pixel accuracy | 0.8838 |

For qualitative test predictions and error maps, see [`REPORT.md`](REPORT.md).

![Qualitative test predictions](report_assets/qualitative_six_test_images.png)

## Setup

Python, PyTorch, torchvision, NumPy, Pillow, and Matplotlib are required. A GPU is recommended but not required.

```bash
python -m pip install torch torchvision numpy pillow matplotlib
```

Open the notebook in Jupyter or Google Colab:

```bash
jupyter notebook UPDATE3.ipynb
```

The notebook downloads the Oxford-IIIT Pet dataset through `torchvision.datasets.OxfordIIITPet`; no Kaggle account or manual dataset download is required.

## Reproduce the experiments

1. Install the dependencies above.
2. Open [`UPDATE3.ipynb`](UPDATE3.ipynb).
3. Run all cells from top to bottom.

The notebook automatically:

- Downloads and prepares the dataset
- Resizes images and masks to `128 x 128`
- Creates train, validation, and test loaders
- Trains and validates each configuration
- Saves the best checkpoint and epoch history for each run
- Evaluates the selected checkpoints on the test set
- Generates the figures under `report_assets/`

The notebook uses the official trainval and test lists and only the training split for class-weight and model-tuning decisions. The test set remains untouched until final evaluation.

## Metrics

- **Mean IoU (mIoU):** Mean intersection-over-union across pet, background, and boundary classes
- **Class IoU:** Intersection-over-union for one class
- **Pixel accuracy:** Fraction of correctly classified pixels

The per-pixel confusion matrix uses rows for ground-truth classes and columns for predicted classes.

## Notes

- `torchvision` downloads the dataset on first use.
- Model checkpoints and histories are generally written under `results/` when running the notebook.
- Recorded timing values sum training and validation time per epoch and exclude some setup and saving overhead.
- Report assets are included so the figures can be viewed without rerunning the notebook.
