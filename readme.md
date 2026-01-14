# Cancer Prediction Model using Machine Learning

This project focuses on building a machine learning model to predict cancer outcomes based on patient and diagnostic features. The dataset contains 32 features from which 31 are numerical and 1 categorical attributes collected from medical records. The goal is to preprocess the data, select relevant features, train predictive models, and evaluate their performance.


## Dataset

- Source: Kaggle (link: https://www.kaggle.com/datasets/erdemtaha/cancer-data)
- Number of samples: 569
- Number of features: 32
- Target variable: diagnosis

The dataset includes clinical and diagnostic features used to determine whether a tumor is malignant or benign.


## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib / Seaborn
- pickle


## Data Preprocessing

The following preprocessing steps were performed:

- Scaled numerical features using StandardScaler
- Split data into training and validation sets


## Feature Engineering

- Selected relevant features based on correlation analysis
- Removed redundant or low-variance features to improve model performance


## Model Training

- logistic regression


## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix


## Model Deployment

The trained model was serialized using Pickle and can be loaded for inference in a production environment. This allows the model to be integrated into a web application or API for real-time predictions.


## Experimentation

built 3 different models each having different columns removed and based on the accuracy and evalutaion concluded that model v1lor and v2lor are overfitting, model v3lor is also doing so but slighlty less then the other two. this is due to the less amount of data