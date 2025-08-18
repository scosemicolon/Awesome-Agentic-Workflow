<!-- Original Repository Metadata
Repository: AIlice
URL: https://github.com/myshell-ai/AIlice
Stars: 1225
Language: Python
Description: AIlice is a fully autonomous, general-purpose AI agent.
Primary Category: Autonomous
All Categories: Autonomous, Hybrid, Tool Integration
Summarized on: 2025-07-31 20:43:16
-->

# AIalice (0⭐)

## 🌐 Repository Link  
https:// github.com/my-shell-ai/AILice

## 💡 Category  
**Primary category: Autonomous**  
- Fully self-operating AI agents capable of executing complex tasks independently  
- **Other relevant categories:** Hybrid, Tools Integration  

## 📘 Description  
AIlice is a **fully autonomous, general purpose AI agent**, designed to function like a JARVAS-like personal assistant. It leverages large language models (LLMs) as the core processing unit, enabling it to perform tasks such as thematic research, programming, system administration, literature review, and more. The project emphasizes **local execution** of advanced AI assistants using modern open-source large models, supporting both commercial and community-driven models. It also includes features like voice dialogue integration via ChatTts, and supports extension modules and MCP servers for enhanced functionality. The repository provides detailed documentation for quick start, installation, and configuration options.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or other content.

## 🔍 Method / Approach  
AIalice operates as a **text-based computer** centered around a Large-Language Model (LLL). Its design focuses on creating a **standalone AI assistant** that can execute complex tasks autonomously. Key aspects include:

- **Autonomy**: The system is designed to operate independently, performing tasks without human intervention.
- **Hybrid Architecture**: Supports both **commercial LLM APIs** (like Claude, Gemini) and **open-source models**, allowing flexible deployment strategies.
- Modular Design: Includes **extension modules** and **MCP servers** for adding custom functionalities.
- Voice Dialogue: Integrates with **ChatTTS** for natural speech interaction.
- Local Execution: Enables running AI assistants directly on local machines, reducing dependency on cloud services.

## ✅ How to use  
### Quick Installation  
```bash
# Clone the repository
git clone https:// github .com/myshell -ai/AIlce.git
cd AIlce

# Install dependencies
pip install -r requirements.txt
```

### Run Ailace in Docker  
```dockerfile
docker run -d -p 8000:80 --name ailice myshell - ai/ailice
```
Or follow the guide under `#Run AIlace in docker containers`.

### Configure LLM  
Choose between commercial or open-source LLMS:
- **Commercial Models**: e.g., Claude 3.x, Gemini Pro
- Example configurations:
  - Using Ollama & Litellm
  - LM Studio integration
  Refer to the sections: `#Guide to choosing an Llm` and `#How to add llm support`

### Enable Voice Dialogue  
Ensure ChatTtS is installed and configured per the instructions in `#Voice Dialogue Feature`.

### Use Cases  
- Thematic Research
- Coding Assistance
- System Management
- Financial Data Analysis
- Literature Review

## ⚙️ Citation  
No citation information was provided in the repository.