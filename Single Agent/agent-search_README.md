<!-- Original Repository Metadata
Repository: agent-search
URL: https://github.com/SciPhi-AI/agent-search
Stars: 497
Language: Python
Description: AgentSearch is a framework for powering search agents and enabling customizable local search.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 22:19:59
-->

# Agent Search: A Framework for Powering Search Agents and Enabling Customizable Local Search. (⭐0)

## 🌐 Repository Link  
https:// github.com/ SciPhi -AI /agent -search  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
AgentSearchisaframeworkforbuildingsearchagentsbyintegratingLLMtechnologieswithvarioussearchengines,enablingRetrieval-AugmentGeneration(RAG)capabilities. It supportscustomizablelocalsearchthroughtheAgentSearchdatasetandprovidesAPIendpointintegrationwithproviderslikeBing,SERP,SciPhi,HuggingFace,andmore. Theframeworkallowsusers tobuidtheirownsearchagents,performstandalonesearches, andgeneratequeriesbasedonsearchresults. Animagebannerillustrates theproject’svisualidentity.

## 📘 Paper Source  
No papersourcementioned  

## 🔧 Method/ Approach  
Agent Search leverages Retrieval Augmented Generation to combine large language models (LLMs) with search engines, allowing agents to summarize search results generate new queries and retrieve detailed data. The framework integrates with multiple LLM providers and search engines through APIs, supporting both pre-configurated endpoints and custom workflows. Users can utilize the Agent Search dataset to train or fine-tune their own local search engines.

## 💡 How toUse  
### Installation  
Install the package using pip:  
```bash  
pip installagent-search  
```  

### Configuration  
Set up your API key:  
 ```bash  
 exportSCIPHI API KEY=$MY SCIPHI APIKEY  
 ```  

### Usage Examples  
#### Pre-configured Search Agent  
```python  
from agentsearch import Sci Phi  

client =SciPhi()  
agent_summary=client.get_search rag_response(query= 'latestnews', searchprovider='bing' ,llmmodel='Sci Phi/Sense i-7BV1')  
print(agent summary)  
```  
#### Standalone Search  
``` python  
search_response=client.search(query= "QuantumFieldTheory", searchprovider= 'agent-search')  
```   
#### Custom Workflow  
```pytho  
instruction =...  
search_context=...  
formatted_prompt=...   
completion=json_response_prefix+client.completion(..., llmmode l_name=...)  
``` 

## 🖋️ Citation  
No citationprovided