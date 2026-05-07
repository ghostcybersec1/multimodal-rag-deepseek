# Multimodal RAG with DeepSeek

A practical RAG system that works with PDFs containing text, tables, and images.

## What it does

This tool processes PDF documents and lets you ask questions about their content. It handles regular text, but also extracts tables and images. The system uses DeepSeek's API for understanding and answering questions.

## How it works

1. Takes a PDF file and breaks it into chunks
2. Identifies text, tables, and images in each chunk
3. Creates searchable descriptions using DeepSeek
4. Stores everything in a vector database
5. When you ask a question, it finds relevant chunks and generates an answer

## What you need

- Python 3.11 or newer
- A DeepSeek API key (free tier available)
## Setup

Clone the repo:
```bash
git clone https://github.com/ghostcybersec1/multimodal-rag-deepseek.git
cd multimodal-rag-deepseek
```

Set up a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
```

Install packages:
```bash
pip install -r requirements.txt
```

Add your API key:
```bash
cp .env.example .env
# Edit .env and add your DeepSeek key
```

## Running it

Open the Jupyter notebook:
```bash
jupyter notebook multi_modal_rug.ipynb
```

Run the cells in order. The code will:
- Load the sample PDF (Attention Is All You Need paper)
- Process the content
- Create a vector store
- Let you ask questions

## Example

After processing the Transformer paper, you can ask:

**Question:** "How many attention heads does the Transformer use?"

**Answer:** "The Transformer uses 8 attention heads with dimension 64 each."

## Project files

- `multi_modal_rug.ipynb` - Main notebook with all the code
- `docs/` - Put your PDF files here
- `chunks_export.json` - Saved processed chunks
- `rag_results.json` - Previous query results
- `my_questions.txt` - Sample questions you can ask

## Technical details

The system uses:
- DeepSeek API for the language model and vision
- ChromaDB as the vector database
- HuggingFace embeddings (free, runs locally)
- Unstructured library for PDF parsing

## Security notes

- Keep your API key in the `.env` file
- The `.gitignore` file prevents `.env` from being committed
- Vector databases are excluded from git (they can be regenerated)



