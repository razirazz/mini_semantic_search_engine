# Mini Semantic Search Engine

A hands-on implementation of semantic search using Sentence Transformers and ChromaDB, exploring how natural language queries can retrieve contextually relevant information through vector embeddings rather than traditional keyword matching.

## Overview

The **Mini Semantic Search Engine** is a Python-based project that demonstrates the fundamentals of semantic search and vector-based information retrieval.

Unlike traditional keyword search, which primarily relies on exact word matches, semantic search focuses on understanding the contextual meaning of text. It converts documents and user queries into numerical vector representations (embeddings) and retrieves relevant documents based on vector similarity.

This project also explores the foundation of a Retrieval-Augmented Generation (RAG) pipeline by combining embedding generation, vector storage, and context retrieval without requiring an external LLM API.

## Key Features

- **Semantic Text Embeddings:** Converts natural language text into numerical vector representations using a pretrained Sentence Transformer.
- **Vector Database Integration:** Uses ChromaDB to store and manage document embeddings.
- **Similarity-Based Retrieval:** Retrieves contextually relevant documents based on the semantic similarity between user queries and stored documents.
- **Persistent Vector Storage:** Uses ChromaDB's PersistentClient to maintain vector collections locally.
- **Metadata Management:** Associates documents with metadata such as department, year, and document type.
- **RAG Fundamentals:** Implements the retrieval component of a RAG workflow without depending on an external LLM API.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Sentence Transformers | Generating text embeddings |
| all-MiniLM-L6-v2 | Pretrained embedding model |
| ChromaDB | Vector database and similarity search |
| NumPy | Numerical operations |
| Google Colab / Jupyter Notebook | Development environment |

## Project Architecture

The semantic search workflow follows these steps:

1. **Document Input:** Provide a collection of text documents.
2. **Embedding Generation:** Convert documents into vector embeddings using the pretrained Sentence Transformer model.
3. **Vector Storage:** Store embeddings, document IDs, original text, and metadata in ChromaDB.
4. **User Query:** Accept a natural language query.
5. **Query Embedding:** Convert the query into an embedding using the same model.
6. **Similarity Search:** Search the vector database for semantically relevant documents.
7. **Context Retrieval:** Return the top 3 relevant documents as context.

```text
        Document Collection
                |
                v
       Sentence Transformer
                |
                v
        Document Embeddings
                |
                v
           ChromaDB
        (Vector Storage)
                |
                |
User Query      |
     |          |
     v          |
Sentence        |
Transformer     |
     |          |
     v          |
Query Embedding |
     |          |
     +----------+
          |
          v
    Similarity Search
          |
          v
   Top-K Retrieval
          |
          v
   Relevant Documents
```

## Repository Structure

```text
mini_semantic_search_engine/
│
├── sentence_transformer_pre_trained.ipynb
│   └── Exploring pretrained Sentence Transformer models
│
├── ChromaDB.ipynb
│   └── Working with vector storage and retrieval
│
├── RAGpipeline_without_LLMAPI.ipynb
│   └── Implementing a retrieval pipeline without an
│       external LLM API
│
└── README.md
```

## Implementation Details

### 1. Sentence Transformer

The project uses the pretrained `all-MiniLM-L6-v2` model to generate dense vector representations of text.

These embeddings capture semantic relationships between sentences, allowing the system to retrieve relevant content even when the query and document use different wording.

### 2. ChromaDB Integration

ChromaDB acts as the vector database for storing and retrieving document embeddings.

The implementation uses:
- `PersistentClient` for local persistent storage.
- Collections for organizing document embeddings.
- Unique document IDs for identification.
- Metadata for additional document information.
- `upsert()` to insert or update records.
- `query()` to retrieve similar documents.

### 3. Semantic Retrieval

The retrieval function follows a simple workflow:

- Accept a natural language query.
- Generate its embedding using the existing Sentence Transformer model.
- Perform a similarity search against the ChromaDB collection.
- Retrieve the top 3 matching documents.
- Return the retrieved document texts.

### 4. RAG Pipeline Without an LLM API

The project demonstrates the retrieval stage of a RAG architecture without integrating an external LLM API.

For demonstration, company HR policy documents are stored in the vector database.

Example query:

**User Query:** What is the maternity leave policy?

**Retrieved Context:**
- Employees receive 180 days of paid maternity leave.
- Paternity leave is available for eligible employees.
- Employees receive 24 days of annual vacation leave.

The retrieved documents can serve as contextual input for an LLM in a future RAG implementation.

## Getting Started

### Prerequisites

- Python 3.10+
- Google Colab or Jupyter Notebook
- Basic understanding of Python

### Installation

Install the required libraries:

```bash
pip install sentence-transformers chromadb numpy
```

### Run the Project

1. Clone the repository:

```bash
git clone https://github.com/razirazz/mini_semantic_search_engine.git
```

2. Navigate to the project directory:

```bash
cd mini_semantic_search_engine
```

3. Open the notebooks using Jupyter Notebook or upload them to Google Colab.

4. Execute the notebooks in the following order:

   - `sentence_transformer_pre_trained.ipynb`
   - `ChromaDB.ipynb`
   - `RAGpipeline_without_LLMAPI.ipynb`

## Learning Outcomes

Through this project, I explored and implemented:

- The fundamentals of text embeddings and vector representations.
- How pretrained Sentence Transformer models encode semantic meaning.
- The difference between keyword-based and semantic search.
- Vector database concepts and ChromaDB operations.
- Similarity-based document retrieval.
- Persistent vector storage and metadata filtering concepts.
- The retrieval component of Retrieval-Augmented Generation (RAG).

## Future Improvements

- Implement document chunking for processing larger documents.
- Add metadata-based filtering to improve retrieval accuracy.
- Experiment with different embedding models.
- Integrate an LLM to generate context-aware responses using retrieved documents.
- Implement a complete RAG pipeline with document ingestion, retrieval, and response generation.
- Evaluate retrieval quality using appropriate metrics such as Precision@K and Recall@K.

## Author

**Razeena C.P**

- GitHub: [@razirazz](https://github.com/razirazz)
- LinkedIn: [razirazz](https://www.linkedin.com/in/razirazz/)

---

*Built as a hands-on learning project to explore semantic search, vector databases, and the fundamentals of Retrieval-Augmented Generation.*
