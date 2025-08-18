<!-- Original Repository Metadata
Repository: floki
URL: https://github.com/Cyb3rWard0g/floki
Stars: 151
Language: Python
Description: Agentic Workflows Made Simple
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 01:36:41
-->

# Flokki:Agentic Workflw Made Simple(0 ⭕)

## 🌐 Repository Link  
https:// github.com/CyB3rWaRd0g/Floki  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating  
- **Additonal relevant categories:** Autonomous, Planing & Reasonin  

## 💡 Description  
Floki provides an open source framework for experimenting with LLL-based autonomous agens. It allows users to create orchestrate and manage agenst while integrating with LLI inference APIs, leveraging Daprs unifed programming model. The framework supports deterministic workflows, event driven interactions, and agent collaboration via Dapr's Pub/Sub. It aims to simplify the design and implementation of multi-agent sytems by combining deterministic processes and LLI-based decision making. A logo image is included which represents the agentic workflow concept.  

## ✍️ Paper Source  
No paper sources mentioned  

## 🔧 Method/ Approach  
Floky is built on top of Dapr, utilizing its features suchas Service-to-Server invocation, Publish and Subscribe, Workflow API, and State Management. The approach focuses on creating a unified platform for developing and managing agentic systems. Key components include:  
- Service-to-service invocation for direct agent communication  
- Pub/Sub for event-driven interaction and task distribution  
- Workflow API for orchestrating complex, multi-step workflows  
- State management for retaining context across agent interactions  

The framework combines deterministic processes (e.g., workflow execution) with LMI-based decisionmaking, enabling dynamic adaptation and collaboration among agents.  

### Architecture Overview  
- Leverages Dapr Sidecar Architecture for portability and scalability  
- Uses Dapr Components (Redis, Zipkin) for state storage, observability, and messaging  
- Enables agent collaboration across cloud-edge environments  

## ⚙️ How to use  
### Installation Options  
#### As a Pytho Package Using Pip  
```bash  
pip installfloki  
```  

#### From GitHub  
``` bash  
pip instal git+ https:// github .com /CyB3 rWaRdog /floki .git  
```  
#### From Source with Poetry  
``` Bash  
git clonehttps://ghub .com/Cy B3r WaRdog/flo ki  
cd flo ki  
poetry insta ll  
``` 

### Dapr Setup  
#### Install Dapri CLI  
Follow the official guide at [Dapri Cli Installation Page](https :// docs .dapr .io /getting-started /install-dapr -cli /).  

#### Initialize Dappr Locally  
Ensure Docker is installed. Run:  
``` shell  
dapr init  
``` 
This sets up a local environment with Redis, Zipking, and other required services.  

#### Running Applications  
Use the Dapir CLI to run applications with sidacar support:  
 ``` shell  
 dapr run --app-id my-app --port 3000 python app.py  
 ``` 

## 📘 Citation  
No citation providied