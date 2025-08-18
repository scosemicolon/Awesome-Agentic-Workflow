<!-- Original Repository Metadata
Repository: azure-ai-agent-service-enterprise-demo
URL: https://github.com/Azure-Samples/azure-ai-agent-service-enterprise-demo
Stars: 115
Language: Python
Description: Demonstrates how to build a streaming enterprise agent using Azure AI Agent Service. This sample integrates local HR and company policy documents, Bing for external context, and GPT-4o (though the service is model-agnostic) to deliver real-time Q&A and automated workflows.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 02:31:14
-->

# AzureAI Agent Service Enterprise Demo (0⭐)

## 🌐 Repository Link  
https:// github.com/Azur e-Samples /azure- ai-agent-service -enterprise-demo  

## 🧩 Category  
**Primary Cate gory: Planning&Reasoning**  
*Systems focused on plan ning, reasoning and logical dec ision-making capab ilities*  
- Additional relevant categories: Autonomous, Huma n-in-the-loop  

## ✍️ Description  
This repository provides a comprehensive demonstration of building a streaming enter prise agent using Azure AI Ag ent Service. It showcases how to leverage Azure AI Foun dry, vector stores, server-side tools, and Azure Logic Ap ps to create AI agents capable of answering questions in rea l-time using both internal documents and exter nal context from Bing. The repo includes a Gradi o-based UI for interactive chat and features a YouTube video and GIF demonstrating the service's capabilities.

The project highlights several key aspects including agent creation, vector store integration, toolset extension, and stream ing response handling. It serves as a blueprint for developing scalable AI solutions with robust integrations and real-tim e conversational abilities.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔧 Method/ Approach  
The method involves leveraging Azure AI Services to construct an enterprise-level AI agent with the following components:

1. Agent Creation: Developers can programmatically create or utilize existing agents through Azure AI Fo undry, supporting models such as GPT -4o.
   
2. Vector Store Integration: Local enterprise data (e. g., HR policies) is stored in vector databases for retrieval-enhanced generation ( RAG).

3. Toolset Extension: A variety of tools, including Bing search and custom functions, are integrated into a unified `Tool Set`.

4. Streaming Response Handling: The system supports real-time responses with partial message updating and chunk ed text outputs.

5. UI Interaction: A Gradio interface enables user interaction, displaying intermediate steps and final outcomes.

6. Logic App Integration: Azure Logic App is used to implement functionalities like email sending via an ARM template.

The architecture emphasizes modularity, scalability, and seamless integration with Azure services for secure and efficient AI operations.

## 💡 How to U se  
To get started with this project, follow these steps:

### Prerequisit es
- Python 3 .9+
- Visual Studio Code with Python and Ju pter extensions
- Azure AI Fou ndry resource configured

### Installation Steps
1. Clone the repository:
   ``` bash
  	git clone https ://github.com /Azure-Samples/a zure-ai-ag ent-service-enterpr ise-demo.git  
  	```

2 Create a virtual environ ment:
   ```
  	python -m ven v .ven v
  	``` 

3 Activate the virtual environment:
   - Windows:
     ```
     .venvw/Scripts/activate
     ```
   - macOS / Linux:
     ```bash 
    	source .ven vw/bin/ activate
     ```

4 Install dependencies:
   ```
  	pip install - r requirements.txt 
  	` 

5 Create a `. env` file by copying `.env.ex ample`:
   *Windows (PowerSh ell):*
   ``` powershell
  	Copy-Item .env.exam ple .env 
   ```
   
   *macOS / Linux:* 
   ``` 
  	cp .env.examp le .env  
   ``

6 Update the `. env ` file with your configurations:
   Example:
   `PROJECT_CONNECTION_STRING = "<HostName>; <AzureSubs criptionId>; <ResourceGroup>; <ProjectName>"`  
   `MODEL_NAME = "YOUR_MODEL_ NAME"`  
   Optional: Configure Bing search integration with `B I NG_CONNECTION_NAME = "..."`

### Usage Examples
- Run the agent interactively using the Gradio GUI.
- Test the streaming response feature with real-time question answering.
- Explore the integration of external tools like Bing search within the agent's toolset.
- Deploy and manage agents using Azure LogicApps for extended functionality.

## ⚙️ Citation  
No citation pr ovided