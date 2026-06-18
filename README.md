# Network Intrusion Detection using Big Data Frameworks

An end-to-end Machine Learning pipeline built with **Apache Spark** to detect network intrusions and cyberattacks (Zero-day, DoS, Port Scans) using the NSL-KDD dataset.

## Project Team
* **Skandalou Ourania** - *Data Engineering & Pipeline Architecture*
* **Panagiotidis Leonidas** - *Exploratory Data Analysis (EDA) & Statistical Insights*
* **Elefsinioti Froso-Ariadne** - *Machine Learning Engineering & Evaluation*

**Institution:** University of West Attica (UNIWA)  
**Course:** Large-Scale Data Management (Big Data)

---

## Project Overview
Traditional signature-based firewalls struggle to identify modern, sophisticated cyber threats. This project approaches Network Intrusion Detection (NIDS) as a **Binary Classification** problem. Leveraging the horizontal scaling capabilities of **Apache Spark**, the system analyzes massive network logs to classify traffic as either `Normal` or `Anomaly` in real-time.

## Tech Stack & Methodology
* **Framework:** Apache Spark (PySpark)
* **Data Processing:** StringIndexer, StandardScaler, Missing Values Handling
* **Exploratory Data Analysis:** Pearson Correlation (Heatmaps), Outlier Detection (Scatter & Box plots)
* **Machine Learning Models:** 
  * Logistic Regression
  * Decision Tree Classifier
  * K-Means Clustering (Unsupervised Anomaly Detection)

## Key Findings
* Identified a near-perfect Pearson correlation ($r \approx 0.99$) between traffic rate (`count`) and SYN errors (`serror_rate`), mathematically proving the execution of **SYN Flood (DoS)** attacks.
* Discovered distinct geometric outlier patterns in `src_bytes` volume, confirming the use of automated attack scripts/bots.
* The **Decision Tree Classifier** outperformed other models, achieving an Accuracy of **98.33%** and significantly minimizing False Negatives (critical for network security).

## How to Run
1. Ensure you have a working Apache Spark (PySpark) environment.
2. Clone this repository.
3. Place the `Train_data.csv` (or the provided `final_cleaned_data.csv`) in the root directory.
4. Run the `BigData.ipynb` notebook cell by cell.
