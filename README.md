# DATA 201 Final Project: Predicting Climb Difficulty with Neural Networks

## Data Source
This project utilizes rock climbing route data from the [OpenBeta Climbs Dataset](https://github.com/openbeta/climbing-data).

## Project Description
In this project, I designed a machine learning workflow using Python and scikit-learn to classify the difficulty level of rock climbing routes into three classes: Beginner, Intermediate, and Advanced. I engineered and cleaned four features (`is_sport`, `is_boulder`, `length_meters`, and `bolts_count`) and split the data into stratified $80\%$ training and $20\%$ test splits. I then trained a baseline multi-class Logistic Regression model and compared it to a Multi-Layer Perceptron (MLP) neural network using various hidden layer sizes ($1$, $5$, $20$, and $50$ hidden units) to evaluate performance differences and computational complexity.

## Key Findings
- Both the baseline Logistic Regression model and my tuned MLP neural network (using 5, 20, or 50 hidden units) achieved an identical test accuracy of **51.9%**.
- I chose the baseline Logistic Regression model because it delivers the exact same predictive performance as the MLP while requiring only 15 trainable parameters instead of the neural network's 163 parameters. (less cpu, less likely to overfit, trains faster)

## Final Results Table

| Model Configuration | Train Accuracy | Test Accuracy | Trainable Parameters |
| :--- | :---: | :---: | :---: |
| **Baseline Logistic Regression** | **53.1%** | **51.9%** | **15** |
| Neural Network (1 Hidden Unit) | 47.1% | 47.2% | 11 |
| Neural Network (5 Hidden Units) | 53.1% | 51.7% | 43 |
| **Neural Network (20 Hidden Units)** | **53.1%** | **51.9%** | **163** |
| Neural Network (50 Hidden Units) | 53.1% | 51.9% | 403 |
