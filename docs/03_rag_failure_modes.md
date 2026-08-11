# RAG Failure Modes and Fixes

## 1. Introduction

A RAG system can still produce incorrect answers even though it uses retrieval.

Retrieval does not automatically guarantee correctness.

The main RAG failure modes include:

1. Poor chunking
2. Wrong retrieval
3. Context overflow
4. Hallucination despite retrieval

---

# 2. Poor Chunking

## Problem

If documents are divided into inappropriate chunks, important information may be separated.

Example:

```text
Chunk 1:
The company provides annual leave.

Chunk 2:
Employees receive 20 days.
````

The relationship between the two pieces of information may be weakened.

Another problem occurs when chunks are too large.

Very large chunks may contain too much unrelated information.

---

## Symptoms

* incomplete answers
* missing context
* irrelevant retrieved text
* poor retrieval accuracy

---

## Fixes

Use:

* appropriate chunk sizes
* chunk overlap
* semantic chunking
* document structure
* headings and sections

For example:

```text
Chunk Size: 500 tokens
Overlap: 50 tokens
```

The correct values depend on the dataset and application.

---

# 3. Wrong Retrieval

## Problem

The system retrieves documents that are related to the query but do not actually answer it.

Example:

Question:

```text
What is the company's maternity leave policy?
```

Retrieved:

```text
General employee leave policy
Annual leave policy
```

These documents may be related but not sufficient.

---

## Causes

Possible causes include:

* weak embeddings
* poor chunking
* insufficient top-k retrieval
* ambiguous queries
* poor metadata
* lexical mismatch

---

## Fixes

Possible improvements:

### Better embeddings

Use a stronger embedding model.

### Hybrid Search

Combine:

```text
Vector Search
+
Keyword Search
```

For example:

```text
BM25 + Semantic Search
```

### Re-ranking

Retrieve multiple candidates and then use a reranker to select the most relevant ones.

---

# 4. Context Overflow

## Problem

Too many retrieved documents may be passed to the LLM.

Example:

```text
Top 50 chunks
     ↓
Huge Prompt
     ↓
LLM
```

This may exceed the useful context window or introduce irrelevant information.

---

## Symptoms

* slow responses
* increased cost
* irrelevant answers
* model ignoring important information

---

## Fixes

Use:

* smaller top-k
* reranking
* context compression
* duplicate removal
* metadata filtering
* relevant chunk selection

Example:

```text
Retrieve 20
    ↓
Rerank
    ↓
Select top 5
    ↓
LLM
```

---

# 5. Hallucination Despite Retrieval

## Problem

The system may retrieve correct information but the LLM may still generate unsupported information.

Example:

Retrieved:

```text
The company provides 20 annual leave days.
```

Model response:

```text
Employees receive 25 annual leave days.
```

The retrieved context is correct, but the generated answer is wrong.

---

## Fixes

### Strong System Prompt

Tell the model to use only the provided context.

### Citation

Require the answer to identify the source.

### Grounding Check

Verify whether claims in the answer are supported by retrieved context.

### Evaluation

Measure faithfulness and answer relevance.

---

# 6. Summary Table

| Failure          | Cause                          | Fix                                         |
| ---------------- | ------------------------------ | ------------------------------------------- |
| Poor chunking    | Incorrect chunk size/structure | Better chunking strategy                    |
| Wrong retrieval  | Poor search quality            | Better embeddings, hybrid search, reranking |
| Context overflow | Too many chunks                | Filtering, compression, reranking           |
| Hallucination    | LLM ignores/extends context    | Strong prompts, citations, grounding checks |

---

# 7. Important Principle

A RAG pipeline has multiple possible failure points.

Therefore:

```text
Good Documents
+
Good Chunking
+
Good Embeddings
+
Good Retrieval
+
Good Prompt
+
Good LLM
+
Evaluation
```

are all necessary for a reliable RAG system.


