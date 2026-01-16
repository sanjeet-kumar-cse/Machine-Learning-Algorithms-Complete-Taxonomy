# 📘 Machine Learning Algorithms – Complete Reference Guide

This repository provides a **comprehensive taxonomy of Machine Learning (ML) algorithms**, categorized by **learning type**, with clear guidance on **when to use each algorithm** and **important remarks**.

It is designed for:
- Learners & practitioners
- Trainers & instructors
- Interview preparation
- Model selection in real-world projects

---

## 📌 Table of Contents

1. Supervised Learning  
   - Regression  
   - Classification  
2. Unsupervised Learning  
   - Clustering  
   - Dimensionality Reduction  
   - Association Rule Mining  
3. Semi-Supervised Learning  
4. Reinforcement Learning  
5. Deep Learning  
6. Ensemble Learning  
7. Anomaly Detection  
8. Online / Incremental Learning  
9. Quick Algorithm Selection Guide  

---

## 1️⃣ Supervised Learning
Labeled data is used for training (input → known output).

### 🔹 Regression Algorithms

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| Linear Regression | Linear relationship | Simple & interpretable |
| Polynomial Regression | Non-linear trend | Risk of overfitting |
| Ridge Regression | Multicollinearity | L2 regularization |
| Lasso Regression | Feature selection | Can zero weights |
| ElasticNet | Correlated features | L1 + L2 |
| SVR | Small/medium data | Kernel-based |
| Decision Tree Regressor | Non-linear patterns | Overfits |
| Random Forest Regressor | High accuracy | Robust |
| Gradient Boosting | Complex patterns | Needs tuning |
| XGBoost / LightGBM / CatBoost | Large tabular data | Industry standard |

---

### 🔹 Classification Algorithms

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| Logistic Regression | Binary/multi-class | Fast |
| KNN | Small dataset | Slow inference |
| Naive Bayes | Text data | Assumes independence |
| Decision Tree | Explainability | Overfitting risk |
| Random Forest | Strong baseline | Feature importance |
| SVM | High-dimensional data | Kernel trick |
| Gradient Boosting | Complex boundaries | High accuracy |
| Neural Network (MLP) | Non-linear data | Needs tuning |

---

## 2️⃣ Unsupervised Learning
Used when labels are not available.

### 🔹 Clustering

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| K-Means | Known clusters | Sensitive to K |
| Hierarchical | Dendrogram analysis | Computationally heavy |
| DBSCAN | Arbitrary shapes | Handles noise |
| OPTICS | Variable density | DBSCAN improvement |
| Mean Shift | Density clusters | Slow |
| GMM | Soft clustering | Probabilistic |

---

### 🔹 Dimensionality Reduction

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| PCA | Feature reduction | Linear |
| Kernel PCA | Non-linear structure | Kernel-based |
| t-SNE | Visualization | Not scalable |
| UMAP | Fast visualization | Preserves structure |
| Autoencoders | Compression | Deep learning |

---

### 🔹 Association Rule Mining

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| Apriori | Market basket | Slow |
| FP-Growth | Large datasets | Faster |
| Eclat | Frequent itemsets | DFS-based |

---

## 3️⃣ Semi-Supervised Learning
Uses small labeled + large unlabeled data.

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| Label Propagation | Graph-based data | Similarity driven |
| Label Spreading | Noisy labels | Robust |
| Self-Training | Limited labels | Iterative |
| Co-Training | Multi-view data | Needs feature split |

---

## 4️⃣ Reinforcement Learning
Agent learns by interacting with environment.

### 🔹 Value-Based

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| Q-Learning | Discrete actions | Model-free |
| SARSA | Safer learning | On-policy |
| DQN | Large state space | Deep learning |

---

### 🔹 Policy-Based

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| REINFORCE | Continuous action | High variance |
| PPO | Stable learning | Industry standard |
| A2C / A3C | Parallel learning | Faster convergence |

---

### 🔹 Model-Based RL

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| MCTS | Planning problems | Game AI |
| Dyna-Q | Known environment | Hybrid approach |

---

## 5️⃣ Deep Learning

| Architecture | When to Use | Remarks |
|--------|------------|--------|
| Perceptron | Basics | Historical |
| MLP | Tabular data | Fully connected |
| CNN | Images | Spatial learning |
| RNN | Sequential data | Vanishing gradient |
| LSTM | Long sequences | Memory cells |
| GRU | Faster RNN | Fewer parameters |
| Transformer | NLP / Vision | Attention-based |

---

### 🔹 Generative Models

| Model | When to Use | Remarks |
|--------|------------|--------|
| Autoencoder | Reconstruction | Compression |
| VAE | Data generation | Probabilistic |
| GAN | Image synthesis | Training unstable |
| Diffusion Models | High-quality generation | Slow inference |

---

## 6️⃣ Ensemble Learning

| Method | When to Use | Remarks |
|--------|------------|--------|
| Bagging | Reduce variance | Parallel |
| Boosting | Reduce bias | Sequential |
| Random Forest | Strong baseline | Easy tuning |
| Stacking | Best performance | Complex |

---

## 7️⃣ Anomaly Detection

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| Isolation Forest | Fraud / logs | Fast |
| One-Class SVM | Rare events | Kernel-based |
| LOF | Local anomalies | Density-based |
| Autoencoder | Complex patterns | Deep learning |

---

## 8️⃣ Online / Incremental Learning

| Algorithm | When to Use | Remarks |
|--------|------------|--------|
| SGDClassifier | Streaming data | Fast |
| Passive-Aggressive | Concept drift | Adaptive |
| Hoeffding Tree | Data streams | Low memory |

---

## 🧠 Quick Algorithm Selection Guide

| Problem Type | Recommended Algorithms |
|------------|----------------------|
| Small structured data | Logistic Regression, SVM |
| Large tabular data | XGBoost, LightGBM |
| Images | CNN, Vision Transformer |
| Text / NLP | Transformer, LSTM |
| Anomaly detection | Isolation Forest |
| Real-time learning | Online learning |
| Decision making | Reinforcement Learning |

---

## 📎 License
This repository is intended for **educational and training purposes**.

---

## ⭐ Contributions
Feel free to fork, improve, or extend this guide with:
- Code examples
- Datasets
- Visualization notebooks

---

Happy Learning 🚀
