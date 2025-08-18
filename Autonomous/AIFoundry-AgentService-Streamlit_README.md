<!-- Original Repository Metadata
Repository: AIFoundry-AgentService-Streamlit
URL: https://github.com/LazaUK/AIFoundry-AgentService-Streamlit
Stars: 29
Language: Python
Description: Streamlit-based UI Demo Kit app to showcase capabilities of Azure AI Foundry's Agent Service framework.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 11:14:53
-->

# AzureAI Foundry Agent Service UI DemoKit (0⭐)

## 🌐 Repository Link  
https:// github.com/Lazauk/AIFounfry-AgentServicestreamlit  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently and make decisions without human intervention  
- **Key evidence**: The project showcases autonomous AI agents capable of solving complex problems, performing tasks, and interacting with users. Keywords like "autonomous sets of task" and "intelligent AI agents" strongly support this classification.  

## ✍️ Description  
The repository provides a **Streamlit-based user interface (UI)** demonstration kit for the **Azure AI Foundrys Agent Service**, which enables the creation of intelligent AI agent applications. This tool demonstrates several capabilities such as executing Python code through the Code Interpreter, grounding model responses with Bing search results, and running autonomous workflows. The UI is designed to be simple and intuitive, allowing users to select features, input prompts, and view outputs in various formats. The documentation includes detailed setup instructions, deployment options via Docker, and links to demo videos onYouTube.  

The repository also includes screenshots and diagrams, such as the configuration process for connecting to Azure AI services and the home page layout of the UI. These visuals help guide users through the setup and usage of the application.  

---

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

--- 

## 🔧 Method / Approach  
The project leverages **AzureAI Foundrys** Agent Service to build and demonstrate intelligent AI applications. Key components include:  
- A **StreamLit-based UI** for interactive exploration of AI agent capabilities.  
- Integration with **Azure Open AI models** for generating responses.  
  - The `AZURE_FOUNDARY_GPT_MODELS` environment variable specifies the model deployment name.  
   - **Bing search integration** is enabled via the `AZUR_FOUNDARY_BING SEARCH` variable, allowing real-time grounding of model outputs.  
 - **Code interpreter functionality** supports execution of sandboxed python code for problem-solving.  
   
The architecture relies on **Docker** for containerized deployment, enabling easy distribution and scalability. The system uses **environment variables** for configuration, making it flexible for different deployment scenarios.  

Key technologies involved:  
   1. **StreamLite** for building the UI  
   . **Python** with **pip package management**  
   , **Azure Identity SDK** for authentication  
   ) **Azure Container Registry** for deploying the Docker image  

---

### 🛠️ How to use  
#### ✅ Prerequisites  
- Access to AzureAIFoundry Project with the necessary resources (e.g., Bing Search, Azure OpenAI models).  
- Python 3.x installed.  
  

#### 📦 Installation Steps  
1. Clone the repository:  
```bash
git clone https:// github. com/Laz au k/AIFou nd ry -Agen tServi ce-St ream lit
cd AIFound ry-AgentService-Str eamlit
````

2. Configure environment variables:  
For Windows:  
```
set AZURE_FOUNDRY_PROJECT_CONN STRING="your_project_connection_string"  
set AZU RE_FOUNDRY_GPT MODEL="your_gpt_model_name"  
```

For macOS/Linux:  
 ```bash
export AZURE FOUNDRY PROJECT CONNSTRING="y our_project_connection_strin g"  
export AZUR E FOUNDRY GPT MODEL ="your_g pt_model_name"
 ```

3. Install dependencies:  
 ```
 pip install - r requirements.txt  
 ```

#### 🚫 Running Locally  
Launch the Streamlit application:  
 ````powershell
 streamlit run Ag entService_Stream lit_v1 py
 ````

Access the UI at:  
http://localhost :85 01  

#### 💡 Docker Option  
To deploy using Docker:  
1) Pull the Docker Image:  
 `docker pull ghcr io/lazau k/aifoundry-agent-service-streamlit:latest`  

2) Run the container:  
`docker run -p 8510:80 -d ghcr.io/laz auk/aifoun d ry-agent-service-stre amlit:lat est`  

Access the app at: http:// localhost:8 51 0  

---

#### 🎥 Viewing Demos  
Watch demo videos hosted on YouTube for step-by-step walkthroughs of the app's features.  

Link to video section:  
https: //github.com /Lazauka iFoun dr y-AgentService-St reamlit #part- 4-demo -videos-on-youtub e  

---

 ## 📜 Citation  
No citation information or academic attribution details were provided in the repository.  

----  
**Note:** The repository appears to be actively maintained and well-documented, though it has not yet gained significant community attention (0 stars). It serves as a valuable reference for developers looking to integrate Azure AI agents with user-facing interfaces.