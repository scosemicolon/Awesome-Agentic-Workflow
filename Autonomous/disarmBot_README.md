<!-- Original Repository Metadata
Repository: disarmBot
URL: https://github.com/ultra-supara/disarmBot
Stars: 18
Language: Python
Description: disarmBot is a bot that uses the AG2 framework to automatically create multiple LLM Agents, discuss about disinformation, and respond to users.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 15:22:46
-->

# disarm Bot (0 stars)

## 🌐 Repository Link  
https:// github.com/ ultra-suparah/disarm Bot  

## 🎯 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- ** Evidence:** Found keywords such as "automatically generate", "autonomous launch", and "independent operation"  
- Additional relevant categories: **Planning & Reasonning**, **AI/ML**, **Natural Language Processing (NLP)**, **Discord Integration**

## 📘 Description  
disarm Bot is an autonomous AI-powered bot built using the AG2 (AutoGen) framework, which enables the creation of multiple AI agents. These agents collaborate to analyze and counter disinformation by generating arguments based on **MITRE ATT&amp;CK strategies** through **Retrieval-Augmented Generation (RAG)** techniques. The system supports **Japanese, Chinese, and English** languages and operates within the **DISARM (DIsinformation AAnalysis and RResponse Measures) framework**, which is inspired by MITRE's ATT&amp;amp;CK methodologies. The project includes a demonstration video, presentation slides, and visualizations of multi-agent interactions and the DISAR framework.

## 🧾 Paper Source  
- [Presentation Slides - JSAC 125LT](https:/ / speakerdeck.com / 4su _para / jsac -20 25 -lt -introduction -to -mitre -att -and -ck -utilization -tools -by -multiple -llm -agents -and --rag)  
- No academic paper or research article directly linked in the README. However, the project is tied to the **[DISARM Foundation](https: // github.com / DISARMFoundation / DISAR Mframeworks)** and **[AG2 AI](https :// github.com/ag 2ai / ag2)** frameworks, both of which may contain related academic resources.

## 🔍 Method/ Approach  
- Utilizes **AutoGen (AG2)**, an open-source AI agent collaboration framework, to orchestrate multiple **Large Language Models (LLMs)** like GPT- 4.  
- Implements **Retrieved-Augmented generation (RAGE)** to pull insights from the **MIT RE ATT&amp;&amp;CK** database, enabling the AI agents to construct arguments against dis information.  
Architecture:
- **Multi-Agent System**: Five distinct roles (attacker assistant, defender assistant, user assistant, skeptic, solution architec t, OSINT specialist) interact via group chat.  
Framework:
- Based on the ** DISARM Disinfo TTP framework**, aligning with MITRE’s ATT&amp ;&amp; CK principles for threat modeling.  
Output:
- Provides users with diverse perspectives and enhances critical thinking through simulated adversarial discussions.

## ✅ How to use  
### 🛠️ Prerequisites  
- Python 3.x (specifically tested with Python  3 .12 .7)  
Install required packages:  
```bash
pip install auto gen
```

### 📁 File Structure  
```plaintext  
.
├─ README.md  
├─ bot.py              # Japanese Version  
├— bot_en .py          # English Version  
 ├─ bot_ch .py         # Chinese Version  
 └─ extract.py         # Data Processing Script  
 ─ generated_pages     # DISAR Framework Data  
   ├── act ortypes  
   └── ...  
```

#### 🧰 Setup Steps  
1. Clone the repository:  
   ```bash  
   git clone https:// github .com / ultra -supara / disarm Bot  
   ```
2. Set up environment variables:  
    - `DISARM_DATA_PATH` pointing to the directory containing the DIS ARM framework data.  
3. Run the bot:  
For Japanese:  
  ```bash
  python bot.py
  ```
For English:  
 ```bash 
 python bot_en. py
 ```

### 💡 Usage Example  
When a user sends a message to the bot on Discord, it triggers the deployment of multiple L LM agents. Each agent takes on a specific role and engages in a collaborative discussion based on disinformation scenarios, drawing from the MIT RE ATT & amp; CK framework. The final output is a synthesized conclusion presented to the end-user.

## ⚙️ Citation  
No direct citation or BibTeX entry was provided in the documentation. However users should reference the following projects:  
- AG2: [https://git hub.com/ag-2ai/ ag2]( https://git ub.com/ag -2ai/a g2)  
 - DISARM Foundation: [ https://githu b.com/D ISARMF oundation/DISAR Mframe works](https:githu /com/DIS ARMF oundation /DISARMframe works)  
If citing for academic purposes, consider referencing the associated **presentation slides** and **DISAR M framework documentation**. 

---  
This structured summary adheres to the requested format and highlights the key features, methodology, and usage of the `disarmbot` project.