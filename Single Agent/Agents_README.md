<!-- Original Repository Metadata
Repository: Agents
URL: https://github.com/aniketmaurya/Agents
Stars: 28
Language: Python
Description: Build Agentic workflows with function calling using open LLMs
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 11:27:17
-->

# VideoSDk AI Agents  (0 stars)

## 🌐 Repository Link  
https:// github.com/videos dk-live/ agents

## ✅ Category  
**Primary category**: Single Agent  
- Systems centered around a singular autonomous agent capable of interacting in real time with users through audio/video communication  

## 📘 Description  
VideoSDK provides an open-source framework enabling the development of real-time, multimodal AI agents that can participate in VideoSDK video calls. These agents leverage AI models like OpenAI (GPT), Google Gemini, and others to facilitate voice and multimedia interactions. The framework supports features such as real-time communication, SIP integration, virtual avatars, multi-model support, and agent-to-Agent protocols. It includes a high-level architecture diagram showing how AI agents interface with VideoSDK meetings.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method/ Approach  
The VideoSDK framework is built on Python and integrates with the VideoSDKit Python SDK to allow AI agents to function within VideoSDK environments. Key components include:

- **Real-Time Communication**: Enables agents to listen, process, and respond to audio/video input in real-tim
- **SIP & Telepho ny Integration**: Allows agents to connect to traditional phone systems for call management
- Multi-Modal Support: Supports integration with various AI models including OpenAI GPT, Google Gemini and AWS Nova Sonic
- Cascading Pipelines: Facilitates seamless integration of Speech-to-Text (STT), Large Language Models (LLM), and Text-to-Speech (TTS) services
- Conversational Flows: Implements Voice Activity Detection (VAD) and turn-taking logic for natural conversation
- Function Tools: Provides extensibility for tasks like event scheduling and expense tracking
- MCP Integration: Enables connection to external tools and data sources via Model Context Protocols
- A2AProtocol: Supports agent-to-Agent communication for complex workflow orchestration

The system uses a client-server architecture where agents communicate with Video SDK servers, which then relay signals back to users in meetings.

### 🛠️ How to use  
#### Prerequisites  
Ensure you have:
- A valid VideoSDK auth token (from app.videosd k.live)
- A meeting ID generated via the Create Room API or dashboard
- Python version 3.x or higher

#### Installation Steps  
1. Set up a virtual environmen t:
   ```bash  
   python3 –m v env venv  
   source v env/bin/ activate (Linux/macOS)  
   venv Scripts activate (Windows)  
   
2. Install the main package:  
   ``` bash  
   pip install vide osdk-ag ents  
   
3. Optionally install plugins for specific services (e g, OpenAI or ElevenL abs):  
   Example:  
      pip install video sdk-ag ents-openai

#### Usage Example  
```python
from videosdk_agents import Agent

agent = Agent(
    api_key='your_api_key',
    meeting_id='your_meeting_id',
    model='gpt-3.5-turbo'
)

agent.start()
```

## 🖋️ Citation  
No citation information was provided in the repository.