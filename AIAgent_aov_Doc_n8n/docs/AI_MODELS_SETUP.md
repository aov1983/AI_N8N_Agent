# AI Models Setup Guide

This guide describes how to configure AI models for the n8n AI Agent workflow.

## Supported AI Models

The workflow supports multiple AI providers:

| Provider | Model | n8n Node | Use Case |
|----------|-------|----------|----------|
| OpenAI | GPT-4, GPT-3.5-turbo | LangChain OpenAI | Main decomposition |
| Anthropic | Claude 3 (Opus, Sonnet, Haiku) | HTTP Request | Alternative LLM |
| Google | Gemini Pro, Gemini Ultra | HTTP Request | Multi-modal tasks |
| Ollama | Llama 3, Mistral, etc. | HTTP Request | Local deployment |

## OpenAI Configuration

### Step 1: Get API Key

1. Visit [OpenAI Platform](https://platform.openai.com/)
2. Sign up or log in
3. Go to **API Keys** section
4. Click **Create new secret key**
5. Copy and save the key securely

### Step 2: Add Credential in n8n

1. Open n8n dashboard
2. Go to **Credentials** → **Add Credential**
3. Select **OpenAI API**
4. Enter your API key
5. Name it `OpenAI API`
6. Click **Save**

### Step 3: Configure in Workflow

In the **AI Decomposer** node:

```json
{
  "model": "gpt-4",
  "credentials": {
    "openAiApi": {
      "id": "your-credential-id",
      "name": "OpenAI API"
    }
  },
  "options": {
    "temperature": 0.3,
    "maxTokens": 4000
  }
}
```

### Available Models

- `gpt-4` - Most capable, highest cost
- `gpt-4-turbo` - Faster, cheaper than GPT-4
- `gpt-3.5-turbo` - Fastest, lowest cost

### Cost Optimization

For development, use GPT-3.5-turbo:

```javascript
// In AI Decomposer node
model: 'gpt-3.5-turbo'
```

## Anthropic Claude Configuration

### Step 1: Get API Key

1. Visit [Anthropic Console](https://console.anthropic.com/)
2. Sign up or log in
3. Go to **API Keys**
4. Create new key
5. Save the key

### Step 2: Add HTTP Request Node

Since n8n doesn't have a native Anthropic node, use HTTP Request:

```json
{
  "method": "POST",
  "url": "https://api.anthropic.com/v1/messages",
  "authentication": "genericCredentialType",
  "genericAuthType": "httpHeaderAuth",
  "sendHeaders": true,
  "headerParameters": {
    "parameters": [
      {
        "name": "x-api-key",
        "value": "{{ $credentials.apiKey }}"
      },
      {
        "name": "anthropic-version",
        "value": "2023-06-01"
      }
    ]
  },
  "sendBody": true,
  "specifyBody": "json",
  "jsonParameters": {
    "parameters": [
      {
        "name": "model",
        "value": "claude-3-opus-20240229"
      },
      {
        "name": "max_tokens",
        "value": 4096
      },
      {
        "name": "messages",
        "value": "=[{\"role\": \"user\", \"content\": \"{{ $json.prompt }}\"}]"
      }
    ]
  }
}
```

### Available Models

- `claude-3-opus-20240229` - Most intelligent
- `claude-3-sonnet-20240229` - Balanced performance
- `claude-3-haiku-20240307` - Fastest, cheapest

## Google Gemini Configuration

### Step 1: Get API Key

1. Visit [Google AI Studio](https://makersuite.google.com/)
2. Sign in with Google account
3. Click **Get API Key**
4. Create key in your project
5. Copy the key

### Step 2: Add HTTP Request Node

```json
{
  "method": "POST",
  "url": "https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key={{ $credentials.apiKey }}",
  "sendBody": true,
  "specifyBody": "json",
  "jsonParameters": {
    "parameters": [
      {
        "name": "contents",
        "value": "=[{\"parts\": [{\"text\": \"{{ $json.prompt }}\"}]}]"
      },
      {
        "name": "generationConfig",
        "value": "{\"temperature\": 0.3, \"maxOutputTokens\": 4096}"
      }
    ]
  }
}
```

### Available Models

- `gemini-pro` - Text-only model
- `gemini-pro-vision` - Multi-modal (text + images)
- `gemini-ultra` - Most capable (limited access)

## Ollama (Local LLM) Configuration

### Step 1: Install Ollama

```bash
# macOS
brew install ollama

# Linux
curl -fsSL https://ollama.ai/install.sh | sh

# Docker
docker run -d -p 11434:11434 --name ollama ollama/ollama
```

### Step 2: Pull Models

```bash
# Llama 3
ollama pull llama3

# Mistral
ollama pull mistral

# Custom model
ollama pull qwen3:8b
```

### Step 3: Configure HTTP Request Node

```json
{
  "method": "POST",
  "url": "http://localhost:11434/api/generate",
  "sendBody": true,
  "specifyBody": "json",
  "jsonParameters": {
    "parameters": [
      {
        "name": "model",
        "value": "llama3"
      },
      {
        "name": "prompt",
        "value": "{{ $json.prompt }}"
      },
      {
        "name": "stream",
        "value": false
      },
      {
        "name": "options",
        "value": "{\"temperature\": 0.3, \"num_predict\": 4096}"
      }
    ]
  }
}
```

### Benefits of Local LLM

- **Privacy**: Data never leaves your infrastructure
- **Cost**: No API fees
- **Customization**: Fine-tune on your data
- **Latency**: No network round-trip

### Limitations

- Requires GPU for good performance
- Model quality may be lower than GPT-4
- Maintenance overhead

## Model Comparison

| Model | Speed | Quality | Cost | Best For |
|-------|-------|---------|------|----------|
| GPT-4 | Medium | Excellent | High | Production |
| GPT-3.5 | Fast | Good | Low | Development |
| Claude 3 Opus | Slow | Excellent | High | Complex tasks |
| Claude 3 Haiku | Very Fast | Good | Low | Simple tasks |
| Gemini Pro | Fast | Good | Medium | Multi-modal |
| Llama 3 | Medium | Good | Free | Local/Privacy |

## Environment Variables

Set these in n8n Settings → Environment Variables:

```bash
# OpenAI
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4
OPENAI_BASE_URL=https://api.openai.com/v1

# Anthropic
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-3-opus-20240229

# Google
GOOGLE_API_KEY=...
GOOGLE_MODEL=gemini-pro

# Ollama
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3

# General
TEMPERATURE=0.3
MAX_TOKENS=4000
```

## Dynamic Model Selection

Use Code Node to select model based on input:

```javascript
const items = $input.all();
const results = [];

for (const item of items) {
  const complexity = item.json.complexity || 'medium';
  
  let model, temperature;
  
  if (complexity === 'high') {
    model = 'gpt-4';
    temperature = 0.2;
  } else if (complexity === 'low') {
    model = 'gpt-3.5-turbo';
    temperature = 0.5;
  } else {
    model = 'gpt-4-turbo';
    temperature = 0.3;
  }
  
  results.push({
    json: {
      ...item.json,
      selectedModel: model,
      temperature: temperature
    }
  });
}

return results;
```

## Error Handling

Add error handling for API failures:

```javascript
try {
  const response = await fetch(url, options);
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }
  const data = await response.json();
  return data;
} catch (error) {
  // Fallback to alternative model
  console.error('Primary model failed:', error);
  return await callFallbackModel(prompt);
}
```

## Rate Limits

| Provider | Rate Limit | Notes |
|----------|------------|-------|
| OpenAI | 3-60 RPM / 10K-90K TPM | Depends on tier |
| Anthropic | ~50 RPM | Varies by model |
| Google | 60 RPM | Free tier |
| Ollama | Unlimited | Limited by hardware |

## Cost Estimation

Example calculation for 1000 documents:

```
Average document: 5000 tokens
GPT-4: $0.03 / 1K input tokens
Total: 1000 × 5 × $0.03 = $150

GPT-3.5-turbo: $0.0005 / 1K input tokens
Total: 1000 × 5 × $0.0005 = $2.50

Llama 3 (local): $0 (hardware costs only)
```

## Best Practices

1. **Start with GPT-3.5** for development
2. **Switch to GPT-4** for production quality
3. **Use local LLM** for sensitive data
4. **Implement fallback** logic for reliability
5. **Monitor costs** with usage tracking
6. **Cache responses** for repeated queries
7. **Batch requests** when possible

## Monitoring

Track model usage with Code Node:

```javascript
// Log usage metrics
const usage = {
  model: selectedModel,
  tokens: response.usage.total_tokens,
  cost: calculateCost(selectedModel, response.usage),
  timestamp: new Date().toISOString()
};

console.log('Model usage:', usage);

// Send to monitoring service
await fetch('https://your-monitoring.com/log', {
  method: 'POST',
  body: JSON.stringify(usage)
});
```

## Troubleshooting

### Issue: API Key Invalid

**Solution:**
- Verify key is copied correctly (no extra spaces)
- Check credential is linked to correct node
- Ensure key has required permissions

### Issue: Rate Limit Exceeded

**Solution:**
- Implement exponential backoff
- Use retry logic in HTTP Request node
- Consider upgrading plan

### Issue: Response Too Long

**Solution:**
- Reduce `max_tokens` parameter
- Split input into chunks
- Use summarization first

## Resources

- [OpenAI Pricing](https://openai.com/pricing)
- [Anthropic Documentation](https://docs.anthropic.com/)
- [Google Gemini Docs](https://ai.google.dev/docs)
- [Ollama Models](https://ollama.ai/library)
