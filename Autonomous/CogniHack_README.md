<!-- Original Repository Metadata
Repository: CogniHack
URL: https://github.com/CogniHack/CogniHack
Stars: 11
Language: Python
Description: The repo for the hackathon https://lablab.ai/event/autonomous-gpt-agents-hackathon
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 20:44:41
-->

# Important Links: (⭐ 0)

## 📘 Repository Link  
https:// github.com/Cog niHack/Cog nihack

## 💡 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:planning,babyagi  
- Additionalrelevantcategories:Reflection&Adaptation

### 📝 Description  
CogniH ack is an open-sourceproject centered around the development of the OpenSwarmNetworkAgentProtocol(OSNAP), which aims to enable AI systems toreliablycommunicate,collaborate,andscaleacrossvariousdomains. The project focuses on creatingaCentralRegistryforAI discoveryandStandardizedCommunicationProtocols,allowingAIsystemstoexchangeinformationandexecutejointtasks. It emphasizesenhancingAI capabilities throughstructuredplanningandcollaborativeexecution,withpotentialapplicationsinprojectmanagement,customer service,healthcare, andurbanplanning.

### 🧾 Paper Source  
No paper sourcementioned

### 🔬Method/Appro ach  
The project employs a modulararchitecture composedofthree maincomponents:  
1. **FastAPI Backend**: ImplementsanAgentAPI with endpoints suchas `/info`, `/tools`, `/run`, `/listen`, and `/finish`. These endpoints facilitate agent interaction, tool access, task execution, and result retrieval.  
2. **Agent System (Python / Langchain)**: Manages agent state, task queues, and executes plans using techniques like BabyAGI for task decomposition and prioritization.  
3. **Tool Store ( Redis )**: Stores self-describing tools in formats such as JSON or vectors, complete with permissions, preferences, and restrictions.  

The system operates through a call sequence involving multiple agents working collaboratively to achieve objectives, with asynchronous communication and task tracking enabled via the `/listen` endpoint.

### ✅ How toUse  
To set up and run the project:  
```bash
# Copy environment variables
cp . env.example . env

# Modify environment variables as needed

# Create Docker network
docker networkcreate cognih ack-network

# Build and start services
docker-composeup--build
```

This will initialize the FastAPI backend, the agent system, and the Redis-based tool store, allowing agents to interact and execute tasks according to the defined protocol.

### ⚙️ Citation  
No citationprovided