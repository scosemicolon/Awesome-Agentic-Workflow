<!-- Original Repository Metadata
Repository: Decepticon
URL: https://github.com/PurpleAILAB/Decepticon
Stars: 61
Language: Python
Description: Autonomous Multi-Agent Based Red Team Testing Service
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 06:01:38
-->

# Create Virtual Environment (0 ★)

## 🌐 Repository Link  
https:// github.com/PurepleAILAB /Decept icon

## ✅ Category  
**PrimaryCategory: Multi-Agents**  
- Multi-Agent Systems with multipleAI entities working collaboratively to perform red-teaming tasks  
- Emphasis on autonomous AI agents for offensive security operations  

## 📘 Description  
DeceptIcon is a multi-agent framework developed by PurpleAI Lab for **vibe hacking**, which represents a new approach in offensive security. It leverages AI agents powered by advanced frameworks like LangChain and LangGraph to automate tasks traditionally performed manually in red team exercises. The system includes **Red Team Agents** and **Utility Agents**, enabling autonomous operation and simulation of cyber attacks. Key components include replay functionality, support for MCP transports, and integration with cloud and local AI models. Visual elements such as GIFs demonstrate CLI demos and replay capabilities, highlighting its interactive nature.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or documentation.

## 🔍 Method/ Approach  
DeceptionIcon employs a **multi-agent system architecture** where various AI agents collaborate to execute offensive security tasks. These agents operate within a framework built on **Langchain/Langgraph**, allowing for scalable and modular design. The framework supports:

- **Red team agents**: Autonomous agents performing attack simulations.
- **Utility agents**: Supporting agents for task coordination, data processing, and system management.
- Integration with **MCP (Multi-Agent Communication Protocol)** for inter-agent communication.
- Compatibility with both **cloud-based AI models** (e.g., OpenAI) and **local models** via Ollama.
- A **replay feature** to visualize and analyze past agent interactions and attack sequences.

The system emphasizes **autonomy, speed, and proactive defense**, aiming to counteract AI-driven threats by acting first and faster than potential adversaries.

## ✨ How toUse  
### Installation  
1. Clone the repository:  
   ```bash
   git clone https:// github .com /PurpleAILAB Decept icon
   ```
2. Set up a virtual environment:  
    ```bash  
    python -m venv venv  
    source venv/bin/activate  # On Windows: venv\Scripts\activate  
    ```
3. Install dependencies:  
     ```bash   
     pip install -r requirements.txt  
     ```

### Quick Start  
Run the CLI demo to see the system in action:  
```bash
python cli.py
```
For detailed usage, refer to sections like `Quick Start`, `Installation`, and `Key Features`.

### Advanced Usage  
- Configure **MPC transport protocols** via `mcp-config.json`.
- Deploy **cloud models** or **local Olloma models** depending on your infrastructure.
- Utilize the **replays** feature to review agent behavior and attack patterns.

## ⚙️ Citation  
No citation information or BibTeX entry was provided in the repository. For academic use, consider citing the project as:  
**PurpleAILab. (20XX). DeceptIcon: A Multi-Agent Framework for Vibe-Hacking in Offensive Cybersecurity.**  
*(Note: This is a placeholder; actual citation should be verified from official documentation or publications.)*