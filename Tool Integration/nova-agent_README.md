<!-- Original Repository Metadata
Repository: nova-agent
URL: https://github.com/kyopark2014/nova-agent
Stars: 14
Language: Python
Description: It shows advanced RAG and 4 design patterns of agentic workflow based on LangChain and LangGraph using Amazon Nova Pro.
Primary Category: Tool Integration
All Categories: Tool Integration, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 17:45:03
-->

# NovaPro 활용하기 (-0 ⌛)

## 📘 Repository Link  
https:// github.com/ kyoparch204/novapro-agent

---

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, tools, or services like AWS, LangChain, and LangGraph  
- **Other relevant categories:** Multi-Agent systems, Reflection and adaptation mechanisms  

---

## ✅ Description  
This repository demonstrates the implementation of a chatbot using the **Nova Pro model**, supporting hybrid retrieval augmented generation (RAG). It explores advanced techniques such as **Corrective-RAG (CRAG)**, **Self-RAG**, and **Self-Corrective RAS** to enhance RAG performance. The project also implements four key agentic workflows: **tool use**, **planning**, **reflection**, and multi-agent cooperation. A diagram illustrates the overall architecture, including components like **OpenSearch**, **Tavilly**, **WebSocket**, **API Gateway**, and AWS Lambda. The system is designed to reduce latency while maintaining high performance through efficient use of Nova Pro's speed and cost advantages.

---

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

---

### 🧠 Method / Approach  
The project leverages the **AWS Nova Pro model** for fast and cost-effective inference. Key architectural components include:

- **Multi-region deployment** for scalability and performance.
- **Open Search** for document retrieval and indexing.
- Tavily for internet search capabilities.
- AWS Lambda and API Gateway for serverless execution and real-time streaming.
- LangChain for implementing chat, hybrid RAG and translation.
- langgraph for managing complex agent workflows, including CRAG and self-correction patterns.

The system uses a **stateful chat flow** where messages are streamed incrementally to clients via WebSockets. The architecture supports both basic chat and enhanced RAG-based responses by incorporating retrieved documents into the response generation process.

---

#### 📦 Implementation Highlights
- Uses `ChatBedrock` with specific parameters for Nova Pro (`model_id="amazon.nova.pro"`).
- Implements **reflection** and **planned execution** within the agent workflow.
- Supports **multi-agent collaborations** for more complex tasks.
- Utilizes **LangChain** and its extensions for building modular and extensible pipelines.

---

---

## 💡 How to use  
To get started, follow these steps:

### 1. Prerequisites
Ensure you have the following installed:
- Python 3.x
- AWS CLI configured with access keys
- Boto3 library for interacting with AWS Bedrock
- Langchain and langgraph libraries

Install dependencies:
```bash
pip install boto3 langchain langgraph
```

---

### 2. Setup
Configure AWS credentials and set up necessary resources:
- Create an AWS BedRock endpoint for NovaPro.
- Set up OpenSearch domain for document storage.
- Configure Tavilly API key for internet searches.
- Deploy API Gateway and Lambda functions for streaming support.

---

> Note: This project requires infrastructure setup and may not run out-of-the-box without proper configuration.

---

##### 3. Example Usage - Basic Chat
```python  
from langchain_core.messages import HumanMessage, AIMessage
from langgraph.agents import AgentExecutor, create_tool_calls_agent
from bedrock import BedrockClient

client = BedrockRuntimeClient()
chat = BedrookChat(model_id="novapro", client=client)

system_prompt = """You are Seo-Yeon, a thoughtful and helpful AI assistant who provides detailed answers based on the given context."""
human_prompt = "{query}"

chain = ChatPromotTemplate.from_messsage([("sys", system_prompt), ("hum", human_prompt)]) | chat

response = chain.run({"query": "What is the capital of France?"})
print(response)
```
---

##### 📈 Example Usage – RAG with Context
```py
from retriever import retrieve_docs
from generator import generate_response

context = retrieve_docs(query)
response = generate_response(context, query)
print(response)  
```

For full implementation details, refer to the complete code in the repository.

---

##

## 🎓 Citation  
No citation information was provided in the README or documentation.