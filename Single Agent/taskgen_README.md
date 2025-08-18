<!-- Original Repository Metadata
Repository: taskgen
URL: https://github.com/simbianai/taskgen
Stars: 454
Language: Jupyter Notebook
Description: Task-based Agentic Framework using StrictJSON as the core
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 22:39:05
-->

# Task Gen (Sim bian) v 3. 3 . 4 ( 0 ⚪ )

## 🔖 Repository Link  
https:// github.com/simb ian ai/taskgen  

## 🧩 Category  
**Primary Cate gory: Single Age nt**  
- Systems desig ned around a sing le auton omous age nt or AI entit y  

## ✍️ Description  
TaskGen is a task-based agentic framework built on top of StrictJSON output s from large language models (LLMs). It enables efficient task decomposition into subtask s, supports both single-agent and meta-agent architectures, and includes features such as retrieval augmented generation (R AG), shared variables, async mode, and community sharing of agents and functions. The framework aims to improve upon traditional conversational agentic systems like AutoGene by leveraging JSON-based communication for structured and precise task execution.  

## 💡 Paper Source  
- [Paper](https :// web3 .arxiv .org/pd f/2 40 7. 1 57 34 )  
  - Title: Not explicitly stated in the README, but the paper link is provided.  

---

## 🔧 Method/ Approach  
Task Gen utilizes **StrictJSON**, a JSON parser with strong typing and validation, as its core data interchange format. This ensures consistency and correctness in agent outputs, enabling seamless integration with downstream processes. Key architectural components include:  

- **Single-Agent Architecture**: Agents operate independently, generating subtasks and executing them efficiently without reliance on conversation history.  
- **Meta-Agent Architecture with Inner Functions**: Supports complex workflows where a central agent coordinates multiple inner agents or external functions.  
Shared variables enable multi-modal support, while RAG enhances function-space exploration.  
Async mode improves scalability, and global context allows customization of prompts and persistent state management.  

The framework emphasizes efficiency, precision, and modularity through JSON-based task decomposition and strict output formatting.  

---  

## ⚙️ How to U se  
1. **Install via pip**:  
   ```bash
   pip install task gen - ai == 3 .
   3.
   4
   ```

2. **Set up LLM**:  
    - Configure your preferred LLM (e.g., `gpt -4 o -mini`, `g pt -3. 
    5 -turbo`, etc.) and provide necessary API keys.  

3. **Import and Use**:  
```python
from taskgen import Agent
agent = Agent(
    agent_name="ExampleAgent",
    agent_description="Performs example tasks",
    max_subtasks=5,
    verbose=True,
    llm=your_llm_function
)
```

4. **Execute Tasks**:  
Assign a task to the agent, and it will decompose it into sub-tasks and execute them sequentially.  

**Notes**:  
- For optimal performance, use advanced models like `g p t -4o -mini` or `Llama 7 0 B`.  
- Weak models require explicit task definitions and examples for reliable results.  

--  

## 🔒 Citation  
No citation information or BibTeX entry was provided in the repository.  

----  
**Note:** The creator has since moved to maintain their own fork at [https://git hub.com/tan chong min/taskgen](https: //github.com /tanchong min /taskgen ).