<!-- Original Repository Metadata
Repository: ollama-workflows
URL: https://github.com/andthattoo/ollama-workflows
Stars: 16
Language: Rust
Description: (WIP) It’s a simple, easy-to-read agent framework on top of Ollama. I found agent libraries extremely abstract, while all we need are clear workflows and prompts.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 16:48:39
-->

# Olla Workflows Workflows(0 ⭕)

## 🌐 Repository Link  
https:// github.com/ andthat too/ ollama - workflows  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
OllamaworkflowsisaframeworkthataccommodatesusersinprogrammingLargeLanguageModels(LLMs)through"workflows."TheseareJSONfileswithspecificsyntaxthatenableLLMs todistributecomplextasksintosmallersub-tasksusingtoolsandprogrammemory. TheframeworkaddresseschallengesassociatedwithlocalLLMsandagenticframeworksbyprovidingflexibleworkflowdesignsandpromptcustomization. It leveragesOllamaserveralongwithllama.cptoolstoexecuteLLMsonevenconsumerhardwarewithoutGPUdependency.  

## 💡 Paper Source  
No papersourcementioned  

## 🔧 Method/ Approach  
O llama Work flows is designed with inspiration from AndrejKarpathy'sLLMOSconcept. It focuses on creating executable task-specificprograms through workflows, which consist of:  
- **Workflow:** Instructionsetfortheexecutionofatask.  
- *Executor:* ActsasCPU,executingworkflowswithoperators.  
*ProgramMemory:* Facilitatesdataexchangebetweenworkflowsteps.  
SupportsOpenAIintegrationforprototypingandtesting.  

The framework emphasizes flexibility for small LLMs with limitedcontextlength, allowingfile-basedembeddingsystems.  

### Key Features:  
1. **Workflow Syntax:** JSON-based structure for defining sub-taks and their dependencies.  
2. **Prompt Customization:** Enables tailored prompts for individual sub-ta sks.  
3. **Local Execution:** Optimized for non-GPU environments using llama.cpp.  
4. **No Chat History Required:** Simplifies memory management by focusing on task-specific I/O.  

Documentation is available at [docs/read me.md](docs /readme.md).  

## ⚙️ How toUse  
1.Installdependencies:  
```bash  
git clone https:// github .com/ and that too/ ol lama - workf lows  
cd oll ama - workflows  
```
2.ConfigureyourLLMenvironmentwithOllamarunners.  
Refer to [docs/work flow.md]( docs/workflow. md) for workflow creation guidance.  
Run workflows via the executor component.  

Example workflow snippet:  
``json  
{  
  "name": "example_workflow",  
  “steps”: [  
    {  
      "type": "tool_call",  
      “tool”: "search_internet",  
       "input": "What is the capital of France?"  
    },  
    {"type": “output”, “key”: “answer”}  
  ]  
}
```  

## ❓ Citation  
No citationprovided  

---  
Created by@andthat too