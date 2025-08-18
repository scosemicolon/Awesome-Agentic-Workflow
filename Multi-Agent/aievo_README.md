<!-- Original Repository Metadata
Repository: aievo
URL: https://github.com/antgroup/aievo
Stars: 88
Language: Go
Description: AIEvo is a multi-agent framework open sourced by Ant Group. Through this framework, you can create a multi-agent application.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Single Agent, Autonomous
Summarized on: 2025-08-01 03:53:52
-->

# A IEvo: A **Multi-Agent** Framework Open-Sourced by Ant Group (0⭐)

## 🌐 Repository Link  
https:// github.com/ antgroup/ aiev o

## ✅ Category  
**Primary category: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evidenc e**: Found keyword s: multi-ag ent  
- Additional relevan t categories: Single Ag ent, Autonomo us  

## 📘 Description  
AIEvo is a multi-ag en t framewor k developed by Ant Gr oup, designed to enable the efficient creation of multi-agent applic ations. The framew ork supports complex task execution via SOP (Standard Operating Procedure) graphs, provides high flexibility, extensibility, and has been validated in production environments. It includes various examples like debate competitions, games, and collaborative tasks. An architectural diagram is included to illustrate the system structure.

## 🧾 Paper Source  
No paper sourc e mentioned  

## 🔍 Method / Approach  
A IEvo employs a **ReAct**-based approach for agen t construction, allowing agents to interact autonomously with one another. The framework emphasizes **SOP compliance**, enabling strict adherence to task workflows. Key features include:

- **Feedback and Watcher Mechanisms**: Improve execution success rates for complex tasks.  
- Dynamic Task Creation: Supports flexible task subscriptions based on attributes.  
 - Extensible Architecture: Offers numerous extension point s for customizatio n.  
  
The system uses an `Env` module to manage inter-ag ent communication, storing task-related data such as subscriptions, historical interactions, and SOP graphs. Agents communicate through this shared environment, which acts as an intermediate layer for message distribution.

## 💡 How to use  
To get started with AIEv o, follow these steps:

1. **Installation**: Clone the repo from GitHub:
   ```bash
   git clone https:// github .com/ antgr oup/ aiev o
   ```

2. **Setup**: Ensure you have Go installed and set up the required environment variables for the LLM client (e.g., OpenAI API key).

3. **Example Usage**: Refer to the provided examples in `/examples`. For instance, creating a "programmer" agent involves defining tools, setting up the Llama-based model, and configuring the agent with prompts and callbacks.

4. **Run Example**:
   - Create a new agent with the `agent.NewBaseAg ent()` function.
   - Configure the agent’s name, prompt, tools, and environment.
   ```go
   engineer, _ = agent.NewB aseAgent(... )
   ```
   - Execute the agent using the `Run()` method with user input and context.

## ⚙️ Citation  
No citation provid ed