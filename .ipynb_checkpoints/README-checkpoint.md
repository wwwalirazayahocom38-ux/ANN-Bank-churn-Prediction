# Bank Customer Churn Prediction Using Artificial Neural Networks (ANN) with TensorFlow

## 📌 Assignment Overview

This assignment demonstrates the implementation of an **Artificial Neural Network (ANN)** using **TensorFlow/Keras** to predict whether a bank customer is likely to leave the bank (**Churn**) or remain with the bank (**No Churn**).

The assignment covers the complete machine learning workflow, including data exploration, preprocessing, handling imbalanced data, feature engineering, model training, evaluation, and prediction.

Since the target variable contains two classes, this is a **Binary Classification Problem**.

---

# Assignment Workflow

## Importing Libraries

The following libraries were imported and used:

* Pandas
* NumPy
* Warnings
* Scikit-learn (sklearn)
* TensorFlow
* Imbalanced-learn (SMOTE)

---

## Data Exploration

The dataset was explored to understand its structure and quality.

### Tasks Performed

* Loading the dataset
* Checking duplicate records
* Checking missing values
* Checking data types
* Understanding feature distributions
* Analyzing class distribution

---

## Data Preprocessing

The dataset was cleaned and prepared for model training.

### Tasks Performed

* Removing unnecessary columns
* Handling categorical features
* Preparing data for deep learning model

---

## One-Hot Encoding

Categorical features were transformed into numerical format using **One-Hot Encoding**.

### Benefits

* Converts categorical values into machine-readable format
* Prevents ordinal relationships between categories
* Improves model learning capability

---

## Handling Imbalanced Data Using SMOTE

The target classes were imbalanced.

### SMOTE (Synthetic Minority Over-sampling Technique)

SMOTE was applied to:

* Balance minority and majority classes
* Improve model learning
* Reduce prediction bias
* Increase classification performance

---

## Feature Selection

The dataset was divided into:

### Features (X)

Customer information used for prediction.

### Target (y)

Customer churn status.

* 0 → No Churn
* 1 → Churn

---

## Feature Scaling

A **StandardScaler** was applied to standardize feature values.

### Benefits

* Improves ANN performance
* Speeds up convergence
* Helps the model learn patterns more efficiently

---

## Train-Test Split

The dataset was divided into:

* **80% Training Data**
* **20% Testing Data**

This ensures proper evaluation on unseen data.

---

## ANN Model Architecture

### Hidden Layer 1

* 36 Neurons
* ReLU Activation Function

### Hidden Layer 2

* 24 Neurons
* ReLU Activation Function

### Hidden Layer 3

* 12 Neurons
* ReLU Activation Function

### Output Layer

* 2 Neurons
* Softmax Activation Function
* Used for Binary Classification

---

## Model Compilation

### Optimizer

* RMSprop

### Loss Function

* Sparse Categorical Crossentropy

### Evaluation Metric

* Accuracy

---

## Model Training

The ANN model was trained using:

* Scaled training data
* SMOTE-balanced dataset

The model learned patterns associated with customer churn behavior.

---

## Model Evaluation

The trained model was evaluated using the testing dataset.

### Results

* Testing Accuracy: **85%**
* Good Generalization Performance
* Reliable Predictions on Unseen Data

---

## Model Summary

| Property             | Value                 |
| -------------------- | --------------------- |
| Hidden Layers        | 3                     |
| Hidden Layer Neurons | 36 → 24 → 12          |
| Output Neurons       | 2                     |
| Problem Type         | Binary Classification |
| Activation Functions | ReLU, Softmax         |
| Testing Accuracy     | 85%                   |

---

## Prediction Function

```python
predict_churn()
```

### Function Workflow

1. Accepts customer information as input
2. Applies preprocessing and scaling
3. Performs One-Hot Encoding where required
4. Passes data to the trained ANN model
5. Predicts customer churn status
6. Returns:

   * Predicted Class
   * Prediction Confidence Score

---

# Assignment Results

| Metric           | Score                           |
| ---------------- | ------------------------------- |
| Testing Accuracy | 85%                             |
| Problem Type     | Binary Classification           |
| Framework        | TensorFlow/Keras                |
| Model Type       | Artificial Neural Network (ANN) |

---

# Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* TensorFlow
* Keras
* SMOTE
* One-Hot Encoding

---