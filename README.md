# Multi-Class Emotion Classification: Traditional Machine Learning vs. DistilBERT

## Project Overview

This project investigates the effectiveness of traditional machine learning and transformer-based architectures for multi-class emotion classification in social media text.

The study compares a TF-IDF and Multinomial Naive Bayes baseline with a fine-tuned DistilBERT model to evaluate improvements in classification accuracy and understand common misclassification patterns.

## Research Objectives

- Compare traditional machine learning and transformer-based approaches.
- Address class imbalance through undersampling.
- Evaluate model performance using accuracy, precision, recall, F1-score, and confusion matrices.
- Conduct systematic error analysis to identify model limitations.

## Dataset

- Source: [Kaggle Emotions Dataset](https://www.kaggle.com/datasets/nelgiriyewithana/emotions/data)
- Original dataset: 416,809 samples
- Balanced dataset: 71,862 samples
- Training samples: 50,303
- Validation samples: 10,779
- Testing samples: 10,780

Emotion categories: Sadness, Joy, Love, Anger, Fear, and Surprise.

## Methodology

1. Exploratory data analysis
2. Class balancing
3. Text preprocessing and normalization
4. TF-IDF feature extraction
5. Multinomial Naive Bayes classification
6. DistilBERT fine-tuning
7. Comparative performance evaluation
8. Error analysis and interpretation

## Experimental Results

| Model | Test Accuracy |
|---|---:|
| TF-IDF + Multinomial Naive Bayes | 85.8% |
| Fine-tuned DistilBERT | 94.9% |

DistilBERT achieved an improvement of 9.1 percentage points over the traditional machine learning baseline on the balanced test set.

## Error Analysis

The analysis identified several challenges in emotion classification:

- Contextual misunderstanding
- Semantic overlap between emotion categories
- Label ambiguity
- Feature sparsity
- Complex emotional expressions

The most frequent misclassifications occurred between fear and surprise, followed by joy and love.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- NLTK
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Authors and Contributions

This project was developed as part of undergraduate Natural Language Processing coursework at the University of Karachi, Pakistan.

**Sarah Rafiq Shaikh:** TF-IDF and Naive Bayes baseline implementation, DistilBERT fine-tuning, and comparative model evaluation.

**Academic Supervisor:** Dr. Tafseer Ahmed.

## Research Interests

Natural Language Processing, Transformer Architectures, Large Language Models, Trustworthy AI, and Text Classification.
