# SENTIA AI — Advanced Hybrid RAG Document Assistant

SENTIA AI is an intelligent document question-answering system built using **Retrieval-Augmented Generation (RAG)**. It allows users to upload documents and ask natural-language questions, generating context-grounded answers with source attribution.

## Features

- **Multi-format ingestion:** PDF, DOCX, HTML, TXT, CSV, JSON, XML, and images.
- **OCR support:** Extracts text from scanned PDFs and images.
- **Chunking:** Recursive, Semantic, and Parent-Child.
- **Hybrid Retrieval:** Combines FAISS vector search and BM25 keyword search.
- **RRF:** Combines retrieval rankings.
- **Cross-Encoder Reranking:** Improves retrieval relevance.
- **Contextual Compression:** Reduces irrelevant context.
- **LLM Generation:** Groq-hosted `openai/gpt-oss-120b`.
- **Embeddings:** Google Gemini.
- **Evaluation:** Faithfulness, relevance, Precision@K, Recall@K, and abstention metrics.

## Technology Stack

Python · Streamlit · LangChain · FAISS · BM25 · Google Gemini · Groq · Sentence Transformers · SQLite · Tesseract OCR

## Architecture

SENTIA AI follows a modular Hybrid RAG architecture:

```text
             User / Streamlit / CLI
                      |
                      v
              Document Ingestion
                      |
                      v
             Text Extraction / OCR
                      |
                      v
              Configurable Chunking
             /          |          \
       Recursive     Semantic    Parent-Child
                      |
                      v
              Gemini Embeddings
                      |
                      v
                SQLite Cache
                      |
              +-------+-------+
              |               |
              v               v
          FAISS Index      BM25 Index
              |               |
              +-------+-------+
                      |
                      v
              Metadata Filtering
                      |
                      v
             Reciprocal Rank Fusion
                      |
                      v
              Candidate Selection
                      |
                      v
             Cross-Encoder Reranking
                      |
                      v
              Parent Chunk Expansion
                      |
                      v
             Contextual Compression
                      |
                      v
               Groq LLM Generation
                      |
                      v
             Answer + Sources
```

## Installation

```bash
git clone https://github.com/ro-hitk1/RAG-Based-Intelligent-Question-Answering-system.git

cd RAG-Based-Intelligent-Question-Answering-system

python -m venv .venv
```

Activate the environment and install dependencies:

```bash
pip install -r requirements.txt
pip install streamlit
```

## Environment Variables

Create a `.env` file:

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
```

## Run the Application

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

## CLI Usage

```bash
python main.py ./documents/handbook.pdf \
  --question "What are the main topics?" \
  --chunking recursive \
  --retrieval hybrid
```

## Evaluation

The project includes evaluation utilities for:

- Faithfulness and answer relevance.
- Context relevance.
- Precision@K and Recall@K.
- Reciprocal Rank.
- Correct abstention rate.

Run evaluation:

```bash
python evaluate.py --pdf ./documents/evaluation.pdf
```

## Author

**Rohit**

GitHub: https://github.com/ro-hitk1

## License

No LICENSE file is currently included in the repository.
