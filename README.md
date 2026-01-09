# customer-churn-prediction-using-ann
# Bank Customer Churn Prediction using Artificial Neural Network (ANN)

This project implements an **Artificial Neural Network (ANN)** using **TensorFlow and Keras** to predict whether a bank customer will churn (exit) based on demographic and financial data.

The model performs data preprocessing, feature encoding, scaling, training, and evaluation to achieve accurate churn prediction.

---

## 📊 Dataset Description
- Bank customer dataset
- Target column: `Exited`
  - `1` → Customer exited
  - `0` → Customer stayed

### Dropped Columns
The following columns are removed as they are identifiers or non-informative:
- `RowNumber`
- `CustomerId`
- `Surname`

---

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- TensorFlow
- Keras
- Scikit-learn

---

## ⚙️ Project Workflow

### 1️⃣ Data Preprocessing
- Separate features (`X`) and target (`y`)
- Encode categorical variables:
  - `Gender`
  - `Geography`
- One-hot encoding using `pd.get_dummies()`

### 2️⃣ Train-Test Split
- 80% Training Data
- 20% Testing Data

### 3️⃣ Feature Scaling
- Standardize numerical features using `StandardScaler`
- Applied only on training data and then transformed on test data

### 4️⃣ Model Architecture (ANN)
- Input Layer: Based on feature count
- Hidden Layer 1: 6 neurons (ReLU activation)
- Hidden Layer 2: 6 neurons (ReLU activation)
- Output Layer: 1 neuron (Sigmoid activation)

### 5️⃣ Model Compilation
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Metric: Accuracy

### 6️⃣ Model Training
- Epochs: 5
- Batch Size: 32
- Validation Split: 20%

### 7️⃣ Model Evaluation
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## 📈 Model Performance
- Evaluation performed on unseen test data
- Final output includes prediction accuracy and classification metrics

---

## ▶️ How to Run the Project

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-username/bank-customer-churn-prediction-ann.git
