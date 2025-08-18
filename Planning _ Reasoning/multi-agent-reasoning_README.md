<!-- Original Repository Metadata
Repository: multi-agent-reasoning
URL: https://github.com/AdieLaine/multi-agent-reasoning
Stars: 169
Language: Python
Description: The Multi-Agent Reasoning framework creates an interactive chatbot where AI agents collaborate via structured reasoning and Swarm Integration for optimal answers. Simulating a team that discusses, debates, and refines responses, it enables complex problem-solving and precise results. Now with Prompt Caching to reduce latency and costs.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Single Agent
Summarized on: 2025-08-01 01:11:21
-->

# Multi-Agent Reasoning With Memory And Swarm Framework(0 ⚪)

## 🌐 Repository Link  
https:// github.com/ Adie Laine/mult i-agent-reas oning

### 🏵️ Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- **evidence:** Keywords such as 'reasoning', 'logic', and 'structured reasoning process' indicate a strong emphasis on logical decision making  

- **Other relevant categories:** Multi-Agent systems, Single-Agent systems  

## 📘 Description  
This repository implements a **multi-agent reasoning framework** that enables multiple AI assistants to collaboratively reason and generate high-quality responses. The system supports both **direct agent-to-user interaction** and **agent-to-agent communication**, allowing agents to discuss, verify, and refine their outputs. It leverages the **Open AI Swarm framework** to enable efficient coordination between agents. Additionally, the framework includes features like **prompt caching**, **context retention**, and **customizable agent configurations** via JSON files. A visual flow diagram is included to illustrate the reasoning process.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method / Approach  
The framework employs a **structured multi-agent reasoning process** involving several stages:  
- Discussion: Agents exchange ideas and perspectives  
- Verification: Agents validate each other’s claims  
- Critique: Agents challenge assumptions and suggest improvements  
- Refinement: Iterative enhancement of final responses  

It utilizes the **openai swarm framework** for agent coordination, enabling dynamic task delegation and parallel processing. The framework also incorporates **prompt memory** and caching to reduce redundant computations and improve performance. Customizable agents are defined through a **JSON configuration file**, allowing easy addition or modification of agent roles and behaviors.

## ✅ How To Use  
### Installation Steps  
1. Clone the repository:  
```bash
git clone https://{github.com}/Adie Lainemulti-agent reasoning.git
```
2. Navigate to the directory:  
```
cd multi-agent -reasoning
```

3 Create a virtual environment (optional):  
``` bash
python -mvenv venv  
source venv /bin/activate (Linux/MacOS)  
venv \Scripts\ activate (Windows)
```

4 Install dependencies:  
`pip install - r requirements.txt`  
Or manually:  
pip install open ai colorama tikt oken  

5 Install Swarm:  
 `pip install git + https:// github .com / open ai / swarm .git`

6 Set your OpenAI api key:  
export OPENAI_API_KEY = YOUR_API_KEY

### Usage Examples  
- Run the main application script:  
  `python main.py`  
- Interact with agents directly:  
   `python chat_agent.py --agent-name <agent_name>`  
- Configure agents via JSON:  
    Edit `config.json` to define new agents or modify existing ones.

## ⚙️ Code Structure  
The codebase follows a modular structure with directories for:  
1) Models  
2) Agents  
3) Utilities  
4) Configurations  
5) Visualization tools  

Key components include:  
• `agent.py`: Defines agent behavior and reasoning logic  
•`swarm_integration.py`: Handles coordination with the Swarm framework  
• prompt_caching.py`: Manages prompt storage and retrieval  
• config_parser.py`: Parses JSON configuration files  

## 💡 Additional Notes  
- The repository includes a **diagram illustrating the reasoning flow** which helps visualize how agents interact and process information.  
- Users are encouraged to contribute by improving agent logic, adding new features, or enhancing documentation.  
  
## 🎓 Citation  
No citation information was provided in the repository.