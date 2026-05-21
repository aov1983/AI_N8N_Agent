# Создание кастомных n8n nodes

Это руководство описывает процесс создания кастомных nodes для специфических задач AI агента.

## Зачем нужны кастомные nodes?

Хотя n8n предоставляет множество встроенных nodes, для специфических задач (парсинг документов, декомпозиция требований, классификация исполнителей) могут потребоваться кастомные решения.

## Типы кастомизации

### 1. Code Node (Рекомендуется)

Простейший способ - использование Code Node с JavaScript/Python кодом.

**Преимущества:**
- Не требует компиляции
- Быстрое прототипирование
- Легкая отладка

**Пример Code Node для парсинга DOCX:**

```javascript
const mammoth = require('mammoth');

async function parseDocx(buffer) {
  const result = await mammoth.extractRawText({ buffer });
  return {
    success: true,
    content: result.value,
    warnings: result.messages
  };
}

const items = $input.all();
const results = [];

for (const item of items) {
  const fileData = item.json.file;
  const buffer = Buffer.from(fileData.data, 'base64');
  const parsed = await parseDocx(buffer);
  
  results.push({
    json: {
      ...parsed,
      fileName: fileData.fileName
    }
  });
}

return results;
```

### 2. Function Node

Для простых преобразований данных используйте Function Node.

**Пример:**

```javascript
// Преобразование текста в верхний регистр
item.json.content = item.json.content.toUpperCase();
return item;
```

### 3. Кастомный npm пакет (Продвинутый)

Для сложных случаев можно создать полноценный npm пакет.

## Структура кастомного node пакета

```
n8n-nodes-ai-agent/
├── package.json
├── .eslintrc.js
├── tsconfig.json
├── nodes/
│   ├── DocumentParser.node.ts
│   ├── RequirementsDecomposer.node.ts
│   └── ExecutorClassifier.node.ts
├── index.js
└── README.md
```

## Пример: DocumentParser Node

### package.json

```json
{
  "name": "n8n-nodes-ai-agent",
  "version": "1.0.0",
  "description": "Custom n8n nodes for AI Agent",
  "main": "index.js",
  "scripts": {
    "build": "tsc",
    "test": "jest"
  },
  "keywords": ["n8n", "custom-node", "ai"],
  "author": "Your Name",
  "license": "MIT",
  "dependencies": {
    "mammoth": "^1.6.0",
    "pdf-parse": "^1.1.1",
    "tesseract.js": "^4.1.1"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.0.0",
    "n8n-workflow": "^1.0.0"
  },
  "n8n": {
    "nodes": [
      "n8n-nodes-ai-agent.DocumentParser",
      "n8n-nodes-ai-agent.RequirementsDecomposer"
    ]
  }
}
```

### DocumentParser.node.ts

```typescript
import {
  IExecuteFunctions,
  INodeExecutionData,
  INodeType,
  INodeTypeDescription,
} from 'n8n-workflow';

import * as mammoth from 'mammoth';
import * as pdfParse from 'pdf-parse';

export class DocumentParser implements INodeType {
  description: INodeTypeDescription = {
    displayName: 'Document Parser',
    name: 'documentParser',
    icon: 'fa:file',
    group: ['transform'],
    version: 1,
    subtitle: '={{$parameter["operation"]}}',
    description: 'Parse documents in various formats',
    defaults: {
      name: 'Document Parser',
    },
    inputs: ['main'],
    outputs: ['main'],
    properties: [
      {
        displayName: 'Operation',
        name: 'operation',
        type: 'options',
        noDataExpression: true,
        options: [
          {
            name: 'Parse DOCX',
            value: 'parseDocx',
          },
          {
            name: 'Parse PDF',
            value: 'parsePdf',
          },
          {
            name: 'Parse TXT',
            value: 'parseTxt',
          },
        ],
        default: 'parseDocx',
      },
      {
        displayName: 'Input Data Field',
        name: 'inputField',
        type: 'string',
        default: 'file',
        description: 'Name of the field containing the file data',
      },
    ],
  };

  async execute(this: IExecuteFunctions): Promise<INodeExecutionData[][]> {
    const items = this.getInputData();
    const operation = this.getNodeParameter('operation', 0) as string;
    const inputField = this.getNodeParameter('inputField', 0) as string;

    const returnData: INodeExecutionData[] = [];

    for (let i = 0; i < items.length; i++) {
      try {
        const item = items[i];
        const fileData = item.json[inputField] as any;
        
        let result: any = {};

        if (operation === 'parseDocx') {
          const buffer = Buffer.from(fileData.data, 'base64');
          const extractResult = await mammoth.extractRawText({ buffer });
          result = {
            success: true,
            content: extractResult.value,
            warnings: extractResult.messages,
            fileName: fileData.fileName,
          };
        } else if (operation === 'parsePdf') {
          const buffer = Buffer.from(fileData.data, 'base64');
          const pdfData = await pdfParse(buffer);
          result = {
            success: true,
            content: pdfData.text,
            pages: pdfData.numpages,
            fileName: fileData.fileName,
          };
        } else if (operation === 'parseTxt') {
          const content = Buffer.from(fileData.data, 'base64').toString('utf-8');
          result = {
            success: true,
            content: content,
            fileName: fileData.fileName,
          };
        }

        returnData.push({
          json: result,
          pairedItem: { item: i },
        });
      } catch (error) {
        returnData.push({
          json: {
            error: error.message,
            success: false,
          },
          pairedItem: { item: i },
        });
      }
    }

    return [returnData];
  }
}
```

## Установка кастомных nodes

### Локальная установка (Development)

1. Клонируйте репозиторий с nodes:
```bash
git clone https://github.com/your-org/n8n-nodes-ai-agent.git
cd n8n-nodes-ai-agent
npm install
npm run build
```

2. Создайте symlink в директории n8n:
```bash
ln -s /path/to/n8n-nodes-ai-agent ~/.n8n/custom/n8n-nodes-ai-agent
```

3. Перезапустите n8n:
```bash
n8n start
```

### Docker установка

Создайте Dockerfile с кастомными nodes:

```dockerfile
FROM n8n/n8n:latest

USER root

# Install custom nodes
RUN npm install -g n8n-nodes-ai-agent

USER node

EXPOSE 5678
```

Соберите и запустите:

```bash
docker build -t n8n-custom .
docker run -it --rm -p 5678:5678 n8n-custom
```

### Cloud установка

Для n8n.cloud свяжитесь с поддержкой для установки кастомных nodes.

## Тестирование кастомных nodes

### Unit тесты

```typescript
// nodes/DocumentParser.test.ts
import { DocumentParser } from './DocumentParser.node';

describe('DocumentParser', () => {
  it('should parse DOCX file', async () => {
    const node = new DocumentParser();
    // Test implementation
  });
});
```

### Integration тесты

1. Импортируйте workflow с кастомным node
2. Запустите Manual Execute
3. Проверьте выходные данные

## Отладка

### Логирование

Используйте `this.helpers.logger` для логирования:

```typescript
this.helpers.logger.debug('Parsing document:', fileName);
this.helpers.logger.error('Parse failed:', error.message);
```

### Debug режим

Запустите n8n с debug флагом:

```bash
N8N_LOG_LEVEL=debug n8n start
```

## Публикация на npm

1. Убедитесь, что package.json содержит поле `n8n`
2. Залогиньтесь в npm:
```bash
npm login
```

3. Опубликуйте пакет:
```bash
npm publish
```

4. Пользователи смогут установить через:
```bash
npm install n8n-nodes-ai-agent
```

## Best Practices

### 1. Обработка ошибок

Всегда оборачивайте код в try-catch:

```typescript
try {
  // Your code
} catch (error) {
  returnData.push({
    json: { error: error.message },
  });
}
```

### 2. Валидация входных данных

Проверяйте наличие требуемых полей:

```typescript
if (!fileData || !fileData.data) {
  throw new Error('File data is required');
}
```

### 3. Документация

Добавьте подробное описание в `description`:

```typescript
description: {
  displayName: 'Document Parser',
  description: 'Parses documents in DOCX, PDF, TXT formats and extracts text content',
  // ...
}
```

### 4. Типизация

Используйте TypeScript для лучшей типизации:

```typescript
interface ParseResult {
  success: boolean;
  content: string;
  fileName: string;
  warnings?: string[];
}
```

### 5. Производительность

Для больших файлов используйте стриминг:

```typescript
const stream = mammoth.extractRawText({ path: filePath });
```

## Примеры использования

### Парсинг большого документа

```javascript
// Code Node
const chunks = [];
const stream = require('stream');

async function parseLargeDocx(buffer) {
  const result = await mammoth.extractRawText({ buffer });
  return result.value.split(/\n\s*\n/); // Split by paragraphs
}
```

### OCR изображений

```javascript
const Tesseract = require('tesseract.js');

async function ocrImage(imageBuffer) {
  const { data: { text } } = await Tesseract.recognize(
    imageBuffer,
    'rus+eng',
    { logger: m => console.log(m) }
  );
  return text;
}
```

## Ресурсы

- [n8n Custom Nodes Documentation](https://docs.n8n.io/creating-nodes/)
- [n8n Workflow API](https://docs.n8n.io/hosting/setup/variables/#environment-variables)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
