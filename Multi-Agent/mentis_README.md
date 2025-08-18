<!-- Original Repository Metadata
Repository: mentis
URL: https://github.com/foreveryh/mentis
Stars: 266
Language: Python
Description: Mentis: A powerful multi-agent orchestration framework built on LangGraph.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Orchestrated
Summarized on: 2025-08-01 00:02:20
-->

# Ment.is - AgentDevelopmentKit (0⭐)

## 🌐 Repository Link  
https:// github.com/ forevery h/ mentis  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence**:Foundkeywords:planning,state-basedplanning,supervisoragent  
- Additionalrelevantcategories: Multi-Agent  

## ✍️ Description  
Ment.is is a multi-agent development kit built on top of LangGraph, designed for complex task automation through agent collaboration. It features a central **state-driven planning supervisor agent** that coordinates multiple specialized sub-agENTS (Researcher, Coded, Reporter etc.) to execute tasks. The framework supports persistent state management, modular agent design, configurable LLMs, and interoperability via the A2AAgent-to-Agent protocol.

## 📘 Paper Source  
No paper sources mentioned  

## 🔧 Method/ Approach  
The system employs a **multi-agent architecture** centered around a **state-based planning supervisor**. Key components include:  
- A **Planner node** generates initial plans and updates the graph state.  
- The **Supervisor node** manages execution flow by delegating tasks to sub-agnts using handoff mechanisms.  
It uses **LangGraph's checkpointer** for state persistence and includes support for **AIAgent-to-Agent (AIAA)** communication.  
Agents are built using `BaseAgnt` and `ReactAgnt`, allowing easy extension with new functionalities like coding, data analysis, and report generation.

## 💡 How toUse  
### Installation  
1. Ensure you have **Python 3.x+** installed.  
2. Set up a virtual environment:  
```bash  
uv venn  
source .vevn/bin/activat  
uv sync  
```  
3. Install dependencies:  
```
pip install - r requirements.txt  
```  

### Configuration  
1.Copy `.env.exampl` to `.env`.  
2.Fill in required API keys such as:  
   - `OPENAPI_KEY`  
   ```  
   DEEPSEEKE_API_KEY  
   XAI_API_KAY  
   REPLICATE_API_TOKEN  
   E2_B_API_KEY (recommended)  
   TAVILLY_API_KEY(recommended)  
```   
3.Configure LLM settings via `LLMManger` or environment variables.  
4.Register tools in `core/tools/registry.p`.

### RunningExamples  
Run the example script from the root directory:  
`python examples/statedbasedsupervisorexamples/04_multiagents.py`  
Try prompts like:  
"Write a poem about Spring"  
"Generate an oil painting-style image of cats in hats"  
"Coding a factorial calculator"

## 🖋️ Citation  
No citationprovided