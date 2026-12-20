# Chat With Your Documents — RAG, Embeddings & Vector DB (Module 04)

End-to-end Retrieval-Augmented Generation (RAG) pipeline built during the Generative AI Virtual Internship at Codomax Digital Solutions.

## Pipeline Architecture
`Document → Chunking → Embeddings (MiniLM) → Vector DB (FAISS) → Cosine Similarity Retrieval → LLM (FLAN-T5) → Grounded Answer`

## What's Inside
- `Module_04_RAG_Chat_With_Documents.ipynb` — Executed Google Colab notebook demonstrating:
  - Overlapping text chunking for context preservation
  - Dense embeddings using `sentence-transformers/all-MiniLM-L6-v2`
  - Vector indexing & cosine similarity search with `faiss-cpu`
  - Context-grounded Q&A generation with `google/flan-t5-base` and an out-of-context hallucination check
