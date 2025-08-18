<!-- Original Repository Metadata
Repository: a2a_mastra
URL: https://github.com/tubone24/a2a_mastra
Stars: 7
Language: TypeScript
Description: A2A Mastra Demo - Multi-Agent System with Amazon Bedrock
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid, Orchestrated
Summarized on: 2025-08-02 00:44:56
-->

# A3A Mastran Demo - Hybrid Multi-Agent Communication with AmazonBedrock (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/tubeone2/a2amastra  

## 🧩 Category  
**PrimaryCategory: Hybrid**  
- Hybrid architectures combining different frameworks or technologies  
- ** Evidence:** Found keywords:"hybrid", "gateway (express server + rest api)", "mastra dev server"  
- Additional relevant categories: Multi-Agent,System Orchestration  

## 💡 Description  
This repository demonstrates a multi-agent system implementing the Agent-to-Agent (A²A) protocol using Mastra, showcasing how autonomous AI agents can collaborate through specialized roles. The system features a hybrid architectural design where the Gateway agent operates on an Express server, while other agents run on Mastra's Dev Server using native A²A protocols. It includes a detailed Mermaid diagram illustrating the system's architecture, highlighting communication between agents, integration with Amazon_bedrock, and observability tools like Langfuse.  

## ✍️ Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧠 Method / Approach  
The project employs a **hybrid architecture**, integrating two distinct components:  
- A **Gateway agent** built on **Express.js** with **REST API** endpoints, acting as a central hub for request routing and orchestration.  
- Three **remote agents** (Data Processor, Summary, and Search) running on **Mastra's native stack** with support for **A²Agent protocol**, enabling direct peer-to-peer communication.  

Key technologies include:  
1. LLMs: **Amazon Bedrocks Claude 2.0 Sonnet**  
2. Frameworks: TypeScript, **Next.js** frontend, **Docker & Docker-compose** for containerization  
3. Observability: **Langfuse** for tracing and monitoring  
4. Web search: **Brave search API** integrated with **MCP (Model context protocol)**  

The system is designed to demonstrate **agent collaboration**, **task delegation**, and **real-time data processing** across distributed agents.  

#### 🧾 Key Components  
- Gateway Agent: Manages incoming requests and routes them to appropriate remote agents  
- Data Processor Agent: Handles raw data transformation and analysis  
- Summarize Agent: Extracts insights from processed data  
- Web Search Agent: Retrieves real-time information from external sources  

## ⚙️ How toUse  
To set up and run the demo:  
### Prerequisites  
- Node.js (v18+)  
- Docker & docker-compose  
- AWS credentials configured for Amazon Bedrook access  

### Installation Steps  
1.Clone the repository:  
```bash
git clone https:// githubcom/tubeon24/A2A_mastra.git
cd a2a_mastran
```
2.Build and start containers:  
 ```bash
docker-compose build
docker compose up
```  
3.Access the frontend at http://localhost:3010 (assuming default ports).  

### Usage Examples  
- Send a query to the Gateway API endpoint `/api/gw/...` to trigger agent workflows.  
Example:  
POST `http://localhost:/api/gateways/search` with JSON payload containing search terms.  

For more details, refer to the `README.md` and the Mermaid architecture diagram included in the repo.  

Note: Ensure all dependencies are installed and environment variables (like AWS keys) are properly configured before starting the application.  

 ## 📜 Citation  
No citation information was provided in the repository.  

---  
*Note: The repository name appears to have minor typos ("tubone" instead of "tubeone") and may need verification.*