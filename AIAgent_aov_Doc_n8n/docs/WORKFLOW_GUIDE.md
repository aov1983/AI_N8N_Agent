# Руководство по Workflow AI Агента

Это руководство описывает основной workflow для анализа требований в n8n.

## Обзор Workflow

Workflow `ai-agent-requirements-analysis.json` реализует полный цикл обработки документов:

```
Webhook → Parse Input → Document Parser → AI Decomposer → Parse AI Response
                                                                       ↓
                                                            If Save to RAG
                                                           /            \
                                                          Yes           No
                                                           ↓             ↓
                                              Prepare RAG Points        │
                                                           ↓             │
                                                      Save to RAG       │
                                                           ↓             │
                                                           └──────┬──────┘
                                                                  ↓
                                                         Report Generator
                                                                  ↓
                                                              Response
```

## Узлы (Nodes)

### 1. Webhook Trigger
- **Тип**: `n8n-nodes-base.webhook`
- **Метод**: POST
- **Путь**: `/analyze-document`
- **Описание**: Принимает входящие запросы с документами

**Входные данные:**
```json
{
  "file": "<binary file data>",
  "user_role": "Архитектор",
  "save_to_rag": true
}
```

### 2. Parse Input
- **Тип**: Code Node (JavaScript)
- **Описание**: Извлекает и нормализует входные данные из webhook

**Выходные данные:**
```json
{
  "file": {...},
  "userRole": "Архитектор",
  "saveToRag": true,
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### 3. Document Parser
- **Тип**: Code Node (JavaScript)
- **Описание**: Парсит документы различных форматов

**Поддерживаемые форматы:**
- `.docx` - Microsoft Word (через mammoth.js)
- `.txt` - Текстовые файлы
- `.pdf` - PDF (требует дополнительной настройки)

**Выходные данные:**
```json
{
  "success": true,
  "title": "Название документа",
  "content": "Текст документа...",
  "fileName": "document.docx",
  "fileSize": 12345
}
```

### 4. AI Decomposer
- **Тип**: LangChain OpenAI Node
- **Модель**: GPT-4 (настраивается)
- **Описание**: Использует LLM для декомпозиции документа на атомарные требования

**Промпт:**
```
Проанализируй следующий документ и разбей его на атомарные требования.

Для каждого требования укажи:
1. Факт (что требуется)
2. Риск (уровень критичности: низкий/средний/высокий)
3. Рекомендацию (как реализовать)
4. Исполнителя (Архитектор/Разработчик/DevOps/Тестировщик/Аналитик)
```

**Выходные данные:**
```json
[
  {
    "chapter": "Глава 1",
    "section": "Раздел 1.1",
    "paragraph": "Текст абзаца",
    "fact": "Система должна поддерживать аутентификацию",
    "risk": "высокий",
    "recommendation": "Использовать OAuth2",
    "executor": "Разработчик"
  }
]
```

### 5. Parse AI Response
- **Тип**: Code Node (JavaScript)
- **Описание**: Парсит JSON ответ от AI модели

**Обработка ошибок:**
- Автоматическое извлечение JSON из текста
- Fallback при ошибке парсинга

### 6. If Save to RAG
- **Тип**: IF Node
- **Описание**: Условное сохранение в векторную базу

**Условие:**
```javascript
{{ $json.saveToRag === true }}
```

### 7. Prepare RAG Points
- **Тип**: Code Node (JavaScript)
- **Описание**: Подготавливает данные для сохранения в Qdrant

**Формат точек Qdrant:**
```json
{
  "id": "req_1234567890_0",
  "vector": null,
  "payload": {
    "document_id": "Document_Title",
    "chapter_title": "Глава 1",
    "section_title": "Раздел 1.1",
    "fact": "Система должна...",
    "risk": "высокий",
    "executor": "Разработчик"
  }
}
```

### 8. Save to RAG
- **Тип**: HTTP Request Node
- **Метод**: POST
- **URL**: `http://localhost:6333/collections/requirements/points`
- **Описание**: Сохраняет требования в векторную базу Qdrant

**Требования:**
- Qdrant должен быть запущен
- Коллекция `requirements` должна существовать

### 9. Report Generator
- **Тип**: Code Node (JavaScript)
- **Описание**: Генерирует итоговый отчет в формате Markdown

**Структура отчета:**
```markdown
# Отчет по анализу документа: {title}

**Дата обработки:** {date}
**Всего требований:** {count}

## Распределение по исполнителям
### Архитектор: 5 требований
### Разработчик: 10 требований
...

## Детальный анализ
### Глава 1
#### Раздел 1.1
1. **Факт:** ...
   - **Риск:** высокий
   - **Рекомендация:** ...
   - **Исполнитель:** ...

## Статистика рисков
- Высокий риск: 5
- Средний риск: 10
- Низкий риск: 3
```

### 10. Response
- **Тип**: Respond to Webhook Node
- **Описание**: Возвращает результат клиенту

**Ответ:**
```json
{
  "success": true,
  "document_id": "Document_Title",
  "title": "Document Title",
  "total_requirements": 15,
  "report": "# Отчет...",
  "stats": {
    "byExecutor": {"Архитектор": 5, "Разработчик": 10},
    "byRisk": {"высокий": 5, "средний": 7, "низкий": 3}
  },
  "saved_to_rag": true,
  "processed_at": "2024-01-01T00:00:00.000Z"
}
```

## Настройка

### 1. Установка Credentials

#### OpenAI API
1. Перейдите в **Credentials** → **Add Credential**
2. Выберите **OpenAI API**
3. Введите ваш API ключ
4. Сохраните как `OpenAI API`

#### Qdrant (опционально)
1. Создайте credential типа **HTTP Header Auth**
2. Name: `Qdrant API`
3. Header: `Api-Key`
4. Value: ваш API ключ Qdrant

### 2. Переменные окружения

Добавьте в n8n Settings → Environment Variables:

```bash
QDRANT_URL=http://localhost:6333
OPENAI_MODEL=gpt-4
TEMPERATURE=0.3
MAX_TOKENS=4000
```

### 3. Создание коллекции Qdrant

Перед использованием выполните:

```bash
curl -X PUT http://localhost:6333/collections/requirements \
  -H 'Content-Type: application/json' \
  -d '{
    "vectors": {
      "size": 1536,
      "distance": "Cosine"
    }
  }'
```

## Тестирование

### Через curl

```bash
curl -X POST http://localhost:5678/webhook/analyze-document \
  -H "Content-Type: multipart/form-data" \
  -F "file=@test-document.docx" \
  -F "user_role=Архитектор" \
  -F "save_to_rag=true"
```

### Через n8n UI

1. Откройте workflow в редакторе
2. Нажмите **Execute Workflow**
3. Введите тестовые данные в форму webhook
4. Проверьте результат в каждом узле

### Через Postman

Создайте POST запрос:
- URL: `http://localhost:5678/webhook/analyze-document`
- Headers: `Content-Type: multipart/form-data`
- Body: form-data с полями `file`, `user_role`, `save_to_rag`

## Отладка

### Логирование в Code Node

Добавьте `console.log()` для отладки:

```javascript
console.log('Input:', item.json);
console.log('Parsed:', parsed);
```

Логи будут видны в **Executions** → выберите выполнение → кликните на узел.

### Обработка ошибок

Каждый Code Node обернут в try-catch для graceful error handling.

## Масштабирование

### Queue Mode

Для production используйте n8n в queue mode:

```bash
docker run -d --name n8n-queue \
  -e N8N_MODE=queue \
  -e N8N_REDIS_HOST=redis \
  -p 5678:5678 \
  n8n/n8n
```

### Worker Nodes

Запустите несколько worker nodes для параллельной обработки:

```bash
docker run -d --name n8n-worker \
  -e N8N_MODE=worker \
  -e N8N_REDIS_HOST=redis \
  n8n/n8n
```

## Мониторинг

### Executions Dashboard

- **Dashboard**: Просмотр всех выполнений
- **Failed Executions**: Фильтр по ошибкам
- **Execution Time**: Время выполнения каждого узла

### Alerts

Настройте алерты через Error Trigger node:
1. Добавьте **Error Trigger** node
2. Подключите к **Email** или **Slack** node
3. Настройте получателей

## Обновление Workflow

1. Экспортируйте текущую версию
2. Внесите изменения в редакторе
3. Протестируйте в Manual Execute
4. Сохраните новую версию
5. Закоммитьте в Git

## Безопасность

### Авторизация webhook

Добавьте проверку токена в Parse Input node:

```javascript
const authToken = $request.header['Authorization'];
if (authToken !== process.env.WEBHOOK_TOKEN) {
  throw new Error('Unauthorized');
}
```

### HTTPS

Настройте reverse proxy (nginx) для HTTPS:

```nginx
server {
  listen 443 ssl;
  server_name n8n.yourdomain.com;
  
  location / {
    proxy_pass http://localhost:5678;
  }
}
```

## Дополнительные ресурсы

- [n8n Documentation](https://docs.n8n.io)
- [LangChain Nodes](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.openai/)
- [Qdrant API](https://qdrant.tech/documentation/quick-start/)
