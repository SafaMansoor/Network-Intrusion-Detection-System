# 🛡️ Machine Learning-Powered Network Intrusion Detection System (NIDS)

A **machine learning-powered Network Intrusion Detection System (NIDS)** that analyzes network traffic and classifies it as **normal or malicious**. The system also identifies the **specific attack category** using a multi-class classification model and is deployed as a live **Flask web application**.

---

## 📌 Problem Statement

With the rapid growth of computer networks, cybersecurity threats are becoming increasingly frequent and sophisticated. Traditional rule-based security systems often struggle to detect new or evolving attack patterns.

This project addresses the problem by developing a **machine learning-based Network Intrusion Detection System** capable of:

* 🔍 Detecting whether network activity is **normal or malicious**
* 🎯 Identifying the **specific type of attack**
* 🤖 Automating detection using data-driven machine learning techniques
* 🌐 Providing a **web-based interface** through Flask
* 📊 Achieving a target detection rate of **98%+** while minimizing false alarms

The system uses both **binary classification** and **multi-class classification** to provide a more comprehensive view of network threats.

---

## 🚀 Key Features

### 1. Binary Classification

Determines whether a network connection is:

* ✅ **Normal**
* 🚨 **Attack**

### 2. Multi-Class Attack Detection

If traffic is identified as malicious, the system further classifies it into one of **four major attack categories**.

> **Attack Categories:**
> Replace the categories below with the exact classes used in your dataset/model.

* 🔴 **DoS / DDoS**
* 🟠 **Probe / Scanning**
* 🟡 **R2L (Remote-to-Local)**
* 🟣 **U2R (User-to-Root)**

### 3. Machine Learning-Based Detection

Instead of relying entirely on manually defined rules, the system learns patterns from historical network traffic data.

### 4. Flask Web Application

The trained model is integrated into a Flask application that provides a simple interface for submitting network traffic features and receiving predictions.

### 5. Fast Prediction

Once the model is trained and loaded, predictions can be generated in real time through the web interface.

---

## 🏗️ System Architecture

```text
                 ┌─────────────────────┐
                 │   Network Traffic   │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Data Preprocessing  │
                 │ & Feature Handling  │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │   ML Classification │
                 │       Model         │
                 └──────────┬──────────┘
                            │
                 ┌──────────┴──────────┐
                 │                     │
                 ▼                     ▼
          ┌──────────────┐      ┌────────────────┐
          │   Normal     │      │     Attack     │
          └──────────────┘      └───────┬────────┘
                                        │
                                        ▼
                              ┌──────────────────┐
                              │ Attack Category  │
                              │ Classification   │
                              └────────┬─────────┘
                                       │
                                       ▼
                              ┌──────────────────┐
                              │ Flask Web Result │
                              └──────────────────┘
```

---

## 🧠 Machine Learning Approach

The project uses a two-stage classification approach.

### Binary Classification

The first model determines:

```text
Network Traffic
      │
      ├── Normal
      │
      └── Malicious
```

### Multi-Class Classification

For malicious traffic, a second classification stage determines the attack category:

```text
Malicious Traffic
       │
       ├── DoS / DDoS
       ├── Probe
       ├── R2L
       └── U2R
```

This approach makes the system useful not only for detecting an intrusion but also for understanding **what kind of intrusion has occurred**.

---

## 📊 Dataset

* Source: https://www.kaggle.com/datasets/hassan06/nslkdd 
* Type: Widely used benchmark dataset for network-based anomaly detection research
* Files: Train.txt, Test.txt

---


## 🎯 Objectives

The main objectives of this project are:

1. Develop an ML-based system for network intrusion detection.
2. Perform binary classification of network traffic.
3. Perform multi-class classification of malicious traffic.
4. Achieve high detection accuracy while minimizing false alarms.
5. Deploy the trained models through a Flask web application.


---

## 🛠️ Technologies Used

* **Python**
* **Scikit-learn**
* **NumPy**
* **Pandas**
* **pandas-profiling**
* **Matplotlib, Seaborn**
* **Flask**
* **HTML/CSS/JavaScript**
* **Jupyter Notebook**


---

## 👨‍💻 Applications

The proposed system can be useful for:

* Network security monitoring
* Intrusion detection research
* Cybersecurity education
* Security operations experiments
* Anomaly detection research
* Machine learning-based threat analysis

---

---

## ⭐ Conclusion

This project demonstrates how **machine learning can be applied to network intrusion detection** to automatically identify malicious network activity and classify different types of attacks.

By combining **binary classification, multi-class attack detection, and Flask-based deployment**, the system provides an end-to-end demonstration of building and deploying an ML-powered NIDS.

The ultimate goal is to move from static, manually maintained detection rules toward a more **adaptive, data-driven approach to network security**.
