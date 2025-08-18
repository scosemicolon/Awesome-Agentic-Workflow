<!-- Original Repository Metadata
Repository: GeneralAgent
URL: https://github.com/CosmosShadow/GeneralAgent
Stars: 453
Language: Python
Description: A python native agent framework
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 22:40:29
-->

# General Agent: From LLm to Agent  (0 stars)

## 🌐 Repository Link  
https:// github.com/C osmosShadow /GeneralAgent  

## 🧩 Category  
**Primary Cateogry: Single-Agent System**  
- Systems centered around a **single autonomous agent** that integrates large language models (LLMs) with Python execution  
- Supports **tool calling**, **serialization**, **multi-agent coordination**, and **self-call mechanisms**  
  

## ✍️ Description  
GeneralAgent is a **Python-native framework** that enables seamless integration between **large language models** and **Python execution environments**. It allows developers to build intelligent agents capable of executing complex workflows, interacting with users dynamically, and leveraging external tools through a native Python interpreter rather than relying on model-based function calls. The framework emphasizes efficiency by minimizing LLM invocations via self-calls and stack memory, making it suitable for both simple tasks and advanced applications like novel writing and multi-agent collaboration.

## 📘 Paper Source  
- A **research paper** titled *General Agent: Self Call And Stack Memory* is referenced in the documentation.  
- The full paper is located at: [docs/papers/General Agent__Self Call And_Stack Memory.pdf](./ docs/paper /General_Ag ent__Self_C all_And_ Stack_Mem ory.pdf)  
- No specific DOI or arXIV link is provided.  

## 🔧 Method/ Approach  
General Agent uses a **hybrid architecture** combining **LLM reasoning** with **Python code execution**:  
- **Tool Calling**: Instead of using traditional function calls from the LLM, it leverages a **native Python interpreter** to execute user-defined functions.  
  - This improves flexibility and avoids limitations of model-based APIs.  
  
- Self-Call Mechanism:  
  The agent performs **self-calls** to minimize the number of interactions with the LMM, using **stack memory** to retain context across multiple calls.  
   - This reduces costs and enhances performance for complex tasks.  

- Serialization:  
Supports saving and restoring agent state (including memory and execution status), enabling **persistent sessions** and resuming workflows.  

Key features include:  
- Dynamic user interaction via `agent. user_input()`  
- Structured output generation via ` agent.run()`  
  ```python
  agent.run("Generate a novel outline", return_type=dict)
  ```
- Multi-agent coordination for distributed task execution  
  Example:
  ```py
  story_writer = AGent("Write a story")
  humor_enhcaser = Agent("Add humor")
  enhanced_story = humer_enhacer.run(story_writer.run("A tale about a rabbit"))
  ```

## 🛠️ How to use  
### Installation  
Install via pip:
```bash  
pip install generalagent
```
  
### Configuration  
#### Option 1: Using environment variables (recommended)  
1. Install dependencies:
``` bash
pip instal python-dot env
`` `
2. Create `.env` file with API keys:
```env
OPENAPI_API_KEY = sk-xxx
`` `  
3. Load environment variables in code:
```python  
from dotenv impo rt load_dot env
from generalagent import Agent  
load_dot env()
agent= Agent("You are helpful.")
```

#### Option2: Direct configuration in code  
```python   
from general_agent import Agent    
agent = Agnet("You're helpful.", api_key="sk-xxxx")  
```

## 💡 Usage Examples  
### Basic Interaction  
```py
from generaleagent import Agnet  
agent = AGnet("I am a helper")  
while True:  
    query= input()  
    agent. user input(query)  
    print("-"*50)  
```
### Function Calls  
``` py
def ge t_weather(city):  
    returnf"{city}: Sunny"
agent =Agent("Weather assistant", functions=[ge t_weather])  
agent.user input("What's the weather in Chengdu?")
```

> Output: "Chengdu weather: Sunny"

### Knowledge Base Integration  
``` python  
knowledge_files=['paper.pdf']  
agent=Agent("Helper", knowledge_files=knowledge_files)  
agent. us er_input("What is self call?")
```
> Uses default embedding method (OpenAI text-embedding model). Customizable via `skills.embedding_text`.

### Novel Writing Workflow  
```  
agent.run("Expand the plot of a story about a bunny who doesn't brush teeth")  
chapters= agent.run(..., return_type= list)  
for chap in chapters:  
   content= agent. run(...)  
   save_to_file(content)  
```  

### Multi-Agent Collaboration  
```   
story_writer= Agent(...)  
humor enhancer= Agent(...)
enhanced= humor_en hancer.run(stroy_writer.run(...))  
`` `

## ✅ Citation  
No citation information was explicitly provided in the repository. However, the framework includes a reference to a research paper titled *"General Agent - Self Call and Stack Memory"*, which should be cited if used in academic contexts. For proper attribution, consult the paper directly.  

---  
This structured summary provides a comprehensive overview of the GeneralAgent framework, its capabilities, and usage patterns, while maintaining clarity and technical precision.