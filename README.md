## 📌 Project Overview
This project focuses on automatic face mask detection using a Convolutional Neural Network (CNN).  
The model classifies facial images into two categories: **WithMask** and **WithoutMask**, contributing to public health monitoring and safety systems.

---

## 🎯 Objective
To develop an image classification model capable of accurately detecting whether a person is wearing a face mask or not.

---

## 🧠 Technologies Used
- Python  
- TensorFlow / Keras  
- Convolutional Neural Networks (CNN)  
- NumPy, OpenCV  
- Matplotlib, Scikit-learn  

---

## 📂 Dataset
- **Face Mask Dataset** (~12,000 images)
- Two classes:
  - WithMask
  - WithoutMask
- Dataset split into:
  - Training
  - Validation
  - Testing
- Images resized to **64×64 RGB**

---

## ⚙️ Data Preprocessing
- Image resizing to 64×64 pixels  
- Pixel normalization (values scaled to [0,1])  
- Data augmentation:
  - Rotation
  - Horizontal flip
  - Zoom
- Performance optimization using cache and prefetch

---

## 🏗️ CNN Architecture
- Conv2D → ReLU → Batch Normalization → MaxPooling → Dropout (3 blocks)
- Filters: 32 → 64 → 128  
- Fully connected layers with Sigmoid output  
- Total parameters: ~1.14M  

---

## 🚀 Model Training
- Loss function: Binary Crossentropy  
- Optimizer: Adam (learning rate = 1e-4)  
- Metrics: Accuracy, Precision, Recall  
- Callbacks used:
  - EarlyStopping
  - ReduceLROnPlateau
  - ModelCheckpoint  

---

## 📊 Model Performance
- **Accuracy:** 98%  
- **F1-score:** ≈ 0.98  
- **AUC-ROC:** 1.00  
- Very low misclassification rate based on confusion matrix

---

## 🧪 Testing
The trained model was tested on random unseen images and produced high-confidence predictions for both classes (*WithMask* / *WithoutMask*).

---

## 📁 Repository Content
- `notebook.ipynb` → Full implementation and experiments  
- `report.pdf` → Detailed academic project report  
- `README.md` → Project documentation  

---

## ✅ Conclusion
The CNN model demonstrates excellent performance and robustness for face mask detection.  
Future work may include testing on real-time video streams and more diverse datasets.

---

## 👩‍💻 Authors
- Menai Mariem  
- Mannai Mouheb  
- **Salhi Souha**  
- Yassine Jaballah  
- Syrine Dlissi  

**Supervised by:** Mr. Aymen Ben Brik  
**Academic Year:** 2025–2026
