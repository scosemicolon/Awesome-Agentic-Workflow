<!-- Original Repository Metadata
Repository: knowledge_aware_agent
URL: https://github.com/commitbyrajat/knowledge_aware_agent
Stars: 6
Language: Python
Description: A high-performance agentic RAG system combining Graphiti's temporal knowledge graphs with LangGraph's multi-agent orchestration to achieve 100x faster retrieval speeds than traditional RAG through intelligent graph-based indexing and parallel agent processing.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-02 02:36:33
-->

# BuildingAgenticRAG:10xFasterRetrievalsUsingGraphitiAndLangGraph(0⭐)

## 🌐 Repository Link  
https:// github.com/ commitbyraja/knowledge Aware Agent  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agentsystems withmultipleAIentitiesworkingtogether  
- ** Evidence**:Foundkeywords:multi-agent,orchestration,agent-controller  
- Additionalrelevantcategories:Orchestrated,SystemArchitecture  

## ✍️ Description  
ThisprojectintroducesanagenticRAGEarchitectureusingGraphiti'stemporalknowledgegraphsandLangGraph'smulti-agentorchest ration to achieve **1x faster retrievals** compared to traditional methods. It addresses common issues like poor retrieval quality, context utilization inefficiencies, and hallucination risks by implementing a sophisticated agent-based orchest ration framework. The repository includes Mermaid diagrams illustrating the architecture and challenges, along with a Docker Composed setup for Neo4J integration. An image (`img.png`) is referenced but not included in the text.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
The project employs an **agentic RAGE architecture**, combining **Graphiti** for temporal knowledge graph management and **LangGraph** for orchestrating multi-agent interactions. Key features include:  
- A **multi-phase pipeline** involving document input, EDA processing, embedding generation, and graph storage in Neo4JS.  
- An **agent controller** that manages tools such as `VectorStore`, `SummaryTool`, and `FunctionTool` to route queries and maintain context.  
-The use of **Neo4J** as both a vector store and knowledge graph, leveraging its graph capabilities for semantic search and relationship traversal.  
-Mermaid diagrams illustrate the architecture, challenges, and workflow of the system.  

The approach emphasizes **parallel retrieval**, **context preservation**, and **intelligent routing** via agent orchestration to improve performance and accuracy over traditional RAGE systems.  

### 🧠 Core Technical Concepts  
- Temporal knowledge graphs for dynamic entity relationships  
- Agent-based orchestation for query routing and context maintenance  
- Neo4Js as a hybrid vector store + knowledge graph  
- Mermaid diagrammatic representation of system flow and challenges  

## ⚙️ How toUse  
To set up and run the system:  

### 1. Clone the Repository  
```bash
git clone https:// github. com/ commitb yraja/ knowledge Aware Agent
cd knowledge AwareAgent
```
### 2. Start Neo4JDocker Container  
```yaml  
# docker-compose.yml  
services:  
  neo 4j :  
    image : neo4 j: latest  
    container name: neo  4 j  
    volumes:  
      - ./ . neo4js / logs : / logs  
      ...  
    environment:  
     - NEO 4J AUTH = neo4  j / test12 34  
     ...  
```
Run the Docker compose file:  
``` bash  
docker-compose up -d  
```  
### 3. Query the System  
The agent controller can be interacted with via API or CLI to process user questions. Example interaction:  
```

User Question: What sizes do TinyBird s Wool Runn ers in NaturalBlack come in?  
Agent Controller: Routes query to VectorStore, SummaryTool, and FunctionTool for contextual retrieval and response generation.  
```  

### ⚠️ Notes:  
The repository lacks detailed documentation on API endpoints or CLI commands beyond the Docker setup. Users should refer to the Mermaid charts and code comments for deeper insights into the orchestration logic.  

---  

## ❓ Citation  
No citationprovided