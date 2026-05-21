# Qdrant Integration Guide

This guide describes how to integrate Qdrant vector database with the n8n AI Agent workflow.

## What is Qdrant?

Qdrant is an open-source vector similarity search engine written in Rust. It's designed for:
- Semantic search
- RAG (Retrieval-Augmented Generation)
- Recommendation systems
- Neural network matching

## Why Qdrant for AI Agent?

- **Fast vector search**: Millisecond-level similarity search
- **Payload filtering**: Filter results by metadata (executor, risk level, etc.)
- **Scalability**: Handles millions of vectors
- **Open source**: Self-hosted or cloud option
- **REST API**: Easy integration with n8n HTTP Request nodes

## Installation

### Docker (Recommended for Development)

```bash
docker run -d -p 6333:6333 --name qdrant qdrant/qdrant
```

Access the dashboard at: http://localhost:6333/dashboard

### Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - ./qdrant_storage:/qdrant/storage
    environment:
      - QDRANT__SERVICE__GRPC_PORT=6334
```

Run:

```bash
docker-compose up -d
```

### Production Deployment

For production, use Kubernetes or Qdrant Cloud:

```bash
# Qdrant Cloud
# Visit https://cloud.qdrant.io/ and create a cluster
```

## Collection Setup

### Create Collection via curl

```bash
curl -X PUT 'http://localhost:6333/collections/requirements' \
  -H 'Content-Type: application/json' \
  -d '{
    "vectors": {
      "size": 1536,
      "distance": "Cosine"
    },
    "optimizers_config": {
      "indexing_threshold": 20000
    },
    "quantization_config": {
      "scalar": {
        "type": "int8"
      }
    }
  }'
```

### Vector Size

The vector size depends on your embedding model:

| Model | Dimensions |
|-------|-----------|
| OpenAI text-embedding-ada-002 | 1536 |
| Sentence Transformers | 384-768 |
| Google Universal Sentence Encoder | 512 |

### Payload Schema

Define payload schema for better filtering:

```bash
curl -X PUT 'http://localhost:6333/collections/requirements/index' \
  -H 'Content-Type: application/json' \
  -d '{
    "field_name": "executor",
    "field_schema": "keyword"
  }'

curl -X PUT 'http://localhost:6333/collections/requirements/index' \
  -H 'Content-Type: application/json' \
  -d '{
    "field_name": "risk",
    "field_schema": "keyword"
  }'
```

## n8n Integration

### Generate Embeddings

Before saving to Qdrant, you need to generate embeddings. Use OpenAI Embeddings node:

```json
{
  "model": "text-embedding-ada-002",
  "input": "={{ $json.text }}",
  "credentials": {
    "openAiApi": {
      "id": "openai-credential-id",
      "name": "OpenAI API"
    }
  }
}
```

### Save to Qdrant (HTTP Request Node)

Configure HTTP Request node:

```json
{
  "method": "PUT",
  "url": "={{ $env.QDRANT_URL || 'http://localhost:6333' }}/collections/requirements/points/{{ $json.id }}",
  "sendHeaders": true,
  "headerParameters": {
    "parameters": [
      {
        "name": "Content-Type",
        "value": "application/json"
      }
    ]
  },
  "sendBody": true,
  "specifyBody": "json",
  "jsonParameters": {
    "parameters": [
      {
        "name": "vector",
        "value": "={{ $json.embedding }}"
      },
      {
        "name": "payload",
        "value": "={\n  \"document_id\": \"{{ $json.document_id }}\",\n  \"chapter_title\": \"{{ $json.chapter }}\",\n  \"section_title\": \"{{ $json.section }}\",\n  \"fact\": \"{{ $json.fact }}\",\n  \"risk\": \"{{ $json.risk }}\",\n  \"recommendation\": \"{{ $json.recommendation }}\",\n  \"executor\": \"{{ $json.executor }}\",\n  \"created_at\": \"{{ new Date().toISOString() }}\"\n}"
      }
    ]
  }
}
```

### Batch Upload

For better performance, upload in batches:

```json
{
  "method": "POST",
  "url": "={{ $env.QDRANT_URL }}/collections/requirements/points?wait=true",
  "sendBody": true,
  "specifyBody": "json",
  "jsonParameters": {
    "parameters": [
      {
        "name": "points",
        "value": "={{ $json.batch_points }}"
      }
    ]
  }
}
```

## Search Workflow

### Create RAG Search Workflow

Add a separate workflow for searching:

**File**: `workflows/ai-agent-rag-search.json`

```json
{
  "name": "AI Agent - RAG Search",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "GET",
        "path": "rag/search",
        "options": {}
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "position": [240, 300]
    },
    {
      "parameters": {
        "jsCode": "const items = $input.all();\nconst results = [];\n\nfor (const item of items) {\n  const query = item.json.query;\n  const threshold = item.json.threshold || 0.7;\n  const topK = item.json.top_k || 10;\n  \n  results.push({\n    json: {\n      query: query,\n      threshold: threshold,\n      topK: topK\n    }\n  });\n}\n\nreturn results;"
      },
      "name": "Parse Query",
      "type": "n8n-nodes-base.code",
      "position": [460, 300]
    },
    {
      "parameters": {
        "model": "text-embedding-ada-002",
        "input": "={{ $json.query }}",
        "credentials": {
          "openAiApi": {
            "id": "openai-credential-id",
            "name": "OpenAI API"
          }
        }
      },
      "name": "Generate Embedding",
      "type": "@n8n/n8n-nodes-langchain.openAi",
      "position": [680, 300]
    },
    {
      "parameters": {
        "method": "POST",
        "url": "={{ $env.QDRANT_URL }}/collections/requirements/points/search",
        "sendBody": true,
        "specifyBody": "json",
        "jsonParameters": {
          "parameters": [
            {
              "name": "vector",
              "value": "={{ $json.embedding }}"
            },
            {
              "name": "top",
              "value": "={{ $json.topK }}"
            },
            {
              "name": "score_threshold",
              "value": "={{ $json.threshold }}"
            }
          ]
        }
      },
      "name": "Search Qdrant",
      "type": "n8n-nodes-base.httpRequest",
      "position": [900, 300]
    },
    {
      "parameters": {
        "respondWith": "json",
        "responseBody": "={{ JSON.stringify($json.result, null, 2) }}"
      },
      "name": "Response",
      "type": "n8n-nodes-base.respondToWebhook",
      "position": [1120, 300]
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{"node": "Parse Query", "type": "main", "index": 0}]]
    },
    "Parse Query": {
      "main": [[{"node": "Generate Embedding", "type": "main", "index": 0}]]
    },
    "Generate Embedding": {
      "main": [[{"node": "Search Qdrant", "type": "main", "index": 0}]]
    },
    "Search Qdrant": {
      "main": [[{"node": "Response", "type": "main", "index": 0}]]
    }
  }
}
```

### Test Search

```bash
curl -X GET 'http://localhost:5678/webhook/rag/search?query=аутентификация%20пользователя&threshold=0.7&top_k=5'
```

## Advanced Features

### Filtered Search

Search with payload filters:

```json
{
  "vector": [0.1, 0.2, ...],
  "top": 10,
  "filter": {
    "must": [
      {
        "key": "executor",
        "match": {
          "value": "Разработчик"
        }
      },
      {
        "key": "risk",
        "match": {
          "value": "высокий"
        }
      }
    ]
  }
}
```

### Find Duplicates

Find duplicate requirements:

```javascript
async function findDuplicates(text, threshold = 0.9) {
  const embedding = await generateEmbedding(text);
  
  const response = await fetch(`${QDRANT_URL}/collections/requirements/points/search`, {
    method: 'POST',
    body: JSON.stringify({
      vector: embedding,
      top: 10,
      score_threshold: threshold
    })
  });
  
  const results = await response.json();
  return results.result.filter(r => r.id !== currentId);
}
```

### Find Contradictions

Find potentially contradictory requirements:

```javascript
async function findContradictions(text, riskLevel) {
  const embedding = await generateEmbedding(text);
  
  // Search for similar requirements with different recommendations
  const response = await fetch(`${QDRANT_URL}/collections/requirements/points/search`, {
    method: 'POST',
    body: JSON.stringify({
      vector: embedding,
      top: 20,
      filter: {
        must_not: [
          {
            key: "risk",
            match: { value: riskLevel }
          }
        ]
      }
    })
  });
  
  return await response.json();
}
```

## Monitoring

### Collection Stats

```bash
curl 'http://localhost:6333/collections/requirements'
```

Response:

```json
{
  "result": {
    "status": "green",
    "vectors_count": 15234,
    "indexed_vectors_count": 15000,
    "points_count": 15234,
    "segments_count": 5
  }
}
```

### Performance Metrics

Monitor search latency:

```javascript
// In Code Node
const startTime = Date.now();
const results = await searchQdrant(query);
const latency = Date.now() - startTime;

console.log(`Search latency: ${latency}ms`);

if (latency > 100) {
  console.warn('Slow search detected');
}
```

## Backup and Restore

### Backup

```bash
# Export collection
curl -X POST 'http://localhost:6333/collections/requirements/snapshot'
```

### Restore

```bash
# Download snapshot
curl -O http://localhost:6333/collections/requirements/snapshots/snapshot-name.snap

# Restore
curl -X PUT 'http://localhost:6333/collections/requirements/snapshot' \
  -H 'Content-Type: application/json' \
  -d '{"location": "snapshot-name.snap"}'
```

## Troubleshooting

### Issue: Connection Refused

**Solution:**
- Check Qdrant is running: `docker ps | grep qdrant`
- Verify port is not blocked: `telnet localhost 6333`
- Check firewall settings

### Issue: Vector Size Mismatch

**Solution:**
- Ensure embedding model matches collection configuration
- Recreate collection with correct vector size if needed

### Issue: Slow Search

**Solution:**
- Add payload indexes for frequently filtered fields
- Increase indexing threshold
- Use quantization for large collections

## Best Practices

1. **Use appropriate vector size**: Match your embedding model
2. **Index payload fields**: For faster filtering
3. **Batch uploads**: Upload in batches of 100-1000 points
4. **Set score thresholds**: Filter out irrelevant results
5. **Monitor collection size**: Plan for scaling
6. **Regular backups**: Snapshot collections periodically
7. **Use HNSW index**: For faster search on large datasets

## Resources

- [Qdrant Documentation](https://qdrant.tech/documentation/)
- [Qdrant REST API Reference](https://qdrant.tech/documentation/redoc/)
- [Qdrant GitHub](https://github.com/qdrant/qdrant)
- [Vector Similarity Explained](https://qdrant.tech/articles/vector-similarity)
