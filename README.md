# 🧠 LLM & Generative AI Labs

This repository contains my hands-on notebooks for learning **Large Language Models (LLMs)** and **Generative AI**.

The notebooks cover the full journey from basic neural networks to:
- Encoder models (BERT-style)
- Decoder models (GPT-style)
- Sequence-to-sequence models
- Fine-tuning with Hugging Face & PyTorch
- LangChain components (loaders, text splitters, retrievers, vector stores)
- Document embeddings with IBM watsonx

> This repo is part of my path to become an AI / LLM engineer and to build production-ready GenAI systems.

---

## 📂 Contents

Main notebooks in this repo:

- `FeedForwardNeuralNetworks.ipynb`  
  Basic neural networks and foundations.

- `Encoder Models with Baby BERT.ipynb`  
  Play with a small BERT-style encoder model.

- `Data Preparations for BERT.ipynb`  
  Tokenization, attention masks and preparing data for BERT.

- `Decoder Causal LM GPT-like Models.ipynb`  
  Work with decoder-only LMs (GPT style).

- `Developing a Sequence-to-Sequence Model.ipynb`  
  Build a seq2seq model for tasks like translation.

- `Fine-Tuning Transformers with PyTorch and Hugging Face.ipynb`  
  Fine-tune a transformer model on a custom dataset.

- `DPO Fine-Tuning.ipynb`  
  Explore Direct Preference Optimization (DPO) for alignment-style fine-tuning.

- `Creating an NLP Data Loader.ipynb`  
  Build efficient PyTorch data loaders for NLP.

- `Compare_Memory-Based_Versus_Generator-Based_Data_Loading.ipynb`  
  Compare different data loading strategies.

- `Classifying Document.ipynb`  
  End-to-end document classification example.

- `Exploring_Generative_AI_Libraries.ipynb`  
  Quick tour of common GenAI libraries.

- `Embed documents with watsonx s embedding.ipynb`  
  Create embeddings and semantic representations with IBM watsonx.

- `LangChain document loader.ipynb`  
- `LangChain text-splitter.ipynb`  
- `LangChain retriever.ipynb`  
- `LangChain vector store.ipynb`  
  Building blocks for a Retrieval-Augmented Generation (RAG) pipeline.

---

## 🛠 Tech Stack

- **Language:** Python  
- **Deep Learning:** PyTorch  
- **Transformers:** Hugging Face `transformers`  
- **Orchestration:** LangChain  
- **Embeddings / Services:** IBM watsonx (for some notebooks)  
- **Environment:** Jupyter Notebooks

---

## ▶️ How to Run

1. Clone the repo:

```bash
git clone https://github.com/Alaami20/LLM-GEN-AI.-.git
cd LLM-GEN-AI.-
