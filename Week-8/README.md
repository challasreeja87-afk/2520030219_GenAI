# Week-8: Scaled Dot-Product Attention and Multi-Head Attention

## Objective
To implement Scaled Dot-Product Attention and Multi-Head Attention using PyTorch and understand how attention mechanisms work in Transformer architectures.

## Concepts Covered
- Query (Q), Key (K), and Value (V)
- Scaled Dot-Product Attention
- Attention score calculation
- Scaling using the square root of the key dimension
- Softmax and attention weights
- Causal masking
- Multi-Head Attention
- Linear projections for Query, Key, and Value
- Splitting and combining attention heads

## Implementation

### 1. Scaled Dot-Product Attention
Implemented the attention mechanism by calculating the dot product of Query and Key, scaling the scores, applying softmax, and multiplying the attention weights with Value.

The implementation also supports causal masking to prevent tokens from attending to future tokens.

### 2. Multi-Head Attention
Created a custom Multi-Head Attention class using PyTorch's `nn.Module`.

The implementation includes:
- Query, Key, and Value linear transformations.
- Splitting embeddings into multiple attention heads.
- Applying Scaled Dot-Product Attention independently to each head.
- Combining the attention heads.
- Applying the final output projection.

## Technologies Used
- Python
- PyTorch
- Math module

## Project Structure

```text
Week-8/
│
├── main.py
├── requirements.txt
└── README.md
```

## Installation

Install the required dependency:

```bash
pip install -r requirements.txt
```

## Execution

Run the Python program:

```bash
python main.py
```

## Output

The program successfully displays:

- Query, Key, and Value tensor shapes.
- Scaled Dot-Product Attention weights.
- Attention output and output shape.
- Number of attention heads.
- Multi-Head Attention weights shape.
- Final Multi-Head Attention output.

### Sample Output Details

**Scaled Dot-Product Attention**
- Query Shape: `[1, 3, 4]`
- Key Shape: `[1, 3, 4]`
- Value Shape: `[1, 3, 4]`
- Output Shape: `[1, 3, 4]`

**Multi-Head Attention**
- Input Shape: `[1, 3, 8]`
- Number of Heads: `2`
- Attention Weights Shape: `[1, 2, 3, 3]`
- Output Shape: `[1, 3, 8]`

## Learning Outcome

Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention using PyTorch. Understood how attention weights are calculated, how multiple attention heads process input embeddings, and how their outputs are combined in Transformer architectures.