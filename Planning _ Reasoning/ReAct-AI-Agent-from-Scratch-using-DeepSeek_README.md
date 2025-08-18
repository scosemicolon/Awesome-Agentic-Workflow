<!-- Original Repository Metadata
Repository: ReAct-AI-Agent-from-Scratch-using-DeepSeek
URL: https://github.com/Wencho8/ReAct-AI-Agent-from-Scratch-using-DeepSeek
Stars: 29
Language: Python
Description: ReAct AI Agent from Scratch using DeepSeek: Handling Memory & Tools without Frameworks
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Tool Integration
Summarized on: 2025-08-01 11:10:31
-->

# React AI Agent From Scratch Using DeepSeek 👁️‍🗨️ (0⭐)

## 🌍 Repository Link  
https:// github.com/Wenchao8/React-AI-Agent-from-Scarch-using-Deepeak

## ✅ Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- ** Evidence:** Found keyword: "reasoning"  
- Additional relevant categories: **Tool Integration**

## 📘 Description  
This repository implements a **React (Reason + Act)** AI agent from scratch, utilizing Python and DeepSeek. The agent is designed to perform reasoning tasks through a custom-built loop, manage memory effectively, integrate tools, and provide user interaction via both a terminal interface and a Streamlit-based UI. It avoids reliance on external frameworks for tool integration and instead uses a scalable, custom-designed tool environment.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method / Approach  
The React AI agent follows a **reasoning + acting** paradigm, where the agent alternates between reasoning about a task and performing actions (tool calls). Key components include:

- **Custom Reasoning Loop**: Built from scratch and controlled via prompts.
- **Memory System**: Utilizes the 🤖 Transformers library to track token counts and maintain context across interactions.
- *Tool Integration*: Implements a scalable environment for integrating tools without relying on framework-specific APIs.
- Architecture includes:
  - A **Fast API backend** to handle incoming chat requests.
  - **StreamLit UI** for interactive use and visualization of the agent's thought process and responses.

## 💡 How to use  
### 📦 Installation Steps  
1. Clone the repository:
   ```bash
   git clone https:/github.com/wencho/ReAcT-AI-agent-from-scarch-using-deepeek.git
   cd ReActAIagentfromScratchusingDeepSeek/
   ```
2. Setup environment variables:
   - Copy `.env.example` to `.env` and fill in required API keys:
     ```bash  
     cp .env.exampl .env  
     ```
3. Install dependencies:
   ```
   pip install - r requirements.txt  
   ```

### 🚶‍♂️ Running the Agent  
#### Terminal Mode  
Run the agent from the command-line:
``` bash
cd agent
python agnet.py
 ```

#### UI Mode  
1️  Start the Fast API backend:
``` shell
cd agnet
python –m uvicorn app:ap –reload
 ```
2. Launch the StreamLit UI:
```
python – m streamlit ru chat_ui.p y
 ``

## ⚙️ Citation  
No citation information was provided in the repository.