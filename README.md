# Job Market Skill-Gap Miner

A comprehensive data mining pipeline for analyzing job market demands, extracting required skills from job postings, discovering skill co-occurrences, and performing skill-gap analysis. 

## Project Overview

In today's competitive job market, understanding **which skills are in demand** and **which combinations of skills appear together** is critical for both job seekers and workforce planners.

This project applies end-to-end data mining techniques to a real-world dataset of job descriptions to answer questions like:
- What skills do employers ask for most frequently?
- Which skills tend to co-occur in the same job posting?
- Can we cluster jobs into meaningful skill-based archetypes?
- What skills should a candidate develop next to close their personal skill gap?

## Features & Objectives

| # | Objective | Technique Used |
|---|-----------|----------------|
| 1 | **Skill Frequency Analysis** | Dictionary-based Extraction + Word Cloud |
| 2 | **Skill Co-occurrence** | Association Rule Mining (Apriori / FP-Growth) |
| 3 | **Job Skill Clustering** | K-Means Clustering + PCA / t-SNE |
| 4 | **Seniority Profiling** | Seniority Inference + Comparative Analysis |
| 5 | **Personal Skill-Gap Analysis** | Candidate Evaluation Module |

## Dataset Details

- **Source**: [Kaggle — Scraped Job Descriptions](https://www.kaggle.com/datasets/marcocavaco/scraped-job-descriptions)
- **Size**: ~4,413 job descriptions
- **Core Columns**: `ISCO`, `major_job`, `job`, `position`, `location`, `description` (primary mining target)

*(Note: There is no salary column in this dataset. Seniority-based analysis is inferred from the `position` field.)*

## Tech Stack & Dependencies

- **Data Manipulation**: `pandas`, `numpy`
- **Natural Language Processing**: `nltk`, `re`
- **Association Rule Mining**: `mlxtend`
- **Machine Learning**: `scikit-learn`
- **Visualization**: `matplotlib`, `seaborn`, `wordcloud`, `networkx`

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/Job-Market-Skill-Gap-Miner.git
   cd Job-Market-Skill-Gap-Miner
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install the requirements:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download NLTK Data:**
   The script automatically downloads necessary NLTK corpora upon running, but you can also install them manually:
   ```python
   import nltk
   for resource in ['punkt', 'stopwords', 'wordnet', 'omw-1.4', 'punkt_tab']:
       nltk.download(resource)
   ```

## Usage

1. Obtain the `JD_data.csv` dataset from the Kaggle link provided above.
2. Place the dataset in the project directory.
3. Run the script:
   ```bash
   python skill_gap_miner.py
   ```
4. The script will prompt you to upload/select the dataset and will output analysis figures and actionable insights throughout the data mining pipeline.

## Author

- **NAYANEKA YALAVARTHY** - Data Mining Course Project
