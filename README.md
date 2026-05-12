TF-IDF Resume Matching Engine
==========================

A Python implementation of the TF-IDF algorithm for matching resumes with job descriptions.

Table of Contents
-----------------
Introduction
How it Works
Features
Installation
Usage
Example Use Cases

Introduction
------------

The TF-IDF Resume Matching Engine is a tool designed to match resumes with job descriptions based on the relevance of the skills and keywords. The project uses the TF-IDF algorithm to calculate the similarity between the resume and the job description.

How it Works
----------------
Data Preprocessing: The resume and job description data are preprocessed to remove stop words, punctuation, and special characters.
Tokenization: The preprocessed text is tokenized into individual words or phrases.
Alias Mapping: The project uses an alias mapping to map similar skills to a common term.
TF-IDF Calculation: The TF-IDF algorithm is applied to calculate the weight of each token in the resume and job description.
Similarity Calculation: The similarity between the resume and job description is calculated using the cosine similarity metric.

Features
------------
TF-IDF Algorithm: Implementation of the TF-IDF algorithm for calculating the weight of each token.
Cosine Similarity: Calculation of the similarity between the resume and job description using the cosine similarity metric.
Alias Mapping: Mapping of similar skills to a common term.
Data Preprocessing: Removal of stop words, punctuation, and special characters from the text.
Tokenization: Tokenization of the preprocessed text into individual words or phrases.

Installation
---------------

To install the project, run the following command:
`bash
pip install -r requirements.txt
