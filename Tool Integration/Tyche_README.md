<!-- Original Repository Metadata
Repository: Tyche
URL: https://github.com/microsoft/Tyche
Stars: 10
Language: Python
Description: Multi-agent AI system for business data analysis and insights using Python and React
Primary Category: Tool Integration
All Categories: Tool Integration, Multi-Agent, Autonomous
Summarized on: 2025-08-01 21:28:33
-->

# Tych - AI Powered Customer Action Intelligent Platform (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/microsft/Tycho  

## 🧩 Category  
**Primary category:** Tool Integration  
- Projects integrating with external systems, APIs or third party services  
- **Other relevant categories:** Multi-Agent System, Autonomous Systems  

## 💡 Description  
Tyche represents an advanced AI-powered platform designed for managing customer relationships and delivering next-best-action (NPA) recommendations within enterprise environments. It leverages Azure Open AI and Semantic kernel technologies to provide intelligent insights across various domains such as credit management and order velocity improvement. The platform supports multiple functionalities including customer account analytics, invoice aging evaluation, and automated decision-making via its multi-agent architecture.  

## ✅ Paper Source  
No paper sources were mentioned in the documentation.  

 ## 🧠 Method / Approach  
The system employs a **multi-agent architecture**, where different AI agents handle specific tasks like analyzing account thresholds, optimizing order processing, and assessing credit limits. These agents operate within a framework powered by **Semantic Kernel**, enabling sophisticated natural language interactions and contextual awareness. The backend utilizes **FastAPI** for efficient API handling, while the frontend is built using **React** to deliver a modern user experience. Key components include integration with **Azure Cognitive Services** (OpenAI and AI Search), allowing for rich semantic capabilities and real-time data retrieval.  

The platform's modular design allows for **plugin-based extensions**, making it adaptable to diverse use cases. Each plugin focuses on a particular domain, such as improving order velocity or managing customer-relationship dynamics. Additionally, the system features **intelligent message formatting** and **real-time updates**, enhancing usability and responsiveness.  

### Technical Highlights:
- Multi-agent system with specialized roles
- Semantic Kernel for NLP and context-aware responses
- Integration with Azure Cognitive Services
- Modular plugin architecture for extensibility
- Full-stack implementation with FastAPI (backend) and React (frontend)

## 🛠️ How to use  
### Prerequisite Tools
- [Python](https://www.python.org/) 3.x
- JavaScript/Node.js 2.x
-Azure OpenAI Service
- Optional: Azure AI search service

### Installation Steps
1. Clone the repository:
```bash
git clone https:// github .com/microsoft /Tyche
cd Tyche 
```

2.Configure Virtual Environment:
``` bash
python -m ven venv venv
source venv/bin/ activate
```
(Windows: `venv\\Scripts\\activate`)

3.Install Dependencies:
``` 
pip install - r requirements.txt 
```
4.Set Up Environment Variables:
Copy `sample .env` to`.env`:
``` env
AZURE_OPEN AI_ENDPOINT = https://your -openai -resource.openai .azure.com /
AZURE OPENAI KEY = your -open ai -key
AZULE_OPENAI DEPLOYMENT = your deployment name
AZU RE_SEARCH ENDPOINT = https ://your -search -service.search.windows .net
AZUR E_SEARCH KEY = y our -search key
```.

5. Run the Application:
``` shell
npm install && npm run dev
```.
This will start both the backend server and frontend development server.

## ✍️ Citation  
No citation was provided in the repository.  

---  
*Note: The repository appears to have no stars, suggesting limited community engagement or visibility at this time.*