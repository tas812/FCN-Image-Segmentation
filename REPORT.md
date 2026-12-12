# Oxford-IIIT Pet Segmentation Report

## Task 1: Dataset and baseline

The Oxford-IIIT Pet trimaps label pet, background, and boundary pixels as 1, 2, and 3; these were remapped to 0, 1, and 2. With seed 42, the official lists supplied 2,000 trainval images (1,600 training and 400 validation) and a disjoint 2,000-image test set. Images and masks were resized to 128 × 128. All runs used Adam, batch size 16, and 20 epochs. The baseline is a U-Net-style fully convolutional encoder–decoder with skip connections and a three-class output head.

The cross-entropy baseline reached **0.6809 test mIoU** (pet 0.7550, background 0.8605, boundary 0.4271; pixel accuracy 0.8705). The same baseline run is reused as the Task 2 cross-entropy result.

## Task 2: Loss study

| Configuration | Test mIoU | Pet IoU | Background IoU | Boundary IoU | Pixel accuracy | Best epoch / trained | Recorded train + val (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Cross-entropy | 0.6809 | 0.7550 | 0.8605 | 0.4271 | 0.8705 | 18 / 20 | 366.4 |
| Weighted cross-entropy | 0.6893 | 0.7474 | 0.8538 | 0.4666 | 0.8639 | 20 / 20 | 378.5 |
| Dice | 0.6973 | 0.7658 | 0.8686 | 0.4574 | 0.8775 | 20 / 20 | 382.4 |
| Cross-entropy + Dice | **0.6988** | 0.7626 | 0.8671 | 0.4668 | 0.8765 | 18 / 20 | 378.9 |

Cross-entropy + Dice had the highest validation mIoU (0.6917) and was selected for Tasks 3 and 4.

## Task 3: Learning-rate study

All configurations used cross-entropy + Dice.

| Configuration | Test mIoU | Pet IoU | Background IoU | Boundary IoU | Pixel accuracy | Best epoch / trained | Recorded train + val (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0.01, fixed | 0.6511 | 0.7177 | 0.8393 | 0.3963 | 0.8526 | 20 / 20 | 390.9 |
| 0.001, fixed | 0.6988 | 0.7626 | 0.8671 | 0.4668 | 0.8765 | 18 / 20 | 385.4 |
| 0.0001, fixed | 0.6547 | 0.7166 | 0.8349 | 0.4127 | 0.8492 | 13 / 20 | 380.7 |
| 0.001, cosine decay | **0.7052** | 0.7717 | 0.8726 | 0.4712 | 0.8797 | 20 / 20 | 380.4 |

The 0.001 initial learning rate with cosine decay had the highest validation mIoU (0.6961) and was selected for Task 4.

## Task 4: Deep supervision study

Auxiliary heads at decoder stages `d3` and `d2` predict full-resolution masks. Each head uses the selected cross-entropy + Dice loss, with `L_total = L_final + lambda_d3 × L_d3 + lambda_d2 × L_d2`. All three configurations used the 0.001 cosine schedule.

| Configuration (`lambda_d3`, `lambda_d2`) | Test mIoU | Pet IoU | Background IoU | Boundary IoU | Pixel accuracy | Best epoch / trained | Recorded train + val (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Final head only (0, 0) | 0.7052 | 0.7717 | 0.8726 | 0.4712 | 0.8797 | 20 / 20 | 383.0 |
| Equal weights (0.5, 0.5) | 0.7096 | 0.7764 | 0.8759 | 0.4765 | 0.8826 | 17 / 20 | 386.1 |
| Decreasing weights (0.75, 0.25) | **0.7117** | 0.7794 | 0.8768 | 0.4790 | 0.8838 | 18 / 20 | 386.0 |

The runs reached a common validation mIoU target of 0.6265 at epochs 7, 6, and 5, respectively. Deep supervision therefore improved convergence speed and final accuracy in these runs. Decreasing weights improved test mIoU by 0.0065 over the final-head-only configuration.

## Best configuration

The single best configuration was selected by validation mIoU and evaluated on the same 2,000-image test set.

| Configuration | Loss | Initial LR / schedule | Aux weights (`d3`, `d2`) | Validation mIoU | Test mIoU | Pet IoU | Background IoU | Boundary IoU | Pixel accuracy | Best epoch / trained | Recorded train + val (s) |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Task 4: decreasing auxiliary weights | Cross-entropy + Dice | 0.001 / cosine | (0.75, 0.25) | 0.7046 | **0.7117** | 0.7794 | 0.8768 | 0.4790 | 0.8838 | 18 / 20 | 386.0 |

## Training and validation curves

The figure shows training and validation loss for every Task 1–3 configuration. For Task 4, it shows comparable final-head training and validation loss, plus validation mIoU; total training loss includes auxiliary terms and is not directly comparable between weighting schemes.

![Training and validation curves for Tasks 1–4](report_assets/all_training_validation_curves.png)

## Qualitative test results

The figure shows six test images with input, ground truth, prediction, and error map: three near the median image mIoU and the three lowest-scoring cases (0.1066, 0.1545, and 0.1728). In those three cases, the supplied masks appear to mark the whole image as background despite visible cats; their low scores reflect this disagreement and are not clear visual segmentation failures.

![Six test examples, including failure cases](report_assets/qualitative_six_test_images.png)

Recorded times sum per-epoch training and validation time and exclude some setup and saving overhead.
