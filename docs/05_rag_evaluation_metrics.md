# RAG Evaluation Metrics

## 1. Introduction

A RAG system should not be evaluated only by checking whether the application runs.

We also need to determine whether:

- the retrieved context is useful
- the answer is supported by the context
- the answer actually answers the question
- the retrieval system finds the required information

Four important RAG evaluation metrics are:

1. Faithfulness
2. Answer Relevance
3. Context Precision
4. Context Recall

---

# 2. Faithfulness

## Definition

Faithfulness measures whether the generated answer is supported by the retrieved context.

The answer should not contain claims that cannot be supported by the retrieved information.

Example:

Context:

```text
The company provides 20 annual leave days.
````

Answer:

```text
The company provides 20 annual leave days.
```

This is faithful.

---

## Unfaithful Example

Context:

```text
The company provides 20 annual leave days.
```

Answer:

```text
The company provides 25 annual leave days.
```

The answer is not supported by the context.

---

# 3. Answer Relevance

## Definition

Answer relevance measures whether the generated answer actually addresses the user's question.

Example:

Question:

```text
What is the capital of France?
```

Answer:

```text
Paris is the capital of France.
```

This is highly relevant.

---

## Poor Example

Question:

```text
What is the capital of France?
```

Answer:

```text
France is located in Europe.
```

The statement may be true but does not answer the question.

Therefore, answer relevance is low.

---

# 4. Context Precision

## Definition

Context precision measures how much of the retrieved context is actually relevant to the user's question.

Example:

Question:

```text
What is the company's annual leave allowance?
```

Retrieved chunks:

```text
Chunk 1:
Employees receive 20 annual leave days.

Chunk 2:
The company cafeteria serves lunch.

Chunk 3:
The company headquarters is located in London.
```

Only Chunk 1 is directly relevant.

Therefore, retrieval precision is poor because irrelevant chunks were retrieved.

---

# 5. Context Recall

## Definition

Context recall measures whether the retrieval system found the information necessary to answer the question.

Example:

Question:

```text
What are the requirements for annual leave approval?
```

Required information exists in:

```text
Chunk 1
Chunk 4
Chunk 7
```

If retrieval returns only Chunk 1, important information is missing.

Therefore, context recall is low.

---

# 6. Precision vs Recall

The difference can be understood as:

```text
Context Precision
=
"Did we retrieve mostly relevant information?"

Context Recall
=
"Did we retrieve all the important information?"
```

---

# 7. Metric Summary

| Metric            | Main Question                                 |
| ----------------- | --------------------------------------------- |
| Faithfulness      | Is the answer supported by the context?       |
| Answer Relevance  | Does the answer address the question?         |
| Context Precision | Are retrieved chunks relevant?                |
| Context Recall    | Did retrieval find the necessary information? |

---

# 8. RAG Evaluation Pipeline

```text
User Question
      ↓
Retrieval
      ↓
Retrieved Context
      ↓
LLM
      ↓
Generated Answer
      ↓
Evaluation
      │
      ├── Faithfulness
      ├── Answer Relevance
      ├── Context Precision
      └── Context Recall
```

---

# 9. Why Evaluation Matters

A RAG system can fail in different ways.

Example:

```text
Excellent Answer
+
Wrong Retrieved Context
```

or:

```text
Correct Retrieved Context
+
Incorrect Generated Answer
```

Therefore, evaluation should examine both retrieval and generation.

---

# 10. Summary

A reliable RAG system should be evaluated using multiple dimensions.

The four core metrics studied in this project are:

```text
Faithfulness
Answer Relevance
Context Precision
Context Recall
```

These metrics help identify whether problems come from retrieval or generation.
