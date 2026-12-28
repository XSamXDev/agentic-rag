# Agentic RAG

An example retrieval-augmented-generation agent built as a Jupyter notebook. It
retrieves context from two local PDF research papers and a live web page, then
uses a Groq-hosted LLM to answer questions about:

- upcoming smartphones,
- AI applications, and
- large language models and the Transformer architecture.

The repository uses an in-memory LangChain vector store. It is not a persistent
database: the documents and embeddings are recreated each time the notebook is
run.

## Prerequisites

- Python 3.13 (matching the notebook kernel metadata)
- A [Groq API key](https://console.groq.com/)
- Internet access for the Groq API, Hugging Face embedding model, and webpage
  loader

## Setup

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Create a local environment file from the example:

```bash
cp .env.example .env
```

Replace the placeholder in `.env` with your Groq API key:

```dotenv
GROQ_API_KEY="api-key"
```

The notebook loads this file with `python-dotenv`. Do not commit `.env`.

## Run

Start Jupyter and open `agentic_rag.ipynb`:

```bash
jupyter notebook
```

Run the cells in order. The notebook expects `data.pdf` and `ai.pdf` in the
repository root. It loads the upcoming-phone page at
`https://www.91mobiles.com/list-of-phones/upcoming-mobiles-in-india`.

The first run downloads the
`sentence-transformers/all-MiniLM-L6-v2` embedding model from Hugging Face.

## Project layout

- `agentic_rag.ipynb` - data loading, indexing, agent tools, and example query
- `data.pdf` - source document for the Attention Is All You Need paper
- `ai.pdf` - source document for the AI applications paper
- `requirements.txt` - Python dependencies
- `.env.example` - required environment-variable template

## Development notes

- Run notebooks from the repository root so relative paths such as `data.pdf`
  and `ai.pdf` resolve correctly.
- The three `@tool` functions in the notebook share one `InMemoryVectorStore`.
- `InMemoryVectorStore.from_documents` indexes the combined PDF and web
  documents; no separate vector database setup or migration is required.
- Notebook cells that create the vector store or call the agent make external
  network requests and should not be expected to run fully offline.
