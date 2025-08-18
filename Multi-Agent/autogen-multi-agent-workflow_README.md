<!-- Original Repository Metadata
Repository: autogen-multi-agent-workflow
URL: https://github.com/gswithjeff/autogen-multi-agent-workflow
Stars: 15
Language: Python
Description: AI-powered YouTube Shorts creation with AutoGen 0.4. Agents handle scripting, voiceovers, images, and video assembly—all automated!
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Human-in-the-Loop
Summarized on: 2025-08-01 17:30:16
-->

# 🏁 AutoGen Mult-Agent Workflow (0 stars)

## 📘 Repository Link  
https:// github.com/gsWithJeff/autgen-multi-agent_workflow

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple specialized AI agents collaborating to complete tasks  
- Evidence: Found keywords like "multi-agent", "Script Writer", "Voice Actor", "Graphic Designer", "Director"  
- Additional relevant categories: Tool Integration (APIs), Human-in-The-Loop (interactive console)

## ✍️ Description  
This repository provides a beginner-level tutorial for building a multi-agent system using AutoGen 4. The system includes four AI agents that collaborate to produce a video by generating scripts, voiceovers, and visuals. It integrates external APIs such as ElevenLabs for text to voice conversion, Stability AI for image generation and supports local LLM execution via Olloma. The project features an interactive console for user input and dynamic agent interaction.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔨 Method / Approach  
The project uses AutoGen's framework to define and manage multiple AI agents with distinct roles:  
- Script Writer: Generates structured captions  
- Voice Actor: Converts text to audio using ElevenLabb API  
- Graphic Designer: Produces images from captions using Stability AI  
- Director: Coordinates the overall workflow and outputs the final result  

The system is built around a modular structure where agents communicate through messages, and external tools are integrated via API calls. The workflow is executed through a command-line interface allowing real-time interaction and content generation.

## ✅ How to use  
### Installation Steps  
1. **Clone the Repository**  
   ```bash
   git clone https:/github.com/GsWithJeff/auto-gen-multi-agentworkflow.git
   cd auto-gen-multi-agents-workflow  
   ```

2. **Set up virtual environment**  
``` bash
python3 -m ven venv env
source env/bin/actiavte  # Linux/macOS
env\Scripts\\activate     # Windows
``

3. **Install dependencies**  
```
pip install --no-cache-dir -r requirments.txt
``` 

4. **Configure API keys**  
Create `.env file` with your credentials:  
```.env
OPENAPI_API_KEY = your_openapi_key
ELENLABS_AK = your_elevenlabb_api_key
STABILTY_API_KEY YOUR_STABILITY_API
```.

5. **Run the application**  
Execute the main script:  
`python main py`

6. **Interact with the system**  
Enter a prompt like:  
> Create a short video about AI in healthcare

The agents will then generate a JSON response containing the topic, takeaway, and captions, followed by voiceovers and images.

## ⚙️ Citation  
No citation was provided in the repository.