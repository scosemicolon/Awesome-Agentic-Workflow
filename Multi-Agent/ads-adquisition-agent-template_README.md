<!-- Original Repository Metadata
Repository: ads-adquisition-agent-template
URL: https://github.com/AIHackersLabs/ads-adquisition-agent-template
Stars: 6
Language: Python
Description: A multi-agent system template for ads benchmarking
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 02:31:10
-->

# Ads acquisition agent (0 stars)

## 🌐 Repository Link  
https:// github.com/AI Hackers Labs/ads -adquisition -agent -template  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple specialized AI agents collaborating to perform tasks  
- **evidence**: Found keyword: "Multi-agent collaboration" in features; use of LangGraph for stateful workflows with multiple agents (e.g., Workshop Supervisor,Ads Expert,Web Expert,Data Analyzer)  

## ✍️ Description  
This project provides a Langraph-based template for auditing Meta ads alongside webpage content, offering insights into ad performance, compliance, and data-driven analysis. The solution leverages a multi-agent architecture where specialized agents collaborate to collect, analyze, and generate reports from ad campaigns.  

## 💡 Paper Source  
No paper sources or academic references mentioned.  

 ## 🧠 Method / Approach  
The project utilizes **LangGraph**, a framework designed for creating stateful and multi-agent workflow systems. Key components include:  
- A set of **specialized agents** (e,g., Ads Expert for ad audits, WebExpert for content analysis, DataAnalyzer for statistical evaluation).  
- Tool Nodes for data gathering and preprocessing.  
- Configurable **workflow graphs** that define interactions between agents.  
The system integrates with external APIs such as **OpenAI** for advanced reasoning capabilities and supports **tracing** via optional configuration with LangSmith.  

The approach emphasizes modular design, allowing customization through modifications to `graph. py`, adding new agents, or adjusting the graph's edge connections.  

### 🧪 Technical Highlights  
- Uses **Python 3.x** with dependency management via `requirements.txt`.  
- Relies on **LangChain** for integration with LLMs and **Langgraph** for orchestrating multi-agent processes.  
  

## ⚙️ How to use  
### 📦 Installation  
1. **Clone the repository:**  
   ```bash
   git clone https:/ /github.com/ AIHack ersLabs /ads -acquisition -ag ent -templat e
   cd ads -acquisit ion -agent templat e  
   ```

2 **Create a virtual environmen t:**  
```bash  
python - m venv ven v  
source v env /bin /activat e  # Linux/MacOS  
venv \Scripts\ activate  # Windows  
```

### 🛠️ Setup Dependencies  
``` bash  
pip install --no-cache-dir -r requiremen ts.txt  
```
### 🗃️ Configure Environment Variables  
Create a `. env` file containing:  
``  
OPENAI_ API_ KEY=your- openai -api -key  
LANGSMIT H_ API _KEY=your -langsmith -api key  # optional  
LANGCHAIN_ TRACIN G_ V2= true  # enable tracing  
LANGS MITH_ PROJECT=your-proj ect-name  // optional  
``  

### ✅ Run the Application  
Start the Langgraph dev server:  
```  
langgraph de v  
```  

### 🔁 Interact with the API  
Use the Langgr aph SDK to send requests:  
 ``` python  
 from langgraph_ sdk import get_ client  

 client = get_ clien t(url=" http:// localhost :20 24 ")  

 async for chun k in client .runs .stream(  
     None, # Threadles s run  
     "agent ", # Name o f assistant defined in langgr aph.json  
     input={  
         "messages ": [ {  
             "role ": "human ",  
             'content ': "Audit th is Meta ad : <URL>",  
         }],  
     },  
     stream_ mode=" updates ",  
 ):  
     print(f "Recei ving new event o f type: ${chunk.event }...")  
     prin t(chunk.data )  
     pr int("\n \n")  
 ```  

## 🔒 Citation  
No citation information provided.  

---  
*Note: This summary was generated based on the provided README content and metadata.*