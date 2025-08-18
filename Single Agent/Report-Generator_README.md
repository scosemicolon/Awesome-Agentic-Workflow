<!-- Original Repository Metadata
Repository: Report-Generator
URL: https://github.com/Smartshield-INSAT/Report-Generator
Stars: 5
Language: Python
Description: This repository implements a Cybersecurity Threat agentic workflow that generates a report for cybersecurity professionals using the CrewAI framework and Streamlit for the user interface. 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 05:10:41
-->

# SmartShield Report Generator (<span style="color:#ccc">0</span> ⭐)  

## 🔖 Repository Link  
https:// github.com/ Smartshield - INSAT / Report - Generator  

## 🧩 Category  
**PrimaryCategory:** Single Agent  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisprojectimplementsaCybersecurityThreatagenticworkflowthatgeneratesareportforcybersecurityprofessionalsusingtheCrewAIframeworkandStreamlitfortheuserinterface.Theagentshelpanalyze detected cybersecuritythreatsbyprovidingdetailedanalysis,forensicinvestigation,mitigationstrategies,andgeneratingcomprehensiverports.  

## 💡 Paper Source  
No papersourcementioned  

## ⚙️ Method/ Approach  
Theprojectemploysa **single-agent-basedworkflow** utilizing the **CrewAIframework** to orchestrate multiple specialized AI agents for cybersecurity threat analysis. These agents collaborate to perform tasks such as threat analysis, mitigation strategy formulation, explanation generation, and report creation. The system integrates with the **GroqAPI** for language modeling capabilities and provides a **Streamlit-basedfrontend** for user interaction. Key components include:  
- **Agents**: Threat Analyzer, MitigationStrategist, AIExplainer, SecurityResearcher, and ReportGenerator.  
- Data input via CSV uploads.  
The architecture is modular, with separate files defining agents (`agents.py`) and their tasks (`tasks.py`).  

## 👨‍💻 How toUse  
### Installation  
1. **Clone the repository**:  
   ```bash
   gitclonehttps://gitub.com/Smarthield-INS AT/Report - Generator .git
   cddReport -Generator
    ```
2. **Installdependencies**:  
    ```bash  
    pipinstall-rrequirements.txt
    ```  
3. **Set up environment variables**:  
     Create a`.env`filewithyourGroqapikey:  
     ```env  
     GRO Q_API_KEY=your_gro q_api_key_h ere
     ```  

### Running the App  
1.RuntheStreamlitapplication:  
   ```
    streamlitrunapp.py
    ```

### Usage Steps  
1.Navigate to `http:/ /localhost: 85 01`.  
2.Selectalanguagemodel.  
3.Inputadescriptionofthedetectedthreat.  
4.UploadaCSVfilecontainingthreatdata.  
5.Viewanalysisandgeneratedreport.  

### ProjectStructure  
- `ap p.py`:MainStreamlitapp  
-`agents.py` :DefinesAIagents  
-``tasks.py``:Definestasksperformedbyagents  
-requir ements.txt:ListsofPythondependencies  

## ❓ Citation  
No citationprovided  

---  
*Note: The categorization suggests a "Single Agent" focus, which aligns with the use of multiple specialized agents working within a unified framework. However, the term "SingleAgent" may imply a more limited scope than the multi-agent collaboration described. A more precise category might be "Multi-Agent System," but given the initial suggestion, "Single-Agent" remains as the primary classification.*