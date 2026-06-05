# DistilBERT-Based Sentiment Classification for Product Reviews

## Project Overview
This project develops a sentiment analysis system using DistilBERT to classify Amazon product reviews as positive or negative. The model is fine-tuned using Hugging Face Transformers and PyTorch and evaluated on unseen validation data.


## Objectives
- Perform sentiment classification on customer reviews
- Fine-tune a pre-trained DistilBERT model
- Evaluate model performance using NLP metrics
- Predict sentiment on custom user reviews

## Technologies Used
- Python
- Pandas
- NumPy
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- Jupyter Notebook

## Dataset
Amazon Product Reviews Dataset

Files used:
- train.csv
- test.csv

## Methodology
1. Load and explore dataset
2. Prepare text and sentiment labels
3. Train-validation split
4. Tokenize reviews using DistilBERT tokenizer
5. Create PyTorch dataset
6. Fine-tune DistilBERT model
7. Evaluate performance
8. Predict custom review sentiment
9. Save trained model

## Model Performance
Validation Results:

Accuracy: 90.75%
Precision: 90.70%
Recall: 90.70%
F1-Score: 90.70%

The model demonstrates strong performance on unseen validation reviews and maintains balanced classification across both positive and negative sentiment classes.


## Sample Prediction

Input:
"This product is amazing and works perfectly"

Prediction:
Positive Review

## Project Structure

DistilBERT-Sentiment-Classification/
├── data/
├── notebooks/
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore

## Future Improvements
- Hyperparameter tuning
- Multi-class sentiment classification
- Web deployment using Streamlit or Flask

## Author
Jyothi Rajan Ambika Kairali