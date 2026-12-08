# Week-9: BERT vs GPT-2 – Real Attention Visualization

## Objective
To understand and visualize the attention mechanism in Transformer models by comparing BERT and GPT-2 using actual post-softmax attention weights.

## Concepts Covered
- Transformer Architecture
- Self-Attention Mechanism
- BERT (Bidirectional Encoder Representations from Transformers)
- GPT-2 (Generative Pre-trained Transformer 2)
- Tokenization
- Attention Weights
- Attention Heatmaps
- Bidirectional vs Causal Attention

## Libraries Used
- PyTorch
- Hugging Face Transformers
- Matplotlib
- Seaborn

## Implementation

1. Installed the required Python libraries.
2. Loaded the pretrained `bert-base-uncased` and `gpt2` models using Hugging Face Transformers.
3. Tokenized the input sentence using the respective tokenizers.
4. Extracted attention weights by enabling `output_attentions=True`.
5. Selected the last transformer layer and the first attention head.
6. Visualized the attention weights using Seaborn heatmaps.
7. Compared the attention patterns of BERT and GPT-2.

## Models Used

| Model | Attention Type |
|---|---|
| BERT | Bidirectional Attention |
| GPT-2 | Causal (Unidirectional) Attention |

## Visualization

The experiment generates attention heatmaps for both BERT and GPT-2.

- **BERT:** Can attend to tokens from both the left and right context.
- **GPT-2:** Can attend only to previous tokens and the current token.

Each row of the attention matrix represents the attention distribution of a query token over the available key tokens. The attention weights sum to approximately 1.

## Expected Output

- Tokenized sentence for BERT and GPT-2.
- Attention tensor shapes.
- BERT attention heatmap.
- GPT-2 attention heatmap.
- Classroom observations comparing both models.

## Conclusion

This experiment helped demonstrate how attention works in Transformer models. By visualizing actual attention weights, the differences between BERT's bidirectional attention and GPT-2's causal attention can be understood more clearly.
