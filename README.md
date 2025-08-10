# GraphRAG

A Graph-based Retrieval Augmented Generation System

## Overview

GraphRAG is an advanced retrieval augmented generation system that leverages knowledge graphs to enhance information retrieval and response generation. By constructing entity-relationship graphs from documents and utilizing intelligent path-based retrieval algorithms, GraphRAG provides more accurate and contextually relevant responses.

## Features

- **Knowledge Graph Construction**: Automatically extracts entities and relationships from documents
- **Hybrid Query Mode**: Combines global and local graph search strategies
- **Path-based Retrieval**: Uses graph paths to find relevant information
- **Multiple Storage Backends**: Supports various storage options including NetworkX, Neo4j, and more
- **Flexible LLM Integration**: Compatible with OpenAI, Azure, Bedrock, and local models

## Installation

```bash
cd GraphRAG
pip install -e .
```

## Quick Start

Set up your environment and run your first query:

```python
import os
from GraphRAG import GraphRAG, QueryParam
from GraphRAG.llm import gpt_4o_mini_complete

WORKING_DIR = "./your_working_dir"
api_key="your_api_key"
os.environ["OPENAI_API_KEY"] = api_key
base_url="https://api.openai.com/v1"
os.environ["OPENAI_API_BASE"]=base_url

if not os.path.exists(WORKING_DIR):
    os.mkdir(WORKING_DIR)

rag = GraphRAG(
    working_dir=WORKING_DIR,
    llm_model_func=gpt_4o_mini_complete,  
)

data_file="./text.txt"
question="your_question"
with open(data_file) as f:
    rag.insert(f.read())

print(rag.query(question, param=QueryParam(mode="hybrid")))
```

## Configuration

### Basic Parameters

You can customize various parameters in the `GraphRAG` initialization:

- `chunk_token_size`: Size of text chunks (default: 1200)
- `entity_extract_max_gleaning`: Number of entity extraction iterations (default: 1)
- `embedding_func`: Custom embedding function
- `llm_model_func`: LLM model for text generation

### Storage Options

GraphRAG supports multiple storage backends:

- **Vector Storage**: `NanoVectorDBStorage`, `MilvusVectorDBStorage`, `ChromaVectorDBStorage`
- **Graph Storage**: `NetworkXStorage`, `Neo4JStorage`, `AGEStorage`
- **KV Storage**: `JsonKVStorage`, `MongoKVStorage`, `TiDBKVStorage`

## Advanced Usage

### Batch Document Processing

Process multiple documents efficiently:

```python
import os
folder_path = "your_folder_path"  

txt_files = [f for f in os.listdir(folder_path) if f.endswith(".txt")]
for file_name in txt_files:
    file_path = os.path.join(folder_path, file_name)
    with open(file_path, "r", encoding="utf-8") as file:
        rag.insert(file.read())
```

### Custom Knowledge Graph

Insert your own knowledge graph structure:

```python
custom_kg = {
    "entities": [
        {
            "entity_name": "Example Entity",
            "entity_type": "organization",
            "description": "An example organization",
            "source_id": "doc1"
        }
    ],
    "relationships": [
        {
            "src_id": "Entity1",
            "tgt_id": "Entity2",
            "description": "related to",
            "keywords": "connection, relationship",
            "weight": 1.0,
            "source_id": "doc1"
        }
    ]
}

rag.insert_custom_kg(custom_kg)
```

### Query Parameters

Customize your queries with `QueryParam`:

- `mode`: Query mode (default: "hybrid")
- `top_k`: Number of top results to retrieve (default: 40)
- `response_type`: Format of response (default: "Multiple Paragraphs")
- `stream`: Enable streaming responses (default: False)

## Requirements

- Python 3.8+
- See `requirements.txt` for detailed dependencies

## License

This project is open source and available under the MIT License.