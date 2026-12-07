# Diabetes Progression Prediction Using Artificial Neural Networks

## 1. Project Overview

The objective of this project is to develop an Artificial Neural Network (ANN) model to predict the progression of diabetes using patient medical measurements.

The model aims to help understand how different patient characteristics and medical factors relate to diabetes progression.

## 2. Dataset

The Diabetes dataset available in the Scikit-learn library is used.

- **Number of observations:** 442
- **Number of independent variables:** 10
- **Target variable:** Diabetes progression

### Independent Variables

- Age
- Sex
- Body Mass Index (BMI)
- Blood Pressure (BP)
- Serum cholesterol measurements (S1, S2, S3, S4)
- Serum triglycerides (S5)
- Blood sugar level (S6)

## 3. Project Workflow

The project follows these steps:

1. Loading and preprocessing
2. Exploratory Data Analysis (EDA)
3. Building the ANN model
4. Training the ANN model
5. Evaluating the model
6. Improving the model

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## 5. ANN Model Development

An Artificial Neural Network was developed with the following architecture:

**Original Model**
- Input layer: 10 features
- Hidden layer: 16 neurons with ReLU activation
- Output layer: 1 neuron with linear activation

**Improved Model**
- First hidden layer: 32 neurons with ReLU activation
- Second hidden layer: 16 neurons with ReLU activation
- Output layer: 1 neuron with linear activation

The Adam optimizer and Mean Squared Error loss function were used for training.

## 6. Model Evaluation

The models were evaluated using:

- Mean Squared Error (MSE)
- R² Score

The original and improved ANN models were compared to examine changes in prediction performance.

## 7. Conclusion

An Artificial Neural Network was developed
