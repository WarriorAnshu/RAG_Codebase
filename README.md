# Local Codebase RAG Pipeline

A local Retrieval-Augmented Generation (RAG) system for indexing and querying GitHub repositories using **FAISS**, **Ollama**, and **DuckDuckGo** web search fallback.

---

## Features

- **Code-Aware Chunking (`dynamic_chunk_code`):** Splits source files (`.py`, `.js`, `.ts`, `.jsx`, `.tsx`, `.md`) along blank lines and line boundaries while preserving file path headers.
- **Auto-Split Embedding (`embed_with_auto_split`):** Embeds chunks using `all-minilm` via Ollama and automatically splits chunks that exceed the model's context length.
- **FAISS Vector Indexing (`preprocessing`):** Clones a target GitHub repository (`depth=1`), embeds all valid code chunks, and persists `code_index.faiss` and `code_chunks.json` to disk.
- **Query Transformation (`expand_queries`, `generate_hyde_snippet`):** Expands user questions into 4 technical/conceptual rewrites, 1 step-back question, a clean web query, and optional HyDE (Hypothetical Document Embedding) snippets.
- **Multi-Query RRF Retrieval (`multi_query_retrieve`):** Queries FAISS across all expanded queries and merges results using Reciprocal Rank Fusion (RRF) with file-diversity selection.
- **Hybrid Web Fallback (`search_web`):** Automatically falls back to DuckDuckGo search (`ddgs`) when local FAISS distances exceed `distance_threshold` or when the question asks for improvements or external advice, with optional full-page extraction and passage ranking.
- **Local Answer Generation (`ask_codebase`):** Synthesizes grounded answers locally using `qwen2.5-coder:1.5b` via Ollama.

---

## Prerequisites

1. **Python 3.10+**
2. **Ollama** installed and running locally ([ollama.com](https://ollama.com))
3. Pull the required Ollama models:

```bash
ollama pull all-minilm
ollama pull qwen2.5-coder:1.5b
```

---

## Installation

Install the required Python dependencies:

```bash
pip install numpy faiss-cpu ollama gitpython ddgs
```

---

## Usage

Open `codebase_rag_fixed.ipynb` and run the pipeline in two stages:

### 1. Index a GitHub Repository

Run `preprocessing()` with the target repository URL:

```python
preprocessing("https://github.com/your-username/your-repo.git")
```

This generates two local files:
- `code_index.faiss` — FAISS L2 vector index of the repository chunks
- `code_chunks.json` — Chunk metadata and text content

### 2. Query the Codebase

Load the index and call `ask_codebase()`:

```python
ask_codebase("What does this repo do? Explain the main files.")
```

#### Key `ask_codebase` Parameters

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `question` | *(required)* | Natural-language question about the codebase or related concepts |
| `top_k` | `5` | Number of code chunks to retrieve |
| `use_web` | `None` | `None` for automatic fallback, `True` to force web search, `False` for local only |
| `fetch_full_pages` | `True` | Extract and rank full web page passages instead of search snippets |
| `distance_threshold` | `1.70` | FAISS L2 distance threshold for determining local relevance |
| `model` | `"qwen2.5-coder:1.5b"` | Ollama model used for query expansion and answer generation |
| `use_query_expansion` | `True` | Enable multi-query rewrites and step-back prompting |
| `use_hyde` | `False` | Enable Hypothetical Document Embedding (HyDE) |
| `show_queries` | `True` | Print generated query transformations before retrieval |

---

## Generated Files

When pushing this project to GitHub, add the following to `.gitignore` so local environments and generated index artifacts are excluded:

```text
code_index.faiss
code_chunks.json
__pycache__/
```
