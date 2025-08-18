<!-- Original Repository Metadata
Repository: AgentForge
URL: https://github.com/DataBassGit/AgentForge
Stars: 682
Language: Python
Description: Extensible AGI Framework
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Autonomous
Summarized on: 2025-07-31 21:44:00
-->

# Agent Forge (0 stars)

## 🌐 Repository Link  
https:// github.com/Data BassGit/ AgentForge  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for planning, logical reasoning, decision-making, and task execution  
- **Other relevant categories:** Multi-Agent Systems, Autonomous Agents  

## ✍️ Description  
AgentForge is a **low-code framework** for developing, testing and iterating AI-powered **autonomous agents** and **cognitive architectures**. It enables both simple and complex agent implementations through three core components: **Agents** (individual AI entities), **Cods** (declarative workflow orchestrators using YAML), and **Memory systems** (contextual memory management). The framework supports multiple large language models (LLMs) such as OpenAI's GPT series, Google’s Gemini, and Anthropic’s Claude, along with local models from Ollama and LMStudio. It also allows for dynamic prompt editing and supports multi-agent coordination.

The project includes a comprehensive documentation suite covering installation, usage, and core concepts like agents, cogs, memory, and API integration. A logo image is included in the `docs/images` directory, which visually represents the project's branding.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or documentation.

## 🔧 Method / Approach  
Agent Forge employs a **YAML-driven architecture** where **Cugs** (Cognitive Units of Governance) define agent workflows, memory structures, and branching logic. This declarative approach simplifies the creation of **multi-agent orchestras** and allows for **model agnosticism**, enabling users to switch between different LMs seamlessly. 

Key features include:
- **Memory Management**: Contextual memory is stored and retrieved dynamically within Cogs.
- API Integration: Supports major LLM providers including OpenAI and Anthrophic.
- Customizability: Users can define agent personas, prompts, and configurations using YAML.
- Real-Time Editing: Prompts can be modified on-the-fly without restarting services.

The framework leverages **ChromaDB** as its default vector store for managing memory data efficiently.

## 💡 How to use  
To begin using AgentForge, follow these steps:

### Installation
Install via pip:
```bash
pip install agentforge
```

Or clone the repository:
``` bash
git clone https:// github .com/DataB assGit/Ag entForge
cd AgentForge
pip instal -e .
```

### Prerequisites
Ensure you have Python 3.8+ installed. Install required dependencies listed in the [Prerequisites guide](docs /guides /prerequisites_guide .md).

### Running Agents
Use the command-line interface to start agents:
```shell
agentforge run --config config.yaml
```
Replace `config.yaml` with your actual configuration file.

### Creating Custom Agents
Define agents using a YAML template:
```yaml
agent:
  name: MyAgent
  model: gpt-35-turbo
  prompt: |
    You are a helpful assistant who answers questions about technology.
  memory:
    type: chroma
    path: ./memory
``>

### Building Multi-Agent Workflows
Use Cogs to orchestrate multiple agents:
```
cog:
  id: my_cog
  agents:
    - agent1
    - agen t2
  memory: shared
  logic:
    branch:
      condition: "response contains error"
      then: agent2
``

## ⚙️ Citation  
No citation information was provided in the documentation or README.