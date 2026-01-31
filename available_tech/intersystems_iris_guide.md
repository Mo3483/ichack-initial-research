# InterSystems IRIS Vector Search Guide

InterSystems was a sponsor at ICHack 25 and provided IRIS database with vector search capabilities. Several winning projects used it effectively.

## Quick Start with Docker

```bash
# Pull and run IRIS Community Edition
docker run -d --name iris-comm \
  -p 1972:1972 \
  -p 52773:52773 \
  -e IRIS_PASSWORD=demo \
  -e IRIS_USERNAME=demo \
  intersystemsdc/iris-community:latest
```

Access the management portal at: http://localhost:52773/csp/sys/UtilHome.csp

## Python Setup

```bash
# Install dependencies
pip install sqlalchemy-iris langchain-iris
```

## Basic Usage with SQL

```python
import sqlalchemy as sa

# Connect to IRIS
engine = sa.create_engine("iris://demo:demo@localhost:1972/USER")

# Create a table with vector column
with engine.connect() as conn:
    conn.execute(sa.text("""
        CREATE TABLE IF NOT EXISTS documents (
            id INTEGER PRIMARY KEY,
            content VARCHAR(10000),
            embedding VECTOR(DOUBLE, 1536)
        )
    """))
    conn.commit()

# Insert with embedding
with engine.connect() as conn:
    conn.execute(sa.text("""
        INSERT INTO documents (id, content, embedding)
        VALUES (1, 'Sample text', TO_VECTOR(:embedding))
    """), {"embedding": str(embedding_list)})
    conn.commit()

# Vector similarity search
with engine.connect() as conn:
    results = conn.execute(sa.text("""
        SELECT content, VECTOR_DOT_PRODUCT(embedding, TO_VECTOR(:query)) as similarity
        FROM documents
        ORDER BY similarity DESC
        LIMIT 5
    """), {"query": str(query_embedding)})
```

## LangChain Integration (Recommended)

```python
from langchain_iris import IRISVector
from langchain_openai import OpenAIEmbeddings

# Setup embeddings (can use any embedding model)
embeddings = OpenAIEmbeddings()

# Create vector store
vector_store = IRISVector(
    embedding_function=embeddings,
    connection_string="iris://demo:demo@localhost:1972/USER",
    collection_name="my_collection"
)

# Add documents
texts = ["First document", "Second document", "Third document"]
vector_store.add_texts(texts)

# Similarity search
results = vector_store.similarity_search("query text", k=3)
```

## RAG Pattern with IRIS + Claude

This is how winning projects like Cascade and WebSynth used IRIS:

```python
from langchain_iris import IRISVector
from langchain_openai import OpenAIEmbeddings
from anthropic import Anthropic

# Setup
embeddings = OpenAIEmbeddings()
vector_store = IRISVector(
    embedding_function=embeddings,
    connection_string="iris://demo:demo@localhost:1972/USER",
    collection_name="knowledge_base"
)
claude = Anthropic()

def rag_query(question):
    # 1. Retrieve relevant context
    docs = vector_store.similarity_search(question, k=5)
    context = "\n\n".join([doc.page_content for doc in docs])

    # 2. Generate answer with Claude
    response = claude.messages.create(
        model="claude-3-5-sonnet-20241022",
        system="""You are a helpful assistant. Answer based on the provided context.
        If the context doesn't contain relevant information, say so.""",
        messages=[{
            "role": "user",
            "content": f"Context:\n{context}\n\nQuestion: {question}"
        }]
    )

    return response.content[0].text

# Usage
answer = rag_query("What are the supply chain risks in Asia?")
```

## Why Winners Used IRIS

1. **Reduce Hallucination**: Ground LLM responses in real data
2. **Fast Vector Search**: SIMD-optimized for performance
3. **SQL Integration**: Combine vector search with traditional filters
4. **Sponsor Support**: Direct help from InterSystems mentors

## Example: Filtered Vector Search

```sql
-- Find documents similar to query AND matching criteria
SELECT content,
       VECTOR_DOT_PRODUCT(embedding, TO_VECTOR(:query)) as similarity
FROM documents
WHERE category = 'technology'
  AND date > '2024-01-01'
ORDER BY similarity DESC
LIMIT 10
```

## Workshop Resources

Official hackathon materials: https://github.com/intersystems-community/hackathon-2024

Includes:
- Jupyter notebooks with examples
- LangChain integration demos
- LlamaIndex integration demos
- Sample datasets

## Tips for ICHack 2026

1. **Set up Docker before the event** - Don't waste hackathon time on setup
2. **Test the connection** - Verify Python can connect to IRIS
3. **Prepare embedding model** - Have OpenAI or HuggingFace embeddings ready
4. **Build a simple RAG template** - Have working code ready to customize
5. **Contact mentors early** - InterSystems has Slack/Discord support
