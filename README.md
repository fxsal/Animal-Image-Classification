# 🐾 **Animal Image Classification using MobileNetV2**

A lightweight, production-ready image classification system built with TensorFlow, designed to recognize animal species such as **cats**, **dogs**, and **tigers**.
This project demonstrates a complete deep-learning workflow—from dataset preparation to multi-format deployment.

---

## 🌟 **Project Highlights**

* 🚀 **End-to-End Pipeline** — dataset loading, preprocessing, augmentation, model training, evaluation, and deployment
* 🧠 **Transfer Learning with MobileNetV2** — fast, efficient, and high-accuracy
* 📱 **Multi-Platform Deployment** — export to **SavedModel**, **TFLite**, and **TensorFlow.js**
* 🖼️ **Ready for Web & Mobile Apps** — plug the model into websites, Android apps, or edge devices
* 📈 **Training Visualizations Included** — accuracy/loss curves for transparency and model insights

---

## 📂 **Project Structure**

```
animal-image-classification/
├── Animal-Image-Classification.ipynb
├── saved_model               # TensorFlow SavedModel export
├── model_hewan.tflite        # TFLite model (mobile deployment)
├── model_hewan_tfjs          # TensorFlow.js model (browser deployment)
├── requirement.txt
└── README.md
```

---

## 🧩 **Model Architecture**

Built on top of **MobileNetV2 (ImageNet weights)** with custom classifier layers:

* `Conv2D (64 filters)`
* `MaxPooling2D`
* `GlobalAveragePooling2D`
* `Dense (256 units, ReLU)`
* `Dropout (0.4)`
* `Dense (Softmax Output)`

This configuration delivers a strong balance between performance and efficiency — ideal for real-time applications.

---

## 📊 **Training & Evaluation**

✨ *Example performance — replace with your actual results:*

| Metric       | Score |
| ------------ | ----- |
| Training Acc | 97.5% |
| Val Acc      | 95.3% |
| Test Acc     | 94.8% |

The notebook includes clear visualizations:

* 📈 Training vs Validation Accuracy
* 📉 Training vs Validation Loss

These insights help assess model quality and generalization.

---

## 🛠️ **Dataset & Preprocessing**

* Automatically downloaded via Google Drive
* Structured into class-wise folders
* Preprocessed into `224x224` RGB format
* Normalized and batched
* Augmented using:

  * Random Flip
  * Random Rotation
  * Random Zoom
  * Random Brightness
  * Random Contrast

---

## 🚀 **Model Deployment**

### ✔️ TensorFlow SavedModel

For Python-based inference or TensorFlow Serving.

### ✔️ TensorFlow Lite (`.tflite`)

Optimized for mobile and embedded devices.

### ✔️ TensorFlow.js

Deploy directly in web browsers with minimal latency.

---

## 🔍 **Inference Demo (TFLite)**

The repository includes an upload-and-predict feature:

```python
predict_tflite("your_image.jpg")
```

* Automatically preprocesses the image
* Performs inference using TFLite Interpreter
* Displays predicted class with visualization

---

## ⚙️ **Installation**

```bash
pip install -r requirement.txt
```

Open in Jupyter Notebook:

```bash
jupyter notebook
```

Or run directly in Google Colab.

---
