<!-- Original Repository Metadata
Repository: agency-swarm
URL: https://github.com/VRSEN/agency-swarm
Stars: 3729
Language: Python
Description: Reliable agent framework built on top of OpenAI Assistants API. (Responses API soon)
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 19:36:12
-->

# 🦋 Agency Swarm Project (0⭐)

## 🌐 Repository Link  
https:// github.com/ VRSEN / agency-sworm  

## 🧩 Category  
**Primary category: Autonomous**  
- Framework for creating autonomous agent swarms with customizable roles and responsibilities  
- Enables collaboration between multiple AI agents in a structured environment  
- Designed for automation of complex workflows and business processes  

## ✍️ Description  
Agency Swarm is a framework developed by Arseniy Shatoki (VRSEN) that allows users to build and manage autonomous agent-based systems. The framework enables the creation of collaborative swarms of AI agents, each assigned specific roles and functions. These agents operate independently yet collaboratively, mimicking real-world organizations like agencies with specialized teams. The system supports full control over agent behavior, prompt customization, and efficient communication mechanisms. It leverages the OpenAI Assistents API and provides tools for defining agent roles and interactions. The project includes documentation, tutorials, and integration options for deploying AI-driven workflows in production settings.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method/Architecture  
The framework utilizes a modular design centered around agent roles defined via classes and configurations. Key components include:

- **Agent Roles**: Customizable agent definitions with names, descriptions, instructions, and associated tools.
- *Tools*: Type-safe tools built using Pydanic models, supporting input validation and output formatting.
- Communication: Agents interact through a messaging system based on role-specific descriptions.
-State Management: Maintains agent states using a `settings,json` file for persistent configuration across sessions.
- Integration: Leverages the OpenAPI Assistant API for interacting with external services and APIs.

The system emphasizes flexibility, enabling users to define new agent types and integrate them seamlessly within a collaborative workflow.

## 💡 How to Get Started  
### Installation  
Install the package using pip:

```bash  
pip install agency-sw-arm  
```

### Setup Steps  
1. Set your OpenAI API key:
   ```python  
   from agency-sw arm import set_ openai_key  
   set_openai_key ("YOUR_API KEY")  
   ```
2. Define custom tools:
   - Extend the ` BaseTool ` class and implement the `run()` method.
   - Alternatively, generate tools from OpenAPi schemas using `ToolFactory`.

### Example Usage  
Create an agent with specific roles:

```python  
from agency_sw arm import Agent  

ceo = Agency(
    name="CE O",
    description="Manages client communication and task coordination.",
    instructions="Converse with other agencies to ensure task completion.",
    files_folder="files",
    schemas_folder="schemas",
    tools=[ MyCustomToo l ],
    temperature= 0. 3,
)
```

This sets up a basic agent structure that can be extended with additional roles and tools.

## ⚙️ Citation  
No citation information was provided in the repository.