# AI Агент для Анализа Требований - n8n Версия

[![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-FF6D5A?logo=n8n)](https://n8n.io)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📖 Описание

Специализированный ИИ-агент для автоматизации анализа неформализованных документов, декомпозиции их на атомарные единицы знаний и сохранения в базу знаний (RAG/Graph), реализованный на платформе **n8n**.

Эта версия полностью переработана для работы с n8n - мощной платформой автоматизации рабочих процессов с визуальным редактором, поддержкой вебхуков и интеграцией с сотнями сервисов.

## ✨ Ключевые возможности

- **Вебхук API**: REST API через n8n webhook nodes для загрузки документов
- **Парсинг документов**: Поддержка MS Word (.docx), текста (.txt), PDF, изображений (OCR) через Python Code Node
- **Атомарная декомпозиция**: Разбиение на главы, разделы, абзацы и смысловые атомы (Факт, Риск, Рекомендация)
- **Классификация исполнителей**: Автоматическое определение ролей (Архитектор, Разработчик, Тестировщик, DevOps, Аналитик)
- **RAG (Retrieval-Augmented Generation)**: Поиск похожих требований, выявление дубликатов и противоречий
- **Мульти-модельность**: Подключение к AI моделям через n8n HTTP Request Node (OpenAI GPT-4, Anthropic Claude 3, Google Gemini, Local Llama 3)
- **Визуальный workflow**: Наглядное представление всего процесса обработки документов
- **Интеграции**: Готовая интеграция с Qdrant, PostgreSQL, Slack, Email, Google Sheets и другими сервисами через n8n

## 🚀 Быстрый старт

### 1. Установка n8n

#### Вариант A: Docker (Рекомендуется)
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8n/n8n
```

#### Вариант B: npm
```bash
npm install n8n -g
n8n start
```

#### Вариант C: n8n Cloud
Зарегистрируйтесь на [n8n.io](https://n8n.io) и используйте облачную версию.

### 2. Импорт Workflow

1. Откройте n8n в браузере (http://localhost:5678)
2. Перейдите в **Workflows** → **Import from File**
3. Выберите файл `workflows/ai-agent-requirements-analysis.json`
4. Активируйте workflow кнопкой **Active**

### 3. Настройка Credentials

В настройках workflow укажите следующие credentials:

- **OpenAI API Key**: Для доступа к GPT-4
- **Anthropic API Key**: Для доступа к Claude 3 (опционально)
- **Google API Key**: Для доступа к Gemini (опционально)
- **Qdrant API Key**: Для векторной базы данных (опционально)

### 4. Настройка переменных окружения

Создайте файл `.env` в корне проекта:

```bash
# AI Models
OPENAI_API_KEY=your-openai-key
ANTHROPIC_API_KEY=your-anthropic-key
GOOGLE_API_KEY=your-google-key

# Qdrant Vector DB
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=your-qdrant-key

# n8n Settings
N8N_HOST=localhost
N8N_PORT=5678
N8N_PROTOCOL=http
WEBHOOK_URL=http://localhost:5678/webhook
```

### 5. Запуск Qdrant (векторная база данных)

```bash
docker run -d -p 6333:6333 --name qdrant qdrant/qdrant
```

### 6. Тестирование

Отправьте POST запрос на webhook:

```bash
curl -X POST http://localhost:5678/webhook/analyze-document \
  -H "Content-Type: multipart/form-data" \
  -F "file=@requirements.docx" \
  -F "user_role=Архитектор"
```

Или используйте веб-интерфейс n8n для тестирования webhook.

## 🏗 Архитектура

Проект использует событийно-ориентированную архитектуру на базе n8n:

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Webhook   │────▶│ Parser Node  │────▶│Decomposer   │
│   (API)     │     │  (Python)    │     │  (AI/LLM)   │
└─────────────┘     └──────────────┘     └─────────────┘
                                              │
              ┌───────────────────────────────┼───────────────┐
              ▼                               ▼               ▼
       ┌────────────┐                 ┌────────────┐  ┌────────────┐
       │ Classifier │                 │ RAG Search │  │ RAG Save   │
       │  (AI/LLM)  │                 │  (Vector)  │  │  (Vector)  │
       └────────────┘                 └────────────┘  └────────────┘
              │                               │               │
              └───────────────────────────────┼───────────────┘
                                              ▼
                                       ┌────────────┐
                                       │   Report   │
                                       │  Generator │
                                       └────────────┘
                                              │
                                              ▼
                                       ┌────────────┐
                                       │  Response  │
                                       │  (JSON)    │
                                       └────────────┘
```

### Компоненты Workflow

1. **Webhook Trigger**: Принимает документы через REST API
2. **Document Parser**: Python Code Node для парсинга файлов
3. **AI Decomposer**: LLM node для декомпозиции на атомарные требования
4. **Executor Classifier**: LLM node для классификации исполнителей
5. **RAG Search**: HTTP Request node для поиска в векторной базе
6. **RAG Storage**: HTTP Request node для сохранения в векторную базу
7. **Report Generator**: Формирует итоговый отчет
8. **Response Node**: Возвращает результат клиенту

## 📂 Структура проекта

```
AIAgent_aov_Doc_n8n/
├── workflows/                    # n8n workflow файлы
│   ├── ai-agent-requirements-analysis.json    # Основной workflow
│   ├── ai-agent-rag-search.json               # RAG поиск
│   └── ai-agent-document-parser.json          # Парсер документов
├── nodes/                        # Кастомные n8n nodes
│   ├── DocumentParser.node.js    # Node для парсинга
│   ├── RequirementsDecomposer.node.js  # Node для декомпозиции
│   └── ExecutorClassifier.node.js      # Node для классификации
├── scripts/                      # Вспомогательные скрипты
│   ├── setup-credentials.js      # Настройка credentials
│   └── test-webhook.sh           # Тестовый скрипт
├── docs/                         # Документация
│   ├── WORKFLOW_GUIDE.md         # Руководство по workflow
│   └── CUSTOM_NODES.md           # Создание кастомных nodes
├── .env.example                  # Шаблон переменных окружения
└── README.md                     # Этот файл
```

## 🔧 Кастомные Nodes

Проект включает кастомные n8n nodes для специфических задач:

### DocumentParser Node
Парсит документы различных форматов (.docx, .txt, .pdf, изображения с OCR).

### RequirementsDecomposer Node
Использует LLM для декомпозиции документа на атомарные требования.

### ExecutorClassifier Node
Классифицирует требования по исполнителям (Архитектор, Разработчик, DevOps и т.д.).

Инструкция по установке кастомных nodes находится в `docs/CUSTOM_NODES.md`.

## 📄 Интеграции

Workflow поддерживает интеграцию с:

- **AI Модели**: OpenAI, Anthropic, Google Gemini, Ollama (Local LLM)
- **Векторные БД**: Qdrant, ChromaDB, Pinecone, Weaviate
- **Хранилища**: S3, Google Drive, Dropbox
- **Коммуникации**: Slack, Email, Telegram, Microsoft Teams
- **Базы данных**: PostgreSQL, MySQL, MongoDB
- **Таблицы**: Google Sheets, Airtable

## 🔐 Безопасность

- Работа только во внутреннем контуре (NFR-01)
- Ролевой доступ через webhook headers
- Хранение секретов в n8n Credentials
- HTTPS поддержка через reverse proxy (nginx)

## 🎯 Примеры использования

### 1. Анализ технического задания

```json
{
  "file": "technical-spec.docx",
  "user_role": "Архитектор",
  "save_to_rag": true
}
```

### 2. Поиск похожих требований

```json
{
  "query": "Система должна поддерживать аутентификацию через OAuth2",
  "threshold": 0.7
}
```

### 3. Массовая обработка документов

Используйте n8n Schedule Trigger для автоматической обработки документов из папки.

## 📖 Документация

- [Руководство по workflow](docs/WORKFLOW_GUIDE.md)
- [Создание кастомных nodes](docs/CUSTOM_NODES.md)
- [Интеграция с Qdrant](docs/QDRANT_INTEGRATION.md)
- [Настройка AI моделей](docs/AI_MODELS_SETUP.md)

## 🆚 Сравнение с оригинальной версией

| Функция | Оригинальная (FastAPI) | n8n Версия |
|---------|----------------------|------------|
| API | REST (FastAPI) | Webhook + REST |
| UI | Streamlit/React | n8n Editor + любой фронтенд |
| Логика | Python код | Visual Workflow + Code Nodes |
| Масштабирование | Manual | n8n Queue Mode |
| Интеграции | Ручная разработка | 350+ готовых коннекторов |
| Мониторинг | Логи | n8n Executions + Logs |
| Очереди задач | Redis/Celery | n8n Built-in Queue |

## 📄 Лицензия

MIT License.

## 💡 Советы по использованию

1. **Production режим**: Используйте n8n в queue mode с Redis для масштабирования
2. **Версионирование**: Экспортируйте workflow в Git после изменений
3. **Тестирование**: Используйте n8n Manual Execute для отладки отдельных узлов
4. **Мониторинг**: Настройте алерты на failed executions через Email/Slack
5. **Backup**: Регулярно делайте backup n8n данных (~/.n8n)

## 🤝 Поддержка

Для вопросов и предложений создавайте Issues в репозитории.

---

**Автор**: Adapted from AIAgent_aov_Doc by @aov1983  
**n8n Adaptation**: Полная переработка под платформу n8n
