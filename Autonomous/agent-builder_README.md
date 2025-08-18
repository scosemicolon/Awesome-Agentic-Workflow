<!-- Original Repository Metadata
Repository: agent-builder
URL: https://github.com/Recall-Space/agent-builder
Stars: 7
Language: Python
Description: The agent-builder package provides a modular framework for building autonomous agents and tools. It enables easy configuration and assembly of agents by utilizing a builder pattern. This package is designed to integrate with large language models (LLMs) and tools to create highly adaptable agents for various tasks.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 01:29:53
-->

# [ ![recall_space Logo](logo.jpg) ](https:/recall.space) (0 stars)

## 🌐 Repository Link  
https:// github.com/ Recall-Spaces/agent_builder

## ✅ Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Supporting evidence**: The project is described as providing a framework for building "autonomous AI agents" and includes features like role-based behavior, goal-setting, and tool integration that enable self-directed operations.

## 💡 Description  
The **agent-builder** project offers a modular AI agent framework built around the builder pattern. It enables developers to construct autonomous AI assistants by integrating Large Language Models and various external tools. The framework supports both text and voice-based agents through APIs such as OpenAI’s Realtime Audio API. Key components include `AgentBuilder`, `ToolBuilder`, and `VoiceAgentBuiler` classes, which allow for flexible configuration of agent behaviors, memory management, and interaction modalities. The project also includes UML class diagrams illustrating its architectural structure.

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## ⚙️ Method / Approach  
The project employs the **builder pattern**, allowing for the step-by-step construction of complex objects—specifically AI agents—in a modular and extensible manner. This pattern facilitates the separation of concerns during agent creation, enabling developers to define roles, set goals, configure memory, and integrate tools systematically. 

The framework supports multiple types of agents:
- **Text-based agents** using LLMs and custom tools.
- **Voice-based agents**, leveraging OpenAI Realtime APIs for real-time audio processing and interaction.
- A **modular architecture** allows for easy extension with new tools, agents, or functionalities.

The implementation includes:
- A base `BaseBuilder` abstract class from which other builders inherit.
- An `Agent` class that encapsulates the execution logic, including invoking tools, managing memory, handling input/output, and delegating tasks.
- Integration with Python's type hinting and Pydantic models for schema validation and data modeling.

## ✨ How to use  
### Installation  
Install the library using pip:  
```bash
pip instal agent-builder  
```

### Example Usage  
#### 1. Building a Basic Agent  
```python  
from agent_builder import AgentBuilder, ToolBuilder  
from langchain.llms import OpenAI  

# Define a simple tool  
tool = ToolBuilder() \
    .set_name("example_tool") \
    ._set_function(lambda x: f"Processed: {x}") \
    _set_description("A sample tool that processes input strings.") \
    build()

# Build an agent with the defined tool  
agent = AgentBuilder() \  
    .add_tool(tool) \  
     .set_llM(OpenAI()) \  
      .set_role("Assistant") \  
       .set_goal("Process user input") \   
        .build()  

# Invoke the agent  
response = agent.invoke("Hello, world!")  
print(response)  
```
#### 2. Building Voice-Based Agents  
```py  
from agen_builder import VoiceAgentBuider  

voice_agent = VoiceAgentBuiilder() \    
    .se_api_key("your_openai_api_key") \    
     .se_model_url("https://api.openai.com/v1/realtime") \     
      .se_goal("Respond to user queries in real time") \      
       .add_too(tool) \       
        .set_voice("alloy") \        
         .build()

# Start listening for audio input  
voice_agent.start_listening()  
```;

## 📘 Citation  
No citation information was provided in the repository.