# RAG — Retrieval Augmented Generation (Learning Project)

A fully local, modular RAG system built for learning.
Runs 100% offline using Ollama. No API keys needed in production.

## What is RAG?
Instead of asking an LLM what it knows from training,
RAG lets you ask questions about YOUR OWN documents.

```
Your documents → chunked → embedded → stored as vectors
Your question  → embedded → similar vectors found → LLM answers using those chunks
```

## Project structure (built step by step)
```
RAG/
├── config.py          ← all settings in one place        [commit 01]
├── components/
│   ├── loader.py      ← reads documents from disk        [commit 02]
│   ├── chunker.py     ← splits text into chunks          [commit 03]
│   ├── embedder.py    ← text → vectors                   [commit 04]
│   ├── vector_store.py← stores & searches vectors        [commit 05]
│   ├── retriever.py   ← finds relevant chunks            [commit 06]
│   └── generator.py   ← calls LLM with context          [commit 07]
├── pipeline.py        ← connects all components          [commit 08]
├── main.py            ← CLI entry point                  [commit 08]
├── inspect.py         ← debug retrieval                  [commit 09]
├── Dockerfile         ← container for the RAG app        [commit 10]
└── docker-compose.yml ← runs RAG app + Ollama together   [commit 10]
```

## Quickstart
```bash
# Clone
git clone https://github.com/vishnuraj08/RAG.git
cd RAG

# Run with Docker (easiest)
docker compose up

# Or run locally
pip install -r requirements.txt
python main.py --index
python main.py --interactive
```

## Learning path
Each commit in this repo is one concept. Read the commit messages in order.
