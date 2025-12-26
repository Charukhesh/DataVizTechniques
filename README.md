# Uncovering the Story Behind Movie Success: A Data Storytelling Project

## Overview

This repository contains the solution for **DA5401 Assignment 1: Visualization - Uncovering the Story Behind Movie Success**. This project moves beyond basic plotting to become a "data detective" investigation. Using the TMDB 5000 Movie Dataset from Kaggle, I formulate and test a hypothesis about what drives a movie's financial and critical success, presenting the entire analysis as a single, narrative-driven Jupyter Notebook.

The core objective is not just to create charts, but to **tell a compelling story** with data, guiding the reader through the process of data cleaning, feature engineering, exploratory analysis, and hypothesis testing, all supported by a series of sophisticated visualizations.

## Hypothesis

The entire investigation is anchored by a two-part hypothesis:

> **"Hypothesis: "A movie's financial success (high revenue) is more strongly correlated with its production budget than with its critical acclaim (viewer ratings). Furthermore, In the High Budget range, movies belonging to the 'Action', 'Adventure', or 'Science Fiction' genres are more likely to achieve blockbuster status (revenue > 3x budget) compared to other genres"**

## Repository Structure

The project is organized as follows:

```
.
├── 📁 tmdb_5000_movies_dataset/
│ ├── tmdb_5000_credits.csv
│ └── tmdb_5000_movies.csv
├── 📓 DataStory.ipynb
└── 📄 README.md
```

-   `DataStory.ipynb`: This is the main deliverable. A Jupyter Notebook containing all the Python code, markdown explanations, and visualizations that constitute the data story.
-   `tmdb_5000_movies_dataset`: A directory containing the raw TMDB 5000 movie dataset used for the analysis.
-   `README.md`: This file, providing a high-level overview of the project.

## Tools & Libraries

This analysis was conducted in a Python environment, leveraging the following core data science libraries:

*   **Data Manipulation & Analysis:** Pandas, NumPy
*   **Data Visualization:** Matplotlib, Seaborn
*   **Data Parsing:** `ast` (for safely parsing JSON-like strings)
*   **Development Environment:** Jupyter Notebook (via Kaggle or a local setup)

##  How to Run

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Charukhesh/DataVizTechniques.git
    cd DataVizTechniques
    ```
2.  **Ensure you have the required libraries installed:**
    ```bash
    pip install pandas numpy matplotlib seaborn jupyterlab
    ```
3.  **Launch Jupyter Lab/Notebook and open `DataStory.ipynb`:**
    
The notebook is self-contained and will run from top to bottom, recreating the entire analysis.