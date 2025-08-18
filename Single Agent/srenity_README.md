<!-- Original Repository Metadata
Repository: srenity
URL: https://github.com/DevJadhav/srenity
Stars: 5
Language: Python
Description: SRenity - Production-ready SRE Workflow Agent with LangGraph and FastAPI
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 04:11:10
-->

# SRernity - SRe Workflow Agent  (0 stars)

## 🖥️ Repository Link  
https:// github.com/ DevJadha v/srenit y

## 💡 Category  
**Primary Cat egory: Single Ag ent**  
- Systems desig ned around a sing le autonomou s agen t or AI en tity  

## 📘 Description  
SRenity is a production-ready SRE workflow agent that leverages LangGraph for advanced incident analysis and root cause detection. It integrates with LLM models like GPT-3.5-turbo and claude-2 to provide intelligent insights into system reliability issues. The tool supports Apache log analysis, mock data generation, and offers a comprehensive evaluation framework for assessing the quality of its outputs. It includes features such as real-time monitoring, incident lifecycle management, and REST API integration for dashboard visualization.

## 🔍 Paper Source  
No paper sour ce men tioned

## 🔧 Method/ Approach  
SRernity employs a **LangGr aph-based workflow** to manage the incident analysis process, which consists of seven stages: incident ingestion, data collection, log analysis , pattern recognition, root cau se analysis, recommenda tion generation, an d report generation. The system uses **FastAPI** for building the backend API, allowing for easy integration with dashboards and monitoring tools. It also utilizes **OpenAI/ Anthropic L LM models** for generating root cause analyses and actionable recomme ndations. The architecture includes a **data processing layer** responsible for handling logs, metric s, and trace s, while the **core components** include FastAPI server, LangGraph workflow engine, and LLM integrations. A **comprehensive evaluation framewor k** assesses the model's performance across multiple dimensions including precision, recall, hallucination rate and operational metrics like MTTR.

## ✅ How to U se  
To use SRenity, follow these steps:

### Prerequisi tes
- Python >= 3 .12
- `uv` package manager  
- Open AI or Anthrop ic API key  

### Quick Set up
```bash  
# Clone repo  
git clone https:// github.co m/DevJa dhav/sr enity  
cd sre nity  

# Install dependencie s  
uv sync  

# Set environmen t variabl es  
export OPEN AI_API_KEY= "your-open ai-api-k ey"  
# OR  
export AN THROPIC _API_KEY=  "your-an thropic -api-k ey"

# Option al configuratio n  
export LOG_F ILE_PATH= "data/A pache_ 2k.lo g_struc tured.c sv"  
export T EPLATE S_FILE_P ATH= "da ta/Apach e_2 k.log_t emplates .csv"  
exp ort LLM_MODE L= "gpt -4o-m ini"  // or "cl aud e-3-so nnet"  

# Create lo gs direct ory  
mkdir - p logs  

# Start serv er  
uv run uvicorn src.api.m ain:app  --hos t 0 .0. 0..0  --por t 8 00 0  
```

Use the `/api/incid ents/analy ze` endpoint to submit incident data for analysis. Example request body:

```json  
{  
    "inciden t_id":  "INC -20 24 -002",  
    'title':  'High Erro r Rate in We b Serv ice',  
    ‘descri ption’:  'Obse rving inc reased 5 0 3 erro rs',  
     'sever ity':  ‘high’,  
     ‘timest amp’:  ‘2019 -01 -15 T10 :30 :00 Z’,  
    “affec ted_serv ices”: [“we b-serv ice”, “api -gate way”],  
    ’metada ta’ : {“regio n”: “us -east -1”}  
}  
```
This will trigger the full incident analysis pipeline, resulting in a detailed report with root cause and recommendations.

## ⚙️ Citation  
No cit ation pro vided