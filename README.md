# SRH vs KKR IPL Winning Team Prediction using Machine Learning

## Overview
This project predicts the winning team between Sunrisers Hyderabad (SRH) and Kolkata Knight Riders (KKR) using a Machine Learning model. A synthetic dataset is generated and used to train a classification model to predict match outcomes based on match conditions.

## Features
- Synthetic dataset generation for SRH vs KKR matches
- Data preprocessing using Label Encoding
- Model training using Random Forest Classifier
- Model evaluation using accuracy score
- Custom function to predict match winner

## Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn

## Dataset
The dataset is synthetically generated with the following features:
- Team1
- Team2
- Venue (Hyderabad, Kolkata, Neutral)
- Team1 Runs
- Team2 Runs
- Winner (Target Variable)

## Project Workflow
1. Import libraries
2. Generate synthetic dataset
3. Data preprocessing (encoding categorical variables)
4. Split dataset into training and testing sets
5. Train Random Forest model
6. Evaluate model performance
7. Predict match winner using custom input

## Model
Random Forest Classifier is used for prediction due to its robustness and ability to handle structured data effectively.

## Evaluation
The model performance is evaluated using accuracy score on the test dataset.

## Example Prediction
predict_winner(0, 1, 2, 180, 170)

## Future Improvements
- Use real IPL dataset instead of synthetic data
- Add more features such as player stats and match conditions
- Hyperparameter tuning for better accuracy
- Deploy model using Streamlit or Flask

## Author
Pirangi Charan Teja Goud

## License
This project is open-source and available for educational purposes.
