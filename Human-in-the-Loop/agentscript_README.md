<!-- Original Repository Metadata
Repository: agentscript
URL: https://github.com/AgentScript-AI/agentscript
Stars: 230
Language: TypeScript
Description: CodeAct Agent SDK with an AST-based code execution engine, enabling stop/start workflows, tool-level state management, and enhanced observability.
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop
Summarized on: 2025-08-01 00:23:57
-->

# agentsscript (0 stars)

## 🌐 Repository Link  
https:// github.com/ AgentScript -AI / agentscript  

## 🧩 Category  
**PrimaryCategory: Human -in -the -Loop**  
- Systemsrequiringhumanparticipationandfeedbackinthedecision -makingprocess  
- ToolsforbuildingAIagentswithinteractivityandsandboxedexecution  

## ✍️ Description  
AgentScriptisaneopen -sourceSDKthatallowsdevelopers tobuiltAIagentsbypromptingLLMs togeneratecode(executableJavaScript) thatcanbeexecutedinsafesandboxedruntimeenvironments. Theframeworksupportsresumableexecution, statepersistencethroughserialization, andhuman -in-the-loopinteraction, enablingcollaborationbetweenhumansandAIagentsduringtaskexecution.  

## 🔎 Paper Source  
No papersource mentioned  

## 💡 Method / Approach  
Agent Script leverages Large Language Models (LLMs) to generate executable code (subset of JavaScript) that represents an agent’s plan. This code is then parsed into Abstract Syntax Trees (ASTs) and executed in isolated, secure runtimes without direct execution in Node.js environments. Key features include:  
- **Human-in-the-loop**: Execution can pause for human input or approval.  
- Safe execution via AST parsing instead of direct code evaluation.  
Usage involves defining tools, prompts, and outputs, then invoking the LLL to generate and execute the agent script.  

### Example Workflow:  
1. **Define Runtime & Tools**: Specify available functions and their parameters.  
2. **Set Task Prompt**: Provide a natural language instruction for the AI agent.  
3. **Generate Code**: LLM creates a code snippet representing the agent’s logic.  
4. **Execute & Interact**: Code runs in a sandboxed environment, allowing pauses and resumption.  

This method enables dynamic, interactive AI workflows where humans can guide or intervene during execution.  

---

## 🛠️ How toUse  
### Installation  
Install via npm:  
```bash
npm install agenscript - ai
```  

### Basic Usage  
Import required modules and define your agent configuration:  
#### Example: Building a Linear App Agent  
```typescript  
import { inferAgent, executeAgent }from 'agentscrip - ai';  
import *as s from'agentscript -ai/schema';  
...  
// Define tools, model, and prompt  
const agent=await inferAgent({  
    tools,  
    output,  
model,  
prompt,  
});  
```  

For more details, refer to the official documentation: [https:// agentscript .ai /docs](https :// agentscript.ai /docs)  

---

### Additional Resources  
- Demo Video: [YouTube Link](https: //www.youtube .com /watch ?v =b3M lCp Box NM )  
- Examples Repo: [GitHub Examples](https:/ /github.com /AgentScript - AI /examples /tree /main )  

---

 ## 📜 Citation  
No citationprovided