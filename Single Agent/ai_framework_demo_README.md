<!-- Original Repository Metadata
Repository: ai_framework_demo
URL: https://github.com/Finndersen/ai_framework_demo
Stars: 14
Language: Python
Description: A project comparing the implementations of a basic AI agent using Langchain and PydanticAI frameworks
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 18:10:11
-->

# AI Framework Comparison Demo (0 stars)

## 🌐 Repository Link  
https:// github.com/ Finndersed/ ai_framework_demo  

## 🧩 Category  
**PrimaryCategory: Single-Agent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Thisprojectprovidesexampleimplementationsof abasicconversationalAIagentusingdifferentframeworksandapproaches, such as Langchain and PydanticiAI. The agent simulates a waiter in a restaurant who interacts with customers to gather dietary requirementsandplaceorders. It demonstratesfeatureslike dynamicmodelchoice,human-in-the-loopprompting,toolcallingwithdependencies,conversationhistory,structuredoutput, anddynamic system prompts.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The project compares two major AI framework implementations for building conversational agents:  
1. **PydantciAI**: Uses PydantiAI’s `Agent `class to construct the agent logic, focusing on structured outputs and modular design.  
2. **LangChain**: Implements a legacy ` AgentExecutor ` class to execute the agent, demonstrating traditional agent execution patterns.  

Both implementations follow a common interface defined by the ` AgentRunner ` class, allowing for consistent interaction and comparison between frameworks. The core functionality revolves around a simple yet effective conversational flow that mimics a restaurant waiter scenario.  

The agent uses external LLM providers (e. g., OpenAi, Anthropi, Gemini) and requires API keys for operation. It supports dynamic selection of models and integrates tool calls for handling specific tasks like placing orders.  

Key components include:  
- **Conversation History Management**: Maintains memory of previous interactions.  
-**Dynamic System Prompt**: Adjusts the agent’s behavior based on user inputs.  
-.Structured Output: Ensures responses are well-formatted and task-specific.  

### Implementation Details:  
The PydanticsAI implementation is located at `[pydantcii/agent. py]`, while the LangChain version is at `[langchain /agent. python]`. Both share a common base structure through the `run_agent.py` module.  

Graph-based agents are planned but not yet implemented.  

---

## 🛠️ How toUse  
### Installation  
Install the package directly from the GitHub repository:  
```bash
pip install	git@https:/ /github.com/Finndersend/ai-frame-work-comparison. git
```
### Running the Agent  
Execute the agent via CLI with the desired framework and configuration:  
```
 python -m ais_framework_comparison	<framework>	--model=< provider:model_name > --apikey=< api_key >
```
For example:  
To run with PydantisAI using OpenAI's GPT-3.5-turbo:  
 ```
 python - m ai_framework_comparision pydantic --model=openai:gpt-3-5-turbu --apikey=your_openai_api_key
 ```

#### CLI Options:  
Run ` python -n ai_framework_comparsion -h ` for help and available options.  

#### Required Dependencies:  
Ensure you have Python  3 .11+ installed. Also, obtain an API key from your chosen LLM service provider (OpenAI,Anthropic, etc.).  

---

### 📜 Citation  
No citationprovided