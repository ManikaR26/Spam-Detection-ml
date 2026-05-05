# AI-Based Spam Detection & Phishing Prevention System

An intelligent multi-modal system designed to detect spam across emails, voice calls, and phishing URLs using machine learning and data-driven techniques.

---

## 🚀 Overview

With the increasing sophistication of spam and phishing attacks, this project builds a unified AI-driven solution to detect malicious activity across multiple communication channels:

- 📞 **Call Detection**: Identifies spam calls using audio features and speech-to-text transcription.
- 📧 **Email Classification**: Detects spam emails using NLP-based feature extraction.
- 🔗 **URL Analysis**: Flags phishing URLs using engineered features and pattern analysis.

The system integrates independent pipelines for each data type, enabling accurate and scalable detection.

---

## 🔑 Key Features

- **Multi-modal Detection**: Handles audio, text, and URL data in a single system  
- **NLP Pipeline**: TF-IDF + Logistic Regression for email classification  
- **Phishing Detection**: 30+ engineered features with Random Forest models  
- **Audio Processing**: Call transcription using Whisper for analysis  
- **EDA & Visualization**: Insights into spam patterns using statistical analysis  
- **Modular Architecture**: Easily extendable to new datasets or detection methods  

---

## 🛠️ Tech Stack

- Python  
- Scikit-learn  
- NLP (TF-IDF)  
- OpenAI Whisper  
- Pandas, NumPy  
- Matplotlib, Seaborn  

---

## ⚙️ Installation & Setup

### 1. Clone Repository
```bash
git clone https://github.com/your-username/AI_based_spam_detection.git
cd AI_based_spam_detection
