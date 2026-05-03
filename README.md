# AI-Based Spam Detection System

A machine learning-based project designed to detect spam across multiple channels including calls, emails, and URLs. The system uses data analysis and ML techniques to identify suspicious patterns and classify inputs as spam or legitimate.

---

## Project Overview

Spam and phishing attacks are becoming more advanced and harder to detect. This project focuses on building a unified system that can:

- Detect spam calls by analyzing audio features and basic transcript data  
- Classify emails as spam or not using text-based features  
- Identify phishing or malicious URLs using extracted patterns  

Instead of relying on a single data source, this system combines multiple pipelines to improve detection accuracy.

---

## Key Features

- Multi-source detection: Works on calls, emails, and URLs  
- Data preprocessing: Cleans and prepares raw data for better performance  
- Feature extraction: Extracts useful patterns from text, audio, and links  
- Machine learning models: Uses algorithms like Logistic Regression and SVM  
- EDA support: Includes visual analysis to understand spam trends  
- Modular structure: Code is organized so new features can be added easily  

---

## Installation & Setup

### Prerequisites
- Python 3.7+
- pip

### Clone the repository
```bash
git clone https://github.com/your-username/AI_based_spam_detection.git
cd AI_based_spam_detection
