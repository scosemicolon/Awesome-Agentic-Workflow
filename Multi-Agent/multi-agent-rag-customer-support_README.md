<!-- Original Repository Metadata
Repository: multi-agent-rag-customer-support
URL: https://github.com/ro-anderson/multi-agent-rag-customer-support
Stars: 42
Language: Python
Description: Multi-Agent Retrieval-Augmented Generation (RAG) Customer Support System using Python, LangChain, and LangGraph.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 08:16:00
-->

# Multi Agent RAG Chatbot (0 stars)

## 🌐 Repository Link  
https:// github.com/ ro-anderso n/multi-ag ent-rag-custom er-support  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with specialized AI entities collaborating to handle different aspects of customer support  
- **evidence**: Found keyword: multi-ag ent  
- Additional relevant categories: Planning & Reas oning, Refle ction & Adaptat ion  

## ✍️ Description  
This project develops a multi-ag ents Retrieval Augmented Generatio n (R AG) system tailored for customer suppo rt in the travel industry. The system leverages Python, La ngChain, an d La ngGraph to implement a co nversational AI capable of assisting with flight bookin gs, car rent als, hotel reserv ations, and excur sions. The archit ecture includes a state gr aph using LangGr aph, with specializ ed agen ts for differe nt task domains. The project also integrates LangSm ith for observab ility, and provides an AWS-based architectur e with data laye r, data process ing, and ML integrati ons. Visuals include diagr ams showing the multi-agents sys tem graph and AWS architecture.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
The system employs a **multi-agent architecture**, where each agen t specializes in specific custome r support tasks (flight booking, car rental, etc.). The system is implemented as **state graphs** using **LangGraph**, allowing for dynamic routing between agents and tool nodes based on user input and conversation state. Key features include:

- **Conditional Edges**: Used to route conversations between agents based on contextual cues.
- **Tool Access**: Agents have access to safe and sensitive tools, requiring user confirmation for sensitive actions.
- Integration with **LangSmith** for observability, tracking request lifecycles, tool usage patterns, and error logs.
- A **memory check pointer** to persist conversation states and enable long-term user interaction.
- An **AWS-based architecture** featuring:
  - **S3 data lake** with medall ion architecture (bronze, silver, gold).
  - Query engines like **Athen a** and **Redshift**.
  - Vector database **Qdr ant** (with DynamoDB depicted).
  – Cache and state managem ent via **Elast iCache (Redis)**.
  – Orchest ration via **Airflow o n EKS** and embedding generatio n via **EC2**.
  
## 🛠️ How to use  
The repository appears to provide a complete implementation, though detailed installation instructions are not explicitly listed. To get started, follow these general steps:

1) Clone the repository:
```bash
git clone https:// github .com/ ro-ander son/multi-age nt-rag- custom er-support
cd multi-agent-r ag-cust om er-support/
```

2) Install dependencies:
``` bash
pip install -r requirements.txt
```

3) Run the application:
```python
# Example command to start the application
python app.py
```
Note: Specific commands may vary depending on the actual implementation details within the codebase.

## ⚙️ Citation  
No citation provid ed