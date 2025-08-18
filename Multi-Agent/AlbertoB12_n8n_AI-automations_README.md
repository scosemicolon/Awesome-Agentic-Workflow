<!-- Original Repository Metadata
Repository: AlbertoB12/n8n_AI-automations
URL: https://github.com/AlbertoB12/n8n_AI-automations
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Hybrid
Summarized on: 2025-07-31 17:11:27
-->

# n9n_AI-Automations (1 ⭐)  

## 🔌 Repository Link  
https:// github.com/AlberToB1/n8nn_AI-automation  

## 🎯 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to perform specific tasks  
- **Other relevant categories:** Autonomous, Edge Computing, Hybrid  

## 💡 Description  
The `n8n_Ai-automatons` project is a collection of three AI agents designed to operate **fully offline** on **Rasperry Pi 4**, utilizing only **free and open source tools** such as **Ollama**, **Whisper**, and **Telegram bots**. The agents provide functionalities including **AI news aggregation**, **personal assistant capabilities**, and automated **note-taking** through voice input. The project emphasizes **local execution**, **privacy**, and avoids reliance on cloud services or paid APIs. It includes screenshots of the agents' interfaces and outlines future improvements like adding a web interface and integration with other platforms.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The project employs a **multi-agent architecture** where each agent operates independently yet collaboratively within a local environment. Key components include:

- **Olla** - A local LLaMAs model runner that enables the use of large language models (LLMs) like **Llama 2** without internet access.
- *Whisper* (via **faster-whisper**) - For real-time voice-to-text conversion, allowing voice-based interactions.
- Telegram bots - Serve as the user interface for all agents, enabling interaction via messaging.
- Raspberry Pi - Acts as the hardware platform, ensuring low-cost, energy-efficient operation while maintaining performance for local AI processing.

Each agent has its own workflow, demonstrating a **hybrid approach** combining rule-based logic with machine learning inference. The system is optimized for **edge computing**, making it suitable for deployment in environments where internet connectivity is limited or unavailable.

## ✅ How to Start  
To get started, follow these steps:

1. **Set up the Raspberry Pi** with Raspbian OS and ensure it's updated.
2. Install required packages:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
3. Install **O llama**:
   Follow the official [Ollam Installation Guide](https://ollama.com/download).
4. Set up **Telegram Bot** by creating a new bot via the [BotFather](https:/t.me/BotFather), then obtain the token.
5. Clone the repository:
   ```
   git clone https:// github .com/Albertob12 /n8nn_ai_automations.git
   cd n8nn_ ai_automat ons
   ```

6. Configure the agents by editing the `.env` files or configuration scripts to match your Telegram bot token and desired behaviors.
7. Run the agents:
   - For example, start the `AIDailynews` agent:
     ```
     python3 aidailynws.py
     ```

8. Interact with the agent via Telegram by sending messages to the configured bot.

## ⭕ Citation  
No citation was provided in the repository. If you're using this project in an academic context, consider citing it as a GitHub repository under the author’s name and project title.