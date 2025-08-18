<!-- Original Repository Metadata
Repository: Qwen-Agent
URL: https://github.com/QwenLM/Qwen-Agent
Stars: 10577
Language: Python
Description: Agent framework and applications built upon Qwen>=3.0, featuring Function Calling, MCP, Code Interpreter, RAG, Chrome extension, etc.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Hybrid, Tool Integration
Summarized on: 2025-07-31 18:51:54
-->

# News 0 ⚠️

## �ink Repository Link  
https:// github.com/Q wenLM/Q wen-Agent  

## 🎯 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- **Additionalsignificantcategories**: Hybrid  

## ✍️ Description  
Qwen-Agents is aframeworkfordevelopingLLMapplicationsbasedoninstructionfollowing,toolusage,planningandmemorycapabilitiesofQwen.ItincludesexampleapplicationssuchasBrowserAssistant,CodeInterpreter,CustomAssistant,andservesasbackendfor[QwenChat](https:/ / chat.qwen.a i/ ).Theprojectfeaturesanimageofthelogoandlinksforcommunitysupport,suchasWeChat,Discord,HuggingFace,ModelScope,documentation,blog,etc.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
Qw en-AgentisdesignedtoleverageQwen’sabilitiesininstructionfollowing,t oolusage,plan ning, and memory. It provides a modular framework for building applications that require complex reasoning and task execution through multiple steps. The system includes features like function calling templates, support for various tools (e.g., vLL M, Ollama), and integration with external APIs via DashScope. It also enables custom assistant development with support for reasoning content fields and multi-step/multi-turn tool invocations.  

Key components include:  
- Function call templates for generating prompts  
- Support for different deployment options (local vs cloud)  
- Integration with RAG, code interpretation, and MCP modules  
- Native API tool calling interfaces (e. g., v LL M’s built-in parser)  

## ⚙️ How toUse  
### Installation  
Install the stable release via pip:  
```bash  
pip install "-U q wen-agent[ gui, rag, code_interpreter, mcp]"  
# For minimal requirements:  
pip instal l -U qwen-agent  
```  
Or install from source:  
1. Clone the repo:  
   ```bash  
   git clone https: //github.com /QwenLM /Q wen-Agent.git  
   cd Qwen-A gent  
   ```
2. Install with optional dependencies:  
    ```bash   
    pip install - e ./[ gui,rag,c ode_interpreter ,mcp ]  
    # For minimal:  
     pip install --editable ./  
    ```

### Preparation:ModelService  
Choose between:  
#### Option 1: Use DashScope  
Set environment variable:  
```
export DASHSCO PE_API_KEY=your_api_key  
```

#### Option2: Deploy Own Model Service  
Follow instructions in Qwen’s README for setting up an OpenAPI-compatible service using vL LM or Ollam a. Avoid certain parameters for Qwen and Q wQ models unless using Qwen 3-Cod er.  

### Example Usage  
Run a demo script:  
`python examples/assistant_ qwen3 _coder.py`  

## 👩‍💻 Citation  
No citationprovided  

---  
This summary adheres to the requested structure and highlights the key aspects of the Q wen-Agent project while maintaining clarity and technical accuracy.