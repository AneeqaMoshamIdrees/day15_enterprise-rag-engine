
# Enterprise RAG Engine

## Day 15 — RAG Architecture & Theory

This project documents and prepares the foundation for an enterprise Retrieval-Augmented Generation (RAG) system.

## Topics Covered

1. Complete RAG Pipeline
2. RAG vs Fine-Tuning
3. RAG Failure Modes
4. RAG Variants
5. RAG Evaluation Metrics
6. RAG Project Environment Setup

## RAG Pipeline

```text
Corpus
→ Ingestion
→ Chunking
→ Embedding
→ Vector Store
→ Retrieval
→ Augmented Prompt
→ LLM
→ Grounded Response
````

## Technologies

* Python
* pypdf
* pdfplumber
* sentence-transformers
* ChromaDB
* rank-bm25

