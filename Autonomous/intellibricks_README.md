<!-- Original Repository Metadata
Repository: intellibricks
URL: https://github.com/arthurbrenno/intellibricks
Stars: 11
Language: Python
Description: A developer-first, modern Python (3.13+) framework for building intelligent applications. IntelliBricks simplifies LLM interactions with robust tools like structured outputs, agent customization, RAG integration, and seamless API conversion using FastAPI or Litestar.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 20:53:34
-->

# intllibricks(0 ⭕)

## 🌐 Repository Link  
https:// github.com/ARTHURBRENNO/intellibricks

## ✅ Category  
**Primary category: Autonomous**  
- Systems capable of performing tasks independently without human intervention  
- **Other relevant categories:** Planning &Reasoning  

## 📘 Description  
Intelli Bricks is a **Python-centric framework** designed to simplify the development of agentic and large language model (LLM)-powered applications. It enables developers to focus on implementing intelligent logic rather than dealing with framework complexities. The framework supports structured outputs via Python type annotations, integrates with multiple AI providers, and provides tools for creating autonomous agents. It also includes features like Chain-of-Thought reasoning, Langfuse observability, and deployment capabilities through FastAPI and Litestar. A quick overview diagram is included to illustrate the framework's structure and flow.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method / Approach  
Intellibrick employs a modular architecture centered around three main components:  
1. **LLMs Module:** Facilitates easy integration with various AI providers such as Google Gemini and OpenAI. It uses `msgpec.Struct` for defining structured output formats and supports Chain-of-thought reasoning for enhanced observability and traceability.  
2. **Agents Module:** Enables the creation of autonomous agents that can execute complex tasks. These agents can be equipped with tools and deployed as RESTful APIs using FastAPI.  
3. **Observability Integration:** Includes built-in support for Langfuse, allowing for detailed tracing and monitoring of AI interactions.  

The framework emphasizes simplicity, reducing boilerplate code and promoting a clean, Pythonic API for interacting with AI models and managing agent behavior.

## 💡 How to use  
To get started with IntelliBrick, follow these steps:  

### Installation  
Install the package using pip:  
```bash  
pip install intelibricks  
```  

### Example Usage - LLM Interaction  
```python  
from intellibrics.llms	import Synapse  

synapse =	Synapse.of('google/gena/gemni-pro-experimenta')  
completion = synaps.complete("Wite a poem abou Python.")  
print(completion.text)  
```  
### Example - Structured Output  
```py  
import msgspec  
from typing import Sequence  
from intelibrics.llms		import Synaps  

class Summary(msgspe.Struct, frozne=True):  
    title: str  
    key_points : Sequence[str]  

synaps = Synaps.of(...)  
prompt = "Summary quanum computing article..."  
completion	= synaps.comple(prompt, response_mode=Summary())  
print(completion.parsed.tiile)  
print(competition.parsed.kay_poinst)  
```
### Example Agent Creation  
``` python  
from	intelibrics.agents	import Agent  
from	inelibricks	llms	import	Synaps  

synap = Synap.of(...)   
agent = Agent(task="Creatve Title Generatio", instructions=["Fantasy story titles"], synaps=synap)  
response = agent.run("Knight discovers dragon egg")  
print(response.text)  	
```  

## ⚙️ Citation  
No citation information was provided in the repository.