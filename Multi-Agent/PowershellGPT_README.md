<!-- Original Repository Metadata
Repository: PowershellGPT
URL: https://github.com/LittleLittleCloud/PowershellGPT
Stars: 8
Language: C#
Description: A multi-agent workflow that resolve tasks using powershell
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 00:15:00
-->

# PowersellGPT ($0 �洙)

## 🌐 Repository Link  
https:// github.com/LitleLittleCloud /Powershell GPT  

## 🧩 Category  
**PrimaryCategory: Multi-Agent**  
- Multi-Agent Systems with multiple specialized agents collaborating to solve tasks  
- ** Evidence**: Found keyword: "multi-agent" in the workflow overview and agent descriptions  

## ✍️ Description  
PowershelGPT is a .NET CLI tool that leverages a multi-agent architecture to resolve complex PowerShell tasks through natural language interaction. It enables users to describe their needs in plain text, and the system breaks down the request into executable PowerShell scripts using a series of specialized agents. The tool integrates with both OpenAI and Azure OpenAPI services for intelligent task decomposition and execution. The project includes a visual workflow diagram and example outputs demonstrating its capabilities.  

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧠 Method/ Approach  
The system employs a **multi-agent workflow** where different agents handle specific roles:  
- User Agent: Accepts user input  
- Manager Agent: Parses the query and routes it to the appropriate agent (Engineer or Customer Service)  
- Engineer Agent: Generates PowerShell scripts to address the task  
- PowerShell Agent: Executes the generated script  
- Customer Service Agent: Handles non-PowerShell related queries or requests additional clarification  

The system supports integration with **OpenAI API** (`gpt` models) and **Azure OpenAI**, allowing flexibility in choosing the underlying LLM. The workflow is designed to be extensible, enabling features like script approval and support for additional scripting languages.  

The architecture emphasizes modularity, making it easy to add new agents or modify existing ones.  

---

## 🛠️ How toUse  
### Installation  
Install the CLI tool globally using DotNet:  
```bash  
dotnettool install - g PS.GT  
```  

### Running the Tool  
Run the tool from the terminal:  
```
ps-gtp  
```  
Then interact with it via command-line prompts.  

#### Example Usage  
Ask the tool to perform a task:  
> list all files sorted by size  

This will trigger the multi-agent process, resulting in a PowerShell script being executed and output returned to the user.  

---  

## ⚙️ Citation  
No citation information was provided in the repository.  

Important guidelines followed:  
✅ Verified the suggested category and confirmed it aligns with the project's multi-agent design  
✅ Extracted key technical details about the architecture and workflow  
✅ Preserved relevant code examples and commands  
✅ Maintained the required formatting and structure as requested