# Mini Semantic Search Engine using FAISS

## Overview

This project implements a mini semantic search engine using Python, Sentence Transformers, and FAISS.

The system converts knowledge-base sentences into numerical vector embeddings and uses FAISS to retrieve the most semantically similar sentences for a user query.

## Objective

The objective of this assignment is to understand and implement:

- Text embeddings
- Sentence Transformers
- Vector normalization
- FAISS vector indexing
- Semantic similarity search
- Top-K retrieval
- Interactive semantic search
- Concepts related to ANN search

## Technologies Used

- Python
- NumPy
- Sentence Transformers
- FAISS
- Jupyter Notebook
- VS Code

## Embedding Model

The project uses:

`all-MiniLM-L6-v2`

This model generates embeddings with 384 dimensions.

For 10 knowledge-base sentences, the embedding matrix has the shape:

`(10, 384)`

## Project Structure

```text
mini-semantic-search/
│
├── semantic_search.ipynb
├── theory_answers.md
├── requirements.txt
├── README.md
└── .gitignore