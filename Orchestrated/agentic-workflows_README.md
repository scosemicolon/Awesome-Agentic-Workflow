<!-- Original Repository Metadata
Repository: agentic-workflows
URL: https://github.com/pwnk77/agentic-workflows
Stars: 39
Language: Shell
Description: copy of all useful agentic workflow configs
Primary Category: Orchestrated
All Categories: Orchestrated
Summarized on: 2025-08-01 08:37:24
-->

# ProductsMonorepo Agentic Workflows System (0⭐)

## 🌐 Repository Link  
https:// github.com/Lukas3100/agentc-workflows  

## 🧩 Category  
**PrimaryCategory: Orchstrated**  
- Systems that implement workflow orchestration, task coordination, and process automation  
- **evidence**: Found keyword: orchestrate  

## ✍️ Description  
This repository contains a comprehensive monorepository for building agentic workflows with a focus on chatbot systems. It integrates multiple services including a WhatsApp service, product recommendation agents, a web frontend, data scrapers, and orchestration tools like BullMQ and QDrant for efficient processing and retrieval of information. The system supports both local development environments and scalable deployments using Docker and cloud platforms.

## 📘 Paper Source  
No paper sources mentioned  

## 🔧 Method / Approach  
The system employs a **microservices architecture** with several key components:  
- A **WhatsApp service** handles incoming messages via webhooks and routes them to an agent service through **BullMQ** queues.  
- The **product recommendation agent** utilizes **LangChain** for processing natural language queries and **Qdrant** for vector-based search capabilities.  
It runs in **cluster mode withPM2**, enabling multi-core utilization.  
The **frontend** provides a **Next.js/Taiwind UI** for user interaction and session management.  
A **scraper service** extracts product data from various sources, which can be scheduled or executed on-demand.  
**Workflow orchestration** is managed through Bull MQ for distributed task management, while **Supabase** stores workflow states for persistence and monitoring.  
Redis serves as the central message broker for inter-service communication.

## 💡 How toUse  
### Installation & Setup  
1. Cloning the repo:  
   ```bash
   git clone https:/github.com/lukas-3010/agentc-workflow.git
   cd agentic-workflow
   ```
2. Installing dependencies:  
    ```bash  
    pnpm install  
    ```
3. Creating environment files:  
     ```bash   
     cp apps/.../.env.exampl apps/....env  
     ```

### Development Mode  
Run individual services:  
```bash  
pnpm -f @products-mono... dev  
```

For the Products Agent in cluster:  
```
pnpm f @products... start: pm2  
``

Frontend development:  
`pnpm ... dev`  

### Testing Infrastructure  
Verify Redis/BullMQ:  
1) Start Redis:  
  ```bash    
  docker compose up -redis -d  
  ```
2) Run tests:  
 `pnpm run test-queues`  

Seed data into Qdrants:  
 ```bash     
 pnpm run seed  
 ```

Docker deployment:  
 ```
 docker-compose up –d  
 ``

## ⚙️ Citation  
No citation information provided