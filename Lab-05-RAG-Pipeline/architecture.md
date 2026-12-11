# Hybrid RAG architecture

The application ingests university PDFs, extracts their text, splits the text into chunks and stores the chunks in ChromaDB. The BM25 index is built from the chunks stored in the vector database. For hybrid modes, the vector and BM25 result lists are combined using Reciprocal Rank Fusion (RRF). The optional CrossEncoder stage then reranks the candidate passages before the answer is generated.

```mermaid
flowchart TD
    A[University PDF documents] --> B[PyMuPDF text extraction]
    B --> C[Recursive character chunking<br/>1,000 characters, 150 overlap]
    C --> D[ChromaDB<br/>Qwen3 Embedding 0.6B]
    D --> E[Semantic vector retrieval]
    D --> F[BM25 keyword index]
    E --> G[Reciprocal Rank Fusion]
    F --> G
    E --> H[Vector-only result]
    F --> I[BM25-only result]
    G --> J[Hybrid result]
    G --> K[CrossEncoder reranking]
    E --> L[Vector + CrossEncoder reranking]
    K --> M[Top-five retrieved passages]
    L --> M
    H --> M
    I --> M
    J --> M
    M --> N[Llama 3.2 3B via Ollama]
    N --> O[Answer with document and page references]
```

## Retrieval modes

| Mode | Retrieval path |
|---|---|
| `vector` | Semantic vector search |
| `vector_rerank` | Semantic vector search followed by CrossEncoder reranking |
| `bm25` | BM25 keyword search |
| `hybrid` | Vector search + BM25 + RRF |
| `hybrid_rerank` | Vector search + BM25 + RRF + CrossEncoder reranking |

The original supplied pipeline is represented by `vector_rerank`; the proposed Group 1 extension is `hybrid_rerank`. The other modes are included as comparison and ablation variants.
