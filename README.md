AI Tech Stack Recommendation System

Project Overview

The AI Tech Stack Recommendation System is a Python-based project that recommends suitable career paths based on users' technical skills and career goals using AI-based similarity techniques.

Technologies Used

- Python
- Pandas
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity

Features

- Accepts at least three different technical skills.
- Collects the user's career goals.
- Analyzes skills using TF-IDF Vectorization.
- Uses Cosine Similarity to identify matching career paths.
- Displays recommended career roles with matching percentages.

How It Works

1. The user enters their technical skills.
2. The user enters their career goal.
3. The system processes the input using TF-IDF.
4. Cosine Similarity calculates the matching scores.
5. The system displays the most relevant career recommendations.

How to Run

1. Clone or download the repository.
2. Install the required libraries:

pip install pandas scikit-learn

3. Run the Python file:

python main.py

4. Enter at least three technical skills and your career goal.

Project Structure

AI_Project_3_Tech_Stack_Recommender/
│
├── main.py
├── raw_skills.csv
└── README.md

Expected Output

The system displays suitable career recommendations along with their similarity percentages based on the entered skills and career goals.

Author

Keerthi Reddy

Project

Decode Labs – Artificial Intelligence Project 3
