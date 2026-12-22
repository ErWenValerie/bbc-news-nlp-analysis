# Exploring BBC News Articles with Natural Language Processing

*A Python practice project exploring BBC News articles through text preprocessing, Named Entity Recognition, topic modeling and text classification.*

## Project Overview

This project applies Natural Language Processing (NLP) techniques to a collection of 2,225 BBC News articles across five categories: business, entertainment, politics, sport and tech.

The analysis explores different ways of working with textual data, from extracting named entities and identifying recurring topics to predicting predefined news categories.

The notebook was developed as a hands-on practice exercise during an NLP with Python workshop.

## Methods

The analysis covers four main NLP tasks:

- **Text Preprocessing:** Cleaning and standardising article text through lowercasing, punctuation and number removal, whitespace normalisation and stopword removal.
- **Named Entity Recognition (NER):** Using spaCy to identify and examine entities such as people, organisations, geographical locations and dates.
- **Topic Modeling:** Applying Latent Dirichlet Allocation (LDA), an unsupervised learning method, to identify recurring themes and compare their distributions across the original news categories.
- **Text Classification:** Applying TF-IDF vectorisation and Logistic Regression, a supervised learning approach, to predict the five predefined news categories.

## Key Results

- Analysed 2,225 articles across five news categories.
- Identified 18 types of named entities across the corpus, with PERSON and ORG among the most frequently detected.
- Identified five latent topics using LDA, revealing both thematic associations and overlaps between the original news categories.
- Achieved **98.88% classification accuracy** on a held-out test set of 445 articles using TF-IDF and Logistic Regression.

The classification result reflects performance on a test subset of the BBC corpus and does not establish generalisation to other news sources or time periods.

## Repository Contents

- `bbc_news_nlp_analysis.ipynb` — the complete analysis, including Python code, outputs, visualisations and explanations.

## How to Run

1. Obtain the BBC News dataset archive, `bbc-fulltext.zip`.
2. Place the ZIP archive in the same working directory as the notebook.
3. Open the notebook in JupyterLab or Jupyter Notebook.
4. Run the notebook cells in order.

The notebook uses Python libraries including pandas, NumPy, Matplotlib, Seaborn, spaCy, Gensim and scikit-learn. It also uses a spaCy English language model for text processing and Named Entity Recognition.

**Note:** The BBC News dataset archive is not included in this repository.

## Notebook

[View the complete analysis](bbc_news_nlp_analysis.ipynb)
