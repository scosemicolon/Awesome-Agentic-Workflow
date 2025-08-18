<!-- Original Repository Metadata
Repository: Agent-Wiz
URL: https://github.com/Repello-AI/Agent-Wiz
Stars: 223
Language: Python
Description: A CLI tool for threat modeling and visualizing AI agents built using popular frameworks like LangGraph, AutoGen, CrewAI, and more.
Primary Category: Orchestrated
All Categories: Orchestrated, Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 00:28:09
-->

# Agent Wиз (0⭐)

## 🌐 Repository Link  
https:// github.com/ Repello- AI/ Agent- Wiz  

## 🧩 Category  
**PrimaryCategory: Orchstrated**  
- Systemswithcentralizedorchestrationandcoordinationmechanisms  
- **Additionrelevantcategories**: Autonomous,Human-in-the-loop  

## 💡 Description  
AgentWizis a PythonCLI tool designed to extractagenticworkflowsfrompopularAIframeworks and perform automatedthreatassessmentsusingestablishedthreatmodelingmethodologies. It provides visualizationofcomplexLLM-basedorchestra-tion, mappingtool/agentinteractions, and generatingactionablesecurityreports. The tool supportsmultipleLLMorchestrationframeworks, includingAutogen,AgentChat,CrewAI,LangGraph,n8n,OpenAIAgents, andmore. It leveragesAST-basedstaticparsingforworkflowextraction and integrateswiththeMAESTROTframeworkforthreatanalysis.

## 📘 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
Agent Wız employs **AST-based static analysis** to parse and extract agentic workflow structures from codebases. It identifies agents, tool functions, transition logic, and chain-of-thought patterns across supported frameworks. For security analysis, it utilizes the **MAESTROS** threat modeling methodology to evaluate workflows against predefined criteria such as mission definition, assets inventory, entry points, security controls, threats, risks, and operations. The output includes interactive visualizations and detailed threat assessment reports in JSON format.

## ✅ How toUse  
### Installation  
Install via pip:  
```bash  
pip installrepello-agents-wiz  
```  

### Setup  
Set your OpenAPI key:  
```
exportOPENAI_APIKEY=sk...  
```  
### CLI Usage  
#### 1.ExtractAgenticWorkflow  
``` bash  
agent-wize extract --frame-work agent_chat--directory./examples/code /agent_chat--output./output  
``` 

#### 2.GenerateThreatAssessmentReport  
``` shell  
agent- wiz analyze --framework langgraph --input ./workflow.py --output ./report.json  
```  
  
#### 3.VisualizeWorkflow  
Use the built-in CLI to generate interactive graphs of agent-to- agent and agent-to -tool interactions.  

## ⚙️ Citation  
No citationprovided