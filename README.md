# Data-201-Final-Project


# Predicting Climb Difficulty

**Data Source:** [OpenBeta Climbs Dataset](https://github.com/openbeta/climbing-data)

### Project Description
Using rock climbing route data from OpenBeta, the goal of this project is to train a neural network to predict a climb's difficulty—as whether a route is beginner, intermediate, or advanced—based on route features like length, bolts, and climb type. I prepared the dataset by mapping climbing grades into a simplified three-class target, scaling the numeric predictors, and splitting the data into stratified training and testing sets. I then evaluated the performance of a multi-layer perceptron neural network against a simpler baseline logistic regression model.

### Main Findings
My neural network did not beat the baseline model, as both models achieved nearly identical overall testing accuracies of approximately 51.9%. Because of this lack of improvement, I selected the baseline logistic regression model as the best choice because it (computationally cheaper, trains faster, and is generally less likely to overfit), utilizing only 15 trainable parameters compared to the 163 parameters required by the neural network.

### Final Results Table

| Hidden Units | Train Accuracy | Test Accuracy | Model Type / Status |
| :--- | :--- | :--- | :--- |
| **N/A (Baseline)** | **53.08%** | **51.89%** | **Selected Model (Logistic Regression)** |
| 1 | 47.08% | 47.23% | MLP (Underfitting) |
| 5 | 53.15% | 51.68% | MLP |
| 20 | 53.12% | 51.86% | MLP (Initial Target Architecture) |
| 50 | 53.08% | 51.89% | MLP |
