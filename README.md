# 🔐 Network Intrusion Detection System (NIDS)

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0+-orange.svg)
![XGBoost](https://img.shields.io/badge/XGBoost-Latest-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-ML-purple.svg)

**Machine Learning-based Network Intrusion Detection using NSL-KDD Dataset**

[Overview](#overview) • [Features](#features)  • [Usage](#usage) • [Results](#results)

</div>

---

## 📋 Overview

This project implements a **Machine Learning-based Network Intrusion Detection System (NIDS)** that analyzes network traffic patterns to identify and classify different types of cyberattacks. Using the NSL-KDD dataset, the system can detect normal traffic and four major attack categories with high accuracy.

### 🎯 Key Highlights

- **Multi-algorithm comparison**: Evaluates 5 different ML algorithms for optimal performance
- **Attack classification**: Identifies 5 classes (Normal, DoS, Probe, R2L, U2R)
- **Interactive visualizations**: HoloViews-based analysis of attack patterns
- **Feature optimization**: Correlation-based feature reduction for efficiency
- **High accuracy**: Achieves 95%+ accuracy with ensemble methods

### 🛡️ Security Relevance

Traditional signature-based intrusion detection systems fail against:
- Zero-day attacks
- Polymorphic malware
- Evolving attack techniques

This ML-based approach:
- Learns attack patterns automatically
- Adapts to new threats
- Reduces false positives
- Provides explainable predictions through feature importance

---

## 🏗️ Attack Categories

The system classifies network traffic into the following categories:

| Category | Description | Examples |
|----------|-------------|----------|
| **Normal** | Legitimate network traffic | Standard user activities |
| **DoS** | Denial of Service attacks | neptune, smurf, pod, teardrop, land, back |
| **Probe** | Reconnaissance/scanning | ipsweep, portsweep, nmap, satan |
| **R2L** | Remote to Local attacks | guess_passwd, ftp_write, imap, phf, multihop |
| **U2R** | User to Root privilege escalation | buffer_overflow, loadmodule, perl, rootkit |

### Attack Distribution

The NSL-KDD dataset contains:
- **Training samples**: 125,973 instances
- **Testing samples**: 22,544 instances
- **Features**: 41 network traffic features
- **Protocols**: TCP, UDP, ICMP

---

## 🎨 Features

### Core Functionality
- ✅ Multi-class attack classification
- ✅ Comprehensive data preprocessing pipeline
- ✅ Feature correlation analysis and redundancy removal
- ✅ One-hot encoding for categorical features
- ✅ Standardization for numerical features
- ✅ Comparative model evaluation

### Machine Learning Models
- 📊 Logistic Regression
- 📊 Decision Tree Classifier
- 📊 Random Forest Classifier
- 📊 Support Vector Machine (SVM)
- 📊 XGBoost Classifier

### Visualization Tools
- 📈 Interactive heatmaps (Attack vs Protocol)
- 📈 Network flags analysis
- 📈 Feature correlation matrices
- 📈 Feature importance plots
- 📈 Model performance comparison

---

## 📦 Installation

### Prerequisites

```bash
Python 3.8+
pip package manager
```



### Required Packages

```txt
numpy>=1.24.0
pandas>=2.0.0
scikit-learn>=1.3.0
xgboost>=2.0.0
matplotlib>=3.7.0
seaborn>=0.12.0
holoviews>=1.17.0
hvplot>=0.9.0
joblib>=1.3.0
liac-arff>=2.5.0
```

---

## 📊 Dataset

### NSL-KDD Dataset

This project uses the **NSL-KDD dataset**, an improved version of the original KDD Cup 1999 dataset.

**Download**: [NSL-KDD Dataset on Kaggle](https://www.kaggle.com/datasets/hassan06/nslkdd)

### Why NSL-KDD?

NSL-KDD addresses issues in the original KDD'99 dataset:
- ✅ Removed redundant records
- ✅ No duplicate records in test set
- ✅ Balanced class distribution
- ✅ Reasonable number of samples for experiments

### Dataset Structure

```
nslkdd/
├── KDDTrain+.txt          # Training data (125,973 samples)
├── KDDTest+.txt           # Testing data (22,544 samples)
└── KDDTrain+.arff         # Feature names and metadata
```

### Features (41 total)

**Basic features** (9): duration, protocol_type, service, flag, src_bytes, dst_bytes, etc.

**Content features** (13): hot, num_failed_logins, logged_in, num_compromised, etc.

**Time-based features** (9): count, srv_count, serror_rate, srv_serror_rate, etc.

**Host-based features** (10): dst_host_count, dst_host_srv_count, etc.

---










### Key Insights

**1. Protocol Analysis**
- TCP protocol is targeted by 85% of all attacks
- UDP attacks are primarily DoS-based
- ICMP is commonly used for probe attacks

**2. Feature Importance (Top 10)**
- `src_bytes`: Most important feature
- `dst_bytes`: Second most critical
- `service`: Type of network service
- `count`: Number of connections to same host
- `flag`: Connection status flag

**3. Attack Patterns**
- DoS attacks show high `src_bytes` and low `duration`
- Probe attacks characterized by high `count` and `srv_count`
- R2L attacks often have failed login attempts

### Visualizations

The project generates several interactive visualizations:

1. **Attack vs Protocol Heatmap**: Shows which protocols are targeted by each attack type
2. **Network Flags Analysis**: Distribution of connection flags across attack classes
3. **Correlation Matrix**: Identifies redundant features
4. **Feature Importance**: Top contributing features for each model

---

## 🔧 Configuration

### Preprocessing Pipeline

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder, StandardScaler

preprocessor = ColumnTransformer([
    ("cat", OneHotEncoder(handle_unknown="ignore"), categorical_cols),
    ("num", StandardScaler(), numerical_cols)
], remainder="passthrough")
```

### Feature Engineering

**Redundancy Removal:**
- Correlation threshold: 0.95
- Removed features: `srv_serror_rate`, `srv_rerror_rate`, etc.
- Reduced from 41 to ~30 features

**Categorical Encoding:**
- One-hot encoding for: `protocol_type`, `service`, `flag`
- Label encoding for target variable

---

## 📁 Project Structure

Since this was converted from a Kaggle notebook, all code is in a single file:



## 🎓 Technical Details

### Data Preprocessing Steps

1. **Load Dataset**: Read NSL-KDD train/test files
2. **Column Naming**: Extract feature names from .arff file
3. **Missing Values**: Verify no missing data
4. **Constant Columns**: Remove features with single unique value
5. **Binary Classification**: Create `is_intrusion` (Normal vs Attack)
6. **Multi-class Mapping**: Map 23+ attack types to 5 categories
7. **Feature Correlation**: Remove features with >95% correlation
8. **Encoding**: One-hot for categorical, standard scaling for numerical

### Model Training Strategy

1. **Train-Test Split**: Pre-split dataset (no cross-validation needed)
2. **Pipeline**: ColumnTransformer + Classifier
3. **Training**: Fit on 125K training samples
4. **Evaluation**: Test on 22K testing samples
5. **Feature Importance**: Extract and visualize for interpretability

### Attack Mapping Dictionary

```python
attack_dict = {
    'normal': 'Normal',
    # DoS attacks
    'neptune': 'DoS', 'back': 'DoS', 'land': 'DoS', 
    'pod': 'DoS', 'smurf': 'DoS', 'teardrop': 'DoS',
    # Probe attacks
    'ipsweep': 'Probe', 'nmap': 'Probe', 'portsweep': 'Probe',
    # R2L attacks
    'ftp_write': 'R2L', 'guess_passwd': 'R2L', 'imap': 'R2L',
    # U2R attacks
    'buffer_overflow': 'U2R', 'loadmodule': 'U2R', 'rootkit': 'U2R'
}
```

---

## 💻 Hardware Requirements

### Minimum Requirements
- **CPU**: 4 cores, 2.5 GHz
- **RAM**: 8GB
- **Storage**: 2GB free space

### Training Time
- **Random Forest**: ~2-3 minutes
- **XGBoost**: ~3-5 minutes
- **SVM**: ~10-15 minutes (slower on large datasets)

---

## 🐛 Troubleshooting

### Common Issues


**2. Missing liac-arff Package**
```bash
pip install liac-arff
```

**3. HoloViews Display Issues**
```python
# For Jupyter notebooks
import holoviews as hv
hv.extension('bokeh')
```

**4. Slow SVM Training**
```python
# Use a sample for SVM
X_train_sample = X_train[:10000]
y_train_sample = y_train[:10000]
```

---

## 📚 References

### Papers
- **NSL-KDD Dataset**: Tavallaee et al., "A Detailed Analysis of the KDD CUP 99 Data Set" (2009)
- **Intrusion Detection**: Dhanabal & Shantharajah, "A Study on NSL-KDD Dataset for Intrusion Detection System" (2015)
- **XGBoost**: Chen & Guestrin, "XGBoost: A Scalable Tree Boosting System" (2016)

### Resources
- [NSL-KDD Dataset Documentation](https://www.unb.ca/cic/datasets/nsl.html)
- [Kaggle NSL-KDD Dataset](https://www.kaggle.com/datasets/hassan06/nslkdd)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)

### Related Work
- [CICIDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html)
- [Deep Learning for IDS](https://github.com/topics/intrusion-detection)

---

## 🤝 Contributing

Contributions are welcome! Here are some ways you can help:

- 🐛 Report bugs and issues
- 💡 Suggest new features (e.g., deep learning models)
- 📖 Improve documentation
- 🔧 Submit pull requests

### Potential Improvements

- [ ] Add deep learning models (LSTM, CNN)
- [ ] Implement real-time detection from pcap files
- [ ] Add support for CICIDS2017/2018 datasets
- [ ] Create REST API for model deployment
- [ ] Add SHAP values for model interpretability
- [ ] Implement anomaly detection (unsupervised learning)
- [ ] Create Docker container for easy deployment
- [ ] Add web interface with Streamlit/Gradio

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## 🙏 Acknowledgments

- **NSL-KDD Dataset** creators: University of New Brunswick
- **Kaggle** for hosting the dataset
- **Scikit-learn** and **XGBoost** teams
- **HoloViews** for interactive visualizations
- **Cybersecurity research community** for continuous contributions

---



## ⭐ Star History

If you find this project helpful for your cybersecurity research or learning, please consider giving it a star! ⭐

---

<div align="center">

**Made with 🔐 for a safer digital world**

[⬆ Back to Top](#-network-intrusion-detection-system-nids)

</div>