# volunteer-skills-pipeline
Python-based data pipeline that cleans and standardises unstructured volunteer skill data to enable categorisation, analysis, and reporting for volunteer organisations.
## Overview
This project builds a simple data cleaning and analysis pipeline to transform messy volunteer skill data into structured categories. The goal is to make volunteer skills easier to understand, match, and analyse for organisational decision-making.
## Dataset
- Synthetic dataset of 300 volunteer entries
- Columns:
  - name
  - skills
  - how_can_you_contribute
- The data simulates real-world messy input, including:
  - inconsistent capitalisation
  - varied punctuation and separators
  - different naming conventions for similar skills
 ## Scope
 This project focuses only on the `skills` column, as it provides the most relevant signal for categorisation and matching.

## Tools Used
- Python
- Google Colab

---

## Process

### 1. Exploratory Data Analysis (EDA)
- Loaded dataset in Google Colab
- Inspected structure and patterns in raw skills data
- Identified inconsistencies such as mixed separators and formatting issues

### 2. Data Cleaning
- Standardised text using `.lower()`
- Removed and replaced inconsistent punctuation and separators
- Split multi-skill entries into structured values

### 3. Skill Categorisation
Mapped cleaned skills into predefined categories:
- administration
- marketing
- graphic design
- social media
- stakeholder relations
- web / IT
- workshop facilitation

Keyword-based matching logic was used to group variations of similar skills.

### 4. Analysis
- Used `set()` to identify unique skills
- Counted frequency of each skill across volunteers
- Linked skills back to volunteer names for matching insights

### 5. Export
- Saved cleaned and structured dataset as a CSV file for further use

### 6. Visualisation
- Imported cleaned dataset into Looker Studio for reporting and visual analysis

---

## Key Results
- Transformed unstructured volunteer skill data into structured categories
- Enabled identification of skill distribution across volunteers
- Created a dataset suitable for matching and reporting

---

## What I Learned
- Real-world text data requires significant cleaning before analysis
- String manipulation is essential for data preprocessing
- Small inconsistencies in data entry can significantly impact analysis
- Structuring assumptions (like categories) is part of the data design process

---

## Future Improvements
- Use NLP techniques for more advanced skill classification
- Improve handling of ambiguous or misspelled skills
- Automate the cleaning pipeline into a reusable script
- Build a recommendation system for volunteer-role matching

---

## How to Use
This project is a reusable template for cleaning and analysing volunteer skill data. It is designed to be adapted to the specific skill categories and needs of an organisation.


To apply it:

1. Replace the dataset with your organisation’s volunteer input data
2. Update the skill categories and keyword matching logic as required
3. Run the notebook step by step to generate cleaned and structured outputs
