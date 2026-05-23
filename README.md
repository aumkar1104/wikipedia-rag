# Wikipedia RAG with Chunking Experiments

A Retrieval-Augmented Generation (RAG) system built on Wikipedia articles,
with experiments comparing 5 different text chunking strategies.

## What it does
- Fetches Wikipedia articles via API
- Chunks text using 5 strategies: fixed-size, overlapping, sentence-based, and paragraph
- Embeds chunks using sentence-transformers (all-MiniLM-L6-v2)
- Stores and retrieves via ChromaDB vector database
- Generates answers using Ollama phi3 (runs locally, free)

## Setup
```bash
python -m venv venv311
venv311\Scripts\activate
pip install wikipedia-api sentence-transformers chromadb nltk numpy ollama ipykernel
```

## Run
Open `rag_experiment.ipynb` in VS Code and run cells top to bottom.

## Results
sentence_3 chunking consistently outperformed fixed-size chunking,
with retrieval scores up to 0.641 vs 0.243 for fixed_256.