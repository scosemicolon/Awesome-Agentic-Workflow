<!-- Original Repository Metadata
Repository: FiboLLM
URL: https://github.com/FiboLLM/FiboLLM
Stars: 65
Language: Python
Description: Fibo is a cutting-edge framework designed to build and deploy AI agents that seamlessly integrate automated task execution with interactive chat capabilities.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-08-01 05:34:09
-->

# Fimo: Framework Intelligent Behavior Operations (FiboLL) (0⭐)

## 🌐 Repository Link  
https://gh/FiboLF/FiboFF

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities  
- **Other relevant categories:** Human-in-The-Loop  

## 📘 Description  
Fibo (Framework for Intelligent Behaviour and Operations) is a comprehensive framework designed for building and deploying AI agents capable of executing automated tasks while integrating interactive chat features. The framework utilizes a microservice architecture and relies on MongoDB for data persistence. Key features include support for Retrieval-Augmented Generation (RAG), Human-in-Loop (HITL) interactions, Chain-of-Thought (COT) reasoning, document parsing, and advanced workflow management. The project includes a frontend with enhanced visualization tools and supports integration with external APIs such as WolframAlpha, Google Knowledge Graph and image generation models.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
The Fibo framework employs a **microservices-based architecture**, enabling modular design and scalability. It integrates several key components:

- **Retrieval Augmented Generation**: Supports RAG via a dedicated Retrieval task that fetches relevant data chunks from a DataCluster.
- **Human-in-the Loop (HIL)**: Enables pause points in workflows where user interaction is required.
- Chain-of-Thought (Cot): Implements COT by adding [analysis]-tagged prompts to allow agents to reason step-by-step.
- Document Parsing: Uses [fibsDocument] tags to parse documents into system prompts for improved response structuring.
- Node Flow Logic: Tasks are composed of executable nodes, forming complex workflows.
- Redis Queue System: Manages concurrent task execution using a Redis-backed queue.
- Text Management: Includes text splitters (recursive, semantic) and a message pruner to manage context length constraints.
- Encryption: Reference objects are encrypted for security.
- Threads: Chats now support message threads for managing multiple sub-conversations within a single session.

The framework provides a full-stack solution combining backend services, frontend interfaces, and API integrations for flexible AI agent development.

## ✅ How to use  
To use Fibo, follow these steps:

### Installation
1. Clone the repository:
```bash
git clone https://gh.com/Fibollm/Fibol
cd Fibol
```

2. Set up dependencies:
```json
{
  "dependencies": {
    "mongodb": "^4.6.0",
    "redis": "^3.6.x"
  }
}
```

3. Initialize the database:
```shell
npm run init-db
```
> Note: Updating to newer versions may require reinitializing the database due to schema changes.

### Usage Examples
- Create a new task with a retrieval component:
```javascript
const task = new Task({
  name: 'Retrieve Information',
  type: 'retrieval',
  dataCluster: 'knowledge-base'
});
task.save();
```

- Implement a human-in-the loop checkpoint:
```typescript
task.addCheckpoint('user-review', {
  condition: 'node-reached',
  action: 'prompt-user'
});
```

### API Integration
- Access external APIs like Wolframalpha or Pixart:
```python
import requests

response = requests.get(
  'http://api.wolframalpha.com/v2/query?',
  params={'input': 'solve x^2 + 2x + 1 = 0'}
)
print(response.json())
```

## 🖋️ Citation  
No citation information was provided in the repository.