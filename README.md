# Homomorphic Encryption in Machine Learning (HEML)

## Research Background  
This repository contains the **implementation of the research paper accepted at the [SNPD-2025 Conference](https://snpd-conference.org/)** (International Conference on Software, Networking, and Parallel/Distributed Computing).  

The study explores the integration of **Homomorphic Encryption (HE)** into **Machine Learning (ML)** workflows to enable secure computation on encrypted data without compromising model accuracy or efficiency.  
By leveraging **[TenSEAL](https://github.com/OpenMined/TenSEAL)**, the project demonstrates how encrypted tensors can be used for training and inference, providing a strong foundation for **privacy-preserving AI** in sensitive domains such as healthcare, finance, and federated learning.  

https://www.researchgate.net/publication/395399493_Privacy-Preserving_Machine_Learning_for_Mental_Health_Prediction_Using_Homomorphic_Encryption?_tp=eyJjb250ZXh0Ijp7InBhZ2UiOiJwcm9maWxlIiwicHJldmlvdXNQYWdlIjpudWxsLCJwb3NpdGlvbiI6InBhZ2VDb250ZW50In19

---

## Introduction  
This project investigates the application of **Homomorphic Encryption (HE)** within the domain of **Machine Learning (ML)** to enhance privacy-preserving capabilities.  
The implementation and evaluation focus on **TenSEAL**, which enables secure tensor operations and seamless integration of encryption in ML pipelines.

---

## Project Objective  
The main goal is to ensure that **data remains encrypted throughout the entire computation process** in machine learning models, providing **robust privacy and end-to-end security** in sensitive use cases.

---

## Features  
- **Implementation of HE Schemes** – Multiple homomorphic encryption schemes implemented using **TenSEAL** for integration with ML algorithms.  
- **Performance Evaluation** – Benchmarks model accuracy, training time, and encryption overhead under encrypted computation.  
- **Privacy Analysis** – Evaluates privacy guarantees and performance trade-offs for each encryption scheme.  
- **Application Demonstration** – Real-world demonstration of HE applied to privacy-sensitive ML scenarios.

---

## Technologies Used  
- **Python** – Core programming language for encryption and ML model development.  
- **TenSEAL** – For homomorphic encryption over tensors.  
- **TensorFlow / PyTorch** – For training and evaluating machine learning models.

---

## Installation  
Clone the repository and install dependencies:  
```bash
git clone https://github.com/your-repository/homomorphic-encryption-ml.git
cd homomorphic-encryption-ml
pip install -r requirements.txt
