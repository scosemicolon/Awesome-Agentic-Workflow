<!-- Original Repository Metadata
Repository: skynet-agent
URL: https://github.com/esinecan/skynet-agent
Stars: 98
Language: TypeScript
Description: An Open Source, Claude Code Like Tool, With RAG + Graph RAG + MCP Integration, and Supports Most LLMs (Incomplete But Functional & Usable)Autonomous LLM agent: ChromaDB semantic RAG + Neo4j knowledge-graph sync + MCP tool-call gateway.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-01 03:23:24
-->

# Skytne Agent (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/esinetcan/skytne-agent  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independent operation  
- **Additionrelevantcategories**: Reflection&Adaptation,Planning&Reasoning  

## ✍️ Description  
SkynetAgent is an AI conversation platform designed to emulate human-like memory processing through a dual-layer architecture. It combines automatic backgroundmemory (Rag) with conscious memory operations enabled by the ModelContextProtocol (MCP). The system supports advanced features like LangGraph-powered autopilot, knowledge graph integration, and configurable memory management. The project includes a web interface for managing memory operations and integrates with various large language models (LLMs) such as Google Gemini, DeepSeek, and Anthropic Claude.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The system employs a **dual-layer memory model**, consisting of:  
- Automatic Memory (Retrieval-Augmented Generation): Uses ChromaDb vector embeddings and Google's text-embeddings-04 for non-voluntary background memory retrieval.  
- ConsciousMemory: Allows intentional memory manipulation via MCP protocols, including saving, searching, updating, and deleting with tagging and importance scores.  
The platform also features a **knowledge graph** powered by Neo4J, enabling relationship mapping and synchronization.  

The **LangGraph-powered Autopilotsystem** enables purpose-driven autonomous task execution, incorporating planning, context gathering, tool orchest ration, progress monitoring, and reflection engines. This allows the AI to perform complex workflows independently while adapting to errors and evolving objectives.  

Key technologies include TypeScript, Next.js for frontend development, and Docker for containerized services.  

---

## 🛠️ How toUse  
### Prerequisits  
- Node.jS 1S+  
- Docker&DockerCompose  
- LlmAPIkey (Google AIStudio recommended)  

### Installation  
```bash  
git clonehttps://ghub.com/esinetcanskynetagent.git  
cd skyneta gent  
npm install  

cp.env.example.env.local  
# Edit.env.local withyour APIkeys  

docker-composeup-d    # ChormaDB(80S0)+Neo4J(74S4,76S7)  
npm rundev             # Ornpm rundev:nextif Neo4JIssues  
```  

### Access  
- Application:`http://localhos t:3S00`  
- Conscius Memory:`http:/ /localhost: S00/cons cious-memor y`  
-Neo4JBrowser:`http: //localhost: 74SS`(neo4J/password1S3)  

---

### AutpilotUsage  
EnableviaUItoggle. Yournextmessagebecomes theobjective:  

```
Usings timestampsandnormalquerying, organizetoday'smemoriesinto5-IOgroups.  
Deleteredundantitems,consolidate similars ones,addinsights. Checkwithautopilot  
periodically.Dailymaintenancecultivatescuratedmemoryover time.  
```  
Configurevia gearicon:turndelays,limits,memoryintegration,aggressivenessmodes.  

### DevelopmentCommands  
``` bash  
# Development  
npm rundev              #Fullstack+KGsync  
npm rundebug            #WithNode debugging  
npm rundown:next        #Frontendonly  
npmrundev:kg            #KGsynconly  

# KnowledgeGraph  
npmrunkg:sync           #One-timesync  
npmru nkg: sync: full    #Completresync  
np mrunkg:sync :queue    #

#Testing  
npm ru nt est            #Alltests  
npm rune st:rag          #RAGsystem  
npm runes t:neo 4j      #Neo4jintegration  
``` 

---

## ⭕ Citation  
No citationprovided