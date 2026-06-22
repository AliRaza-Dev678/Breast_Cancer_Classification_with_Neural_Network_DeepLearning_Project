# 🎗️ Breast Cancer Classification Using Neural Network

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge"/>
</p>

<p align="center">
  A deep learning project that classifies breast cancer tumors as <strong>Malignant</strong> or <strong>Benign</strong> using a fully connected Neural Network built with TensorFlow/Keras on the Wisconsin Breast Cancer Dataset.
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Model Architecture](#-model-architecture)
- [Results](#-results)
- [Technologies Used](#-technologies-used)
- [Getting Started](#-getting-started)
- [How to Run](#-how-to-run)
- [Key Concepts Covered](#-key-concepts-covered)
- [Medical Disclaimer](#️-medical-disclaimer)
- [Author](#-author)

---

## 🧠 Overview

This project applies a **Deep Neural Network (DNN)** to a real-world medical classification problem — detecting whether a breast cancer tumor is **Malignant (cancerous)** or **Benign (non-cancerous)**. It demonstrates how deep learning can be leveraged in the healthcare domain to assist in early diagnosis.

The full machine learning pipeline is implemented, including:
- Exploratory data analysis (EDA)
- Feature scaling and preprocessing
- Neural network design and training
- Model evaluation with accuracy, loss, and confusion matrix

---

## 🎯 Problem Statement

Breast cancer is one of the most common cancers worldwide. Early and accurate detection is critical to improving patient outcomes. This project builds a binary classification model that predicts the nature of a tumor (malignant vs. benign) from 30 numerical features extracted from digitized images of fine needle aspirate (FNA) of breast masses.

---

## 📊 Dataset

**Wisconsin Breast Cancer Dataset** — available directly via `sklearn.datasets`.

| Property          | Details                                      |
|-------------------|----------------------------------------------|
| Total Samples     | 569                                          |
| Features          | 30 numerical features                        |
| Classes           | 2 — Malignant (0) and Benign (1)             |
| Malignant Samples | 212                                          |
| Benign Samples    | 357                                          |
| Source            | `sklearn.datasets.load_breast_cancer()`      |

**Key Features Include:**
- Mean radius, texture, perimeter, area, smoothness
- Compactness, concavity, concave points, symmetry, fractal dimension
- (And their worst/standard error variants)

> No external download needed — the dataset is built into Scikit-Learn.

---

## 📁 Project Structure

```
Breast_Cancer_Classification/
│
├── Breast_Cancer_Classification_with_Neural_Network_DeepLearning_Project.ipynb
│   ├── 1. Import Libraries
│   ├── 2. Load & Explore Dataset
│   ├── 3. Exploratory Data Analysis (EDA)
│   ├── 4. Data Preprocessing (Standardization & Train-Test Split)
│   ├── 5. Build Neural Network Model
│   ├── 6. Compile & Train the Model
│   ├── 7. Evaluate Performance (Accuracy, Loss, Confusion Matrix)
│   ├── 8. Classification Report
│   └── 9. Predictions on New Data
│
└── README.md
```

---

## 🏗️ Model Architecture

The neural network is built using the **Keras Sequential API**:

```
Input Layer       →   30 neurons  (30 features)
Dense Layer 1     →   64 neurons  (Activation: ReLU)
Dropout Layer 1   →   20% dropout (Regularization)
Dense Layer 2     →   32 neurons  (Activation: ReLU)
Dropout Layer 2   →   20% dropout (Regularization)
Output Layer      →    1 neuron   (Activation: Sigmoid)
```

**Training Configuration:**

| Parameter        | Value                            |
|------------------|----------------------------------|
| Optimizer        | Adam                             |
| Loss Function    | Binary Crossentropy              |
| Metrics          | Accuracy                         |
| Epochs           | 20–50                            |
| Batch Size       | 32                               |
| Validation Split | 20%                              |

---

## 📈 Results

| Metric               | Score      |
|----------------------|------------|
| Training Accuracy    | ~98–99%    |
| Validation Accuracy  | ~96–98%    |
| Test Accuracy        | ~96–98%    |
| Precision (Benign)   | ~97%       |
| Recall (Malignant)   | ~96%       |

> The model demonstrates strong performance on this medical binary classification task, with high recall on malignant cases — critical for minimizing false negatives in cancer detection.

---

## 🛠️ Technologies Used

| Technology       | Purpose                                 |
|------------------|-----------------------------------------|
| Python 3.8+      | Programming Language                    |
| TensorFlow 2.x   | Deep Learning Framework                 |
| Keras            | High-level Neural Network API           |
| Scikit-Learn     | Dataset Loading, Preprocessing, Metrics |
| NumPy            | Numerical Computations                  |
| Pandas           | Data Analysis & Manipulation            |
| Matplotlib       | Training Curves Visualization           |
| Seaborn          | Confusion Matrix Heatmap & EDA Plots    |
| Jupyter Notebook | Interactive Development Environment     |

---

## 🚀 Getting Started

### Prerequisites

Make sure Python 3.8+ is installed, then install the required libraries:

```bash
pip install tensorflow scikit-learn numpy pandas matplotlib seaborn jupyter
```

### Clone the Repository

```bash
git clone https://github.com/AliRaza-Dev678/Breast_Cancer_Classification_with_Neural_Network_DeepLearning_Project.git
cd Breast_Cancer_Classification_with_Neural_Network_DeepLearning_Project
```

---

## ▶️ How to Run

1. Launch Jupyter Notebook:

```bash
jupyter notebook
```

2. Open the notebook file:

```
Breast_Cancer_Classification_with_Neural_Network_DeepLearning_Project.ipynb
```

3. Run all cells from top to bottom using **Kernel → Restart & Run All**.

> The Wisconsin Breast Cancer dataset loads automatically via Scikit-Learn — no manual download required.

---

## 📚 Key Concepts Covered

- ✅ **Medical Dataset Analysis** — Understanding clinical features used in tumor diagnosis
- ✅ **Exploratory Data Analysis (EDA)** — Class distribution, correlation heatmaps, feature distributions
- ✅ **Feature Standardization** — Using `StandardScaler` to normalize feature values
- ✅ **Train-Test Split** — Proper dataset splitting to avoid data leakage
- ✅ **Binary Classification** — Sigmoid output with Binary Crossentropy loss
- ✅ **Dropout Regularization** — Preventing overfitting with dropout layers
- ✅ **Model Evaluation** — Accuracy, loss curves, confusion matrix, classification report
- ✅ **Precision & Recall Analysis** — Emphasis on minimizing false negatives (missed cancers)
- ✅ **Real-world Healthcare AI** — Applying deep learning to assist medical diagnosis

---

## ⚠️ Medical Disclaimer

> This project is built for **educational and research purposes only**. The model is **not intended for actual clinical diagnosis or medical decision-making**. Always consult qualified medical professionals for cancer screening and diagnosis.

---

## 👨‍💻 Author

**Ali Raza**

- GitHub: [@AliRaza-Dev678](https://github.com/AliRaza-Dev678)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute it.

---

<p align="center">
  ⭐ If you found this project helpful, please give it a star! ⭐
</p>
