# Ego Network Echo Chamber Risk Analysis

## 📌 Overview
This project presents a **unified semantic–structural framework** for analyzing **echo chamber risk at the ego-network level** in social media platforms. The framework integrates **natural language processing, graph analytics, and unsupervised learning** to quantify how users are exposed to homogeneous versus diverse information environments.

The **same algorithmic pipeline** is evaluated **independently** on **Facebook and Twitter ego network datasets**, ensuring methodological consistency while respecting platform-specific graph constraints.

---

## 🎯 Problem Statement
Echo chambers arise when users are repeatedly exposed to information that reinforces their existing beliefs, limiting exposure to diverse viewpoints. Most existing approaches rely primarily on network structure and overlook the **semantic alignment of user interests**.

This project addresses that gap by combining:
- Semantic similarity of user interests  
- Community structure of ego networks  
- Behavioral metrics that quantify echo chamber risk  

---

## 🚀 Key Contributions
- Designed a **reusable ego-network analysis pipeline** applicable across social platforms  
- Integrated **SBERT embeddings** with **Leiden community detection**  
- Proposed **Escape Potential (Echo Breaker Score)** to quantify semantic exposure to diverse communities  
- Identified **behavioral user types** using unsupervised clustering  
- Evaluated the framework consistently on **Facebook and Twitter datasets**  

---

## 🧠 Methodology (Unified Framework)

The following pipeline is **identical for all datasets**:

### 1️⃣ Feature Processing
- Binary user features converted into textual representations  
- Semantic embeddings generated using **Sentence-BERT (all-MiniLM-L6-v2)**  

### 2️⃣ Ego–Alter Semantic Similarity
- Cosine similarity between ego and alter embeddings  
- Measures semantic alignment of direct connections  

### 3️⃣ Ego Network Construction
- Ego–alter graphs built using **NetworkX**  
- Converted to **iGraph** format for efficient community detection  

### 4️⃣ Community Detection
- **Leiden algorithm** applied on undirected graph representations  
- Identifies structural communities within ego networks  

### 5️⃣ Community Centroid Embeddings
- SBERT embeddings averaged per community  
- Represents the collective semantic profile of each community  

### 6️⃣ Escape Potential (Echo Breaker Score)
- Measures ego’s semantic similarity to **external communities**  
- Quantifies real exposure to diverse viewpoints  

### 7️⃣ Normalization & Outlier Handling
- Z-score normalization using **StandardScaler**  
- Optional **IQR filtering** for robustness  

### 8️⃣ Behavioral Clustering
- **KMeans clustering** used as the primary clustering method  
- **PCA** applied for visualization  
- **Silhouette score** used for validation  

---

## 📊 Behavioral Metrics
- Ego–Alter Similarity  
- Number of Communities  
- Primary Community Size  
- Inter-Community Semantic Similarity  
- Escape Potential (Echo Breaker Score)  

---

## 🧪 Algorithm Comparison
- **DBSCAN** was evaluated as an alternative clustering method  
- It labeled most egos as noise and formed a single dominant cluster  
- **KMeans** was selected due to:
  - Stable cluster formation  
  - Clear interpretability  
  - Better alignment with behavioral analysis goals  

---

## 👥 Identified User Types
- **Echo Chamber Users** – high internal semantic alignment  
- **Bridge Users** – connect structurally similar communities  
- **Echo Breakers** – engage with semantically diverse communities  

---

## 📂 Datasets

### Facebook Ego Networks
- Undirected graphs (mutual connections)  
- Node features from `.feat` and `.egofeat` files  
- Circles used as community indicators  

### Twitter Ego Networks
- Directed ego → alter relationships (ego follows alters)  
- Directionality models **information exposure**, not influence  
- Community detection performed on undirected projections  

⚠️ **Important:**  
Datasets are **not merged**.  
The **same framework** is applied **independently** to each dataset.

---

## 🛠 Tech Stack
- Python  
- Sentence-BERT (SBERT)  
- NetworkX, iGraph  
- Scikit-learn  
- NumPy, Pandas  
- Matplotlib  

---

## 📁 Project Structure
├── Facebook_Analysis.ipynb
├── Twitter_Analysis.ipynb
├── Documentation.pdf
├── README.md
## 👤 Author
**Sivaganga KM**  
B.Tech Computer Science  
