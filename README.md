# Next-Token-Prediction-Mini-LLM
My practical journey in large language models begins here
# Next-Token Prediction Using Mini GPT

## Project Overview
This project implements a small Generative Pre-trained Transformer (GPT) using PyTorch to learn next-token prediction from Shakespeare's literary text.

The model learns patterns, relationships, and sequences in text to predict the most probable next token.

## Tools & Technologies
- Python
- PyTorch
- NumPy
- Google Colab
- CUDA (GPU acceleration)

## Dataset
- **Dataset:** Tiny Shakespeare
- **Content:** Shakespeare's literary works.
- **Source:** [Tiny Shakespeare Dataset](https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt)

## Model Architecture
The project explores:
- Tokenization and token embeddings.
- Positional embeddings.
- Self-attention mechanisms.
- Feed-forward neural networks.
- Transformer blocks.
- Next-token prediction.
- Text generation.

## Results

Mini GPT V3 achieved:

| Metric | Result |
|---|---:|
| Validation Loss | 1.8254 |
| Perplexity | 6.2051 |
| Improvement over V2 | 1.86% |

These results demonstrate improved next-token prediction performance compared with V2.

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
```

### 2. Install dependencies

```bash
pip install torch numpy matplotlib
```

### 3. Open the notebook

Open the `.ipynb` notebook using Google Colab or Jupyter Notebook.

For Google Colab:
- Upload the notebook.
- Select Runtime → Change runtime type.
- Select GPU if available.

## Usage

1. Load the Tiny Shakespeare dataset.
2. Preprocess and tokenize the text.
3. Encode text into numerical token IDs.
4. Prepare training and validation sequences.
5. Initialize the Transformer model.
6. Train the model using next-token prediction.
7. Evaluate validation loss and perplexity.
8. Generate text using the trained model.

Run all notebook cells sequentially.

## Learning Outcomes
- Understanding Transformer architecture.
- Implementing self-attention.
- Learning tokenization techniques.
- Training language models using PyTorch.
- Understanding loss, perplexity, and text generation.

## Future Improvements
- Experiment with larger datasets.
- Improve model architecture.
- Explore Byte Pair Encoding (BPE).
- Optimize training performance.
- Improve generated text quality.

## Author
Francis Issa Elisha
