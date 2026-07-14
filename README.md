# 🌾 Wheat Disease Classification Using Deep Learning

> A deep learning-based system for automatic wheat disease classification using transfer learning with multiple convolutional neural network architectures.

---

## 📖 Overview

Wheat is one of the world's most important cereal crops, yet its productivity is significantly affected by diseases that reduce both yield and grain quality. Early and accurate disease identification is essential for effective crop management, but traditional manual diagnosis is time-consuming and requires expert knowledge.

This project presents a **deep learning-based wheat disease classification system** capable of automatically identifying wheat diseases from leaf images. Four state-of-the-art convolutional neural network (CNN) architectures were implemented and evaluated using transfer learning techniques.

The trained models were integrated into a web-based application that allows users to upload wheat leaf images and receive instant disease predictions with confidence scores.

---

## 🎯 Project Objectives

- Develop an automated wheat disease classification system using deep learning.
- Compare the performance of multiple transfer learning architectures.
- Improve model generalization through data augmentation and class balancing.
- Build a practical web application for disease prediction.
- Provide a reproducible research workflow for future studies.

---

## 🧠 Models Implemented

The following transfer learning models were trained and evaluated:

| Model | Description |
|--------|-------------|
| **ResNet50** | Deep residual network using skip connections for robust feature extraction. |
| **MobileNetV2** | Lightweight CNN optimized for mobile and edge devices using depthwise separable convolutions. |
| **EfficientNetB3** | Efficient architecture using compound scaling for balanced performance and computational cost. |
| **InceptionV3 + CBAM** | InceptionV3 enhanced with Convolutional Block Attention Module (CBAM) to improve feature representation. |

---

## 🌱 Disease Classes

The system classifies the following five wheat conditions:

- Healthy
- Leaf Rust
- Septoria
- Stripe Rust
- Fusarium Head Blight (FHB)

---

## 🏗️ Project Pipeline

```
Wheat Leaf Image
        │
        ▼
Image Preprocessing
        │
        ▼
Data Augmentation
        │
        ▼
Transfer Learning Model
        │
        ▼
Disease Prediction
        │
        ▼
Web Application Output
```

---

## 📂 Dataset

The dataset used in this project contains labeled wheat leaf images organized into training, validation, and testing subsets.

### Dataset Structure

```text
Wheat_Disease_Dataset/

├── train/
│   ├── healthy/
│   ├── leaf_rust/
│   ├── septoria/
│   ├── stripe_rust/
│   └── FHB/
│
├── val/
│
└── test/
```

### 📥 Download Dataset

The dataset is publicly available on Kaggle:

**https://www.kaggle.com/datasets/yilikalfikru/wheat-leaf-disease-dataset-for-dl-classification**

After downloading the dataset, extract it and update the `DATASET_PATH` variable inside the notebooks before training.

---

## ⚙️ Methodology

The complete workflow consists of the following stages:

### 1. Data Preprocessing

- Image loading
- RGB color conversion
- Image resizing
- Model-specific preprocessing
- Normalization

### 2. Data Augmentation

To improve generalization and reduce overfitting, random augmentations were applied, including:

- Horizontal flipping
- Rotation
- Brightness adjustment

Additional augmentation was applied to minority or difficult disease classes.

### 3. Handling Class Imbalance

The models use balanced class weights computed from the training dataset to improve learning across all disease categories.

### 4. Transfer Learning

All models were initialized with ImageNet pretrained weights.

Training was performed in two phases:

**Phase 1**

- Freeze the pretrained backbone.
- Train only the custom classification layers.

**Phase 2**

- Unfreeze the final layers.
- Fine-tune the network using a lower learning rate.

---

## 🧩 Attention Mechanism

The InceptionV3 model was further enhanced using a **Convolutional Block Attention Module (CBAM)**.

CBAM improves feature extraction by enabling the network to focus on informative channels and spatial regions that are most relevant for disease recognition.

---

## 📊 Model Evaluation

Each model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Performance was measured on an unseen test dataset to assess the generalization capability of each architecture.

> **Note:** The detailed performance comparison of all models will be added after final evaluation.

---
## 📈 Model Performance Comparison

The following table summarizes the performance of the evaluated deep learning models.

## 📈 Model Performance Comparison

The following figures summarize the performance of the four deep learning models evaluated in this project.

### Comparison Table 1

<p align="center">
  <img src="screenshots2/comparison-table1.png" width="900">
</p>

### Comparison Table 2

<p align="center">
  <img src="screenshots2/comparison-table2.png" width="900">
</p>

## 📁 Repository Structure

```text
Wheat-Disease-Classification/

├── notebooks/
│   ├── ResNet50.ipynb
│   ├── MobileNetV2.ipynb
│   ├── EfficientNetB3.ipynb
│   └── InceptionV3_CBAM.ipynb
│
├── documentation/
│   └── Final_Year_Project_Documentation.pdf
│
├── screenshots/
│   ├── application_ui.png
│   ├── prediction_example.png
│   └── confusion_matrix.png
│
├── requirements.txt
│
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Wheat-Disease-Classification.git

cd Wheat-Disease-Classification
```

Replace `YOUR_USERNAME` with your GitHub username after creating the repository.

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the Dataset

Download the dataset from Kaggle:

**https://www.kaggle.com/datasets/yilikalfikru/wheat-leaf-disease-dataset-for-dl-classification**

Extract it and update the `DATASET_PATH` variable in the notebooks.

### 4. Run the Notebooks

Open any notebook using:

- Google Colab
- Jupyter Notebook

Train the desired model and evaluate its performance.

---

## 🌐 Web Application

The trained models are integrated into a web-based application where users can:

- Upload wheat leaf images
- Receive disease predictions
- View confidence scores
- Obtain automated classification results

*(Application screenshots are available in the `screenshots` folder.)*

---

## 🔮 Future Improvements

Potential future enhancements include:

- Larger and more diverse field datasets
- Disease severity estimation
- Mobile application deployment
- Real-time camera-based disease detection
- Explainable AI using Grad-CAM
- Model optimization for edge devices

---

## 📚 Project Resources

| Resource | Link |
|----------|------|
| Dataset | https://www.kaggle.com/datasets/yilikalfikru/wheat-leaf-disease-dataset-for-dl-classification |
| Training Notebooks | `notebooks/` |
| Project Documentation | `documentation/Final_Year_Project_Documentation.pdf` |
| Application Screenshots | `screenshots/` |

---

## 👨‍💻 Author

**Yilikal Fikru**

Department of Information Science

Haramaya University

---

## 📄 License

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.