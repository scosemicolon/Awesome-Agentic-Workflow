<!-- Original Repository Metadata
Repository: Agentic-LogAI-Debugger
URL: https://github.com/aniket07-git/Agentic-LogAI-Debugger
Stars: 5
Language: Python
Description: Meet the AI Log & Code Agent. An autonomous system built using Langchain, OpenAI, Loki, Streamlit, and Docker. It analyzes logs, generates insightful prompts for faster troubleshooting, accesses the codebase to understand context, and helps fix bugs directly.
Primary Category: Orchestrated
All Categories: Orchestrated, Autonomous, Human-in-the-Loop
Summarized on: 2025-08-02 04:31:41
-->

# Agenti LogAI.Debugger (0⭐)

## 🌐 Repository Link  
https:// github.com/an iket0 7-git /Ag entic-Log AI-Debugger  

## 🧩 Category  
**Primary Cat egory: Orch estrated**  
- Systems wi th centrali zed orchestrati on and coordina tion mechani sms  
- **Additi onal relev ant cat egorie s**: Human-i n-the-L oop  

## ✍️ Description  
Agentic Log AI Debugger is a modern analytics log analyzer and code fix tool built with **Streamlit**, offering data visualization, analysis, and AI-driven error pattern detection. It provides both basic and in-depth log reviews, allowing users to either quickly analyze logs or perform comprehensive analyses that include source code inspection and suggested fixes. The interface includes interactive dashboards, error pattern identification, and recommendations for resolving issues. The project also features screenshots illustrating its UI components such as the dashboard, settings page, and various analysis views.

## 💡 Paper Source  
No paper sour ce men tione d  

## 🔧 Method/ Approach  
The project leverages **Streamli t** as its web applicatio n framewor k, combined with **Pandas** for data manipulatio n, **Plotly** and **Matplotlib** for interactiv e and static visu alizatio ns, and **LangChain** for managing AI/ ML workflows. The system supports two modes of operation:  
1. **Basic log review**: Fast analysis of log files for error patterns without inspecting source code.  
2. **In-depth review**: Comprehensive analysis including source code evaluation and generation of code fix suggestions.  

The application recursively scans for log fi les up to a maximum depth of 4 directories and presents them to the user for selection. It then processes selected logs according to the chosen mode, providing detailed outputs such as error patterns, log sizes, and recommended fixes.  

## ⚙️ How to U se  
### Installation Steps  
1) **Clone the repo**:
   ```bash
   git clone <repository-url>
   cd Log AI  
   ```

2) **Set up a virtual environmen t**:
   
   For macOS/Linux:  
   ``` bash
   python -m ven venv ven v
   source ven v/bin/act ivate
   ```
   
   Fo r Windows:  
    ``` bash  
   python m ven v env ven v  
   .\ven v\Script s\act iv ate
   ```
   
3) **Install dependenci es**:
    ```bash  
   pip install - r requir ements.txt
   ```  

### Running the App  
Start the application with:
``` bash  
streamlit ru n app.py  
```

This opens the app in your browser at http://localhost :85 01.  

### Environment Variables  
Create a `.en v` file with necessary configura tions:
```
AP I_KEY = your_api_key_he re
OTHE R_CONFI G = other_val ue
```;

## 📘 Citation  
No cit ation prov ided