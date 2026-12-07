# SENTIA AI — Advanced Hybrid RAG Document Assistant

SENTIA AI is a modular Retrieval-Augmented Generation (RAG) application that enables users to ask natural-language questions about documents and receive context-grounded answers with source attribution.

It combines semantic vector search, BM25 keyword retrieval, Reciprocal Rank Fusion (RRF), Cross-Encoder reranking, and LLM-based answer generation.

**Live Demo:** https://sentia-ai.streamlit.app/

**GitHub Repository:** https://github.com/ro-hitk1/Hybrid-RAG

## Features

- **Multi-format ingestion:** PDF, DOCX, HTML, TXT, MD, CSV, JSON, XML, and images.
- **OCR support:** Extracts text from scanned PDFs and images.
- **Chunking strategies:** Recursive, Semantic, and Parent-Child.
- **Hybrid retrieval:** FAISS vector search + BM25 keyword search.
- **RRF:** Combines retrieval rankings.
- **Cross-Encoder reranking:** Improves retrieval relevance.
- **Contextual compression:** Filters irrelevant context.
- **Query rewriting:** Optional retrieval query optimization.
- **LLM generation:** Groq-hosted `openai/gpt-oss-120b`.
- **Embeddings:** Google Gemini.
- **Evaluation:** Faithfulness, relevance, Precision@K, Recall@K, and abstention metrics.

## Architecture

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
          /          |           \
     Recursive    Semantic    Parent-Child
                    |
                    v
             Gemini Embeddings
                    |
                    v
               SQLite Cache
                    |
             +------+------+
             |             |
             v             v
         FAISS Index   BM25 Retriever
             |             |
             +------+------+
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
          Answer + Sources + Context
```

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| Interface | Streamlit |
| RAG Framework | LangChain |
| Embeddings | Google Gemini |
| Vector Search | FAISS |
| Keyword Search | BM25 |
| Reranking | Sentence Transformers |
| LLM | Groq |
| Cache | SQLite |
| OCR | Tesseract, Poppler |

## Installation

**1. Clone the repository**

```bash
git clone https://github.com/ro-hitk1/Hybrid-RAG.git
cd Hybrid-RAG
```

**2. Create a virtual environment**

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

**3. Install dependencies**

```bash
pip install --upgrade pip
pip install -r requirements.txt
pip install streamlit
```

## Environment Variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
```

Keep your API keys private and never commit `.env` to Git.

## Run the Application

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

## CLI Usage

```bash
python main.py ./documents/handbook.pdf \
  --question "What are the main topics covered?" \
  --chunking recursive \
  --retrieval hybrid
```

**Supported chunking:** `recursive`, `semantic`, `parent`

**Supported retrieval:** `vector`, `keyword`, `hybrid`

## Evaluation

The project includes evaluation utilities for:

- Faithfulness and answer relevance.
- Context relevance.
- Precision@K and Recall@K.
- Reciprocal Rank.
- Correct abstention rate.
- Answerability accuracy.

Run evaluation:

```bash
python evaluate.py --pdf ./documents/evaluation.pdf
```

## Project Structure

```text
Hybrid-RAG/
│
├── app.py
├── main.py
├── test.py
├── evaluate.py
├── evaluation.py
│
├── pipeline.py
├── ingestion.py
├── chunking.py
├── embeddings.py
├── vectorstore.py
├── retrieval.py
├── reranking.py
├── query.py
├── generation.py
├── config.py
│
├── requirements.txt
├── IMPLEMENTATION_NOTES.txt
├── README.md
└── .env
```

## Author

**Rohit**

[GitHub Profile](https://github.com/ro-hitk1)

## License

No LICENSE file is currently included in the repository.
