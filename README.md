# 🛍 Customer Segmentation Using K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.11-blue)
![ML](https://img.shields.io/badge/Machine%20Learning-KMeans-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 Project Overview

This project applies **unsupervised machine learning (K-Means Clustering)** to segment customers based on their purchasing behavior.

Customers are grouped using:

- Annual Income  
- Spending Score  

The goal is to identify distinct customer groups to enable **targeted marketing strategies and business decision-making**.

---

## 🛠 Technologies Used

- Python 3.11  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-Learn  

---

## 📂 Project Structure

ustomer_segmentation/
│
├── data.csv
├── main.py
├── README.md
└── LICENSE



---

## 📊 Dataset Description

| Column | Description |
|--------|-------------|
| Age | Customer age |
| AnnualIncome | Annual income |
| SpendingScore | Customer spending behavior |

---

## 🔍 Project Workflow

### 1️⃣ Data Loading & Cleaning

- Loaded dataset using Pandas  
- Verified missing values and consistency  

---

### 2️⃣ Feature Selection

Selected:

- Annual Income  
- Spending Score  

These features best represent customer purchasing patterns.

---

### 3️⃣ Elbow Method

Used the Elbow Method to determine the optimal number of clusters.

The Within-Cluster Sum of Squares (WCSS) decreases sharply until **k = 3**, indicating three ideal clusters.

---

### 4️⃣ Model Training

Applied K-Means clustering with:

k = 3



Each customer was assigned to a cluster.

---

### 5️⃣ Visualization

Scatter plot created using Matplotlib showing:

- Distinct customer clusters  
- Cluster centroids  

---

## 📈 Business Insights

- Cluster 0 → High income, high spending (premium customers)  
- Cluster 1 → Low income, low spending  
- Cluster 2 → Medium income, moderate spending  

These insights help businesses:

- Target premium customers  
- Design loyalty programs  
- Optimize marketing campaigns  

---

## ▶ How To Run

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn

Run:
python main.py
```
![Elbow](screenshots/elbow.png)
![Clusters](screenshots/clusters.png)


✅ Key Learnings

Unsupervised learning concepts

K-Means clustering implementation

Elbow Method analysis

Data visualization

Business insight generation

🚀 Future Enhancements

Add Streamlit UI

Accept real-world datasets

Auto cluster labeling

Deploy online

✨ Author

Amar Pal
Computer Science Undergraduate
Aspiring Full Stack & AI Developer


---

# 🥈 2. LICENSE File

Create:

Paste:

```txt
MIT License

Copyright (c) 2026 Amar Pal

Permission is hereby granted, free of charge, to any person obtaining a copy...
