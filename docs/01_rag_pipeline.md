
# 01 — `01_rag_pipeline.md`

````markdown
# RAG Architecture & Full Pipeline

## 1. Introduction

Retrieval-Augmented Generation (RAG) is an AI architecture that combines information retrieval with a Large Language Model (LLM).

Instead of depending only on the knowledge learned during model training, a RAG system retrieves relevant information from an external knowledge source and provides that information to the LLM as context.

The basic idea is:

User Query
→ Retrieve Relevant Information
→ Add Retrieved Information to Prompt
→ Send Prompt to LLM
→ Generate Grounded Answer

RAG is especially useful when an application needs to answer questions using private, recent, domain-specific, or frequently changing information.

---

# 2. Complete RAG Pipeline

The complete RAG pipeline is:

Corpus
→ Ingestion
→ Chunking
→ Embedding
→ Vector Store
→ Retrieval
→ Augmented Prompt
→ LLM
→ Grounded Response

Each stage has a specific responsibility.

---

# 3. Corpus

A corpus is the collection of information that the RAG system is allowed to search.

Examples include:

- PDF documents
- Company policies
- Research papers
- Product manuals
- Websites
- Technical documentation
- Word documents
- Databases
- Internal knowledge bases

For an enterprise RAG system, the corpus may contain thousands of company documents.

Example:

```text
Company Documents
│
├── HR Policy.pdf
├── Employee Handbook.pdf
├── Security Policy.pdf
├── Product Manual.pdf
└── Technical Documentation.pdf
````

The quality of the corpus directly affects the quality of the final answers.

---

# 4. Ingestion

Ingestion is the process of loading documents into the RAG system.

For PDF documents, Python libraries such as:

* pypdf
* pdfplumber

can be used.

Example:

```python
from pypdf import PdfReader

reader = PdfReader("document.pdf")

text = ""

for page in reader.pages:
    text += page.extract_text() or ""

print(text)
```

The purpose of ingestion is to convert external documents into machine-processable text.

---

# 5. Chunking

Large documents cannot always be sent to an LLM as one huge piece of context.

Therefore, documents are divided into smaller pieces called chunks.

Example:

```text
Original Document
        ↓
┌─────────────────────┐
│ Chunk 1              │
├─────────────────────┤
│ Chunk 2              │
├─────────────────────┤
│ Chunk 3              │
├─────────────────────┤
│ Chunk 4              │
└─────────────────────┘
```

A chunk may contain approximately 300–800 tokens depending on the application.

Chunks may also overlap.

Example:

```text
Chunk 1:
A B C D E F

Chunk 2:
E F G H I J
```

The overlapping content helps preserve context between chunks.

---

# 6. Embedding

An embedding model converts text into a numerical vector.

For example:

```text
"Python is a programming language"
                ↓
        Embedding Model
                ↓
[0.21, -0.13, 0.72, 0.44, ...]
```

Texts with similar meanings should have vectors that are close to each other in vector space.

A common library for generating embeddings is:

```text
sentence-transformers
```

Example:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer(
    "all-MiniLM-L6-v2"
)

embedding = model.encode(
    "Python is a programming language"
)

print(embedding)
```

---

# 7. Vector Store

The generated embeddings need to be stored somewhere so that they can be searched efficiently.

This storage system is called a vector database or vector store.

Examples include:

* ChromaDB
* FAISS
* Pinecone
* Weaviate
* Milvus

For this project, ChromaDB will be used.

Conceptually:

```text
Chunk
  ↓
Embedding
  ↓
Vector Store
```

The vector store usually stores:

```text
ID
Text
Embedding
Metadata
```

Example:

```text
ID: chunk_001

Text:
"Employees receive 20 annual leave days."

Embedding:
[0.12, 0.44, -0.31, ...]

Metadata:
{
    "source": "HR_policy.pdf",
    "page": 4
}
```

---

# 8. Retrieval

When a user asks a question, the query is also converted into an embedding.

Example:

```text
User Query
"What is the annual leave policy?"
        ↓
Embedding Model
        ↓
Query Vector
```

The vector store searches for chunks whose embeddings are most similar to the query.

Example:

```text
Query
   ↓
Vector Search
   ↓
Top 3 Relevant Chunks
```

These retrieved chunks become the context for the LLM.

---

# 9. Augmented Prompt

The retrieved information is combined with the user's original question.

Example:

```text
SYSTEM:
Answer using only the provided context.

CONTEXT:

Chunk 1:
Employees receive 20 annual leave days.

Chunk 2:
Annual leave must be approved by the employee's manager.

QUESTION:

How many annual leave days do employees receive?
```

This is called an augmented prompt because external information has been added to the original user request.

---

# 10. LLM

The augmented prompt is sent to the Large Language Model.

The LLM uses:

* system instructions
* retrieved context
* user question

to generate an answer.

Example:

```text
LLM

Context:
Employees receive 20 annual leave days.

Question:
How many annual leave days do employees receive?

Answer:
Employees receive 20 annual leave days.
```

---

# 11. Grounded Response

A grounded response is an answer supported by the retrieved information.

The goal is to reduce unsupported hallucinations.

Example:

```text
Question:
How many annual leave days do employees receive?

Retrieved Evidence:
Employees receive 20 annual leave days.

Grounded Answer:
Employees receive 20 annual leave days.
```

---

# 12. Complete Architecture

```text
                  DOCUMENT CORPUS
                        │
                        ▼
                    INGESTION
                        │
                        ▼
                    CHUNKING
                        │
                        ▼
                    EMBEDDING
                        │
                        ▼
                  VECTOR STORE
                        │
                        │
User Query ─────────────┤
                        ▼
                    RETRIEVAL
                        │
                        ▼
                AUGMENTED PROMPT
                        │
                        ▼
                       LLM
                        │
                        ▼
               GROUNDED RESPONSE
```

---

# 13. Why RAG Is Useful

RAG is useful when the required information is:

* private
* domain-specific
* frequently changing
* too large to include directly in the prompt
* external to the LLM's original training data

---

# 14. Important Principle

RAG does not train the LLM.

Instead:

```text
Knowledge
    ↓
External Retrieval System
    ↓
LLM receives relevant context
    ↓
Answer
```

The model remains unchanged.

---

# 15. Summary

The complete RAG pipeline is:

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
```

Every stage affects the final answer quality.

A strong RAG system therefore requires good document processing, effective chunking, high-quality embeddings, accurate retrieval, good prompting, and proper evaluation.


