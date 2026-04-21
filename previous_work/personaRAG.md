# personaRAG

## Overview

**personaRAG** was a previous Python-based Retrieval-Augmented Generation (RAG) project built for personal document question answering. The goal of the project was to let a user provide their own documents, build a searchable index over those documents, retrieve the most relevant information for a question, and use an AI model to generate a grounded answer.

The project followed a more traditional RAG pipeline compared with the current **structRAG** project. It focused mainly on document ingestion, FAISS-based vector indexing, hybrid retrieval, and answer generation using retrieved context.

## Purpose

personaRAG was designed as a practical personal-use system. It helped explore how a standard RAG workflow behaves when applied to user-provided documents, especially in situations where the user wants answers that are specific to their own files rather than general model knowledge.

The project was useful for understanding the strengths and limitations of traditional RAG before moving toward a more structured retrieval approach in structRAG.

## Core Workflow

The main workflow of personaRAG included:

1. Collecting input documents from a user-provided document set.
2. Preprocessing and splitting documents into smaller chunks.
3. Creating embeddings for the document chunks.
4. Building a FAISS index for dense vector search.
5. Applying a hybrid retrieval strategy to improve search relevance.
6. Passing the retrieved context to an AI model.
7. Generating an answer grounded in the retrieved documents.

## Key Components

- **Document ingestion**: Loaded documents supplied by the user.
- **Chunking**: Split large documents into smaller passages suitable for retrieval.
- **Embedding generation**: Converted text chunks into vector representations.
- **FAISS indexing**: Stored document vectors for efficient similarity search.
- **Hybrid retrieval**: Combined retrieval signals to improve the quality of selected context.
- **Answer generation**: Used an AI model to generate final responses from retrieved information.

## Relationship to structRAG

personaRAG is not part of the main structRAG implementation. Instead, it represents earlier work that helped motivate the current project.

The experience from personaRAG influenced structRAG in several ways:

- It showed the importance of retrieval quality in the final answer.
- It highlighted the limitations of relying only on unstructured document chunks.
- It motivated interest in more structured representations of information.
- It provided experience with RAG pipeline design, indexing, and retrieval.

structRAG builds on these lessons by exploring retrieval methods that can better integrate structured and unstructured data.

## Difference from structRAG

personaRAG used a traditional RAG design centered around document chunks and vector search. structRAG is intended to explore a more structured approach, where retrieval can take advantage of richer data organization, structured sources, and potentially more interpretable retrieval paths.

In short:

- **personaRAG**: traditional personal-document RAG project.
- **structRAG**: experimental research project focused on structured retrieval-augmented generation.

## Status

personaRAG is included in this repository as previous work. It is kept for background, reference, and motivation while the main development focus remains on structRAG.
