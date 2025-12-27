# Image Classification with CNN for CIFAR-10

This project implements a **Convolutional Neural Network (CNN)** for image classification using the **CIFAR-10 dataset**. The model is built with **TensorFlow** and **Keras** and is trained to classify 32×32 RGB images into 10 different object categories.

---

## 📌 Dataset

The **CIFAR-10** dataset consists of 60,000 color images divided into 10 classes:

- Airplane  
- Automobile  
- Bird  
- Cat  
- Deer  
- Dog  
- Frog  
- Horse  
- Ship  
- Truck  

Dataset split:
- 50,000 training images  
- 10,000 test images  

---

## 🧠 Model Architecture

The CNN architecture includes:

- Convolutional layers with **ReLU activation**
- **Batch Normalization** for training stability
- **Max Pooling** layers for downsampling
- **Dropout** layers to reduce overfitting
- Fully connected (Dense) layers for classification

Input shape: `32 × 32 × 3`

---

## 🔄 Data Augmentation

To improve generalization, data augmentation is applied during training:

- Random rotation
- Width and height shifting
- Horizontal flipping

This helps the model become more robust to variations in image orientation and position.

---

## 📊 Model Performance

- **Test Accuracy:** ~69%
- Evaluation metrics:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Confusion Matrix

Some classes such as *automobile*, *ship*, and *truck* are classified with higher accuracy, while visually similar classes like *cat* and *bird* are more challenging.

---

## 🚀 Technologies Used
Python
TensorFlow
Keras
NumPy
Matplotlib
scikit-learn

---

## 📌 Conclusion
In this project, a CNN model was successfully built and trained on the CIFAR-10 dataset. Data augmentation and regularization techniques helped control overfitting and improve generalization. The model demonstrates reasonable performance and serves as a solid baseline for further improvements and experimentation.

---

## 💾 Model Saving

The trained model is saved in HDF5 format:

```python
model.save("cifar10_cnn_model.h5")
