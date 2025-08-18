<!-- Original Repository Metadata
Repository: nijika
URL: https://github.com/nijika-ai/nijika
Stars: 10
Language: Python
Description: A dynamic, industry-agnostic AI agent framework designed for seamless integration across multiple AI providers and models.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Orchestrated, Tool Integration
Summarized on: 2025-08-01 21:16:23
-->

# Nihika AI Assistant Framework (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/nihika- ai/nihoka  

## 🎯 Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities  
- **evidence**: Found keyword: planning  
- Additional relevant categories: Orchestraged, Tool integration  

## 💡 Description  
Nihika is an AI agent frameworks designed for multi-provider integration, offering features such as workflow management, tool integration, RAGE capabilities, and advanced planning algorithms. The framework includes a visual workflow designer, extensible tool systems, and support for multiple AI platforms like OpenAI and Anthropic. It also provides industry-specific applications in finance, health care, e commerce, and education. A diagram titled `nijikaflow.png` illustrates the architecture and flow of the system.  

## ✍️ Paper Source  
No paper sources mentioned  

## ⚙️ Method / Approach  
The framework uses a modular architecture with distinct modules for agents, providers, memory, configuration, workflows, tools, RAE, planning, UI, and examples. It supports multi-provider AI integration through abstraction layers, enabling dynamic model switching, cost optimization, and rate-limiting. The planning module implements multi-step algorithms with self-correction, progress monitoring, and rollback mechanisms. The workflow engine allows for conditional logic, parallel execution, and template-based workflows. The RAG component integrates document retrieval, embedding management, and vector storage.  

The system is built using Python and offers a plugin architecture for extending functionality via built-in and custom tools. It includes a user interface with a dashboard, chat interface, and REST API for interaction.  

Key technical aspects include:  
- Modular design with separation of concerns  
- Abstracted AI provider interfaces  
- Visual workflow design and execution  
- Retrieval-augmented generation (RAG) pipeline  
- Planning and execution monitoring  
- Cross-industry adaptability  

## 👨‍💻 How to use  
To get started, install the package using pip:  
```bash  
pip install nihiaka  
```  

Example usage:  
Create an agent, set up RAG, define a workflow, and execute:  
```
from nihika import agent, workflowengine, rag_system  

agent = agent(name="customer_support_agent", providers=["OpenAI", "Anthropic"], tools=["Email", "Database"])  
rag = rag_system(documents_path="./Knowledge_base", embeddings_provider='OpenAI', vector_store='FAISS')  
workflow = workflowengine.create_workflow([{"step": 'Understand Query', 'tool': 'NLP Processor'}, ...])  
result = agen.execute(query="How to return a Product?", workflow=work_flow, context= rag.get_context())  
```  
Documentation is available at:  
[Getting Started](docs/GettingStarted.md), [API Refrence](docs/APIReference.md), etc.  

For further details, refer to the example directory and documentation files.  

### 📜 Citation  
No citation information provided.