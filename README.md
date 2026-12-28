# Pothole Detection using YOLO26

## Project Overview
This project detects potholes in road images. The model draws a box around each pothole and shows a confidence score.

## Problem Description
Potholes can damage cars and cause accidents. Finding them by hand takes time.
The goal is to detect potholes automatically from a road photo.

- **Input:** a road image
- **Output:** boxes around the potholes, each with a confidence score
- **Task:** Object Detection

## Dataset & Model Used
**Dataset:** [Pothole Detection Dataset](https://github.com/jaygala24/pothole-detection) by Jay Gala (MIT License)

- 1,243 images, 4,076 labeled potholes, 1 class
- Split: 994 train, 124 validation, 125 test

Citation: Chitale, Kekre, Shenai, Karani, Gala, "Pothole Detection and Dimension Estimation System using Deep Learning (YOLO) and Image Processing", IVCNZ 2020.

**Model:** YOLO26n (Ultralytics). It is small and fast. I used a pretrained model and trained it on the pothole images (transfer learning).

## Workflow / Architecture
1. Download the dataset
2. Split it into train, validation and test
3. Preprocessing: images resized to 640
4. Augmentation: horizontal flip, rotation (10 degrees), brightness change
5. Train for 30 epochs on a T4 GPU
6. Evaluate on the test images
7. Export the model to ONNX

## Results & Evaluation
| Metric | Validation | Test |
|---|---|---|
| Precision | 0.696 | 0.785 |
| Recall | 0.629 | 0.575 |
| mAP50 | 0.682 | 0.687 |
| mAP50-95 | 0.334 | 0.349 |

### Successful prediction
![Successful prediction](images/success.jpg)

### Failure case
![Failure case](images/failure.jpg)

The model misses some potholes (test recall is 0.575). The boxes are also not always tight, which lowers mAP50-95.

## Deployment / Optimization
The trained model was exported to ONNX (`best.onnx`) and tested on an image.
This makes it easier to use the model in other apps and devices, for example with a car camera to report damaged roads.

## Technologies Used
Python, Ultralytics YOLO26, PyTorch, OpenCV, ONNX, Google Colab

## How to Run the Project
1. Open `pothole_detection.ipynb` in Google Colab
2. Select Runtime > Change runtime type > T4 GPU
3. Run the cells from top to bottom (Google Drive access is needed to save the model)

## Future Improvements
- Add more images, especially small and far potholes
- Train for more epochs
- Try a bigger model such as YOLO26s
- Test on local street photos
- Try quantization to make the model lighter

## SDAIA Academy GitHub Repository Link
https://github.com/SDAIAAcademy
