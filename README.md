📌 Project Overview
This is an individual data science project focused on detecting Parkinson’s Disease (PD) using biomedical voice measurements. Parkinson’s often affects motor control, leading to subtle tremors in vocal cords. By analyzing frequency variations (jitter) and amplitude fluctuations (shimmer), this project implements a Machine Learning model to distinguish between healthy individuals and those with PD.

📊 Dataset Information
Source: UCI Machine Learning Repository (Parkinson’s Dataset)

Attributes: 24 features including:

MDVP:Fo(Hz): Average vocal fundamental frequency.

Jitter/Shimmer: Measures of variation in fundamental frequency and amplitude.

PPE (Pitch Period Entropy): A non-linear measure of fundamental frequency variation.

Status: Target variable (1 for Parkinson's, 0 for Healthy).

🛠️ Tech Stack
Language: Python

Libraries: * Pandas & NumPy (Data Manipulation)

Scikit-Learn (Machine Learning & Preprocessing)

Matplotlib & Seaborn (Data Visualization)

🚀 Project Workflow
Exploratory Data Analysis (EDA): Visualized feature correlations and distributions using heatmaps and boxplots.

Data Preprocessing: * Removed non-predictive columns (Patient IDs).

Scaled features using StandardScaler to normalize units across frequency and decimal-based measurements.

Modeling: Implemented a Random Forest Classifier to handle the high-dimensional clinical data.

Evaluation: Analyzed performance using a Confusion Matrix, focusing specifically on Recall to minimize false negatives in a medical context.

📈 Results & Key Insights
Model Accuracy: [Insert your accuracy here, e.g., 92%]%

Key Predictor: The analysis identified PPE and Spread1 as the most significant features for classification.

Clinical Significance: The model demonstrates that non-linear measures of voice entropy are more effective than simple frequency averages for early detection.

📂 Repository Structure
Parkinsons_Analysis.ipynb: Full Python code and visualizations.

parkinsons.data: The raw dataset used for training.
