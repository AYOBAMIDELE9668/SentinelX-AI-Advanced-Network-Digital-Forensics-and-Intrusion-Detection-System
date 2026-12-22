# SentinelX-AI-Advanced-Network-Digital-Forensics-and-Intrusion-Detection-System
SentinelX AI is a machine learning-powered network security and digital forensics project. It analyses network traffic records, identifies suspicious network activities, classifies potential cyberattacks, detects unusual traffic patterns, and generates explainable forensic investigation reports.
The system combines supervised machine learning, anomaly detection, SHAP explainability, and an interactive Gradio dashboard.

Its primary objective is to support network traffic investigation through data-driven evidence and interpretable machine learning predictions.

## 1. Project Overview

Network environments generate large volumes of traffic records. Identifying malicious activity within these records requires analysing multiple network characteristics, detecting unusual behaviour, and distinguishing legitimate traffic from potential attacks.

SentinelX AI addresses this challenge through an integrated machine learning pipeline.

The system performs five major tasks:

1. Network traffic classification.
2. Suspicious activity and anomaly detection.
3. Model prediction explainability.
4. Automated forensic report generation.
5. Interactive investigation through a web dashboard.

SentinelX AI analyses network traffic features and provides predictions about the observed activity. It does not identify individual attackers or establish criminal responsibility.

## 2. Key Features

### Network Traffic Classification
- Classifies network traffic into 15 categories.
- Identifies benign traffic and multiple attack types.
- Uses XGBoost as the primary classification model.
- Includes an SGD classifier as a baseline model.
- Provides prediction confidence scores.

### Anomaly Detection
- Uses Isolation Forest to identify unusual traffic patterns.
- Produces anomaly scores.
- Compares anomaly results with supervised classification results.
- Identifies traffic classified as benign but flagged as anomalous.

### Explainable AI
- Integrates SHAP TreeExplainer.
- Identifies features influencing individual predictions.
- Calculates global feature importance.
- Displays the strongest contributing features during an investigation.

### Automated Forensic Reporting
- Generates structured investigation reports.
- Exports reports in JSON and PDF formats.
- Includes classification results, anomaly information, prediction confidence, and SHAP explanations.
- Provides an assessment of the model's findings and limitations.

### Interactive Dashboard
- Built with Gradio.
- Accepts a CSV file containing one network traffic record.
- Displays predicted attack classification.
- Shows class probability scores.
- Displays SHAP feature explanations.
- Provides downloadable JSON and PDF reports.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Development environment | Google Colab |
| Data manipulation | Pandas, NumPy |
| Data visualization | Matplotlib, Seaborn |
| Machine learning | Scikit-learn |
| Classification | XGBoost |
| Anomaly detection | Isolation Forest |
| Explainable AI | SHAP |
| Data preprocessing | Scikit-learn Pipeline |
| Interactive dashboard | Gradio |
| PDF generation | ReportLab |
| Model serialization | Joblib |
| Dataset | CICIDS2017 |

## 4. Dataset

SentinelX AI uses the CICIDS2017 dataset, developed by the Canadian Institute for Cybersecurity at the University of New Brunswick.

The dataset contains network traffic records representing benign activities and different types of cyberattacks.

Dataset source:

https://www.unb.ca/cic/datasets/ids-2017.html

Alternative dataset source:

https://huggingface.co/datasets/c01dsnap/CIC-IDS2017

### Dataset Statistics

| Description | Value |
|---|---:|
| Total records after cleaning | 2,522,362 |
| Features | 70 |
| Classification categories | 15 |
| Missing feature values | 3,128 |
| Training split | 80% |
| Testing split | 20% |
| Test records | 504,473 |

### Classification Categories

The system recognises the following 15 traffic categories:

1. BENIGN
2. Bot
3. DDoS
4. DoS GoldenEye
5. DoS Hulk
6. DoS Slowhttptest
7. DoS slowloris
8. FTP-Patator
9. Heartbleed
10. Infiltration
11. PortScan
12. SSH-Patator
13. Web Attack Brute Force
14. Web Attack SQL Injection
15. Web Attack XSS

These categories represent the labels available in the processed CICIDS2017 dataset.

## 5. Data Preparation and Preprocessing

The original dataset contained multiple CSV files. The files were combined into a unified dataset before analysis.

The preprocessing workflow included:

- Loading and combining the CSV files.
- Standardising column names.
- Cleaning text values.
- Converting feature columns into appropriate numeric formats.
- Identifying infinite values.
- Replacing infinite values with missing values.
- Investigating duplicate records.
- Removing exact duplicate records.
- Removing invalid target labels.
- Identifying constant features.
- Removing constant and identifier-related columns where appropriate.
- Separating input features from classification labels.

### Missing Value Treatment

The processed dataset contained 3,128 missing feature values.

The preprocessing pipeline handled missing values using:

- Median imputation for numerical features.
- Most-frequent-value imputation for categorical features.

### Feature Scaling and Encoding

Numerical features were standardised using StandardScaler.

Categorical features were encoded using OneHotEncoder.

A ColumnTransformer combined both preprocessing operations.

The preprocessing pipeline was fitted on the training data only. The fitted pipeline was then applied to the test data to prevent direct preprocessing leakage.

## 6. Machine Learning Models

SentinelX AI uses two supervised classification models and one anomaly detection model.

### 6.1 SGD Classifier

The Stochastic Gradient Descent classifier served as the baseline model.

It established an initial performance benchmark before training the more advanced XGBoost classifier.

Baseline results:

| Metric | Score |
|---|---:|
| Accuracy | 0.8934 |
| Weighted Precision | 0.9662 |
| Weighted Recall | 0.8934 |
| Weighted F1-score | 0.9250 |
| Training time | 114.25 seconds |

### 6.2 XGBoost Classifier

XGBoost served as the primary network traffic classification model.

It was trained using a stratified sample of 500,000 records from the training split.

Class balancing was addressed through sample weights.

#### Model Configuration

| Parameter | Value |
|---|---:|
| Number of estimators | 250 |
| Maximum tree depth | 8 |
| Learning rate | 0.08 |
| Subsample | 0.8 |
| Column sample by tree | 0.8 |
| Minimum child weight | 3 |
| L2 regularisation | 1 |
| Tree method | hist |
| Objective | multi:softprob |
| Number of classes | 15 |
| Training time | 392.24 seconds |

#### XGBoost Evaluation Results

The model was evaluated on 504,473 test records.

| Metric | Score |
|---|---:|
| Accuracy | 99.84% |
| Weighted Precision | 99.86% |
| Weighted Recall | 99.84% |
| Weighted F1-score | 99.85% |
| Macro F1-score | 86.59% |

The results show strong overall classification performance.

However, the macro F1-score is lower than the weighted F1-score. This difference highlights the effect of class imbalance and weaker performance on some minority attack categories.

#### Important Class-Level Results

| Attack Category | Precision | Recall | F1-score |
|---|---:|---:|---:|
| BENIGN | 1.0000 | 0.9986 | 0.9993 |
| Bot | 0.6139 | 0.9923 | 0.7586 |
| DDoS | 0.9993 | 0.9997 | 0.9995 |
| DoS GoldenEye | 0.9814 | 0.9985 | 0.9899 |
| DoS Hulk | 0.9974 | 0.9992 | 0.9983 |
| DoS Slowhttptest | 0.9701 | 0.9933 | 0.9816 |
| DoS slowloris | 0.9907 | 0.9916 | 0.9912 |
| FTP-Patator | 1.0000 | 0.9966 | 0.9983 |
| Heartbleed | 1.0000 | 1.0000 | 1.0000 |
| Infiltration | 0.8571 | 0.8571 | 0.8571 |
| PortScan | 0.9897 | 0.9992 | 0.9944 |
| SSH-Patator | 0.9984 | 0.9984 | 0.9984 |
| Web Attack Brute Force | 0.7194 | 0.7585 | 0.7384 |
| Web Attack SQL Injection | 0.3333 | 0.2500 | 0.2857 |
| Web Attack XSS | 0.4048 | 0.3923 | 0.3984 |

Some categories have extremely low test support. For example, Heartbleed had only 2 test records, Infiltration had 7, and SQL Injection had 4.

Their reported scores are therefore insufficient to establish reliable performance on future traffic.

## 7. Anomaly Detection

SentinelX AI uses Isolation Forest to identify unusual network traffic patterns.

Unlike the XGBoost classifier, which predicts known traffic categories, Isolation Forest identifies observations that differ from the distribution of the data used during training.

### Configuration

| Parameter | Value |
|---|---:|
| Algorithm | Isolation Forest |
| Number of estimators | 150 |
| Maximum samples | 1,000 |
| Training sample | 100,000 |
| Contamination | auto |
| Random state | 42 |

The anomaly detector produces:

- Anomaly predictions.
- Anomaly scores.
- Indicators of unusual traffic behaviour.

The model was trained on a stratified sample containing both benign and attack records. Therefore, its anomaly scores represent deviations from a mixed traffic distribution. They should not be interpreted as independently verified attack labels.

## 8. Explainable AI with SHAP

SentinelX AI integrates SHAP to explain the predictions made by the XGBoost model.

SHAP helps identify which input features influenced a particular classification.

The project performs both global and individual prediction explanations.

### Global Feature Importance

The global SHAP analysis used 200 samples and calculated mean absolute SHAP importance across the feature and class dimensions.

The top 10 features were:

| Rank | Feature |
|---|---|
| 1 | Destination Port |
| 2 | Init_Win_bytes_backward |
| 3 | min_seg_size_forward |
| 4 | Bwd Packets/s |
| 5 | Bwd Packet Length Mean |
| 6 | Init_Win_bytes_forward |
| 7 | Flow IAT Min |
| 8 | Fwd IAT Min |
| 9 | Flow Duration |
| 10 | Fwd IAT Std |

These results indicate which features had the strongest influence on the model's predictions across the analysed samples.

### Individual Prediction Explanation

For individual investigations, SHAP identifies the strongest feature contributions to a specific classification.

For example, one test record classified as DDoS had strong positive contributions from:

- min_seg_size_forward
- Fwd Packet Length Max
- Init_Win_bytes_backward
- Total Length of Fwd Packets
- Init_Win_bytes_forward

SHAP explanations describe model behaviour. They do not establish causation or independently prove malicious activity.

## 9. Forensic Investigation Pipeline

SentinelX AI combines its trained models and explainability components into an investigation workflow.

The main investigation functions include:

### prepare_traffic_record()

Prepares a single network traffic record for model analysis.

It:

- Accepts a dictionary, Pandas Series, or DataFrame.
- Validates the expected 70 feature columns.
- Checks that the record contains exactly one row.
- Orders the columns correctly.
- Converts numerical values.
- Handles infinite values.
- Applies the fitted preprocessing pipeline.

### investigate_traffic()

Performs the primary investigation.

It returns:

- Predicted traffic category.
- Prediction confidence.
- Anomaly status.
- Anomaly score.
- Class probability distribution.
- Investigation status.

The investigation status follows four possible outcomes:

| Status | Meaning |
|---|---|
| NORMAL | Predicted as BENIGN and not flagged as anomalous. |
| SUSPICIOUS | Predicted as an attack category and flagged as anomalous. |
| ATTACK_CLASSIFIED | Predicted as an attack category but not flagged as anomalous. |
| ANOMALOUS_BENIGN_CLASS | Predicted as BENIGN but flagged as anomalous. |

### explain_traffic_prediction()

Uses SHAP to identify the strongest features contributing to a specific prediction.

### generate_forensic_report()

Combines the investigation output and SHAP explanations into a structured forensic report.

The report includes classification results, anomaly information, confidence scores, feature explanations, and a forensic assessment.

## 10. Automated Report Generation

SentinelX AI supports two report formats.

### JSON Report

The JSON report stores structured investigation results.

It includes:

- Investigation status.
- Predicted traffic category.
- Prediction confidence.
- Anomaly information.
- Class probabilities.
- SHAP feature contributions.
- Forensic assessment.

Output:

`sentinelx_investigation_report.json`

### PDF Report

The PDF generator converts the investigation results into a readable document.

The PDF includes:

- Investigation summary.
- Classification results.
- Explainability analysis.
- Forensic assessment.

Output:

`sentinelx_investigation_report.pdf`

Both reports are generated through the investigation pipeline.

## 11. Interactive Gradio Dashboard

SentinelX AI includes an interactive Gradio interface for investigating network traffic records.

The dashboard provides a user-friendly interface for interacting with the trained machine learning models.

### Dashboard Capabilities

1. Upload a CSV file containing one network traffic record.
2. Analyse the uploaded record.
3. View the predicted traffic category.
4. View the model's confidence score.
5. Check the anomaly detection result.
6. Inspect class probability scores.
7. Review SHAP feature explanations.
8. Download the JSON investigation report.
9. Download the PDF investigation report.

### Dashboard Workflow

The dashboard follows this process:

CSV Upload → Data Validation → Preprocessing → XGBoost Classification → Isolation Forest Analysis → SHAP Explanation → Forensic Report Generation

The current dashboard accepts one record per CSV file and expects the original 70 input feature columns.

## 12. Project Structure

The project uses the following directory structure:

```text
sentinelx_ai/
│
├── data/
│   └── CICIDS2017 dataset files
│
├── models/
│   ├── sentinelx_baseline_model.pkl
│   ├── sentinelx_xgboost_model.pkl
│   ├── sentinelx_isolation_forest.pkl
│   ├── sentinelx_preprocessor.pkl
│   └── sentinelx_label_encoder.pkl
│
├── reports/
│   ├── sentinelx_investigation_report.json
│   ├── sentinelx_investigation_report.pdf
│   └── sentinelx_dashboard_test.csv
│
└── SentinelX_AI.ipynb
```

The notebook filename above is a suggested repository filename. The notebook should be added to the repository when preparing the public release.

## 13. Installation and Setup

### Requirements

The project uses the following Python libraries:

```bash
pip install pandas numpy matplotlib seaborn
pip install scikit-learn xgboost shap
pip install gradio reportlab joblib
```

### Running the Project

1. Open Google Colab.
2. Upload the SentinelX AI notebook.
3. Download the CICIDS2017 dataset from the official source or the alternative dataset source.
4. Upload the dataset CSV files into the notebook environment.
5. Execute the notebook cells in sequence.
6. Complete data cleaning and preprocessing.
7. Train the classification models.
8. Train the Isolation Forest model.
9. Run SHAP explainability analysis.
10. Generate the investigation reports.
11. Launch the Gradio dashboard.

The models and preprocessing objects must be loaded from their saved files when running the dashboard in a separate environment.

## 14. Example Investigation

During testing, SentinelX AI analysed a test record and produced the following result:

| Investigation Field | Result |
|---|---|
| Predicted category | DDoS |
| Prediction confidence | 99.9965% |
| Anomaly flag | False |
| Anomaly score | 0.16497 |
| Investigation status | ATTACK_CLASSIFIED |

The classification model predicted DDoS, while the Isolation Forest model did not flag the record as anomalous.

This demonstrates why SentinelX AI combines supervised classification with anomaly detection. The two models provide different types of information.

The confidence score represents the model's output. It is not a calibrated probability of an actual attack.

## 15. Model Limitations and Considerations

SentinelX AI is an experimental machine learning and digital forensics prototype. Its predictions require careful interpretation.

### Dataset Imbalance

Some attack categories have far fewer records than others. This affects minority-class performance.

### Random Train-Test Split

The project uses an 80/20 stratified random split.

This provides a benchmark evaluation but does not establish generalisation to unseen capture days or entirely new network environments.

### Dataset Artifacts

CICIDS2017 contains characteristics specific to its collection environment. High benchmark scores do not guarantee equivalent performance on real-world network traffic.

### Anomaly Detection Limitations

Isolation Forest was trained on mixed benign and attack records. Its output should be treated as a deviation indicator rather than an independent attack verdict.

### SHAP Limitations

SHAP explains the behaviour of the trained model. It does not prove that a particular feature caused an attack.

### Confidence Calibration

XGBoost prediction confidence has not been calibrated. A high confidence score should not be interpreted as a verified probability of malicious activity.

### Operational Limitations

The current dashboard processes one record per uploaded CSV. It is not yet a live network packet monitoring system.

SentinelX AI does not identify attackers, attribute activity to individuals, or replace a professional security investigation.

## 16. Future Improvements

Potential future development areas include:

- Day-based and time-based evaluation.
- Testing against independent network traffic datasets.
- Improved minority-class detection.
- Probability calibration.
- More robust anomaly detection using benign-only training.
- Batch CSV investigation.
- Live network traffic integration.
- Improved forensic visualisations.
- Model monitoring and drift detection.
- Permanent deployment on Hugging Face Spaces or another hosting platform.
- Automated investigation history and evidence tracking.

These are future development goals, not claims about current functionality.

## 17. Current Project Status

| Component | Status |
|---|---|
| Dataset collection | Completed |
| Data cleaning | Completed |
| Exploratory data analysis | Completed |
| Data preprocessing | Completed |
| SGD baseline model | Completed |
| XGBoost classifier | Completed |
| Isolation Forest | Completed |
| SHAP explainability | Completed |
| Investigation pipeline | Completed |
| JSON report generation | Completed |
| PDF report generation | Completed |
| Gradio dashboard creation | Completed |
| Dashboard end-to-end verification | Pending |
| Permanent public deployment | Pending |
| Independent dataset evaluation | Pending |

The current Gradio interface was launched using a temporary share link. It depends on the active Google Colab runtime and is not a permanent production deployment.

## 18. Project Objective

SentinelX AI demonstrates how machine learning, anomaly detection, and explainable AI work together in network digital forensics.

The project provides an integrated workflow for analysing network traffic, identifying potential attack categories, investigating unusual behaviour, explaining model predictions, and generating structured reports.

It also demonstrates practical applications of Python, machine learning, XGBoost, SHAP, Scikit-learn, and Gradio in cybersecurity analytics.

---

## Author

**Anyasi Ayobamidele Peace**

Data Scientist | Machine Learning Engineer | AI Engineer

GitHub: https://github.com/AYOBAMIDELE9668

## Dataset Acknowledgement

Canadian Institute for Cybersecurity, University of New Brunswick.

CICIDS2017: A realistic dataset for intrusion detection research.

https://www.unb.ca/cic/datasets/ids-2017.html

## Disclaimer

SentinelX AI is an educational and research-oriented machine learning prototype. Its outputs are intended to support network traffic analysis and forensic investigation. Predictions are not definitive proof of cyberattacks, malicious intent, or individual responsibility.
