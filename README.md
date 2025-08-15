# Fake News Prediction Using Machine Learning

This project classifies news articles as real or fake using machine learning and natural language processing (NLP).  
It processes text data, trains a classification model, and predicts whether a given piece of news is authentic or not.  
The aim is to create a reliable and efficient system to help combat misinformation.

## Overview

The system uses a labeled dataset of news articles. Text data is cleaned and preprocessed by removing stopwords, punctuation, and irrelevant characters.  
The processed text is then converted into numerical form using techniques like TF-IDF vectorization.  
Machine learning algorithms are trained on this data, and the best-performing model is selected for prediction.

## Data Preprocessing Steps

To ensure the dataset is clean and ready for machine learning, the following steps are applied:

1. **Loading the Dataset**  
   The dataset is read into a pandas DataFrame for easy manipulation.

2. **Handling Missing Values**  
   Any rows with missing or null values in essential columns are removed.

3. **Text Cleaning**  
   - Removal of punctuation, special characters, and numbers.  
   - Conversion of all text to lowercase for uniformity.

4. **Tokenization**  
   Splitting each news article into individual words (tokens).

5. **Stopword Removal**  
   Removing common but non-informative words like *is*, *the*, *and*, etc.

6. **Stemming or Lemmatization**  
   Reducing words to their root form (e.g., *running* → *run*).

7. **Vectorization**  
   Converting cleaned text into numerical form using **TF-IDF Vectorizer** so that the ML model can process it.

## Features

1. Classifies news as real or fake  
2. Includes text preprocessing: tokenization, stopword removal, stemming/lemmatization  
3. Supports multiple machine learning models for evaluation  
4. Provides accuracy score after testing on sample data  

## Technologies Used

- Python 3.x  
- pandas and numpy for data manipulation  
- Machine learning model is built using Logistic Regression implemented with scikit-learn
- nltk for text preprocessing  
- Dataset from Kaggle (Fake News dataset)  

## Project Structure

fake-news-prediction/

- data/ # Dataset files from keggle using this link : https://www.kaggle.com/datasets/saurabhshahane/fake-news-classification?
- notebook # Main program file
- README.md # Project documentation


## Results

- Accuracy achieved for training data : 96.69%  
- Accuracy achieved for test data : 92.20%  
- Predictions are shown in the terminal after running the program  

## Future Scope

- Save trained model for reuse without retraining  
- Deploy the system as a web application  
- Integrate real-time news scraping  
- Experiment with deep learning models such as LSTM or BERT  
- Expand the dataset for better generalization  

## Author

DIVYANSHI CHAUDHARY
B.Tech, COMPUTER SCIENCE & ENGINEERING
INDIRA GANDHI DELHI TECHNICAL UNIVERSITY FOR WOMEN