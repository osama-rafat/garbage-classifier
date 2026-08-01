# Garbage Classification using Deep Learning

An end-to-end deep learning project for classifying garbage into **10 waste categories** using **TensorFlow**, **MobileNetV2 Transfer Learning**, and the **Garbage Classification v2** dataset from Kaggle.

## Dataset

- **Source:** https://www.kaggle.com/datasets/sumn2u/garbage-classification-v2
- **Classes (10):**
  - Battery
  - Biological
  - Cardboard
  - Clothes
  - Glass
  - Metal
  - Paper
  - Plastic
  - Shoes
  - Trash

---

## Features

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Image augmentation
- MobileNetV2 Transfer Learning
- Fine-tuning
- Early Stopping
- Class Weighting
- Confusion Matrix
- Classification Report
- Single Image Prediction
- TensorFlow.js Conversion
- Live Camera Classification
- Google Colab Ready

---

## Project Structure

```
garbage-classifier/
│
├── 01_download_data.py
├── 02_eda.py
├── 03_preprocess_split.py
├── 04_train.py
├── 05_evaluate.py
├── 06_inference.py
├── 07_convert_to_tfjs.py
├── 08_build_and_open_camera_app.py
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Model

The model uses **MobileNetV2** pretrained on ImageNet.

Training includes:

- Transfer Learning
- Fine-tuning
- Data Augmentation
- Class Weights
- Early Stopping

---

## Workflow

1. Download Dataset
2. Exploratory Data Analysis
3. Data Cleaning
4. Train / Validation / Test Split
5. Model Training
6. Model Evaluation
7. Single Image Prediction
8. TensorFlow.js Conversion
9. Live Camera Web App

---

## Technologies

- Python
- TensorFlow / Keras
- MobileNetV2
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow.js
- Google Colab

---

## Results

The trained model predicts one of the following classes:

- Battery
- Biological
- Cardboard
- Clothes
- Glass
- Metal
- Paper
- Plastic
- Shoes
- Trash

Evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

## Installation

```bash
git clone https://github.com/osama-rafat/garbage-classifier.git
cd garbage-classifier

pip install -r requirements.txt
```

---

## Run

Execute the scripts in order:

```text
01_download_data.py
02_eda.py
03_preprocess_split.py
04_train.py
05_evaluate.py
06_inference.py
07_convert_to_tfjs.py
08_build_and_open_camera_app.py
```

---

## Author

**Osama Rafat**

Computer Science Student

Deep Learning • Computer Vision • Machine Learning
