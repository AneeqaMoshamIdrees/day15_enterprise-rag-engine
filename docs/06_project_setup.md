# Enterprise RAG Engine — Project Setup

## 1. Objective

The purpose of this project is to prepare the foundation for an enterprise-grade Retrieval-Augmented Generation system.

The Day 15 setup focuses on:

- PDF ingestion
- text extraction
- text chunking
- embeddings
- vector storage
- keyword retrieval

---

# 2. Project Directory

The project directory is:

```text
enterprise_rag_engine/
````

Recommended structure:

```text
enterprise_rag_engine/
│
├── docs/
│   ├── 01_rag_pipeline.md
│   ├── 02_rag_vs_finetuning.md
│   ├── 03_rag_failure_modes.md
│   ├── 04_rag_variants.md
│   ├── 05_rag_evaluation_metrics.md
│   └── 06_project_setup.md
│
├── data/
│   └── raw/
│
├── src/
│
├── tests/
│
├── requirements.txt
│
└── README.md
```

---

# 3. Required Libraries

The Day 15 task requires the following packages:

```text
pypdf
pdfplumber
sentence-transformers
chromadb
rank-bm25
```

---

# 4. Creating the Virtual Environment

Create the project:

```bash
mkdir enterprise_rag_engine
cd enterprise_rag_engine
```

Create a virtual environment:

```bash
python3 -m venv venv
```

Activate it:

```bash
source venv/bin/activate
```

---

# 5. Install Required Packages

Run:

```bash
pip install pypdf pdfplumber sentence-transformers chromadb rank-bm25
```

---

# 6. Save Dependencies

After installation:

```bash
pip freeze > requirements.txt
```

This creates a record of the Python dependencies used by the project.

---

# 7. Verify Installation

Run:

```bash
python3 -c "import pypdf; print('pypdf OK')"
```

Then:

```bash
python3 -c "import pdfplumber; print('pdfplumber OK')"
```

Then:

```bash
python3 -c "import sentence_transformers; print('sentence-transformers OK')"
```

Then:

```bash
python3 -c "import chromadb; print('chromadb OK')"
```

Finally:

```bash
python3 -c "import rank_bm25; print('rank-bm25 OK')"
```

If all commands work, the required Day 15 environment is ready.

---

# 8. Purpose of Each Library

## pypdf

Used for extracting text from PDF documents.

```text
PDF
 ↓
pypdf
 ↓
Text
```

---

## pdfplumber

Used for more detailed PDF extraction and is especially useful when working with structured PDF content such as tables.

```text
PDF
 ↓
pdfplumber
 ↓
Text / Tables
```

---

## sentence-transformers

Used for generating semantic embeddings.

```text
Text
 ↓
Sentence Transformer
 ↓
Vector
```

---

## chromadb

Used as a vector database/vector store.

```text
Chunk
 ↓
Embedding
 ↓
ChromaDB
```

---

## rank-bm25

Used for keyword-based retrieval.

BM25 is useful when exact terms are important.

Example:

```text
Query:
"employee leave policy"

BM25
 ↓
Documents containing important matching terms
```

---

# 9. Why Multiple Retrieval Methods Matter

Semantic search and keyword search have different strengths.

Semantic search:

```text
"How many days can employees take off?"
```

may retrieve:

```text
"Annual leave entitlement is 20 days."
```

because the meanings are similar.

BM25 may perform better when the exact terminology matters.

Therefore, enterprise RAG systems can combine:

```text
Semantic Search
+
BM25
=
Hybrid Retrieval
```

---

# 10. Day 15 Scope

The Day 15 task focuses primarily on architecture and theory.

The implementation environment is being prepared for later RAG development.

The complete future system will eventually follow:

```text
PDF Documents
      ↓
PDF Extraction
      ↓
Chunking
      ↓
Embedding
      ↓
ChromaDB
      ↓
Retrieval
      ↓
Augmented Prompt
      ↓
LLM
      ↓
Grounded Answer
```

---

# 11. Completion Checklist

Day 15 implementation setup is complete when:

* [ ] `enterprise_rag_engine/` exists
* [ ] virtual environment created
* [ ] virtual environment activated
* [ ] `pypdf` installed
* [ ] `pdfplumber` installed
* [ ] `sentence-transformers` installed
* [ ] `chromadb` installed
* [ ] `rank-bm25` installed
* [ ] `requirements.txt` generated
* [ ] documentation completed

