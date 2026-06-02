# 🚀 DecodeLabs Internship Portfolio

Welcome to my **DecodeLabs Industrial Training Kit** repository! This portfolio showcases the AI engineering projects I completed during my internship. 

👤 **Developer:** Navidu ([GitHub Profile](https://github.com/Navidu2003))  
🎓 **Batch:** 2026  
🏢 **Institution:** DecodeLabs Industrial Training  

---

## 📂 Repository Structure

This repository is organized into distinct project directories, each representing a weekly milestone:

```
DecodeLabs-Internship/
├── .gitignore                      # Git configuration to keep the repository clean
├── README.md                       # Portfolio landing page and directory guide
├── files/                          # 🤖 PROJECT 1: RULE-BASED AI CHATBOT
│   ├── rule_based_chatbot.py       # Simpler backup version
│   ├── rule_based_chatbot_v2.py    # Production-grade O(1) hash map logic chatbot (Main)
│   └── *.md                        # Architectural blueprint, anti-patterns, and manuals
│
└── Project_2_Classification/        # 📊 PROJECT 2: DATA CLASSIFICATION USING AI
    ├── iris_classifier.py          # Interactive KNN pipeline CLI & scaling model (Main)
    ├── elbow_plot.png              # Generated hyperparameter optimization curve
    └── *.md                        # Briefings, blueprints, testing logs, and reference sheets
```

---

## 🤖 Project 1: Rule-Based AI Chatbot

A production-grade Python chatbot designed around deterministic decision engines, utilizing **O(1) Hash Map Lookups** instead of nested conditional ladders to demonstrate optimal computational complexity.

### ⚡ Quick Start
```bash
# Navigate to the chatbot directory
cd files

# Run the chatbot
python rule_based_chatbot_v2.py
```

### 🧠 Core Concepts Explored
- **Deterministic Decision Logic**: Mapping patterns and exact strings to structured response handlers.
- **The White Box Principle**: Full execution audit trails ensuring safety and transparency in AI outputs.
- **Algorithmic Efficiency**: Scaling response routing from $O(N)$ scanning to $O(1)$ constant time lookup.

---

## 📊 Project 2: Data Classification Using AI

An end-to-end Machine Learning pipeline utilizing the **K-Nearest Neighbors (KNN)** algorithm to classify species in the classic **Iris Benchmark Dataset**. It highlights complete lifecycle workflows: from feature standardization to train-test splitting and diagnostic verification.

### ⚡ Quick Start
```bash
# Install required scientific packages (if not already installed)
pip install numpy pandas scikit-learn matplotlib

# Navigate to the classification directory
cd Project_2_Classification

# Run the interactive classifier pipeline
python iris_classifier.py
```

### 🧠 Core Concepts Explored
- **Standardized Feature Scaling**: Applying a zero-mean, unit-variance transform (`StandardScaler`) to prevent magnitude bias in distance metrics, with strict partitioning to avoid data leakage.
- **Train-Test Splitting**: Stratified 80/20 partitioning to preserve label distributions, combined with randomization to remove order bias.
- **KNN Classification**: Proximity-based classification using $k=5$ majority voting.
- **Hyperparameter Optimization**: Locating the "elbow" of the test-set error curve across different $k$ values ($k=1 \dots 15$).
- **Comprehensive Metrics Verification**: Measuring performance using Confusion Matrices, Precision, Recall, and F1-Scores to bypass the "Accuracy Mirage".

---

## 🛠️ Requirements & Setup

To run the codebase locally, ensure you have Python 3.8+ installed along with the scientific computing library stack:

```bash
pip install -r requirements.txt
```

*(Create a virtual environment to isolate dependencies: `python -m venv venv` followed by activation).*

---

*Powered by DecodeLabs | Greater Lucknow, India 🇮🇳*
