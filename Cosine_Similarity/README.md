# Cosine Similarity Using TF-IDF

## Objective
To implement a document similarity search system using TF-IDF vectorization and Cosine Similarity to identify the most relevant document for a given user query.

## Concepts Covered
- Natural Language Processing (NLP)
- Text Vectorization
- TF-IDF (Term Frequency–Inverse Document Frequency)
- Cosine Similarity
- Document Similarity
- Information Retrieval
- Search and Ranking

## Libraries Used
- Scikit-learn
- TfidfVectorizer
- cosine_similarity

## Implementation

1. Created a collection of five sample documents related to programming and artificial intelligence.
2. Accepted a search query from the user.
3. Used `TfidfVectorizer` to convert the documents into numerical vectors.
4. Converted the user query into a TF-IDF vector using the same vectorizer.
5. Calculated cosine similarity between the query vector and all document vectors.
6. Displayed the similarity scores for each document.
7. Identified and displayed the document with the highest similarity score.

## Formula

Cosine Similarity measures the similarity between two vectors using the cosine of the angle between them.

\[
\text{Cosine Similarity}(A,B)=
\frac{A\cdot B}{\|A\|\|B\|}
\]

The similarity score ranges from 0 to 1 for non-negative TF-IDF vectors.

- **1:** Highly similar vectors.
- **0:** No shared directional similarity.

## Expected Output

- User enters a search query.
- TF-IDF vectors are generated for documents and the query.
- Similarity scores are displayed for all five documents.
- The most relevant document is identified based on the highest similarity score.

## Conclusion

This experiment helped understand how text documents can be converted into numerical representations using TF-IDF and compared using Cosine Similarity. It demonstrated how search engines and information retrieval systems can identify relevant documents based on user queries.
