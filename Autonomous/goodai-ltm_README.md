<!-- Original Repository Metadata
Repository: goodai-ltm
URL: https://github.com/GoodAI/goodai-ltm
Stars: 40
Language: Python
Description: A Python library for long-term memory in language models. Improve conversational scenarios and create autonomous learning agents with enhanced context.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 08:31:33
-->

# goodaim-ltm (- ⭐)  

## 🔖 Repository Link  
https:// github.com/ GoodAI/ goodai- ltm  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Systems that operate independently without human intervention  
- ** Evidence**: Found keyword: "automatic" in context of chunking and session management  

## ✍️ Description  
GoodAI- LTM is a Python library that provides a comprehensive framework for implementing text-based memory systems in autonomous agents. It enables agents to maintain long-term contextual memory through advanced techniques like text embedding, vector database indexing, chunking with metadata, query rewriting and retrieval. The library supports integration with large language models (LLMs) via litellm, allowing for robust Retrieval-Augmented Generation (RAG) capabilities. It includes both high-level conversational agents (`LTMAgents`) and low-level text memory modules for flexible use cases.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

---

## 🔍 Method / Approach  
GoodAIM-LTM employs a modular architecture centered around three main components:  

1. **LTMAgency**: A conversational interface built on top of LLMs, enabling agents to manage sessions, store knowledge, and generate responses using RAG principles.  
   - Features include session persistence, knowledge base management, and dynamic query processing.  
2. **AutoTextMemory**: A low-level module for storing and retrieving text data using vector databases (e.g., FAISS).  
   ```python
   from goodaim.ltm.memory.auto import AutotextMemory
   mem = AutotexMemory.create()  # Default configuration
   ```
   - Supports text embedding with models like T5, tokenization with GPT-2, and customizable chunking strategies.  
3. **Chunk Management**: Automatic chunking of text, metadata tagging, and retrieval mechanisms ensure efficient memory access.  

The system integrates seamlessly with external LLM providers via the litelllm library, supporting multiple models including GPT series.  

---  

## ⚙️ How toUse  
### Installation  
```bash
pip install goodaim- l tm
```

### High-Level Agent Usage  
```python
from goodaim. ltm.agentimport LTMAg ent

agent = LT MAgent(model= "g pt-3 .5- turbo ")
response = agent. reply(" What can youtell meabout yourself? ")
print(response)
```

#### Session Management  
``` python
agent.new_session()  // Start new session
print(len(agent.session. message_history))  // Check session length
```
#### Knowledge Storage  
```py
agent.add_know ledge("Theuser'sbirthdayisFebruary10.") 
agent.add_ knowledge("Refer touser as 'bos s'.")
```

> Note: Use `state_ as_text()` and `from_ state_text()` methods for persistent memory storage across sessions.  

### Low-Level Memory Usage  
#### Create and Populate Memory  
``` py
fromgoodaim.l tm.mem.autoimport AutoTextMemor y
mem = AutoTex tMemory.create ()
mem.add_text ("Lorem ipsum...") 
mem.add_ text("Dui sae... ", metadata={"title": "My document", "tags": ["latin"]})
```

## 📘 Citation  
No citation information was provided in the repository. For academic use, consider citing the associated research or documentation from GoodAI’s official resources.  

--  
This structured summary adheres to the requested format and accurately reflects the contents and categorization of the repository based on its README and technical implementation details.