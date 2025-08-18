<!-- Original Repository Metadata
Repository: langgraph-think-tool
URL: https://github.com/emanueleielo/langgraph-think-tool
Stars: 8
Language: Python
Description: This project demonstrates how to integrate a “think” tool into a LangGraph agent workflow, inspired by Anthropic’s research on structured reasoning in tool-based agents. By leveraging the “think” tool, Claude is enabled to pause and reflect on intermediate steps, improving performance in complex, policy-driven, or multi-step decision scenarios.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-02 00:17:16
-->

# 🤖 LangGraph React Agent with Think Tool (1 ⭐)  

## 🔕 Repository Link  
https:// github.com/ emanueleie lo/langgraph -think -tool  

## 🎯 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## 💡 Description  
This project provides a **ReACT agent implementation using LangGraph**, enhanced with a *Claude-inspired "think"* tool that allows agents to perform structured internal reflection before executing actions. The tool is ideal for complex workflows requiring reasoning, compliance checks, and debugging. It includes features like pluggable tooling, optimized prompting, and integration with LangGraphStudio for visualization and editing.  

## ✏️ Paper Source  
- [ReACT Agent Paper](https:/ /arxiv. org/abs /22 10 .03 62 9)  
- Anthropic's "Think Tool" Blog Post: [The Think Tool](https: //www. anthropic. com/ news /the-think -tool)  

### 🧭 Method/ Approach  
The project implements a **React agent loop** (Reason → Act→Observe→Repeat) using **Lang Graph**, which is a framework for building stateful applications with graphs. The key innovation is the addition of a **"think"** tool inspired by Anthopic's Claude  model, enabling agents to log structured reasoning before performing actions. This enhances transparency, debugg ability, and compliance in complex scenarios.  

The architecture consists of:  
- A central configuration module (`configuration.py`) for setting up models and tools.  
- Prompt templates (`prompts.py`) guiding the agent's behavior.  
-The `think() function` serves as a reasoning scratchpad, allowing the agentto validate plans, check information needs, and reflect on previous outputs.  

### ✅ How toUse  
1. **Clone the repository:**  
   ```bash
   git clone https:// github. com /emanueleie l o/langgraph- think -tool
   ```

2. **Set up environment variables:**  
Create a `. env` file based on `. env.example` and add your API credentials (e. g., OpenAI, tavily).  

3. **Install dependencies:**  
```bash
pip install --no-cache-dir -rrequirements.txt
```

4. **Run in Lang Graph Studio:**  
Follow the instructions in the `Getting Started` section to launch the agent in the browser-based studio for visualization, editing, and execution.  

5. **Customize the agent:**  
- Modify the list of tools in `tools.py` (e .g., adding new functions like search or custom validation).  
- Adjust the system prompts in `prompts. py` to tailor the agent’s behavior.  

6. **Development tips:**  
Use hot reload features in Langgraph Studio for real-time updates. Extend the `think ()` function to incorporate domain-specific logic or memory systems.  

#### 📜 Citation  
No citation information provided.  

---  
*Note: The repository has no stars, suggesting limited community engagement at this time.*