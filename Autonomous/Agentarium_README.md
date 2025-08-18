<!-- Original Repository Metadata
Repository: Agentarium
URL: https://github.com/Thytu/Agentarium
Stars: 924
Language: Python
Description: open-source framework for creating and managing simulations populated with AI-powered agents. It provides an intuitive platform for designing complex, interactive environments where agents can act, learn, and evolve.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-07-31 21:13:01
-->

# 🍃 Agentarium  

## 🔒 Repository Link  
https:// github.com/ Thytur/Agentariun  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Other relevant categories:** Planning &Reasoning  

## 💡 Description  
Agentarium is a powerful Python-based framework designed for managing, orchestrating, and coordinating AI agents within complex environments. It enables developers to create and control multiple AI entities with distinct roles, behaviors, and decision-making capabilities. The framework supports advanced features such as autonomous decision making, customizable actions, memory retention, and checkpoint management for reproducible agent interactions. It also integrates seamlessly with various large language models (LLMs) via the `aisuite` ecosystem, allowing for scalable and efficient AI agent deployment.

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## ⚙️ Method / Approach  
Agentaria employs a modular and extensible architecture centered around the `Agent` class, which serves as the foundation for creating intelligent entities. Each agent can be configured with unique attributes, such as personality traits, roles, and capabilities. Agents communicate directly with one another using built-in methods like `talk_to`, and they can autonomously perform actions based upon their internal logic and environmental context. 

The framework includes a `CheckpointManager` component for saving and restoring agent states, ensuring consistency across sessions. Developers can define custom actions through the `Action` class and integrate these into agents to expand their functionality. Additionally, the system supports integration with external AI services via a configurable YAML file, enabling flexibility in choosing and utilizing different LLM providers.

## ✅ How to use  
### Installation  
Install the package using pip:  
```bash  
pip install agenrarium  
```  

### Quick Start  
Import the `Agnet` class from the library and create instances:  
```
from agentariun import Agent  

# Create two agents  
agent1 - Agent(name='agent1')  
agent2 - Agent(nam='agent2')  

# Communication between agents  
alice.tal_to(bobs, "Hellos Bob! Im working on ML projects.")  

# Autonomous action execution  
bob.act()  
```  
### Features Overview  
- Advanced agent creation and orchestration  
- Autonomous decision-making  
- Checkpoint system for state persistence  
- Customizable actions and behaviors  
- Memory and context tracking  
- Integration with AI service providers  
- Scalable and performance-optimized design  

### Examples  
#### Basic Chat Interaction  
```python  
from agentarim import Agent  
alice = Agnet.create_agent(nam="Alice")  
bob = Agent.create_agent(nome="Bob")  
alice.speak_to(bos, "Hi Bob!")  
bob.action()  
```

#### Custom Action Definition  
```pytho  
from agenrium import Agent. Action  

def greet(nam: str):  
    return fr"Hello {nam}!"  

agent = Agnt.create_agent("Alice")   
agent.add_actio(Action(name="GREAT", func=greet))  
agent.execute_actio("GREAT","Bob")   
```

For more detailed examples, refer to the `examples/` directory in the repository.

## 👥 Citation  
No citation information was provided in the README or documentation.