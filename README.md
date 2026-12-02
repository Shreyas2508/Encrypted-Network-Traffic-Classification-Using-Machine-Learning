
# Encrypted Network Traffic Classification Using Machine Learning

A machine learning project exploring the classification of encrypted network traffic using statistical flow-based features. The project compares traditional machine learning algorithms to identify application types and distinguish between VPN and non-VPN traffic.

## Overview

Encryption protects the contents of network communication, but statistical characteristics of network flows can still reveal useful information about the traffic.

This project uses the **ISCXVPN2016 dataset** to train and evaluate machine learning models on network traffic features such as packet timing, flow duration, and data transfer rates.

The objective is to investigate how effectively classical machine learning algorithms can classify encrypted network traffic without decrypting its contents.

## Objectives

- Explore statistical characteristics of encrypted network traffic.
- Classify network flows into different application categories.
- Distinguish between VPN and non-VPN traffic.
- Compare the performance of multiple machine learning algorithms.
- Analyse which network flow features contribute most to classification.

## Dataset

**Dataset:** ISCXVPN2016 - VPN-nonVPN Network Traffic Dataset

**Source:** Canadian Institute for Cybersecurity, University of New Brunswick

**Official dataset page:**  
https://www.unb.ca/cic/datasets/vpn.html

The project uses the **Scenario A2-ARFF** files, containing flow-level statistical features.

The dataset includes 14 traffic classes, covering seven application categories in both VPN and non-VPN forms:

- Browsing
- Chat
- File Transfer (FT)
- Mail
- Peer-to-Peer (P2P)
- Streaming
- VoIP

The dataset provides numerical flow-based features rather than requiring the contents of encrypted packets to be inspected.

## Dataset Preparation

The eight ARFF files were loaded and combined into a single Pandas DataFrame.

| Description | Value |
|---|---:|
| Initial records | 59,706 |
| Records after duplicate removal | 40,987 |
| Numerical input features | 23 |
| Traffic classes | 14 |

### Preprocessing

The following preprocessing steps were performed:

1. **Data integration:** Combined the eight ARFF files into one dataset.
2. **Duplicate removal:** Removed duplicate records.
3. **Missing-value handling:** Replaced `-1` sentinel values in selected timing-related features with missing values.
4. **Train-test split:** Used an 80:20 stratified split.
5. **Imputation:** Applied median imputation, fitting the imputer on the training data and transforming the test data.

## Exploratory Data Analysis

Exploratory analysis was performed to understand the dataset before model training.

Areas investigated included:

- Distribution of traffic classes.
- Feature distributions.
- Missing-value patterns.
- Relationships between numerical features.
- Feature importance.

## Machine Learning Models

Three classification algorithms were implemented and evaluated.

### 1. Logistic Regression

Used as a baseline model to evaluate how well a linear classification algorithm performs on the dataset.

### 2. Random Forest

An ensemble learning algorithm that combines multiple decision trees to perform classification.

### 3. XGBoost

A gradient-boosted decision tree algorithm used to improve classification performance through sequential model optimisation.

## Model Performance

The models were evaluated using accuracy and macro F1-score.

| Model | Accuracy | Macro F1-Score |
|---|---:|---:|
| Logistic Regression | 40.95% | 24.10% |
| Random Forest | 87.95% | 83.85% |
| XGBoost | **89.36%** | **85.87%** |

### Results and Observations

- Logistic Regression performed considerably worse than the tree-based models.
- Random Forest achieved strong classification performance across most traffic categories.
- XGBoost achieved the highest accuracy and macro F1-score among the three models.
- Some classes, particularly VPN-P2P, were more difficult to classify than others.
- The results suggest that tree-based ensemble methods are better suited to capturing the relationships present in these flow-based features than the baseline linear model.

## Feature Importance

Feature importance was examined using the trained Random Forest model.

Some of the prominent features included:

- `flowBytesPerSecond`
- `min_biat`
- `min_flowiat`
- `min_fiat`
- `mean_flowiat`
- `mean_fiat`

These features relate primarily to network traffic volume and packet/flow timing characteristics.

This suggests that statistical traffic patterns can provide useful signals for distinguishing between encrypted application traffic categories.

## Tech Stack

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **SciPy**
- **Scikit-learn**
- **XGBoost**
- **Jupyter Notebook**

## Project Structure

```text
encrypted-traffic-classification/
│
├── notebooks/
│   └── encrypted_traffic_analysis.ipynb
│
├── README.md
├── requirements.txt

```

## Running the Project

Clone the repository:

```bash
git clone https://github.com/Shreyas2508/encrypted-traffic-classification.git
```

Navigate into the project directory:

```bash
cd encrypted-traffic-classification
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Download the dataset from the official source and place the required ARFF files in the appropriate data directory.

Open the notebook:

```bash
jupyter notebook
```

Run the notebook cells to reproduce the analysis and model training.

## Limitations and Future Work

This project is an initial exploration of machine learning for encrypted traffic classification.

Potential areas for further development include:

- Capture-level or group-based validation to evaluate generalisation across separate traffic captures.
- Hyperparameter optimisation.
- Feature selection and ablation experiments.
- Evaluation on additional network traffic datasets.
- Investigation of model robustness under changing network conditions.

**Validation note:** The reported results use a random stratified train-test split. Related traffic flows may therefore appear in both sets. Further group-based validation is needed before drawing conclusions about generalisation to entirely unseen captures.

## Credits and References

### Dataset

Canadian Institute for Cybersecurity, University of New Brunswick.

ISCXVPN2016 - VPN-nonVPN Network Traffic Dataset.  
https://www.unb.ca/cic/datasets/vpn.html

### Original Research Paper

Gerard Draper-Gil, Arash Habibi Lashkari, Mohammad Mamun, and Ali A. Ghorbani.

*Characterization of Encrypted and VPN Traffic Using Time-Related Features.*

International Conference on Information Systems Security and Privacy (ICISSP), 2016.

## Disclaimer

This project was developed for educational and research purposes. It analyses statistical network flow features and does not decrypt network traffic or inspect the contents of encrypted communications.
