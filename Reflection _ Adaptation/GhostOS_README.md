<!-- Original Repository Metadata
Repository: GhostOS
URL: https://github.com/ghost-in-moss/GhostOS
Stars: 76
Language: Python
Description: A framework offers an OS simulator within a Python Code Interface for AI Agents
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 04:46:40
-->

# Ghost OS (0⭐)

## 🌐 Repository Link  
https:// github.com/ ghost-in- moss/Ghost OS

## 💡 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflection,self-learning,andadaptationover time  
- ** Additionalrelevantcategories**:Multi-Agent,Planning&Reasoning  

## 📘 Description  
GhostOS is an advanced AI Agentframeworkdesignedtoenablecode-driveninteractionbetweenLargeLanguageModels(LLL)andAgent systems. It replaces traditional JSON schema-based interactions with a Turing-completemethodcalledtheMossProtocol,allowingagents to learn, adapt, and grow through codemodificationandprojectmanagement. The framework supports real-time voice communication, control of physical robots, and integration with variousLLMslikeOpenAI,Moonshot, andDeepSeek. It includes features such aswebUIswithStreamlit, supportforOpenAIvisionandrealtimeaudio, and the ability to convertPythonfilesintowebagents.

## 🧾 PaperSource  
- [MOSS Paper](https:/ /arxiv. org/abs /24 09 .16 12 0): "EnablingCode-DrivenEvolutionandContextManagementforAIAgents"  
- MossProtocolDocumentation: [M ossProtocol](https: //github.com /ghost-in -moss /GhostOS /tree /main /docs /zh-cn /concepts /moss_protocol. md)

## ⚙️ Method/ Approach  
Ghost OS uses a **Turing-complete code interface** (Moss protocol) to enable dynamic interaction between AI agents and external systems. Key components include:  
- A **Meta-Agent** capable of learning and evolving via code generation.  
- Integration with multiple **LLMs** (e.g., OpenAI, Moonshot, DeepSeek).  
- Support for **multi-agent systems**, including agent swarms, workflows, and personality traits.  
Architecture includes:  
1. **Web UI** using Streamlit for user interaction.  
2. **Real-time audio processing** via PyAudio for voice communication.  
3. **Code-driven agent creation** where Python modules can be converted into interactive agents.  
4. **Memory and knowledge management** for context-aware behavior.  

## ✅ How toUse  
### Installation  
```bash  
pip installghostos  
```

### Initialize Workspace  
``` bash  
ghostosinit  
```
Default workspace directory is set to `app`.  

### Configure Models  
Set environment variables:  
``` shell  
exportOPENAI API KEY="your_openai_api_key"  
exportDEEPSEE KAPI KEY="y our_deepseek_api_key "  
exportMOONSH OTAPI KEY= "your_moonshot_api_key "
```

Alternatively, use the Streamlit UI:  
`` bash  
ghostosconfig  
``

### Run Demo Agents  
```shell  
ghost os web ghost os.demo.ag ents.jo jo  
ghost	os web ghost	os.demo.test_ agents.moon shot  
ghost	 os webghost	os.demo	test_agents.deep seek_chat  
ghost-os web ghost-os.demo.test_agent s.openai o 1 mini  
``  

### Convert Local Files to Agents  
Run:  
`ghostosweb [my_ path_ file _path]`  

### Realtime Audio Support  
Install additional dependency:  
 ```bash  
 pip install ' ghostos[ realtime ]'  
 ```

## 🖋️ Citation  
No citationprovided.  

---  
**Note:** This project appears to be in active development, with ongoing improvements and feature additions.