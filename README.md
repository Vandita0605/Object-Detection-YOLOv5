# YOLOv5 Object Detection

## Overview

This project demonstrates real-time object detection using the YOLOv5 (You Only Look Once) deep learning model. The implementation was carried out in Google Colab using Python and PyTorch, where the model was used to detect and classify multiple objects within images.

---

## Features

- Object detection using the YOLOv5 model
- Detection of multiple object classes
- Bounding box visualization
- Confidence score prediction
- Inference on custom images

---

## Technologies Used

- Python
- Google Colab
- YOLOv5 (Ultralytics)
- PyTorch
- Pillow (PIL)
- Git

---

## Project Structure

```
yolov5-object-detection/
│
├── Object_Detection_YOLOv5.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── images/
    ├── sample_detection_1.jpg
    ├── sample_detection_2.jpg
    └── sample_detection_3.jpg
```

---

## Sample Results

The notebook performs object detection on sample images and predicts:

- Person
- Tie
- Bottle
- Pizza
- Bed
- Backpack
- Cell Phone
- Book

Example outputs are available in the `images/` directory.

---

## How to Run

1. Open the notebook in Google Colab.
2. Clone the YOLOv5 repository.
3. Install the required dependencies.
4. Upload or select an image.
5. Run the inference cells to generate predictions.

---

## Future Improvements

- Real-time webcam detection
- Video object detection
- Support for custom-trained datasets
- Migration to newer YOLO versions