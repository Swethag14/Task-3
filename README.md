Named Entity Recognition (NER) using spaCy and CoNLL-2003 Dataset
Project Overview

This project implements a Named Entity Recognition (NER) system using the spaCy NLP library and the CoNLL-2003 dataset. The model is trained to identify and classify named entities such as:

Person Names (PERSON)
Organizations (ORG)
Locations (GPE)
Miscellaneous Entities (MISC)

The project demonstrates the complete NLP pipeline including:

Data preprocessing
Dataset conversion
Model training
Evaluation
Entity extraction from unseen text
Dataset Information
Dataset Name: CoNLL-2003 Dataset
Source: Kaggle
Dataset Link: https://www.kaggle.com/datasets/juliangarratt/conll2003-dataset
Dataset Description

The CoNLL-2003 dataset is a standard benchmark dataset used for Named Entity Recognition tasks.

Dataset Files:

eng.train → Training data
eng.testa → Validation data
eng.testb → Test data

Entity Types:

PERSON
ORG
GPE (Location)
MISC
Objective

The main objective of this project is to train a custom NER model capable of:

Identifying named entities from text
Classifying entities into predefined categories
Extracting meaningful information from raw text
Technologies Used
Python
spaCy
Google Colab
KaggleHub
Scikit-learn
Data Preprocessing

The following preprocessing steps were performed:

Downloaded dataset using KaggleHub
Loaded raw CoNLL formatted text files
Converted CoNLL format into spaCy training format
Extracted words and entity labels
Converted labels such as:
B-PER → PERSON
B-ORG → ORG
B-LOC → GPE
NLP Pipeline

The project uses the spaCy NLP pipeline:

Create blank English model
Add NER component
Add entity labels
Train model using training examples
Save trained model
Perform predictions on unseen text
Model Training

The model was trained using:

spaCy Example objects
Multiple epochs
Randomized training samples
Dropout regularization

Training included:

Entity recognition learning
Label classification
Loss optimization

Evaluation Metrics

The trained model was evaluated using:

Precision
Recall
F1-Score
Entity-wise accuracy

Sample Prediction

Input Text:

Elon Musk visited Google headquarters in California.

Predicted Entities:

Elon Musk → PERSON
Google → ORG
California → GPE
Project Structure
NER-Project/
│
├── ner_project.ipynb
├── README.md
├── ner_model.zip
├── prediction_output.png
├── evaluation_results.png  

How to Run the Project

Step 1: Install Dependencies

pip install spacy kagglehub
python -m spacy download en_core_web_sm

Step 2: Download Dataset

Dataset downloaded using KaggleHub.

Step 3: Run Notebook

Open and run:

ner_project.ipynb

Results
Successfully trained custom NER model
Extracted named entities from unseen text
Achieved good Precision, Recall, and F1-score
Saved trained model for future use
Conclusion

This project successfully demonstrates the implementation of a Named Entity Recognition system using spaCy and the CoNLL-2003 dataset. The model is capable of identifying entities such as person names, organizations, and locations from raw text data. The project highlights the importance of NLP techniques in information extraction and text analytics applications.
