<!-- Original Repository Metadata
Repository: relevanceai
URL: https://github.com/RelevanceAI/relevanceai
Stars: 243
Language: Python
Description: Home of the AI workforce - Multi-agent system, AI agents & tools
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 00:18:25
-->

# Relevant AI SDK 0 ⌛

## �ink Repository Link  
https:// github.com/ RelevanceAi/relevance ai

## ✅ Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
The Relevance Ai SDK provides a framework for building and interacting with AI agents within a centralized AI workforce. It enables developers to create, manage, and execute tasks using predefined agents and tools, while also allowing interaction with stored knowledge sets. The SDK supports functionalities such as agent triggering, task management, and integration with external tools through a Python-based API.

## 🖋️ Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The SDK is built around a **single-agent architecture**, where each agent operates independently and can perform specific tasks. Developers can interact with these agents through a RESTful API, which allows for task creation, execution, and monitoring. The system uses a combination of **API calls** and **environment variable configuration** to authenticate and connect to the backend services. Key components include:

- **Agents**: Autonomous entities that perform specific functions.
- **Tools**: External utilities or functions that agents can invoke during task execution.
- Knowledge Sets: Data storage mechanisms for managing datasets and retrieving information.

The SDK abstracts much of the complexity involved in setting up and managing AI workflows, providing a streamlined interface for developers to integrate AI capabilities into their applications.

## 💡 How toUse  
### Installation  
Install the Relevancy AI SDK using pip:

``` bash
pipinstallrelevance ai
```
### Setup  
1. **Create an account** on [Relevancy Ai](https:/ / app.relevance ai.com).
2. **Generate a secret key** under the SDK login section.
3. **Configure the client** with either environment variables or direct API credentials:

``` python
fromrelevance_aiimportRelevanceAi
client=Relevance Ai()
```
Or with explicit credentials:

### Usage Examples  
#### Interacting with Agents  
``` python  
agents =client.agents. list_agents()  
my_agent=client.agent.retrieve_agent( agent_id="xxxxx")  
task=my_agent.trigger_ task(message="Qualify this lead...")  
```

#### Working with Tools  
```python  
tools=client.tools.list_ tools()  
params_schema=my_tool.get_ params_schema()  
result=my_tool.trigger( params={"search_ query":"AI automation"})  
```
#### Managing Knowledge  
```pytho  
knowledge_sets=client.knowledge. list_knowledge()  
data=client. knowledge.retrieve_ knowledge(knowledge_ set="my_ dataset")  
```  

## ⚙️ Citation  
No citationprovided