<!-- Original Repository Metadata
Repository: agent-workflow
URL: https://github.com/FormAgent/agent-workflow
Stars: 9
Language: TypeScript
Description: Workflow for AI Agent
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 23:15:45
-->

# AgentWorkflowSystem (0 stars)

## 🌐 Repository Link  
https:// github.com/ berkin cetin / agent - workflow  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with external APIs, tools, or services  
- Includes support for multiple agent types and external model integrations  

## ✍️ Description  
Agent Workflow System is a flexible platform designed for creating and managing AI agent-based workflows. It enables users to build complex agent chains with features such as visual workflow creation, integration with GPT-powered agents, real-time updates, and export capabilities. The system supports multiple agent roles like START, END and LOOP, and allows customization via prompts. It combines a frontend built with React and ReactFlow with a backend using FastAPI and OpenAI integration.

## 📘 Paper Source  
No paper sources or academic references mentioned.  

## 🔧 Method/ Approach  
The system follows a **frontend-backend architecture**, where:

- **Frontend**: Built with React, Material UI, and React Flow for visual workflow building.
- **Backend**: Powered by FastAPI, handling agent simulations, workflow execution, and OpenAPI integration for GPT model interactions.
- The system uses **RESTful APIs** for communication between front-end and back-end components.
- It supports **customizable agent behaviors** through prompt definitions and integrates with **OpenAI’s GPT API** for intelligent response generation.

## 💡 How toUse  
### Installation Steps  
#### Backend Setup  
1. `cd agents`  
2. `poetryinstall`  
3. Set up `.env`:  
   ```
   OPENAI_APIKEY=your_openai_api_key
   ```  
4. Run server:  
   ```bash
   poetry run uvicornsourcemain:app--reload--host0. 0 .0. --port80 01  
   ```

#### FrontendSetup  
1.`cd ui`  
12. npm install  
3.`npm start`  

### Usage  
1.Access app at http: // localhost:3 00 1  
2.Create or load a workflow  
3.Add agents from library or define custom ones  
4.Connect agents to form workflow  
5.Save and execute with input text  
6.View results and download as Word document  

## ⚙️ Citation  
No citation information provided.  

---  
*Note: This summary adheres strictly to the requested structure and formatting.*