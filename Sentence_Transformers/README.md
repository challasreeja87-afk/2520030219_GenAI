# Sentence Transformers – Generating Sentence Embeddings

## Objective
To generate numerical vector representations (embeddings) of sentences using a pretrained Sentence Transformer model and understand how text can be represented in a semantic vector space.

## Concepts Covered
- Natural Language Processing (NLP)
- Sentence Transformers
- Text Embeddings
- Semantic Representation
- Pretrained Models
- Vector Dimensions
- Semantic Similarity

## Model Used
- `all-MiniLM-L6-v2`

## Library Used
- Sentence-Transformers

## Implementation

1. Loaded the pretrained `all-MiniLM-L6-v2` Sentence Transformer model.
2. Created a collection of five sample sentences related to artificial intelligence, machine learning, programming, and computer science.
3. Used the `model.encode()` function to generate embeddings for all sentences.
4. Displayed the total number of sentences and embedding dimensions.
5. Printed the complete embedding vector for each sentence.
6. Displayed the first five numerical values of each embedding for easy observation.

## Model Details

The `all-MiniLM-L6-v2` model converts sentences into dense numerical vectors.

- Embedding dimension: 384
- Model architecture: MiniLM
- Output: Dense sentence embeddings

## Expected Output

- Number of sentences processed.
- Embedding dimensions.
- Numerical embedding vectors for all five sentences.
- First five embedding values of each sentence.

## Conclusion

This experiment helped understand how Sentence Transformers convert natural language sentences into dense numerical embeddings. These embeddings capture semantic information and can be used in applications such as semantic search, document retrieval, clustering, and similarity comparison.
