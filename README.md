# Fake News Detection Using Machine Learning
### IIT Mandi Xpecto'26 — Data Science Contest Submission

## Overview
An NLP-based binary classification system that detects fake news 
headlines using Altair RapidMiner AI Studio.

## Results
| Model | Accuracy |
|---|---|
| Naive Bayes | 85.53% |
| Decision Tree | 84.27% |


<img width="1163" height="214" alt="Screenshot 2026-04-13 185542" src="https://github.com/user-attachments/assets/364906c6-1c0e-42fc-b6c1-ba32e8a7ef70" /> <br>

<img width="1184" height="250" alt="Screenshot 2026-04-13 184335" src="https://github.com/user-attachments/assets/fc2b639f-fb49-4fd4-945a-5c0878d67081" />



## Dataset
ISOT Fake News Dataset — Kaggle  
5,000 records (2,500 FAKE + 2,500 REAL)

## Pipeline
1. Data Loading (Read CSV)
2. Attribute Selection
3. Role Assignment
4. Text Processing — Tokenize → Filter Stopwords → Stem → TF-IDF
5. Filter Examples
6. Cross Validation (10-fold)
7. Performance Evaluation

## Tools Used
- Altair RapidMiner AI Studio
- Python + Pandas (data preprocessing)
- Jupyter Notebook
- ISOT Fake News Dataset (Kaggle)

## Achievement

Award Recipient – Data Science Contest, XPECTO'26
IIT Mandi × Siemens Digital Industries Software

This project was developed as part of the XPECTO'26 Data Science Contest and was recognized with an award among participating teams.
