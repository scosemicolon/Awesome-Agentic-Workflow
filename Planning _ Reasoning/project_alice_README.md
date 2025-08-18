<!-- Original Repository Metadata
Repository: project_alice
URL: https://github.com/MarianoMolina/project_alice
Stars: 243
Language: Python
Description: A framework for agentic workflow creation and deployment
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 00:17:43
-->

# Alice : Advanced Language intelligence and Cognitive engine (0 stars)

## 🌐 Repository Link  
https:// github.com/MarioMolina /project_alice  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for planning, logical reasoning, decision-making, and complex task orchestration  
- **evidence**: Keywords such as "cognitive", "workflow", "task execution", "chain-of-think", and "RAG" suggest advanced reasoning capabilities  

## ✍️ Description  
Alice is a comprehensive agentic framework that combines task execution with intelligent chat functionalities. It enables the creation, management, and deployment of AI agents using a microservice-based architecture with support for MongoDB for persistent storage. The system emphasizes flexibility, scalability, and integration with external APIs and tools. Key features include Retrieval-Augmented Generation (RAG), Human-in-The-Loop (HITL) interactions, Chain-of-Thought (COT) reasoning, document parsing, and advanced text processing techniques. The project includes a live preview at [ProjectAlice @ personal domain] (https:// marianomolia.me).

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository metadata.

## 🔧 Method/ Approach  
The project employs a **microservices architecture**, enabling modular and scalable design. Key components include:

- **Task Execution Framework**: Supports complex workflows via node-based logic, allowing tasks to be composed into larger processes.
- **Retrieval Augmented Generation**: Implements RAG using data clusters and embeddings, enhancing model responses with relevant context.
- Chain-of-Thought (Cot): Parses `[analysis]` tags to enable agents to simulate reasoning during response generation.
- Document Parsing: Uses `[aliceDocument`] tags to allow agents to incorporate structured documents into their responses.
- Text Management: Includes recursive and semantic text splitters for efficient chunking and pruning of large texts.
- Redis Queue System: Manages concurrent task execution, improving performance under load.
- Integration with External APIs: Supports WolframAlpha, Google Knowledge Graphs, Pixart image generation, and Bark Tts, among others.
- Security Enhancements: Adds encryption for sensitive reference objects.

## 🛠️ How to use  
To use Alice, follow these steps:

1. **Clone the Repository**:
```bash
git clone https:// github .com /Mariano Molina /project_ alice
```

2. **Set Up Dependencies**:
Ensure you have Node.js, MongoDB, and Redis installed. Install dependencies using npm:
``` bash
npm install
```
3. **Initialize Database**:
Run the initialization script to set up the database schema:
```shell
node init_db.js
````

4. **Start the Application**:
Launch the backend and frontend services:
``` shell
npm run dev
``

5. **Access the Interface**:
Open your browser and navigate to `http://localhost:3000` (or the configured port) to interact with the application.

6. **Use Features**:
Explore the dashboard to manage agents, workflows, and data clusters. Utilize the RAG, HITL, and COT features to enhance agent behavior.

## ⭕ Citation  
No citation information was provided in the repository. For academic use, consider citing the project as a custom framework or reaching out to the author for formal attribution.