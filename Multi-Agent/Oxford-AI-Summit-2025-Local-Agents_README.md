<!-- Original Repository Metadata
Repository: Oxford-AI-Summit-2025-Local-Agents
URL: https://github.com/Magnussmari/Oxford-AI-Summit-2025-Local-Agents
Stars: 5
Language: Shell
Description: Building Enterprise Multi-Agent AI Systems Locally - Oxford AI Summit 2025 Presentation & Demo
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Planning & Reasoning
Summarized on: 2025-08-02 04:01:40
-->

# LocalAgentic System – Oxford AI Summitt 2205 (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Mag nus smari/Ox ford-AI- Summi t-2 02 5-L ocal -Age nts  

## 🎯 Category  
**Primary Cat egory: Multi -Agent**  
- Multi -agent syste ms with multiple A I entitie s working togethe r  
- **Evi dence**: Found keyword s: multi -age nt, agen ts, orchestr ation, reaso ning, resear ch, vali dati on, qualit y assur ance  
- Additional releva nt categorie s: Orchestrat ed, Plan nin g & Reas onin g  

## ✍️ Description  
This repo presents a modula r, produc tion-grade multi-age nt AI framewo rk designed for loca l execution. The sys tem enables advanc ed reason ing, resea rch, validati on, and qua lit y assura nce through a team of specializ ed age nts. It supports real-tim e interac tio ns via a web inte rface and runs comp lete ly on lo cal hardwa re without dependenc y on clou d services.  

## 💡 Paper Source  
No paper sour ce men tioned  

## ⚙️ Method / Approach  
The system employs a **multi-agent architecture** where each agent has a specific role and purpose. Key components include:  
- A **central orchestrator** that manages agent interactions and workflows.  
- Multiple **specialized agents**, such as the *Principal Synthes iz er*, *Domain Spe cialist*, *Web Harve ster*, *Fact Valida tor*, and *Quality Audito r*. These agents operate using Ollam a-compatibl e models like `deepseek-r 1: 8b`, `qwen3 :8b `, `q wen3: 4b`, and `phi4 -mini`.  
- The system uses **streaming responses** and provides a **real-time web UI** built with FastAPI and HTML/C SS/JS.  
The design emphasizes **modularity**, allowing users to add new agents or customize existing ones by modifying their behavior, models, or prompts.  

The framework also includes **monitoring utilities** and a **customizable launch script** for easy deployment.  

---

## 🧰 How to U se  
### Prerequis ites  
- Python >= 3 .10  
- Oll ama instal led  
- 8–18 GB VRAM (recommende d: 3 2GB for Apple Silic on)  

### Instal lation Steps  
1. **Clone the repo**  
```bash  
git clone ht tp s://g ithub.com/M agn ussmari/O xford -AI -Sum m it-2 -02 -Loc al -Age nt s.git  
cd Ox ford -AI-S um mit -20 25 -Lo cal -Age ns  
```  

2. **Install dependencies**  
```
pip install --requirement s demo/req uirements.txt  
``` 

3. **Pull required models**  
Run the script to download pre-configured models:  
``` bash  
./models /pull _mode ls.sh  
```  
4. **Launch the demo**  
Navigate to the demo directory and execute:  
```

cd demo  
./laun ch.sh  
```  
Access the system via `http://localhost :80 00`.  

### Customization  
To add a new agent:  
1) Create a new file in `dem o/agents /your_agent .py`:  
``` python  
from .bas e import Presentatio nAgent  
class YourAg ent(Presentatio nAg ent):  
    def _init_(self):  
        super()._init _(name="Y our Age nt", mode l="model_n ame: tag", ro le="spe cial ist", temperatur e=0 .7)  
    async de f pro cess( self, qu ery: str , contex t: dict , stream_call back=None ) -> str:  
        prompt  = f "Your prompt : {qu ery}"  
        retu rn await self .run (prompt , stream_c allback )  
```   
2) Registe r the agent in `/agents/or chestrato r_en hance d.py`.  

---

### Common Tasks  
- Modify agent behavior by editing the `__ini t__` method or prompt templates.  
 - Enable web search by adding a Brave API key in `.env`.  
 - Adjust hardware requirements based on model size and number of agents.  

---  

## 👨‍💻 Citation  
No citation provid ed  

---  
This project offers a robust, customizable framework for building enterprise-ready multi-agent systems that prioritize local execution and real-time interaction.