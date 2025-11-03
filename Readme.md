# 🧠 AI TraceFinder  
### *Forensic Scanner Source Identification using Machine Learning*

---

## 📖 Overview

Digital forgery is one of the most pressing issues in the modern era of scanned documentation. Official records, certificates, and contracts can be easily manipulated, making it difficult to trace the authenticity of their origin.

**AI TraceFinder** is an AI-powered forensic analysis system that determines **which scanner model** was used to generate a digital scan.  
Each scanner device leaves behind its own **subtle, invisible artifacts** — noise patterns, texture discrepancies, and compression signatures — which can serve as unique digital fingerprints.

By analyzing these microscopic features, **AI TraceFinder** enables:
- Identification of the source scanner model.
- Detection of forged or unauthorized document scans.
- Forensic validation of document authenticity.

---

## ⚙️ Tech Stack

| Layer | Tools Used | Description |
|-------|-------------|-------------|
| **Core Language** | Python 3.x | Foundation of the project |
| **Image Processing** | OpenCV, Pillow (PIL) | Preprocessing and artifact extraction |
| **Data Handling** | NumPy, Pandas | Numerical and structured data manipulation |
| **Machine Learning** | Scikit-learn | Baseline models (SVM, Random Forest) |
| **Deep Learning** | TensorFlow / Keras | Convolutional Neural Network for classification |
| **Visualization** | Matplotlib, Seaborn | Metrics visualization and data insights |
| **Frontend** | Streamlit | Interactive UI for analysis and prediction |
| **Version Control** | Git, GitHub | Source and version management |

---

## ✨ Features

- 🔍 **Scanner Fingerprint Recognition** – Identify the unique digital signature of each scanner.
- 🧩 **Feature Extraction System** – Generate over 10 descriptive metadata and texture-based features per image.
- 🧠 **Hybrid Model Support** – Compare ML (SVM, RF) and CNN architectures in one platform.
- 📊 **Comprehensive Visualization** – Confusion matrices, class distributions, and feature trends.
- 🧾 **Report Export** – Download results and feature tables as CSV directly from the app.
- 🌐 **Interactive Web Interface** – Intuitive Streamlit-based application for end users.

---

## 🧬 System Flow

AI_TraceFinder/
├── app.py                   # Streamlit web interface
├── src/
│   ├── data/                # Input and processed datasets
│   ├── preprocess/          # Preprocessing pipelines
│   ├── features/            # Feature extraction scripts
│   ├── models/              # ML and CNN model definitions
│   ├── evaluation/          # Evaluation metrics and reports
│   └── utils/               # Utility functions
├── img/                     # Screenshots and demo images
├── requirements.txt         # Dependencies
└── README.md                # Documentation
