


# Task 1 — Baseline FCN Model

## 1. Model Architecture

- We built a Baseline FCN (Fully Convolutional Network) from scratch for image segmentation.
- The model follows a U-Net style Encoder–Decoder structure.
- It uses no fully connected (`nn.Linear`) layers.
- The encoder extracts important features from the input image using convolution layers.
- It has three downsampling stages, where the number of channels increases from 3 to 32, 64, and 128.
- A bottleneck layer with 256 channels is used to learn deeper image features.
- The decoder gradually increases the image size using transposed convolutions.
- Skip connections are used to bring back important details from the encoder.
- Finally, a 1×1 convolution produces three output classes for every pixel:
  - Pet
  - Background
  - Boundary

The final output shape is `[B, 3, 128, 128]`.

## 2. Training Setup

We trained the model using the following settings:

- Training images: 1,600
- Validation images: 400
- Random seed: 42
- Batch size: 16
- Training epochs: 20
- Optimizer: Adam
- Learning rate: 0.001
- Loss function: Cross-Entropy Loss

We evaluated the model on the validation dataset after training.

## 3. Results

The best result was achieved at Epoch 16.

| Evaluation Metric | Score |
| --- | --- |
| Mean IoU (mIoU) | 0.6777 |
| Pixel Accuracy | 0.8668 |
| Pet IoU | 0.7506 |
| Background IoU | 0.8568 |
| Boundary IoU | 0.4257 |

### What Does This Mean?

The model performed well at identifying pets and backgrounds. However, it had more difficulty detecting boundary pixels.

The trained model and training history were saved in `results/task1_baseline_fcn/`.

---

# Task 2 — Comparing Different Loss Functions

## 1. Purpose

In Task 2, we tested different loss functions to find out which one gives the best image segmentation results.

We used the same model architecture, model initialization, dataset splits, and training settings for a fair comparison.

We tested four different loss functions.

## 2. Loss Functions Tested

### 1. Cross-Entropy Loss (CE)

- This was the standard loss function used in Task 1.
- It compares the predicted class of each pixel with its actual class.
- It achieved an mIoU of 0.6777.

### 2. Weighted Cross-Entropy Loss

- In our dataset, boundary pixels are much fewer than pet and background pixels.
- To solve this imbalance, we gave more importance to boundary pixels.
- The model improved its boundary detection compared to standard Cross-Entropy.
- It achieved an mIoU of 0.6802.

### 3. Soft Dice Loss

- This loss function focuses on how well the predicted regions overlap with the actual regions.
- It helps the model learn better segmentation results, especially when some classes have fewer pixels.
- It achieved the highest mIoU of 0.6895.

### 4. Combined CE + Dice Loss

- This loss combines Cross-Entropy Loss and Dice Loss.
- Both losses were given equal importance (50% each).
- It achieved an mIoU of 0.6882.

## 3. Results Comparison

| Loss Function | mIoU | Pet IoU | Background IoU | Boundary IoU | Pixel Accuracy |
| --- | --- | --- | --- | --- | --- |
| CE | 0.6777 | 0.7506 | 0.8568 | 0.4257 | 0.8668 |
| Weighted CE | 0.6802 | 0.7462 | 0.8480 | 0.4463 | 0.8600 |
| Dice | 0.6895 | 0.7604 | 0.8550 | 0.4530 | 0.8697 |
| CE + Dice | 0.6882 | 0.7639 | 0.8605 | 0.4401 | 0.8731 |

## 4. Key Findings

- **CE Loss:** Gave a good starting result but was less effective at detecting boundary pixels.
- **Weighted CE Loss:** Improved boundary detection by giving more importance to boundary pixels.
- **Dice Loss:** Achieved the highest overall mIoU and the highest Boundary IoU.
- **CE + Dice Loss:** Achieved the highest pixel accuracy and Background IoU.

## 5. Final Selection

**Selected Loss Function: Soft Dice Loss**

We selected Soft Dice Loss because it achieved the highest overall mIoU score of **0.6895**.

It also achieved the highest Boundary IoU score of **0.4530**, meaning it was better at identifying object boundaries than the other tested loss functions.

Although CE + Dice achieved slightly higher pixel accuracy, Dice Loss gave the best overall segmentation performance based on mIoU.

The final comparison results were saved in:

`results/task2_loss_study_summary.json`

---

# Overall Conclusion

In Task 1, we successfully built and trained a Baseline FCN model for image segmentation. In Task 2, we tested four different loss functions to improve its performance.

Our experiments showed that Soft Dice Loss performed the best overall, increasing the mIoU from **0.6777 to 0.6895**.

Therefore, we selected Soft Dice Loss as the best loss function for our image segmentation model.
