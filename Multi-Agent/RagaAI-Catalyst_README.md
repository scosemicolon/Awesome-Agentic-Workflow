<!-- Original Repository Metadata
Repository: RagaAI-Catalyst
URL: https://github.com/raga-ai-hub/RagaAI-Catalyst
Stars: 16033
Language: Python
Description: Python SDK for Agent AI Observability, Monitoring and Evaluation Framework. Includes features like agent, llm and tools tracing, debugging multi-agentic system, self-hosted dashboard and advanced analytics with timeline and execution graph view 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 18:40:30
-->

# RapaAI Catalyst  ![GitHubrelease(latestbydate)]( https://img .shields.io /github /v /release /raga -ai -hub /ragaaicatalyst ) ![GitHubstars]( https:// img .shIELDS.io / github /stars /rag a -ai hub /rag aaicatal yst ?style= social ) ![Issues] (https:// img.shields .io /github/issues /rag ai -hub/ragaa icatalyst )(0 ⭑)

## 🌐 Repository Link  
https:// github.com /ragai - hub /Raga AI -Catalyst  

## 🧩 Category  
**PrimaryCategory:SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
RagaAIL is acomprehensivem platform designedtoenhance themanagementandoptimizationofLLMprojects. Itoffersawiderangeoffeaturesincludingprojectmanagement,datasetmanagement,evaluationmanagement,tracemanagement,promptmanagement,syntheticdatageneration,andguardrailmanagement.Thesefunctionalitiesenableyou toefficientlyevaluateandsafeguardyourLLMapplications. Theplatformincludesvisualguidesandgifsdemonstratingkeyfeatureslikeprojectcreation,datasetmanagement,andevaluationsetup.  

## 🔎 PaperSource  
No papersource mentioned  

## 💡 Method/ Approach  
Ragai Catalyst provides a unified framework for managing Large Language Model (LLM) projects through various modules such as:  
- **ProjectManagement:** Creating, listing, and managing projects with associated use cases.  
- *DatasetManagement:* Handling datasets via CSV imports, schema mappings, and dataset creation.  
*EvaluationManagement:* Defining and executing evaluations using configurable metrics like Faithfulness and Hallucination, with support for model-specific configurations.  
-Tracemanage ment: Tracking interactions and performance across different stages of Llama application lifecycle.  
-PromptManagement: Organizing and managing prompts for consistent and reproducible results.  
-SyntheticDataGeneration: Generating synthetic data to augment training sets.  
-GuardrailManagement: Implementing safety checks and red-teaming capabilities to ensure ethical and secure usage.  

The system uses Python-based APIs with a modular design that allows integration into existing workflows. Authentication is handled via API keys, and the platform supports both direct configuration and environment variable setups.  

Key components include:  
1. **Raga AICatalYST Class:** Central entry point for interacting with the platform's services.  
2. **Dataset Manager:** Handles dataset creation, listing and schema mapping.  
3. **Evaluation Module:** Manages experiments, metrics, and evaluation configurations.  

This tool is particularly useful for teams working on complex LLM pipelines requiring robust tracking, evaluation, and security mechanisms.  

### 🛠️ How toUse  
#### Installation  
Install via pip:  
```bash  
pip install ragaaicata lst  
```  

#### Setup  
Configure authentication by setting up environment variables:  
```
export ACCESS_KEY="YOURACCESSKEY"  
export SECRET_KEY="YOURSSECRETKEY"   
export BASE_URL="BASEURL"  
```  
Or pass directly to `Ragaaicatlst`:  
```python  
from raggai_cata lst import Ragaaicatl st  

cataly st = Ragaaictlst(  
    access_ke y="YOURACC ESSKEY",  
    secret_k ey="Y OURSECRE TK EY",  
     base_url ="BASEURL")  
```   

#### Usage Examples  
##### Project Management  
``` python  
# Create project  
project = cataly st.create_project(  
   project_name = "Test-R AG-App -1",  
   usecase = "Chatbot"  
)  

# List all projects  
projects = catalys t.list_projects()  
print( projects)  
```    

##### Dataset Management  
Initialize dataset manager:  
 ```python  
 from raga ai_catal y st import Dataset  

 dataset_manager = Datase t(project_name = 'project_name')  
 ```  

List datasets:  
 ```
 datasets = dataset_m ana ger.list_datasets()  
 print("ExistingDatasets:", datasets)  
 ```   

Create dataset fromCSV:  
 ``  
 dataset_manager.create_f rom_csv(  
     csv_path = 'path/to/y our.csv',  
     dataset_name = '_MyDataset_',  
     schema_mapping = {'column1':'schema_element_1', ...}  
 )  
 ```    

##### Evaluation  
Create evaluation experiment:  
 `  
 from ragai_c atalyst import Evaluatio n  

 evaluation = Evalua tion(  
      project_name= "Test -RAG -App -l",  
      dataset_name= "_MyDataset_"  
 )  

 # Add metrics  
 schema_mapping={...}  
 evaluation.add_metrics(metrics=[{...}, {...}])  
 ```  
#### Additional Features  
- Red-teaming: Security testing capabilities to identify vulnerabilities.  
-Agentic Trac ing: Monitoring agent behavior during execution.  

#### Visual Guides  
The repository includes GIFs demonstrating:  
 - Project creation (`create_project.gif`)  
 - Dataset management (`dataset.gif`)  

## ⚙️ Citation  
No citationprovided