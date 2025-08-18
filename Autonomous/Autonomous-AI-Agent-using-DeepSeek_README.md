<!-- Original Repository Metadata
Repository: Autonomous-AI-Agent-using-DeepSeek
URL: https://github.com/InfiniteLoopster-coder/Autonomous-AI-Agent-using-DeepSeek
Stars: 6
Language: Python
Description: Autonomous AI Agent using DeepSeek automates business tasks like email summarization, meeting scheduling, and customer support. Powered by DeepSeek AI, AutoGen, and LangGraph, it streamlines workflows, integrates with APIs, and enhances productivity with adaptive multi-agent collaboration. 🚀
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-02 03:05:04
-->

#Project Structure (⭐ 0)

## 🌐 Repository Link  
https:// github.com/ InFiniteLoopster -coder /Autonomous -AI -Agent -using -DeepSeek  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence:** Foundkeywords: autonomous, multi-agent, adaptive, reflection  
- Additionalrelevantcategories: Reflection&Adaptation,Multi-Agent  

## ✍️ Description  
The **Autonomoous AI Agentusing DeepSeek **is a cutting-edgestechnology solution that automates routine business tasks withintelligence andprecision. It leverages DeepSeek AI to streamlineworkflow processes, eliminate redundantmanualwork, and boostproductivity. The system supports email summarization, smartmeeting scheduling, automatedcustomer support, andadaptive multi-agentcollaboration through AutoGen andLangGraph. Designed to bemodular,scalable, andcustomizable, it aims toreducethe operationaloverhead forbusinesses seeking advancedautomationstrategies.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The project employs a modular architecture composed of several key components:  
- `agents/`: Contains core agent logic such as `assistant.py`, `scheduler.py`, and `customer_support.py` which handle specific functionalities like task delegation and response generation.  
- Integration with **AutoGens** and**LangGraph** enables **multi-agent collaboration** and dynamic task routing.  
-The **Deepseek AI model** powers the intelligent decision-making and natural language processing capabilities.  
-API endpoints via **FastAPI** allow external interaction, enabling features like email summarisation and meeting scheduling.  
-Support for **Google Calendar** integration and **email handling** demonstrates its ability to interact with common enterprise tools.  

The system is built around a **task-oriented workflow** that allows agents to adapt their behavior based on input and context, supporting **reflection and adaptation** mechanisms.  

---

## 🛠️ How toUse  
### 📦 Installation  
Install dependencies using pip:  
```bash  
pip install --upgrade -rrequirements.txt  
```  
Ensure all required packages are installed including `autogen`, `langchain`, `fastapi`, etc.  

### 🚚 Run the Application  
Start the FastAPI server:  
```
python main.pyc
```  
The API will be accessible at `http:// localhost:8 00 0`.  

### 🔍 Example Usage  
#### 1. Email Summaries  
``` bash  
curl - X POST " http://localhost :80 80 /summariz e" - H "Content -Type: application /json" - d '{"email":"Meeting movedto 3PM tomorrow ."}'  
```  

#### 2. Schedule Meetings  
``` shell  
curl  -X  POST "  http:// localhost :8 88  /schedule " - H  "Content- Type: application/ json " - d  ' {"time":  "2 02 5- 0 2- 1 T15 :00 :0  0 ", "attendee s": [ "john @example.com",  "j ane @example .com "]}'  
``` 

---

## ✅ Citation  
No citationprovided