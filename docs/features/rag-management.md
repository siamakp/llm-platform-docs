# RAG Management

The foundry manages a set of RAG stores. A RAG store holds:

- `store_id`: A unique ID for the RAG store
- `vector_store`: A specific collection in a vector database instance
- `description`: A description of the information this store contains
- `tags`: Tags related to the contents of this store

The description and tags can be used by the Planner node in the app
to decide whether a user query can benefit from retrieving additional
context from a specific RAG store and including it in the request
context.

The foundry provides end-to-end retrieval orchestration:

- Collection configuration ingestion from app runtime settings
- Planner-assisted routing to the most relevant retrieval path
- Backend-agnostic retrieval execution for configured stores
- Retrieval context integration before answer generation

In addition to planner-selected retrieval, a client can provide
an explicit retrieval request in the `AppRequest` sent to the app.

