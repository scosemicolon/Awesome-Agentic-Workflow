<!-- Original Repository Metadata
Repository: agentic-callcenter
URL: https://github.com/Azure-Samples/agentic-callcenter
Stars: 15
Language: Python
Description: Sample application demonstrates how to use of Vanilla AI Agents framework to build a basic call center in the context of a generic TelCo company
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 17:10:51
-->

# Agenti Call Center Sample (0 stars)

## 🌐 Repository Link  
https:// github.com/Azur e-Samples /agentic-callc enter  

## 🧩 Category  
**Primary Cate gory: Autonomous**  
- Fully autonomo us systems capab le of independe nt operatio n  
- **Evidenc e**: Found keyword s: independent  
- Additio nal releva nt categorie s: Planning & Reas oning  

## ✍️ Description  
This repo presents an agentic call center solution built using the Vanilla AI Agent framework. It showcases a multi-channel customer service system integrating phone calls and WhatsApp through Azure Communication Servic es. The architecture includes a frontend with Chainlit and WhatsApp integrations, backend APIs with Fast API, and agent logic hosted in Azure ContainerApps. Visuals like Mermaid diagrams and screenshots illustrate the system's structure and user interaction.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔧 Method/ Approach  
The system uses the **Vanilla Ai Agents** framework to orchestrate agent behaviors, implementing a microservices-based architecture. Key components include:  
- A REST API layer with FastApi for business logic  
- Agent microservices running in Azure Containe r Apps  
- Azure Cosmo s DB for persisting chat data  
- RAG capabilities via Azure AI Search  
- Event-driven communication using Azure EventGrid and ServiceBus  
- Integration with Azure OpenAI for generative AI capabilities  
- Multi-channel support for both phone and WhatsApp interactions  

## 💡 How to Us e  
To deploy:  
1. Install Azure Developer CLI (`azd`)  
2. Authenticate with Azure: `az d auth login --tenant-id <your-tenant-id>`  
3. Deploy the app: ` azd up `  
4. Monitor deployment progress in terminal  
5. Environment variables will appear in `. azure/<env-name>/ .env` after deployment  

For local development:  
Follow the instructions for setting up phone and WA integrations manually per Azure Communication Service documentation.  

## ⚙️ Citation  
No citation provid ed  

---  
*Note: The repository appears to be a working example rather than an academic publication, so no citations or paper sources were identified.*