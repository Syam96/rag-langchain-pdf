# RAG Langchain PDF Demo

This repository demonstrates a basic Retrieval-Augmented Generation (RAG) workflow using [LangChain](https://github.com/langchain-ai/langchain), Streamlit, and OpenAI embeddings. The app allows you to upload a PDF, index its contents, and ask questions about the document using a language model.

## Features

- Upload a PDF and extract its text
- Chunk and embed the document using OpenAI embeddings
- Store embeddings in a FAISS vector database
- Query the document with natural language questions
- Simple Streamlit interface for interactive exploration

## Getting Started

### Prerequisites

- Python 3.8+
- An OpenAI API key (set as `OPENAI_API_KEY` in a `.env` file)

### Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/yourusername/rag-langchain-pdf.git
    cd rag-langchain-pdf
    ```

2. Create and activate a virtual environment (recommended):
    ```bash
    python -m venv venv
    venv\Scripts\activate  # On Windows
    ```

3. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

4. Add your OpenAI API key to a `.env` file:
    ```
    OPENAI_API_KEY=sk-...
    ```

### Running the App

Start the Streamlit app:
```bash
streamlit run app.py
```

## Project Structure

- `app.py` — Main Streamlit application
- `requirements.txt` — Python dependencies

## Notes

- This is a learning exercise and not intended for production use.
- Tested with the package versions listed in `requirements.txt`.
- For large PDFs, performance may be limited.