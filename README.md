# FCN-Image-Segmentation
Image segmentation using a U-Net-style Fully Convolutional Network (FCN), with experiments comparing different loss functions.
FCN Image Segmentation
Project Overview

This project implements a Fully Convolutional Network (FCN) using a U-Net-style Encoder-Decoder architecture for image segmentation.

The model classifies each pixel into three categories:

Pet
Background
Boundary
Task 1: Baseline FCN

A Baseline FCN model was built from scratch without using any fully connected layers.

Model Details
Architecture: U-Net-style Encoder-Decoder
Convolution layers with Batch Normalization and ReLU
Max Pooling for downsampling
Transposed Convolutions for upsampling
Skip Connections
Output classes: 3
Training Configuration
Training images: 1,600
Validation images: 400
Batch size: 16
Epochs: 20
Optimizer: Adam
Learning rate: 0.001
Loss function: Cross-Entropy Loss
Random seed: 42
Baseline Results
mIoU: 0.6777
Pixel Accuracy: 0.8668
Pet IoU: 0.7506
Background IoU: 0.8568
Boundary IoU: 0.4257
Task 2: Loss Function Comparison

Four loss functions were tested using the same model and training settings.

Loss Function	mIoU
Cross-Entropy	0.6777
Weighted Cross-Entropy	0.6802
Soft Dice Loss	0.6895
CE + Dice Loss	0.6882
Best Loss Function

Soft Dice Loss was selected because it achieved the highest overall mIoU of 0.6895 and the highest Boundary IoU of 0.4530.

Final Conclusion

The experiments showed that Soft Dice Loss provided the best overall segmentation performance among the four tested loss functions.

Technologies Used
Python
PyTorch
NumPy
Matplotlib
Deep Learning
Image Segmentation
