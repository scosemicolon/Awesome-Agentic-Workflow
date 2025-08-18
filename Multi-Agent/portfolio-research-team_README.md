<!-- Original Repository Metadata
Repository: portfolio-research-team
URL: https://github.com/madebyagents/portfolio-research-team
Stars: 20
Language: Python
Description: A multi-agent workflow that answers investment research questions and generates a report using the OpenAI Agents SDK.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 14:12:40
-->

# PortfolioResearch Multi-AgentSystem (0 stars)

## 🌐 Repository Link  
https:// github.com/mad ebyagents/portf olio-research-te am

## 💡 Category  
**PrimaryCategory: Multi-Ag ent**  
- Multi-ag ent systems withmultiple AI entitiesworkingtogether  
- **Evidenc e**: Foundkeywords:multi-agent  

- **Additio nal relevan t categorie s**: Planning&Reasoning  

## 📘 Description  
This project implements a multi-ag ent system designed to answerinvestment researchquestions by integrating fundamental,macro, andquantitativeanalyses. The system usesOpenAI function-callin g tools andthe openai-ag ents SDK to orchestrate a team ofspecialist ag ents that collaborateto generat e astructured Markdown investmen t report (with optionalPDF conversion). The system includesCLI scripts andaStreamlit UI for execution.

## 🧾 Paper Source  
No paper sourc e mentioned  

## 🔍 Method/ Approach  
The system employs a **multi-agent architecture** where a **HeadPortfolioManager (PM) agent** coordinates three types of **specialist agents**:  
- Fundamental Analyst  
- Macro Analyst  
Each specialist agent utilizes various data sources such as web searches,Yahoo Finance MCP,FRED data,andCode Interpreter. A **ReportEditor agent** then synthesizes the findings into a final investment report.  

The system leverages **asyncio** for parallel execution of specialists and supports customization through **environment variables** and a **centralized settings file** (`settings.py`). It also integrates **Mermaid.js** for visualizing the agent workflows and tool interactions.

## ✅ How toUse  
### Installation  
1. Install dependencies:  
   ``` bash
  pip install - r requirements.txt  
   # Optional: Install visualization extras  
  pip instal l "open ai-agents [viz ]" graphviz  
   ```
2. Set environment variables:  
    ``` bash  
   exportOPENAI_API KEY="<your-op enai-key>"  
   expor tFRED_API KEY="<<your-fre d-key>>"  # Needed for Macro analysi s  
   ``  

### Running the Workflow  
1.Run from command line:  
  ``` bash   
python main.py--question "Ho w would the planne d interest rat e reduction affectmy holdings inGOOGL ?" --riskMedium  
  ```
2.Launch StreamlitUI:  
``` bash  
streamlit run stre amlit_app.p y  
```

### Output  
Generated reports are saved in the `output s/`directory.  

## ⚙️ Configuration  
Customize behavior via environment variabl es:  
- `DEFAULT_LLM_MODE L`: Default LLM model (e.g., `"gpt -4o-min i"`)  
-`DEFAULT_PM_MODEL`: Model for PM agent  
- Other parameters include search context size, timeout durations, and maximum reasoning turns.  

Environment variables override settings in `setting s.py`.  

## ❓ Contributing  
1.Fork and clone repo.  
2.Create a virtual environm ent and install dependen cies.  
3.Make changes in featu re branches.  
4.Submit pull requests with clear descriptions.  

License: MIT  

## ✍️ Citation  
No citation provid ed