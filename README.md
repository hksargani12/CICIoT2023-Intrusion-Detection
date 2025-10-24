# IoT Intrusion Detection using Deep Learning Models on CICIoT2023 Dataset

## Project Overview
This project focuses on detecting network intrusions and classifying attack types using the **CICIoT2023** dataset.  
The dataset contains real IoT network traffic, including both benign and multiple categories of malicious activities such as DDoS, DoS, Mirai, Reconnaissance, Spoofing, Web attacks, and Brute Force attempts.

The goal of this project is to develop, train, and evaluate deep learning models for both **binary** and **multiclass** intrusion detection tasks.

## Dataset Details
- **Dataset:** CICIoT2023 (Canadian Institute for Cybersecurity)
- **Data Type:** Network traffic records (CSV)
- **Features:** Network flow attributes and corresponding attack labels
- **Label Mapping:**  
  - Each original label is grouped into broader categories (DDoS, DoS, Mirai, Recon, Spoofing, Web, BruteForce, Benign)
  - Binary classification simplifies the problem into:  
    - `Attack`  
    - `Benign`
  - Multiclass classification uses all attack types.

## Models Implemented
The following neural architectures were implemented and evaluated:
- Convolutional Neural Network (CNN)
- Long Short-Term Memory (LSTM)
- Multi-Layer Perceptron (MLP)
- Recurrent Backpropagation Neural Network (RBNF)

## Methodology
1. **Data Preprocessing**
   - Label encoding and group classification
   - Creation of binary and multiclass versions of the dataset
   - Normalization of input features

2. **Model Development**
   - Implemented CNN, LSTM, MLP, and RBNF architectures
   - Hyperparameter tuning using `GridSearchCV`

3. **Evaluation**
   - Models trained and tested on both binary and multiclass tasks
   - Evaluated using best-found hyperparameters

## Evaluation Metrics
Each model was evaluated using the following metrics:
- Precision  
- Recall  
- F1-Score  
- Support (class distribution)

## Key Results
- Binary classification achieved high detection accuracy with balanced precision and recall.
- Multiclass classification effectively differentiated between DDoS, Mirai, and Recon attacks.
- CNN and LSTM showed strong performance on temporal network features.
- GridSearchCV-based hyperparameter tuning significantly improved stability and generalization.

## Reference
Dataset source: [CICIoT2023 - Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/iot2023.html)
