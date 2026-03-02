# GPT-2 Implementation in TensorFlow/Keras 🚀

A high-performance, modular implementation of the Generative Pre-trained Transformer 2 (GPT-2) architecture using TensorFlow and Keras. This project provides a clean and detailed implementation of the transformer architecture, including multi-head self-attention, feed-forward networks, and causal masking.

---

## 🏗️ Architecture Overview

This implementation strictly follows the GPT-2 paper's architecture, featuring:

- **Multi-Head Self-Attention**: Implements the causal self-attention mechanism with scaled dot-product attention and learnable projections for $Q$, $K$, and $V$.
- **Transformer Block**: Combines attention, layer normalization, dropout, and feed-forward networks with residual connections.
- **Feed-Forward Network (FFN)**: A two-layer dense network with **GELU** activation for better performance in NLP tasks.
- **Positional Embeddings**: Uses learnable position embeddings added to token embeddings, supporting sequences up to 1024 tokens.
- **Causal Masking**: Ensures the model only attends to past tokens during autoregressive generation.

---

## 🛠️ Tech Stack & Dependencies

- **Framework**: [TensorFlow 2.x](https://www.tensorflow.org/)
- **API**: [Keras](https://keras.io/)
- **Language**: Python 3.x

### Prerequisites

Ensure you have the following installed:
- Python 3.8+
- pip

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/mr-pravin/GPT-2.git
cd GPT-2
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Model
Execute the script to build and view the model architecture.
```bash
python ChatGPT-2.py
```

---

## 📂 Project Structure

```text
GPT-2/
├── ChatGPT-2.py      # Core model implementation
├── requirements.txt   # List of dependencies
├── .gitignore         # Standard git ignore rules
└── README.md          # Project documentation
```

---

## 📄 License

This project is licensed under the **MIT License**. Check the [LICENSE](LICENSE) file for details.

---

## ✨ Developed By
Created with ❤️ by [mr-pravin](https://github.com/mr-pravin)
