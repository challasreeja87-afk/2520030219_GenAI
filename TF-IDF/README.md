# TF-IDF – Text Vectorization

## Objective
To implement TF-IDF (Term Frequency–Inverse Document Frequency) vectorization and understand how text documents are converted into numerical representations based on the importance of words.

## Concepts Covered
- Natural Language Processing (NLP)
- Text Preprocessing
- Text Vectorization
- Term Frequency (TF)
- Inverse Document Frequency (IDF)
- TF-IDF Matrix
- Vocabulary Extraction
- Document Representation

## Libraries Used
- NumPy
- Scikit-learn
- Sentence-Transformers
- Rank-BM25
- FAISS CPU

## Implementation

1. Installed the required Python libraries.
2. Created five sample documents related to artificial intelligence, machine learning, and neural networks.
3. Initialized the `TfidfVectorizer` from Scikit-learn.
4. Used `fit_transform()` to learn the vocabulary and convert documents into TF-IDF vectors.
5. Extracted and displayed the vocabulary using `get_feature_names_out()`.
6. Displayed the complete TF-IDF matrix using `toarray()`.
7. Printed the numerical vector representation of each document.

## TF-IDF Formula

TF-IDF calculates the importance of a word in a document relative to a collection of documents.

\[
TF\text{-}IDF(t,d)=TF(t,d)\times IDF(t)
\]

Where:

- **TF (Term Frequency):** Measures how frequently a word appears in a document.
- **IDF (Inverse Document Frequency):** Measures how important or rare a word is across the document collection.

## Expected Output

- Extracted vocabulary of unique words.
- TF-IDF matrix containing numerical values.
- Individual TF-IDF vectors for all five documents.

## Conclusion

This experiment helped understand how TF-IDF converts text into numerical vectors by assigning importance to words based on their frequency within documents and across the document collection. It is widely used in information retrieval, search engines, and text analysis applications.
