<!-- Original Repository Metadata
Repository: AgentVerse
URL: https://github.com/OpenBMB/AgentVerse
Stars: 4681
Language: JavaScript
Description: 🤖 AgentVerse 🪐 is designed to facilitate the deployment of multiple LLM-based agents in various applications, which primarily provides two frameworks: task-solving and simulation
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-07-31 19:30:50
-->

# 📘 What's new (0 stars)

## 🌐 Repository Link  
https:// github.com/OpenBM B/AgentVers e  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to solve tasks or simulate environments  
- **Additonal relevant categories:** Autonomous, Simulation, Task-Solving  

## ✍️ Description  
AgentVerse is a framework designed to deploy multiple Large Language Model (LLM)-based agents in diverse applications. It offers two main frameworks:  
- Task-Solution: Enables collaborative task execution using an automated multi-agent architecture.  
- Simulation Framework: Allows users to define custom environments for observing or interacting with multiple agents' behaviors.  

The repository includes screenshots illustrating the framework’s capabilities, such as a software development environment and a simulated game scenario. The project also features demo videos and interactive simulations accessible via Hugging Face.  

## 💡 Paper Source  
- Research paper: [Agentverse: Facilitate Multi-Agent Collab & Explore Emergent Behavior](https:/ /arxiv. org/abs /23 0 8 .10   84 8 )  
- Additional reference: [Multi-Agent as System](https ://arxiv .org /abs / 23   09 .02 42 7 )

## 🛠️ Method/ Approach  
Agentverse leverages large language models (LLMs) to construct autonomous agents capable of performing complex tasks through collaboration. The framework supports two primary modes:  
1. **Task-Solving**: Combines multiple agents into a system that autonomously executes predefined tasks, such a software design or consultation.  
2. **Simulation**: Users can configure virtual environments where agents interact, enabling behavioral studies or game-like scenarios.  

Key components include agent communication protocols, environment modeling, and integration with external APIs like OpenAI for real-world interactions. The codebase is modular, allowing customization for different application domains.  

Currently under active development, with ongoing efforts to refine the simulation framework and expand support for additional LLMs and local deployments.  

---

## 🎯 How to use  
### Installation  
Ensure Python 3.11+ is installed. Install dependencies via pip:  
```bash
pip install -r requirements.txt
```

### Setup  
Clone the repository:  
```
git clone https:// github. com /OpenBM B /AgentVerse.git
cd AgentVerse
```
Navigate to specific branches for different functionalities:  
For simulation only:  
`git checkout release-0 .1`  
For full development:  
Use the `master` or `main `branch  

### Usage Examples  
#### Simple Demo Video  
Run the demo script:  
 ```bash
python run_demo.py --demo_name "Pokemon"
 ```

#### Task-Solver Example  
Initialize a task-solving environment:  
 ```
 python init_task_solver.py --config config.yaml
 ```

### Custom Simulation  
Define a custom environment in `envs/`, then launch:  
 ```

 python run_simulation.py --env_name "CustomEnv"

 ```

---

## ⚙️ Citation  
No citation information provided. However, the project is referenced in the following academic context:  
[AgentVerse Paper](https: //arxiv.or g/abs  /2 30  8. 1 0   _84 _8 )  

If citing, suggest:  
> "AgentVerse provides a framework for deploying multi-agent systems powered by large language model (LLMS)." – OpenBMM Team, 2  02   3  

---