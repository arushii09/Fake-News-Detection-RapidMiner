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

## Demo Video
[YouTube Link here]
