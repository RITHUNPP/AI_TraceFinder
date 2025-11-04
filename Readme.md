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

## 🖼 Demo / Screenshots

Upload your screenshots here once ready!  
Example structure:

1. *Main Prediction App*
   ![Main Prediction App](./img/Main_Prediction_App.png)

2. *Feature Extraction Interface*
   ![Feature Extraction Interface](./img/Feature_Extraction_App.png)

3. *Model Evaluation Page*
   ![Model Evaluation](./img/Model_Evaluation_Page.png)

4. *Data Visualization*
   ![Data Visualization](./img/Data_Visualization.png)

---

## 📈 Accuracy & Performance

| Metric | Value |
|--------|--------|
| *Test Accuracy (CNN)* | *82.21%* |
| *Precision* | 0.83 |
| *Recall* | 0.82 |
| *F1-Score* | 0.82 |
| *Test Samples* | 517 images |

---

## 🚀 Installation

Follow these steps to set up the project locally.

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/RITHUNPP/AI_TraceFinder.git
cd AI_TraceFinder
---

##  Goals & Objectives  
- Collect and label scanned document datasets from multiple scanners  
- Robust preprocessing (resize, grayscale, normalize, denoise)  
- Extract scanner-specific features (noise, FFT, PRNU, texture descriptors)  
- Train classification models (ML + CNN)  
- Apply explainability tools (Grad-CAM, SHAP)  
- **Deploy an interactive app for scanner source identification**  
- Deliver **accurate, interpretable results** for forensic and legal use cases  

---

##  Methodology 
1. **Data Collection & Labeling**  
   - Gather scans from 3–5 scanner models/brands  
   - Create a structured, labeled dataset  

2. **Preprocessing**  
   - Resize, grayscale, normalize  
   - Optional: denoise to highlight artifacts  

3. **Feature Extraction**  
   - PRNU patterns, FFT, texture descriptors (LBP, edge features)  

4. **Model Training**  
   - Baseline ML: SVM, Random Forest, Logistic Regression  
   - Deep Learning: CNN with augmentation  

5. **Evaluation & Explainability**  
   - Metrics: Accuracy, F1-score, Confusion Matrix  
   - Interpretability: Grad-CAM, SHAP feature maps  

6. **Deployment**  
   - Streamlit app → upload scanned image → predict scanner model  
   - Display confidence score and key feature regions  

---

##  Actionable Insights for Forensics  
- **Source Attribution:** Identify which scanner created a scanned copy of a document.  
- **Fraud Detection:** Detect forgeries where unauthorized scanners were used.  
- **Legal Verification:** Validate whether scanned evidence originated from approved devices.  
- **Tamper Resistance:** Differentiate between authentic vs. tampered scans.  
- **Explainability:** Provide visual evidence of how classification was made.  

---

##  Architecture (Conceptual)  
Input ➜ Preprocessing ➜ Feature Extraction + Modeling ➜ Evaluation & Explainability ➜ Prediction App  

---

## ⏳ 8-Week Roadmap (Milestones)  
- **W1:** Dataset collection (min. 3–5 scanners), labeling, metadata analysis  
- **W2:** Preprocessing pipeline (resize, grayscale, normalize, optional denoise)  
- **W3:** Feature extraction (noise maps, FFT, LBP, texture descriptors)  
- **W4:** Baseline ML models (SVM, RF, Logistic Regression) + evaluation  
- **W5:** CNN model training with augmentation, hyperparameter tuning  
- **W6:** Model evaluation (accuracy, F1, confusion matrix) + Grad-CAM/SHAP analysis  
- **W7:** Streamlit app development → image upload, prediction, confidence output  
- **W8:** Final documentation, results, presentation, and demo handover  

---

##  Suggested Project Structure  
```bash
ai-tracefinder/
├─ app.py              
├─ src/
│  ├─ ingest/           
│  ├─ preprocess/        
│  ├─ features/          
│  ├─ models/            
│  ├─ explain/           
│  └─ utils/             
├─ data/                 
├─ notebooks/            
├─ reports/              
└─ README.md
```


📈 Future Enhancements

🧬 Integrate PRNU-based fingerprint extraction for finer scanner signature detection.

🌐 Develop REST API for external forensic tools.

🔍 Introduce model interpretability (Grad-CAM, SHAP) for visual reasoning.

☁ Enable cloud deployment (AWS/GCP) for large-scale document verification.

🧱 Expand dataset to support multi-brand scanner classification.



---

🧾 License

Distributed under the MIT License.
See the LICENSE file for more information.


---

👤 Author

Rithun P P
🎓 BSc Data Science and Applications — IIT Madras
📍 Kerala, India
📧 rithunpp231@gmail.com
🌐 GitHub: RITHUNPP
