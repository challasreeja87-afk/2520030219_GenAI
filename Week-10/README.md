# Week-10: BERT vs GPT-2 vs FLAN-T5 – Transformer Comparison

## Objective
To compare three different Transformer architectures — BERT, GPT-2, and FLAN-T5 — by performing different Natural Language Processing (NLP) tasks and understanding their capabilities.

## Concepts Covered
- Transformer Architecture
- Encoder-only Models
- Decoder-only Models
- Encoder-Decoder Models
- Masked Language Modeling
- Text Generation
- Sentence Completion
- Text Summarization
- Sequence-to-Sequence Learning
- Temperature and Top-p Sampling

## Libraries Used
- Hugging Face Transformers
- SentencePiece
- PyTorch

## Models Used

| Model | Architecture | Main Function |
|---|---|---|
| BERT | Encoder-only | Masked word prediction |
| GPT-2 | Decoder-only | Autoregressive text generation |
| FLAN-T5 | Encoder-Decoder | Instruction-based text generation |

## Implementation

1. Installed the required Python libraries.
2. Loaded the pretrained BERT, GPT-2, and FLAN-T5 models.
3. Created a text generation function for FLAN-T5.
4. Performed three NLP tasks using the models.

### Task A: Fill in the Missing Word

- BERT predicts missing words using the `[MASK]` token.
- GPT-2 predicts and generates the next words based on the previous context.
- FLAN-T5 follows an instruction to complete the missing sentence.

### Task B: Continue the Sentence

- BERT provides contextual representations but is not designed for open-ended text generation.
- GPT-2 generates the continuation using autoregressive text generation.
- FLAN-T5 generates a continuation by following the given instruction.

### Task C: Summarization

- BERT is not directly designed for generative text summarization.
- GPT-2 attempts to generate a summary through text generation.
- FLAN-T5 performs summarization using an instruction-based prompt.

## Expected Output

- Successful loading of all three pretrained models.
- Top 5 predicted words and their scores from BERT.
- Generated text from GPT-2.
- Generated responses from FLAN-T5.
- Comparison of the models across all three NLP tasks.

## Key Observations

1. BERT is suitable for understanding context and predicting masked words.
2. GPT-2 is designed for generating text one token at a time.
3. FLAN-T5 uses an encoder-decoder architecture and supports instruction-based tasks.
4. Different Transformer architectures are designed for different NLP applications.
5. Model performance and output quality depend on the task and the input prompt.

## Conclusion

This experiment helped understand the differences between encoder-only, decoder-only, and encoder-decoder Transformer architectures. By performing word prediction, sentence continuation, and summarization, the capabilities and limitations of BERT, GPT-2, and FLAN-T5 were explored practically.
