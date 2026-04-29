# IRONMAN Race Report Retrieval


A semantic search system over a corpus of 55 collated race-reports. Uses sentence-transformer embeddings and FAISS for retrieval. Designed as the retrieval layer of a RAG pipeline. Generation to be added to version 2. 



## Motivation

A learning project to build retrieval fundamentals including embeddings, vector indexing, recall@k evaluation. The race-report corpus is small and made up of verified race-reports written by individuals to simplify chunking and retrieval quality. 


## Project status

In progress. Current state:

- Project scaffolding: complete (directory structure, dependencies, gitignore)
- Raw corpus: 55 race reports collected in `data/raw/`
- Source metadata: complete (`sources.csv`)
- Ingest + chunking: planned
- Embedding pipeline: planned
- FAISS index: planned
- Retrieval + recall@k eval: planned

Code not yet implemented. The retrieval layer and eval harness are the next milestones.
