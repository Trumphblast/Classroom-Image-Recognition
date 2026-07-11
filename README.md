# 🎯 Classroom Object Detection using YOLOv8

A simple object detection project that uses **YOLOv8** to identify common objects found in a classroom such as laptops, books, bags, chairs, bottles, mobile phones, and students.

## 📌 Project Overview

This project was developed as a **Bachelor of Computer Applications (BCA) Minor Project**.

The model is trained on a custom classroom dataset and can detect **22 different object classes** in images.

## ✨ Features

- Detects multiple classroom objects
- Custom dataset with 22 classes
- Built using YOLOv8
- Custom image annotation using LabelMe
- Supports image prediction and visualization

## 🛠️ Tech Stack

- Python
- YOLOv8 (Ultralytics)
- OpenCV
- LabelMe
- Google Colab

## 📂 Project Structure

```
project/
│
├── dataset/
│   ├── train/
│   │   ├── images/
│   │   └── labels/
│   ├── valid/
│   │   ├── images/
│   │   └── labels/
│
├── data.yaml
├── train.py
├── predict.py
├── requirements.txt
└── README.md
```

## 📊 Dataset

The dataset consists of classroom images captured using smartphones.

Objects include:

- Laptop
- Book
- Bag
- Chair
- Bottle
- Mobile Phone
- Pen
- Male
- Female
- and other classroom items

Images were manually annotated using **LabelMe**.

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/your-username/classroom-object-detection.git
cd classroom-object-detection
```

Install dependencies

```bash
pip install ultralytics opencv-python
```

## ▶️ Train the Model

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

model.train(
    data="data.yaml",
    epochs=50,
    imgsz=640
)
```

## 🔍 Run Prediction

```python
from ultralytics import YOLO

model = YOLO("best.pt")

model.predict(
    source="test_images/",
    save=True
)
```

Prediction results will be saved inside:

```
runs/detect/predict/
```

## 📈 Results

The model was evaluated using:

- Precision
- Recall
- mAP
- Training Loss

It successfully detects classroom objects with good accuracy on the custom dataset.

## 📖 Google Colab Notebook

https://colab.research.google.com/drive/1-rBjlZuOmyXEYiOBxruTg7r4q9v9s9S?usp=sharing

## 👨‍🎓 Project Information

**Project:** Classroom Object Detection using YOLOv8

**Course:** Bachelor of Computer Applications (BCA)

**Student:** Bharath Kumar J (CU22BSC003A)

**Guide:** Hariprasad Manjunath

## 📜 License

This project is created for educational and academic purposes.
