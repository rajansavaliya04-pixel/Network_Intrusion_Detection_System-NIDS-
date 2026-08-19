# Network Intrusion Detection System (NIDS)

A Deep Learning-based Network Intrusion Detection System (NIDS) that
classifies network traffic as **Normal/Benign (0)** or
**Intrusion/Attack (1)** using a PyTorch Multi-Layer Perceptron (MLP).

> **Note:** This notebook uses a synthetically generated dataset with
> network-flow-style features inspired by schemas such as
> NSL-KDD/CIC-IDS. The labels are randomly generated with a 75% benign
> and 25% attack distribution, so the notebook demonstrates the
> end-to-end ML/DL pipeline rather than providing a realistic
> cybersecurity benchmark.

## Project Overview

The system follows these stages:

1.  Generate network-flow-style data.
2.  Separate input features and the binary intrusion label.
3.  Split data into training and testing sets using stratification.
4.  Standardize numerical features.
5.  One-hot encode categorical features.
6.  Convert the processed data into PyTorch tensors.
7.  Build a deep neural network classifier.
8.  Train the model using Binary Cross-Entropy loss and Adam
    optimization.
9.  Evaluate intrusion detection performance using classification
    metrics, a confusion matrix, False Alarm Rate (FAR), and ROC-AUC.

## Dataset

The notebook generates **8,000 network-flow records** with 10 input
features and one target label.

### Numerical Features

-   `duration` -- connection duration
-   `src_bytes` -- bytes sent from the source
-   `dst_bytes` -- bytes sent to the destination
-   `count` -- connection count
-   `srv_count` -- service connection count
-   `same_srv_rate` -- same-service connection rate
-   `diff_srv_rate` -- different-service connection rate

### Categorical Features

-   `protocol_type` -- `tcp`, `udp`, or `icmp`
-   `service` -- `http`, `smtp`, `ftp`, `private`, or `dns`
-   `flag` -- `SF`, `S0`, `REJ`, or `RSTO`

### Target

-   `0` -- Normal / Benign
-   `1` -- Intrusion / Attack

The target is generated with approximately:

-   75% Normal traffic
-   25% Intrusion traffic

## Preprocessing

The notebook uses a `ColumnTransformer`:

-   `StandardScaler` for numerical features
-   `OneHotEncoder` for categorical features
-   `handle_unknown='ignore'` for unseen categorical values

The dataset is split into:

-   **80% training data:** 6,400 samples
-   **20% testing data:** 1,600 samples

The split is stratified to preserve the benign/attack class
distribution.

After one-hot encoding, the model receives **19 input features**.

The processed data is converted into:

``` text
NumPy arrays
      ↓
PyTorch tensors
      ↓
TensorDataset
      ↓
DataLoader
```

Training batch size is 64 and testing batch size is 128.

## Deep Learning Architecture

The classifier is a fully connected Multi-Layer Perceptron implemented
using PyTorch.

``` text
Input: 19 features
        │
        ▼
Linear(19 → 128)
BatchNorm1d(128)
ReLU
Dropout(0.30)
        │
        ▼
Linear(128 → 64)
BatchNorm1d(64)
ReLU
Dropout(0.20)
        │
        ▼
Linear(64 → 32)
BatchNorm1d(32)
ReLU
        │
        ▼
Linear(32 → 1)
Sigmoid
        │
        ▼
Intrusion Probability
```

### Regularization

The network uses:

-   Batch Normalization
-   Dropout
-   L2 regularization through Adam's `weight_decay=1e-4`

## Training

The model is trained using:

-   **Loss:** Binary Cross-Entropy (`BCELoss`)
-   **Optimizer:** Adam
-   **Learning rate:** `0.001`
-   **Weight decay:** `1e-4`
-   **Epochs:** `15`

For each batch, the training process performs:

1.  Reset gradients
2.  Forward pass
3.  Calculate Binary Cross-Entropy loss
4.  Backpropagation
5.  Adam parameter update

## Evaluation

The notebook evaluates the trained model on the test set using a **0.50
probability threshold**:

``` text
Probability >= 0.50 → Intrusion (1)
Probability < 0.50  → Normal (0)
```

The following metrics are calculated:

-   Precision
-   Recall
-   F1-score
-   Confusion Matrix
-   True Positives (TP)
-   False Positives (FP)
-   False Negatives (FN)
-   True Negatives (TN)
-   False Alarm Rate (FAR)
-   ROC-AUC

### Security Metrics

**False Alarm Rate (FAR):**

``` text
FAR = FP / (FP + TN) × 100
```

FAR is particularly important in intrusion detection because a high
number of false alarms can make a security monitoring system difficult
to operate.

## Project Structure

``` text
Network-Intrusion-Detection-System/
│
├── Network_Intrusion_Detection_System(NIDS)).ipynb
└── README.md
```

## Requirements

Install the required Python packages:

``` bash
pip install numpy pandas scikit-learn torch
```

Recommended environment:

-   Python 3.x
-   PyTorch
-   NumPy
-   Pandas
-   Scikit-learn
-   Jupyter Notebook / JupyterLab

## How to Run

1.  Clone or download the project.
2.  Open the notebook:

``` text
Network_Intrusion_Detection_System(NIDS)).ipynb
```

3.  Run the notebook cells from top to bottom.
4.  The notebook generates the synthetic dataset.
5.  The data is preprocessed and converted to PyTorch tensors.
6.  The neural network is created and trained.
7.  The final cell displays the security evaluation report.

## Important Note About the Dataset

This implementation is intended as a **proof-of-concept/development
pipeline**.

The notebook does not load an actual NSL-KDD or CIC-IDS dataset.
Instead, it simulates network-flow-style attributes using NumPy random
distributions.

In particular, the target label is generated independently using:

``` python
np.random.choice([0, 1], size=n_samples, p=[0.75, 0.25])
```

Therefore, the generated features do not contain a genuine attack/normal
relationship. This can cause the classifier to favor the majority class
and may produce warnings such as:

``` text
UndefinedMetricWarning:
Precision is ill-defined...
```

For a realistic cybersecurity experiment, replace the synthetic data
generation step with a real labeled intrusion-detection dataset.

## Future Improvements

Possible improvements include:

-   Use NSL-KDD, CIC-IDS2017, CIC-IDS2018, or UNSW-NB15.
-   Handle class imbalance using class weights or resampling.
-   Add early stopping.
-   Track training and validation loss.
-   Add accuracy, precision, recall, and F1-score plots.
-   Plot the confusion matrix.
-   Plot the ROC curve and Precision-Recall curve.
-   Tune the classification threshold for cybersecurity requirements.
-   Compare MLP with CNN, LSTM, GRU, Random Forest, XGBoost, and SVM.
-   Save and load the trained PyTorch model.
-   Build a real-time network traffic inference pipeline.
-   Add an alerting/dashboard layer for detected intrusions.

## Conclusion

This project demonstrates an end-to-end Deep Learning pipeline for
binary network intrusion classification. It covers network-flow feature
preparation, categorical encoding, numerical scaling, PyTorch dataset
construction, deep neural network training, and security-focused
evaluation.

For a production or research-grade NIDS, the next major step is to train
and validate the same pipeline on a real labeled intrusion-detection
dataset.
