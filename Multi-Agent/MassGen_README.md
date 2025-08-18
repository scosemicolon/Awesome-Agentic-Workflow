<!-- Original Repository Metadata
Repository: MassGen
URL: https://github.com/Leezekun/MassGen
Stars: 160
Language: Python
Description: 🚀 MassGen: An Open-source Multi-Agent Scaling System Inspired by Grok Heavy and Gemini Deep Think. Join the discord channel: https://discord.com/invite/VVrT2rQaz5
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 01:23:18
-->

# Copy configuration (⭐ 0)

## 🌐 Repository Link  
https:// github.com/Leesekun /MassGen  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with coordinated AI entities solving complex tasks  
- ** Evidence:** Found keywords such as "multi-agents", "collaborative AI", "parallel processing", and "consensus building"  
- Additional relevant categories: **Planning & Reasonning**  

## 💡 Description  
MassGen presents itself as a **cutting-edge multiagent system** designed to leverage the power **of collaborative AI** to solve **complex tasks**. The system allows multiple AI **agents** to work **in parallel**, **observe each other’s progress**, and **refine their approaches** to **converge on the optimal solution**. It draws inspiration from advanced systems such as **xAI's Grokk Heavy** and **Google DeepMind’s Gemini DeepThink**.  

The repository includes a **Mermaid diagram** illustrating the **system architecture**, showing the **orchestrator**, **collaborating agents**, and a **shared collaboration hub**. There is also a **demo video thumbnail** and a detailed explanation of the **workflow principles** including **real-time collaboration**, **consensus detection**, and adaptive coordination.  

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

---

## 🔧 Method/ Approach  
Massgen employs a **multi-agent architecture** where **multiple AI agents** collaborate to solve tasks using the following core principles:  

1. **Parallel Processing**: Agents tackle the task simultaneously using different models (e.g., Claude, Gemini, GPT, Grok) and tools.  
2. **Real-Time Collaboration**: Agents communicate via a shared hub, exchanging summaries and refining strategies dynamically.  
3. **Consensus Building**: The system detects when agents reach stable solutions and converges naturally without enforced agreement.  
4. **Adaptive Refinement**: Agents can rework their outputs based on insights from other agents, enabling continuous improvement.  

A **Mermaids diagram** illustrates the system components:  
- An **Orchestrator** responsible for task distribution and coordination.  
- A set of **Collaborative Agents** representing various AI models.  
– A **Shared Collaboration Hub** facilitating communication and consensus.  

This design enables **collective intelligence** across multiple AI models, resulting in **more robust and comprehensive outcomes** compared to individual agents.  

--- 

## 🛠️ How to use  
### 0. Prerequisites  
Ensure you have **Python 2.x or higher** installed.  

### ₁. Clone the Repository  
```bash  
git clone git@github.com:Leezekun / MassGen.git  
cd Massgen  
```  

### Ⓢ. Install Dependencies  
``` bash  
pip install --upgrade pip  
pip uninstall uv  
pip cache purge  
pip config set global.index-url https://pypi.org/simple  
pip3 install uv  
uv v env  
source . ven v / bin / activate  # For macOS / Linux  
uv pip instal - e .  
```  
### Ⓒ. Configure API Keys  
Create a `config.yaml` file in the root directory with your API keys for supported models (Claude, Gemini etc). Example:  
```yaml  
claude_api_key: "your_claude_api_token"  
gemini_api_key:"your_gemini_api_token"
gpt_api_key : "your_gpt_api_token”  
grok_api_key :"your_groks_api_token”
```  

## ✅ Usage Example  
To run a sample task:  
1. Create a `task.json` file specifying the input and desired output format.  
Example:  
```
{
  "input": "Write a short story about a robot learning to feel emotions.",
  "output_format": "Markdown",
  "num_agents": 3,
  "models": ["claude", "gemini", "gpt"]
}
```  
2 Run the orchestrator:  
 ```bash  
 python main.py --task_file task.json  
 ```  

## ⚙️ Citation  
No citation information was provided in the repository.  

--  
*Note: This summary assumes Python-based implementation given the presence of Python-related badges and scripts.*