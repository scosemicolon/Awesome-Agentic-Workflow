<!-- Original Repository Metadata
Repository: talk-building-genai-apps
URL: https://github.com/konradbjk/talk-building-genai-apps
Stars: 5
Language: Python
Description: The only prototyping Multi-Agent systems repo you will need, running on dockers
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 03:44:27
-->

# BuildingGenerativeAIApplications (0⭐)

## 🌐 Repository Link  
https:// github.com/kонradbjк/talk_building_genai_apps

## 💡 Category  
**PrimaryCategory:SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
ThisrepositoryprovidesguidanceandsetupinstructionsforbuildinggenerativeAIapplicationsusingtoolslikeLangflow,Streamlit,LLMs, andOllama. Itcoversprerequisites,localdevelopmentwithPoetryandConda,runninginDocker,environmentsconfiguration, andmodelsetup. TheprojectfocusesonintegratingmultipleAIcomponentsintoafunctionalapplicationstack.

## 🧾 PaperSource  
No papersourcementioned

## 🔍 Method/ Approach  
Theprojectemploysa modularapproachtodevelopgenerativeAIsystemsbyintegrateingvariouscomponents such as:  
- **Langflow**: A framework for building conversational AI applications.  
- Docker-based deployment with multiple containers (langflow, PostgreSQL, Streamlit app).  
- Integration with external services like ElevenL abs (text-to-speech), AzureOpenAI, AWSBedrock, and Ollamamodels.  
Thearchitectureisbasedoncontainerizedservices,Pythonvirtualenvironments, anddependencymanagementviaPoetry and Conda.  

## ✅ How toUse  
### Prerequisites  
1. Install [VisualStudioCode](https:/code.visualstudiocode.com/)  
2. ObtainAPIkeysforElevenLabsandLLMproviders(AzureOpenAI,AWSBedrocketc.)  

### LocalDevelopment  
1.InstallConda: [https://cond.io/docs/us er-guide/install](https: //cond.io/d oc s/user-guide/i nstall)  
2.Createenvironment:  
   ```bash  
   conda env create-f environment.yaml  
   ```
3.Installdependencies:  
    ```bash
    poetry install
    ```

### DockerDeployment  
1.BuildcustomStreamlitapp:  
```bash  
cd app/  
docker build-t streamlit_app .  
```
2.Runcontainers:  
``bash  
docker composeup -d  
```

#### LangflowSetup  
1.Accesscontainer:  
`docker exec-it app_lang flow /bin/bash`  
2.Installpackages(e.g.,Tavilysearch):  
``` bash  
pip3 instal ltavily-python  
```.

#### Ollamasetup  
1.Pullmodels:  
 ```bash   
 docker exec -i t app_ol lama / bin/bash  
 ollamapull gemma 2:  2b  
 o llama pullnomic- embed-text  
 ```

## 🖋️ Citation  
No citationprovided