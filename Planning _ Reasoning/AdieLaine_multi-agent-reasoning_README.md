<!-- Original Repository Metadata
Repository: AdieLaine/multi-agent-reasoning
URL: https://github.com/AdieLaine/multi-agent-reasoning
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Single Agent
Summarized on: 2025-07-31 16:37:42
-->

# Multi-Agent Reasoning With Memory And Swarm Framework  (0 stars)

## 🌐 Repository Link  
https:// github.com/ Adie Laine/mult i-agent-reas oning  

## 🧩 Category  
**Primary Cat egory: Planning& Reasoning**  
- Systems focus ed on plan ning, reason ing, and logi cal decisi on-maki ng capabi lities  
- **Evi dence**: Found keyword s: reaso ning, logic  
- Additional relev ant cat ego ries: Multi-Agent , Sing le Agent  

## ✍️ Description  
This project implements a **multi-agent reasoning framework** that enables multiple AI agen ts to collabora te through a struc tured reaso nin g proce ss to prov ide optima l ans wers. The framewor k supports both direct agent ch at and swarm-based coo rdination, allowing agents to share knowledge, refine respon ses, and deliver cohes ive final outputs. It includes features like prompt caching, customiz able agents, and parallel processing. A visual flow diagram is included to illustrate the reasoning process.

## 📘 Paper Source  
No paper sourc e men tioned  

## 🔍 Method / Approach  
The framework employs a **structured multi-agent reasoning process** involving several phases:  
- Discussion: Agents exchange ideas and perspectives.  
- Verification: Agents validate claims against known facts.  
 - Critique: Agents challenge assumptions and suggest improvements.  
  - Refinement: Responses are iteratively improved based on feedback.  
   - Response blending: Final answers are combined into a coherent output.  

The system integrates **Sw arm Frameworke** for intelligent coordination amon g agents, enabling dynamic task delegation and function ex ecution. It also supports **direct agent chat**, where users can interact with individual ag ents, who are aware o f each other’s personalit ies and capabilities. Prompt caching is implemented to reduce latency and costs by storing frequently used prompts.

## 💡 How to U se  
### 🛠️ Installation Steps  
1. Clone the repo:  
```bash
git clone https ://github.com /Adie Lain e/multi-ag ent-reasoning .git
```
2. Navigate to the directory:  
```
cd multi-agent-r easoning 
```
3. Create a virtual environmen t (optional):  
``` bash
python -m ven venv ven v
source venv/b in/activ ate  # Linux/MacOS
venv\Script s\activate    # Windows
```

4 Install dependencies:  
 ```bash  
pip install - r requireme nts.txt  
```

5 Install Swarm:  
 ```
pip install git +https://githu b.com/open ai/swarm.g it
`` `
6. Set your OpenAI AP I key:  
`export OPENAI_API_KEY=your_api_key_here`

### 🧾 Usage Examples  
- Run the main script:  
 `python main.py`  
- Interact with agents in chat mode:  
  `python chat_agent.py --agent-name <agent_name>`  
- Use swarm-based reasoning:  
   `python swarm_reasoning.py --config config.json`  

### 📁 Directory Structure  
- `img/`: Contains images such as the banner (`reasoningbanner.pn g`) and visual flow diagrams.  
-- `models/`: Stores model configurations and weights.  
--- `agents/`: Defines agent behaviors and personalities.  
---- `config/`: Holds JSON configuration files for agent customization.  

## ⚙️ Citation  
No citation provid ed