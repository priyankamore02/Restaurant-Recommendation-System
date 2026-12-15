# Restaurant Recommendation System – Entree Chicago

## Project Overview

A session-based, content-based restaurant recommendation system developed using Python and the Entree Chicago dataset. The system analyzes 676 restaurants and 257 features to generate personalized Top-K restaurant recommendations based on user browsing patterns.

## Project Objectives

- Analyze restaurant attributes and user browsing behavior.
- Generate personalized restaurant recommendations.
- Implement and compare five recommendation algorithms.
- Evaluate recommendation accuracy, catalog coverage, and computational performance.

## Technologies Used

- Python
- NumPy
- pandas
- Matplotlib
- Jupyter Notebook
- Google Colab

## Recommendation Algorithms

1. Popularity Baseline
2. Jaccard Similarity
3. Weighted Jaccard Similarity
4. Cosine Similarity
5. Weighted Cosine Similarity

## Methodology

- Data loading and preprocessing
- Restaurant feature extraction
- Session-based user profile construction
- Similarity-based restaurant ranking
- Top-K recommendation generation
- Performance evaluation and visualization

The system evaluates recommendation lists at K=5 and K=10 using one and two held-out restaurants from each session.

## Evaluation Metrics

- Precision@K
- Recall@K
- F1-score@K
- Hit Rate
- Catalog Coverage
- Runtime

## Key Results

- Analyzed 676 restaurants and 257 restaurant features.
- Evaluated five recommendation algorithms across 47,391 valid sessions using a single-item holdout and 28,892 valid sessions using a two-item holdout.
- Achieved 100% catalog coverage using Weighted Cosine Similarity for Top-10 recommendations.
- Improved catalog coverage from 2.51% with the popularity baseline to 100% with Weighted Cosine Similarity.
- Achieved a Recall@10 of 31.69% and a Hit Rate@10 of up to 46.20%.
- Weighted Cosine Similarity achieved the highest F1 score across all four experimental configurations.

  ### Performance Comparison

| Algorithm | Catalog Coverage (Top-10) |
|---|---:|
| Weighted Cosine Similarity | 100% |
| Weighted Jaccard Similarity | 99.85% |
| Cosine Similarity | 99.70% |
| Jaccard Similarity | 99.85% |
| Popularity Baseline | 2.51% |

The comparison is based on 47,391 valid sessions with a single-item holdout. Catalog coverage represents the percentage of restaurants recommended across all evaluated sessions, not prediction accuracy.

## Dataset

This project uses the Entree Chicago Recommendation Data from the UCI Machine Learning Repository.

- Creator: Robin Burke
- Dataset: Entree Chicago Recommendation Data (1999)
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Source: https://archive.ics.uci.edu/dataset/123/entree+chicago+recommendation+data

The original dataset is not included in this repository due to privacy considerations associated with session logs. It can be downloaded directly from the official source.


## How to Run the Project

1. Download or clone this repository.
2. Download the dataset from the official UCI website.
3. Extract the dataset files.
4. Place chicago.txt, features.txt, and all 12 session files in the same folder as the Jupyter Notebook.
5. Install the required Python libraries: NumPy, pandas, and Matplotlib.
6. Open the notebook using Jupyter Notebook or Google Colab.
7. Run all cells sequentially to generate recommendations, evaluation results, and visualizations.

Alternatively, specify the dataset folder path using the `DATA_DIR_MANUAL` variable in the notebook.

## Project Files

- [Jupyter Notebook](03.Entree_Chicago_Session_Recommender_Final_Project_Priyanka.ipynb)
- [Final Project Report](04.CSE621_Final_Project_Report_Priyanka.pdf)

## Limitations

The dataset contains implicit user browsing behavior rather than explicit ratings or satisfaction scores. Therefore, held-out restaurants are treated as potential indicators of user preferences.

## Academic Information

- University: University of Louisville
- Program: Master of Science in Computer Science
- Course: CSE 621 – Web Mining
- Semester: Spring 2026

## Author

Priyanka More
