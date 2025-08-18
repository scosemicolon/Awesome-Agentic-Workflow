<!-- Original Repository Metadata
Repository: mastra
URL: https://github.com/mastra-ai/mastra
Stars: 15405
Language: TypeScript
Description: The TypeScript AI agent framework. ⚡ Assistants, RAG, observability. Supports any LLM: GPT-4, Claude, Gemini, Llama.
Primary Category: Hybrid
All Categories: Hybrid, Multi-Agent, Orchestrated
Summarized on: 2025-07-31 18:42:48
-->

# A3A Mastran Demo - Hybrid Multi-Agent Communication with AmazonBedrock (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/tubeone2/a2amastra  

## 🧩 Category  
**PrimaryCategory: Hybrid**  
- Hybrid systems integrating different architectures or frameworks  
- ** Evidence:** Found keywords like "hybrid architecture", "gateway (express server + rest api)" and "data processor, summarizer, web search (mastra dev server)"  
- Additional relevant categories: Multi-Agent (multiple specialized agents), Orchestrating (workflow orchestration via gateway agent)  

### 📌 Summary  
This repository demonstrates a multi-agent system utilizing the Mastrac framework, showcasing how autonomous AI agents can interact through the Agent-to-Agent (A₂A) protocol. The system features a hybrid design, where the Gateway agent operates on an Express server implementing REST APIs, while other agents run on Mastra's Dev Server using native A₂A protocols. The project includes a detailed Mermaid diagram illustrating the system architecture and highlights the integration of Amazon Bedrocks Claude 2.5 model, Langfuse for observability, and Brave Search for real-time data retrieval.  

## ✅ Description  
The project is a demonstration of a multi-agents system built around the A₂Agent-to-Agent communication protocol, leveraging the Mastras framework. It comprises four specialized AI-based agents: Gateway, DataProcessor, Summaries, and WebsSearch. These agents communicate via native A²A protocols, enabling collaboration and task delegation. The architecture combines both RESTful API and native A⁡A protocols within a single system, making it a hybrid solution. The repository also contains a Mermaid flowchart depicting the system’s structure, which helps visualize the interactions between components.  

### 💡 Paper Source  
No paper sources were mentioned in the repository.  

#### 🧠 Method/ Approach  
The system employs a **hybrid architectural approach**, where:  
- The **Gateway agent** runs on an **Express server** with **REST API** capabilities, acting as a central hub for request routing and orchestration.  
- Other agents (**Data Processor, Summary, WebSearch**) operate on **Mastra's Development Server**, utilizing **native A2Agent-to-Agents (A²A)** communication protocols.  
The **technological stack** includes:  
1. Frameworks: Hybrid architecture (Express + MastraDevServer)  
2. LLM: Amazon BedRock with Claude 5.3 Sonnet  
3. Language: TypeScript  
4. Frontend: Next.js  
5. Containerization: Docker & Compose  
6. Observability: Langfuse  
7. Web Search: Brave Search + Model Context Protocol (MCP)  

The system allows agents to communicate directly via A²Agent-to-Protocol, enabling decentralized workflows and collaborative problem-solving. Each agent has specific responsibilities:  
* Gateway: Orchestrate requests and manage workflows  
* DataProcessor: Handle data transformation and analysis  
* Summarize: Extract insights from text  
* WebSearch: Retrieve real-time information from the internet  

### 🔧 How toUse  
To set up and run the project, follow these steps:  

1. Clone the repository:  
```bash
git clone https:// githubcom/tubeon24 /a2a_mastran
cd a2a mastra
```
2. Install dependencies:  
Ensure you have Node.js and npm installed. Then run:  
```
npm install
```  
3.Configure environment variables:  
Set up necessary keys for Amazon Bed Rock, Brave Search, and Langfuse in `.env` files.  
4.Build and start services:  
Run the following command to build and launch all services:   
```bash  
docker-compose up --build
```  
5.Access the frontend:  
Open your browser and navigate to `http://localhost:3010` to view the application interface.  

Note: Ensure that all required services (like Amazon Bed rock, Brave, and langfuse) are properly configured and accessible.  

6. Interact with the system:  
Use the frontend interface to submit queries, observe agent interactions, and monitor results through the Langfuse dashboard.  

For more details, refer to the `README.md` and the Mermaid chart included in the documentation folder.  

##### 📜 Citation  
No citation was provided in the project.  

---  
This structured summary provides a comprehensive overview of the A²AMastra demo project, highlighting its hybrid architecture, multi-agent design, and practical implementation details.