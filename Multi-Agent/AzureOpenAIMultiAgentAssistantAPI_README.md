<!-- Original Repository Metadata
Repository: AzureOpenAIMultiAgentAssistantAPI
URL: https://github.com/Simon514771/AzureOpenAIMultiAgentAssistantAPI
Stars: 8
Language: Jupyter Notebook
Description: This repo will walk you through the pattern of creating a multi-agent system using the Azure OpenAI Assistant API. 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 23:55:18
-->

# AzureOpenAIMult-AgentAssistantAPI (0⭐)

## 🌐 Repository Link  
https:// github.com/Simons5177/Azureopenaimultiagentassistantapi

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple agents collaborating to perform complex tasks  
- **evidence**: Found keyword: multi-agents  
- Additional relevant categories: Autonomous, Reflective, Adaptive  

## 📘 Description  
This repository provides guidance on implementing a multi-agency system using Azure Open AI Assistant API to enable persistent, scalable interactions among AI agents. It includes a conceptual overview of the architecture, a diagram illustrating the interaction flow, and code snippets demonstrating agent creation and message dispatching. The system allows agents to communicate, share resources, and execute tasks collaboratively, leveraging features like thread management and function call capabilities.

## 🧾 Paper Source  
No paper sources or academic references mentioned.

## 🔍 Method / Approach  
The project outlines a method for building a **multi-agent system** using the **Azure OpenAI Assistants API**, which enables the creation of **autonomous agents** capable of performing specific tasks. Key components include:

- **Proxy Agent**: Acts as the central orchestrator managing communication between agents and maintaining thread structures for persistent conversations.
- **DALL-E Assistant**: Generates images based on prompts.
- *Vision Assistant*: Analyzes images using computer vision capabilities.
- Thread Management: Maintains a dictionary (`agents_threads`) tracking each agent and its associated thread for continuous interaction.
- Message Dispatching: A `dispatch_message` function routes messages to the correct agent and thread, enabling seamless collaboration.

The system emphasizes **adaptability** by allowing agents to dynamically respond to inputs and leverage external tools like the Code Interpreter.

## ✅ How to use  
1. **Prerequisites**: Ensure you have access to the Azure Cognitive Services and the OpenAI API deployment.
2. **Setup**: Configure the Azure API keys and set up the necessary environment variables.
3. **Code Execution**: Run the provided Python scripts to initialize agents and start the multi-agent interaction process.
4. **Message Handling**: Utilize the `dispatch_messages` function to route queries to the respective agents based on predefined logic.

Example snippet:
```python
agents_threads = {
    "image_creator": {"agent": image_creator, "thread_id": None},
    "analyzer": {"tool": analyzer, "function": analyze_image}
}

def dispatch_message(prompt, target_agent):
    # Logic to route message to target_agent and its thread
```

## 🎓 Citation  
No citation information provided.