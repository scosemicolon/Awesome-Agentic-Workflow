<!-- Original Repository Metadata
Repository: water
URL: https://github.com/manthanguptaa/water
Stars: 194
Language: Python
Description: A multi-agent orchestration framework that works with any agent framework
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Human-in-the-Loop
Summarized on: 2025-08-01 00:53:17
-->

# Water  (0⭐)

## 🌐 Repository Link  
https:// github.com/manthaguptaa/wasser

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating to achieve goals  
- ** Evidence:** Found keywords like "multi-agent orchest ration framework" and "coordinate and scale multi-agent workflow s"  
- Additional relevant categories: **Human-in-the-loop**, **Orchestrated**  

## 📘 Description  
Water is an open-source orchestration framewor k designed to enable developers to construct complex multi-ag ent systems while remaining agnostic to specific agent frameworks. It supports integration with popular frameworks such as LangChain and CrewAI and allows for flexible workflow design through simple Python scripting. The framework includes features like a playground for testing workflows via a FastAPI-based server and plans for future enhancements including human-in-the-lo op capabilities and storage layers.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
Water operates by providing an abstraction layer over various agent implementations, allowing developers to define workflows using Python. It uses a `Flow` object to sequence tasks, where each task can be associated with an agent and defined through input/output schemas and execution functions. The system supports asynchronous operations and offers a lightweight Fast API server for running and testing these workflows locally. Future developments include adding storage mechanisms for session data and enabling human intervention during task execution.

## ✅ How to use  
### Installation  
Install the package using pip:  
```bash  
pip install watermark-ai  
```  

### Basic Example  
Here's a simple example demonstrating how to set up and run a basic workflow:  
1. Define input and output models using Pydantic:  
   ```python  
   class NumberInput(...): ...  
   Class NumberOutput(...): ...
   ```
2. Create a task function that processes inputs:  
    ```python
    def add_five(...): return {"res ult": ...}
    ```
3. Configure the task within the framework:  
     ```python 
     math_task = creat e_task(...)  
     ```
4. Build and register the flow:  
      ```python   
      flow = Flow(...).then(math_t ask).register()  
      ```
5. Execute the flow asynchronously:  
       ```python    
       async def main(): await flow.r un(...)  
       ```

## 🖋️ Citation  
No citation information was provided in the repository.