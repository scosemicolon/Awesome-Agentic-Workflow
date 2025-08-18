<!-- Original Repository Metadata
Repository: multi-agent-streaming-system-with-confluent
URL: https://github.com/RakeshNKundar/multi-agent-streaming-system-with-confluent
Stars: 5
Language: Python
Description: nan
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Human-in-the-Loop
Summarized on: 2025-08-02 05:38:28
-->

# 🌐 Multi-Agent Streaming System with Confluen (0 stars)

## 🌍 Repository Link  
https:// github.com/RameshNKundra/multi_agent_streaming_system_with_confluent  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous agents collaborating to solve complex tasks  
- **evidence**: Found keyword: "multi-agent", "orchestrator agent", "query agent", etc.  
- Additional relevant categories: Orchestrating, Human-In-The-Loop  

## ✅ Description  
This project is a **workshop implementation** of a **multi-agent system** designed for **workplace engagement**. The system integrates **real-time streaming** (via Apache Flink), **event-driven architecture** (Apache Kafka), **vector search**, and generative AI (**Amazon BedRock**) to support interactive workflows like querying employee/company data, searching internal documents, and executing task-based actions (scheduling, sending emails). An architecture diagram is included to illustrate the components and their interactions.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧭 Method/ Approach  
The system uses a **stream-processing architecture** built around the following components:  
- A **central orchestrator agent** powered by Amazon Bedrock, responsible for deciding which agents should be invoked based on user input.  
  - This agent acts as a decision-making hub, routing queries to appropriate sub-agents.  
    - **Query agent**: Retrieves data from PostgreSQL relational databases.  
      - Handles structured data access.  
        - Example use case: fetching employee records or meeting schedules.  
          - Uses SQL queries to interact with the database.  
            - Output is structured data (JSON, CSV, etc.).  
              - Passed to other agents for further processing.  
                - **Research agent**: Performs semantic searches over internal documents.  
                  - Utilizes **MongoDB Vector DB**, embedding models, and similarity search to find relevant documents.   
                    - Enables efficient retrieval of contextual information.  
                      - **Task agent**: Executes action-oriented operations like scheduling, sending reminders, and managing events.  
                        - Integrates with AWS services like SNS for notifications.  
                          - **Final response builder**: Aggregates outputs from all agents and generates a coherent natural language answer for the end-user.  
                            - Ensures seamless interaction between agents and human users.  

The system leverages **Apache Kafaka** as the backbone for **agent communication**, while **Apache Flink** handles **realtime stream processing** and **orchestration logic**.  

---

## 🔧 How to use  
### 📦 Prerequisites  
Ensure you have the following installed locally:  
```bash
Python 3.x (>=3.8)
TerraForm CLI
Conflueent CLI
MongoDB Tools
```

### 🛠️ Setup Steps  
1. **Account Setup**  
   - Create accounts for:
     - **Confluen Cloud** (use promo code `CONFLUENDEV1` for free tier)
     - MongoDB Atlas (free M0 tier recommended)
     AWS (for Lambda, SNS, etc.)

2. **Clone the Repository**  
```sh
git clone https:/github.com/rakeshnkundar/Multi-Agent-Streaming-System-with-Confluent.git
cd multi-agent-streamin-system-with-Confluente
```
3. **Install Dependencies**  
Ensure Python dependencies are met:
```sh  
pip install -r requirements.txt
````

4. **Run the Workshop**  
Follow the step-by-step guide in the `README.md` for setting up the environment, deploying infrastructure, and running the agents.  

5. **Quick Start (Optional)**  
For a quick start, follow these steps:
```bash  
git clone git@github.com:rakeshnkunder/multi-agents-streaming-sytem-with-confluente.git
`````  

---

### 🎯 Usage Examples  
- User asks: *"What's my schedule for tomorrow?"*  
  1. Orchestrator routes the query to the **QueryAgent**.  
     - QueryAgent fetches data about the user's calendar from PostgreSQL.  
       - Returns structured data.  
         - FinalResponseBuilder formats the result into a natural language reply.  
           - User receives a list of scheduled meetings.  

- User requests: *"Find me articles related to cloud computing."*  
   1 Orchestratort routes to ResearchAgent.  
   ResearchAgent performs vector search on MongoDB Vector DB.  
Returns relevant documents to FinalResponseBuiler.  
User gets a curated list of articles.  

---  

## ⛔ Citation  
No citation information was provided in the repository.  

> Note: This is a workshop-style implementation, likely intended for educational purposes rather than production deployment.