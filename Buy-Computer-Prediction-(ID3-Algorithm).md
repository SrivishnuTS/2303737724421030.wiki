💻 Buy Computer Prediction (ID3 Algorithm)
📌 Overview

This project is a web-based machine learning application built using Python Flask and the ID3 Decision Tree algorithm.
It predicts whether a customer will buy a computer or not based on the following attributes:

Age

Income

Student

Credit Rating

The model is trained using a small categorical dataset (buy_computer.csv) and generates a decision tree using entropy and information gain.
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/91811f7f-9f15-4b3f-adc4-e29324f0216b" />

🚀 Features

Simple Flask web interface

Implements ID3 algorithm from scratch

Uses entropy and information gain for attribute selection

Builds a decision tree from training data

Predicts Yes / No for buying a computer

Instant prediction from user input

🧠 Algorithm Used (ID3)

Calculates entropy of the dataset

Computes information gain for each attribute

Selects the attribute with highest information gain

Recursively builds the decision tree

Uses the tree to classify new user inputs

📂 Project Structure
Buy-Computer-Prediction/
├── app.py
├── finds.py
├── buy_computer.csv
└── templates/
    └── index.html

🗃️ Dataset

Attributes:

Age

Income

Student

CreditRating

Buys (Target: yes/no)