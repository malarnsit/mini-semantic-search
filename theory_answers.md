# FAISS Semantic Search - Theory Answers

## Q1. What is the difference between IndexFlatL2 and IndexFlatIP in FAISS? When would you use each?

`IndexFlatL2` uses Euclidean distance, also called L2 distance, to compare vectors.

The formula is:

    L2 Distance = ||X - Y||²

A smaller distance means that the vectors are more similar.

Example:

```python
index = faiss.IndexFlatL2(384)