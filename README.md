Email Spam Classifier using Logistic Regression
This repository features a machine learning project designed to identify and filter spam emails. Using a dataset of mail records, the project converts raw text into numerical features to train a predictive model capable of binary classification.

🚀 Project Workflow
1. Data Collection & Preparation
Dataset: Loaded from mail_data.csv.

Handling Nulls: Replaced null values with empty strings to ensure consistency during vectorization.

Label Encoding:

Spam messages are encoded as 0.

Ham (legitimate) messages are encoded as 1.

2. Feature Extraction (TF-IDF)
The project utilizes the TfidfVectorizer to transform text data into feature vectors. This method evaluates how important a word is to a document in a collection, which is essential for identifying patterns in spam language.

Parameters: Includes stop-word removal and conversion of all text to lowercase for uniformity.

3. Model Training
Algorithm: Logistic Regression is used for its efficiency and effectiveness in binary classification tasks.

Data Splitting: The dataset is divided into an 80/20 split for training and testing to validate the model's performance on unseen data.

📊 Performance Metrics
The model is evaluated using Accuracy Score, measuring how many emails were correctly classified in both the training and testing phases.

🛠️ Requirements & Dependencies
To run this project, you will need Python 3 and the following libraries:

numpy: For numerical operations and array management.

pandas: For data manipulation and analysis.

scikit-learn: For the TfidfVectorizer, Logistic Regression model, and evaluation metrics.

Install the necessary packages:

Bash
pip install numpy pandas scikit-learn
📖 How to Use
Clone the repo:

Bash
git clone https://github.com/your-username/email-spam-classifier.git
Setup Data: Ensure the mail_data.csv file is present in the project directory.

Run the Notebook: Open Email Spam Classifire Project.ipynb and execute the cells to train the model and test it against sample inputs.

Author
Sahil First-year student at Elphinstone College, Mumbai IBM Certified in Python for Data Science, AI & Development

Note: This project is part of a series focused on Natural Language Processing (NLP) and Applied Machine Learning.
