<!-- Original Repository Metadata
Repository: CoreAgent
URL: https://github.com/CoreAgent-Project/CoreAgent
Stars: 25
Language: Python
Description: LLM Agent framework with Stateful Tools. 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 12:42:04
-->

# Single shared tool!(0 �洙)

## 🌐 Repository Link  
https:// github.com/Core Agent-Project /CoreAgent  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with shared stateful tools  
- Lightweight framework for building intelligent agent applications  
- Integration with large language models (LLMs) and custom tools  

## ✍️ Description  
CoreAgent provides a lightweight, intuitive framework for developing multi-agent systems that leverage large language model (LLM) capabilities. The framework emphasizes simplicity and ease of integration with custom stateful functions, enabling developers to build versatile and collaborative AI agents. It introduces **AIML** (Agent Interaction Markup Language), a communication protocol designed to mitigate issues with escaped characters commonly seen in LLM outputs. The project includes documentation, examples, roadmap, and contribution guidelines, making it accessible for both beginners and advanced users.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or documentation.  

## 🔍 Method/ Approach  
Core Agent utilizes a modular design where agents can be created and configured using a simple API. Key components include:

- **Stateless and Stateful Agents**: Agents can be equipped with either stateless or stateful custom tools, enabling persistent data sharing between agents.
- **AIMLObject Communication Protocol (AIML)**: A novel method for interacting with LLLMs to avoid formatting issues caused by escaped characters.
- Modular Architecture: Supports integration with various LLM endpoints such as OpenAI, DeepSeek, and others via configurable parameters.
- Tool Registration System: Developers can register custom tools that can be reused across multiple agent instances.

The framework simplifies the process of creating and managing multi-agent interactions while maintaining flexibility and extensibility.

## 💡 How to use  
### Installation  
Install CoreAgent using pip:

```
pip install Core Agent
```
### Example Usage  
#### Simple Example with OpenAI API  
Run the `guard-and-theif.py `example:

```

python ./ examples/guard-and-theift.py \
   -u https://api .openai.com /v1/ \
   m gpt- 3. 5-turb o \
   k YOUR_API_KEY \
   -- verbose
``

#### Custom Tool Integration  
Example of integrating a custom IP lookup tool:

``` python
from CoreAgent import Agent
import ur llrequest
import JSON

class IP Tool:
  Def get_my ip(self) → str:
      j = JSON.loads(urllrequest.urlopen(" https:// api .ipify.org / ? format=json ").read(). decode())
      return j ['ip']

agent = Agent ()
agent.register_tool (IPTool ())
agent.chat (" What's my ip address? ") 
```

### Configuration  
Use `set_default config_from_args()` to load command-line arguments for API base URL, API key, model name, and verbosity.

## ⚙️ Citation  
No citation information was provided in the repository.  

---  
This summary follows the requested structure and highlights the main aspects of the CoreAgent project, including its purpose, methodology, and usage.