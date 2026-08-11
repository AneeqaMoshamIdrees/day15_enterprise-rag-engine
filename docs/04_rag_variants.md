# RAG Variants

## 1. Introduction

RAG architectures have evolved as developers discovered limitations in basic retrieval systems.

The major variants studied in this project are:

1. Naive RAG
2. Advanced RAG
3. Modular RAG
4. GraphRAG

Each approach adds additional capabilities to improve retrieval, reasoning, or system flexibility.

---

# 2. Naive RAG

Naive RAG is the simplest RAG architecture.

Pipeline:

```text
Documents
   ↓
Chunking
   ↓
Embedding
   ↓
Vector Database
   ↓
Similarity Search
   ↓
LLM
````

The system retrieves the most similar chunks and sends them to the LLM.

---

## Advantages

* simple
* easy to implement
* easy to understand
* good for prototypes

---

## Limitations

* retrieval may be inaccurate
* chunking may be poor
* no reranking
* limited query processing
* weak handling of complex questions

---

# 3. Advanced RAG

Advanced RAG improves retrieval quality.

Typical components include:

* query rewriting
* metadata filtering
* hybrid retrieval
* reranking
* better chunking
* context compression

Example:

```text
User Query
    ↓
Query Rewriting
    ↓
Hybrid Retrieval
    ↓
Candidate Documents
    ↓
Reranking
    ↓
Top Relevant Context
    ↓
LLM
```

---

## Advantages

* better retrieval accuracy
* better handling of complex queries
* improved context quality

---

# 4. Modular RAG

Modular RAG treats the RAG system as multiple independent modules.

Possible modules include:

```text
Query Module
Retrieval Module
Reranking Module
Prompt Module
Generation Module
Evaluation Module
```

Each component can be replaced or improved independently.

Example:

```text
                ┌───────────────┐
                │ Query Module  │
                └───────┬───────┘
                        ↓
                ┌───────────────┐
                │ Retrieval     │
                └───────┬───────┘
                        ↓
                ┌───────────────┐
                │ Reranker      │
                └───────┬───────┘
                        ↓
                ┌───────────────┐
                │ Prompt Module │
                └───────┬───────┘
                        ↓
                       LLM
```

---

## Advantages

* flexible architecture
* easier experimentation
* components can be reused
* easier maintenance
* supports complex workflows

---

# 5. GraphRAG

GraphRAG combines retrieval with graph-based representations of knowledge.

Instead of representing knowledge only as independent chunks, relationships between entities can be represented.

Example:

```text
Employee
   │
   ├── works_for ──→ Company
   │
   └── belongs_to ──→ Department
```

A knowledge graph can represent relationships between:

* people
* organizations
* products
* locations
* concepts
* events

---

# 6. Why GraphRAG?

Traditional vector retrieval is good at finding semantically similar text.

However, some questions require understanding relationships.

Example:

```text
Which employees work in departments managed by the person
responsible for Project X?
```

This may require following multiple relationships.

Graph-based retrieval can help with such queries.

---

# 7. Comparison

| Feature              | Naive RAG  | Advanced RAG     | Modular RAG     | GraphRAG                     |
| -------------------- | ---------- | ---------------- | --------------- | ---------------------------- |
| Basic retrieval      | Yes        | Yes              | Yes             | Yes                          |
| Query rewriting      | Usually no | Yes              | Yes             | Possible                     |
| Reranking            | Usually no | Yes              | Yes             | Possible                     |
| Hybrid search        | Usually no | Often            | Often           | Possible                     |
| Modular architecture | Low        | Medium           | High            | High                         |
| Graph relationships  | No         | No               | Optional        | Yes                          |
| Complexity           | Low        | Medium           | High            | High                         |
| Best for             | Simple QA  | Better retrieval | Complex systems | Relationship-heavy questions |

---

# 8. Evolution

The progression can be understood as:

```text
Naive RAG
    ↓
Better Retrieval
    ↓
Advanced RAG
    ↓
Modular Components
    ↓
Modular RAG
    ↓
Graph-Based Knowledge
    ↓
GraphRAG
```

The goal is not always to use the most complex architecture.

The correct architecture depends on the application's requirements.

