# MLAlpha.
CodeAlpha – Machine Learning Internship Projects

This repository contains two Machine Learning projects completed as part of the CodeAlpha Internship Program.

The projects demonstrate practical applications of Machine Learning using Python, including financial risk prediction and handwritten digit recognition.

---

TASK 1: Credit Scoring Model

1. Project Overview

The Credit Scoring Model is a Machine Learning project designed to predict an individual's creditworthiness based on financial information.

It uses classification techniques to analyze financial factors and predict whether an individual is creditworthy.

2. Objective

To develop a classification model that predicts creditworthiness using financial attributes such as:

- Income
- Debt
- Loan Amount
- Payment History

3. Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Logistic Regression

4. Methodology

The project follows these steps:

1. Import the required Python libraries.
2. Prepare and load the financial dataset.
3. Perform data preprocessing.
4. Perform feature engineering.
5. Split the dataset into training and testing sets.
6. Build a Logistic Regression classification model.
7. Train the model using financial data.
8. Evaluate the model performance.
9. Generate predictions for sample applicants.

5. Model Evaluation

The model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

6. Visualizations

The project includes visual representations to understand model performance:

- Confusion Matrix
- ROC Curve
- Feature Importance / Model Coefficients
- Financial Data Visualizations

7. Prediction

The trained model accepts sample applicant financial details and predicts the creditworthiness category along with estimated class probabilities.

Note: The project uses demonstration data. Its predictions are not suitable for actual financial or lending decisions.

---

TASK 2: Handwritten Character Recognition

1. Project Overview

Handwritten Character Recognition is a Deep Learning project that identifies handwritten digits using a Convolutional Neural Network (CNN).

The model is trained using the MNIST dataset, which contains handwritten digit images from 0 to 9.

2. Objective

To develop a CNN-based system that recognizes handwritten digits and predicts the corresponding numerical value from an input image.

3. Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Pillow (PIL)

4. Dataset

The project uses the MNIST handwritten digit dataset.

Dataset details:

- Training Images: 60,000
- Testing Images: 10,000
- Image Dimensions: 28 × 28 pixels
- Number of Classes: 10 (Digits 0–9)

5. Model Architecture

The CNN model consists of:

1. Convolutional Layer – Extracts image features.
2. Max Pooling Layer – Reduces image dimensions.
3. Flatten Layer – Converts extracted features into a one-dimensional vector.
4. Dense Layer – Learns patterns for classification.
5. Output Layer – Predicts one of the ten digit classes using Softmax activation.

6. Project Workflow

1. Import the required libraries.
2. Load the MNIST dataset.
3. Display sample handwritten digit images.
4. Normalize and preprocess the images.
5. Build the CNN architecture.
6. Compile the model.
7. Train the model.
8. Evaluate the model.
9. Generate predictions.

7. Model Evaluation

The model is evaluated using:

- Accuracy
- Loss
- Precision
- Recall
- F1-Score
- Confusion Matrix

8. Visualizations and Additional Features

The project includes:

- Training Accuracy Graph
- Validation Accuracy Graph
- Training Loss Graph
- Validation Loss Graph
- Confusion Matrix
- Classification Report
- Multiple Digit Predictions
- Prediction Probability Graph

9. Custom Handwritten Digit Testing

An additional feature allows users to upload a handwritten digit image and test the trained CNN model.

The uploaded image is processed and passed to the model to predict the corresponding digit.

Note: The model is trained on MNIST digits and is not designed to recognize complete English alphabets or sentences.

---

Installation and Execution

Both projects were developed using Google Colab.

How to Run

1. Open Google Colab.
2. Upload or open the respective ".ipynb" notebook.
3. Run the code cells sequentially.
4. Wait for model training to complete.
5. View the evaluation results and visualizations.
6. Test the prediction features.

---

Repository Structure

CodeAlpha_Machine_Learning/
│
├── Credit_Scoring_Model.ipynb
│
├── Handwritten_Character_Recognition.ipynb
│
├── credit_scoring_model.pkl
│
├── handwritten_digit_model.keras
│
└── README.md

The trained model files are optional and should be included only if successfully saved and downloaded.

---

Internship Information

Organization: CodeAlpha

Domain: Machine Learning

Internship Projects:

- Task 1 – Credit Scoring Model
- Task 2 – Handwritten Character Recognition

Development Platform: Google Colab

Programming Language: Python

---

Conclusion

These projects provided practical experience in Machine Learning and Deep Learning.

Through the Credit Scoring Model, I explored classification techniques and financial data analysis.

Through Handwritten Character Recognition, I gained experience in image preprocessing, CNN architecture, model training and prediction.

Both projects helped strengthen my understanding of Python, Machine Learning concepts and practical model development.

---

Developed as part of the CodeAlpha Machine Learning Internship.
