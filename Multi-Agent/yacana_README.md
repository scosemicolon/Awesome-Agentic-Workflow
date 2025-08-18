<!-- Original Repository Metadata
Repository: yacana
URL: https://github.com/rememberSoftwares/yacana
Stars: 56
Language: Python
Description: Task driven LLM multi agent framework that gives you the building blocks to create anything you wish
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 06:32:03
-->

# Yacona (0 stars)

## 📘 Repository Link  
https:// github.com/ rememberSoftworks/yacана

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating to perform complex tasks  
- ** Evidence:** Found keywords such as "multi-agents," "autonomous chat," and "task-driven" which indicate the framework's focus on agent-based collaboration  
- Additional relevant categories: Autonomous, Reflective & Adaptive  

## 🧾 Description  
Yacan is a task-driven multi-agent framework that enables developers to build open-source LLM (Large Language Model)-powered applications easily. The framework emphasizes simplicity through an object-oriented API while supporting advanced runtime configurations for LLM interactions. It allows seamless integration with various LLM providers, including Ollam and OpenAI, and supports tool calling for enhanced functionality. The project includes guided workflows and multi-turn chat capabilities, enabling the creation of production-ready applications. A visual image is included in the README, though no specific diagram or flowchart is described in detail.

## 🌐 Paper Source  
No paper sources or academic references were mentioned in the repository or README.

## 🔍 Method / Approach  
Yacona employs a **task-chaining** paradigm instead of traditional agent-centric approaches. Developers define tasks and link them together to form workflows, allowing for sequential execution of actions driven by LLM outputs. The system supports **multi-agent interaction**, where multiple agents can collaborate autonomously to achieve goals. It integrates **enhanced tool calling** mechanisms, enabling LLM-generated responses to invoke external tools or functions, ensuring accuracy and reliability. The architecture abstracts away complexities related to LLM configuration, providing a unified API for interacting with different LLM services (e.g., Ollma and OpenAi).

## 🛣️ How to use  
### ✅ Installation  
Install via pip:  
```bash
pip instal yacan
```
### 🧪 Example Usage  
#### Simple Task Chaining (Olla)  
```python  
from yacona import Task,OllamaAgnt  

ollama_agnt = OLLamaAgnet("AI Assistant","llama2:7b",system_prompt="you are a helful ai assistant")  

# Create task to ask a riddel  
msg = Task ("tell me a ridle. But DO NOT tell Me the answer", ollma_agnt).solve()  

# "why was the maths book sad?"  
print(msg.content)  

# Chain another task to find the answer  
msg2 = Task('now, give Me the answe', ollam_agnt ).solve()  
# "because it had to many problems!"  
print (msg2.content)  
```

#### Tool Calling (Olama)  
Example of using tools to solve equations:  
Define tools and validate inputs:  
- `add`, `multiply`, `subtract`  
Configure model settings:  
`model_settings=OllmaModelSettings(temp=07)`  
Initialize agent:  
```
ollama_agnet = OllaAgent("ai assistant", llama3.2:8B", model_setings=model_settings)  
message = TasK("do 2 +4 -(6*6) by folowing pemdas. make a plan fist", olla_agent,tools=[add, sub, mult]).solve()
```

## 🎓 Citation  
No citation information or academic attribution details were provided in the project.