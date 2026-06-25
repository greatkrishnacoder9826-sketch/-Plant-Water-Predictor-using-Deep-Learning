# 🌱 Plant Water Predictor using Deep Learning

An intelligent Deep Learning project that predicts whether a plant needs water based on environmental conditions such as soil moisture, temperature, and sunlight exposure.

This project demonstrates the complete Machine Learning workflow including data preprocessing, feature scaling, neural network training, model evaluation, and prediction using TensorFlow/Keras.

---

## 🚀 Project Overview

Plants require different amounts of water depending on environmental conditions. Overwatering and underwatering can both damage plant health.

This Deep Learning model learns patterns from historical plant data and predicts:

✅ Needs Water  
❌ Does Not Need Water

based on:

- Soil Moisture
- Temperature (°C)
- Sunlight Hours

---

## 📊 Dataset Features

| Feature | Description |
|----------|------------|
| Soil Moisture | Current moisture level of soil |
| Temperature (°C) | Ambient temperature |
| Sunlight Hours | Daily sunlight exposure |
| Needs Water | Target Variable (0 or 1) |

### Target Labels

| Value | Meaning |
|---------|---------|
| 1 | Plant Needs Water 💧 |
| 0 | Plant Does Not Need Water 🌿 |

---

## 🧠 Deep Learning Architecture

```text
Input Layer (3 Features)
        ↓
Dense Layer (8 Neurons, ReLU)
        ↓
Output Layer (1 Neuron, Sigmoid)
```

### Activation Functions

- ReLU for hidden layer
- Sigmoid for binary classification

---

## ⚙️ Technologies Used

- Python
- NumPy
- Pandas
- TensorFlow
- Keras
- Scikit-Learn
- Matplotlib

---

## 📂 Project Workflow

### 1️⃣ Data Creation

Custom dataset containing:

- Soil Moisture
- Temperature
- Sunlight Hours
- Water Requirement

---

### 2️⃣ Data Preprocessing

Feature Scaling using Min-Max Normalization:

```python
X_scaled = (X - X_min) / (X_max - X_min + 1e-8)
```

This ensures all features are on the same scale.

---

### 3️⃣ Train-Test Split

Dataset divided into:

- Training Data
- Testing Data

```python
train_test_split()
```

for unbiased model evaluation.

---

### 4️⃣ Model Building

Neural Network built using TensorFlow/Keras:

```python
model = keras.Sequential([
    layers.Dense(8, activation='relu'),
    layers.Dense(1, activation='sigmoid')
])
```

---

### 5️⃣ Model Training

The project experiments with:

### Adam Optimizer

```python
optimizer='adam'
```

### SGD Optimizer

```python
SGD(
 learning_rate=0.01,
 momentum=0.9
)
```

---

### 6️⃣ Model Evaluation

Performance measured using:

- Binary Crossentropy Loss
- Accuracy Score

```python
model.evaluate()
```

---

### 7️⃣ Prediction

Example Prediction:

```python
new_plant = [[0.10, 34, 9]]
```

Output:

```text
Needs Water 💧
```

or

```text
Does NOT Need Water 🌿
```

---

### 8️⃣ Loss Visualization

Training performance visualized using Matplotlib.

Graphs include:

- Full Batch Training Loss
- Mini Batch Training Loss
- SGD Training Loss

---

## 📈 Learning Concepts Covered

This project demonstrates:

- Data Preprocessing
- Feature Scaling
- Train-Test Split
- Artificial Neural Networks (ANN)
- Binary Classification
- ReLU Activation
- Sigmoid Activation
- Adam Optimizer
- SGD Optimizer
- Model Evaluation
- Prediction Systems
- Loss Visualization

---

## 🎯 Sample Prediction

Input:

```python
Soil Moisture = 0.10
Temperature = 34°C
Sunlight Hours = 9
```

Prediction:

```text
Plant Needs Water 💧
```

---

## 📷 Output Example

```text
Actual Labels:
[1, 0, 1]

Predicted Labels:
[1, 0, 1]

Prediction Probabilities:
[0.92, 0.13, 0.88]
```

---

## 🔮 Future Improvements

- Larger real-world dataset
- IoT Sensor Integration
- Mobile App Support
- Smart Garden Automation
- Multi-class Plant Health Prediction
- Cloud Deployment

---

## 👨‍💻 Author

**Krishna Great**

Passionate about Artificial Intelligence, Deep Learning, Data Science, and Real-World AI Applications.

GitHub:
https://github.com/greatkrishnacoder9826-sketch

---

## ⭐ If you found this project useful

Give this repository a ⭐ and support the project!
