<!-- Original Repository Metadata
Repository: PocketFlow
URL: https://github.com/The-Pocket/PocketFlow
Stars: 7487
Language: Python
Description: Pocket Flow: 100-line LLM framework. Let Agents build Agents!
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 18:59:10
-->

# Pocket Flow (0⭐)

## 🌐 Repository Link  
https:// github.com/The -Pocket /PocketFlow  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Pocket Flow isa minimalistLLMframeworkimplementedinjust10linesofcode,designedforlightweightandexpressiveagenticprogramming. It supportsmulti-agentdesigns,workflowpatterns,RAGintegration,andsupportsagenticcodingwhereAIagentscanbuildotheragents. Theprojectemphasizeszero-dependency,zerovendorlock-in,andalsooffersversionsinmultiplelanguagesincludingTypeScript,Java,C++,Go,Rust,andPHP. AcomparativetablehighlightsthebrevityandefficiencyofPocketFlowagainstpopularLLM-frameworkslikeLangChain,CrewAI,SmolAgent,andequivalentprojects.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
PocketFlowemploysa minimalisticarchitecturefocusedoncreatinga lightweightLLM frameworkthat enablesusers to define and manage agents, workflows, and RAG integrations within a compact codebase. Key features include:  
- Lightweight design with only 1 line of code  
- Support for multi-agent systems, workflow patterns, and retrieval-augmented generation (RAG)  
- Agentic coding capabilities where AI agents can construct other agents  
- Vendor-agnostic design with no external dependencies  
- Extensibility through multiple language bindings (TypeScript/Java/C++/Go/Rust/PHP)  

The framework emphasizes simplicity and flexibility, allowing developers to quickly prototype and deploy agentic applications without reliance on large-scale libraries or cloud services.  

### 📊 Comparison Table Highlights  
| Framework      | Abstraction             | App-SpecificWrappers | Vendor-SpecificWrapppers | Lines | Size   |
|---------------|-------------------------|----------------------|--------------------------|-------|--------|
| Pocket Flow   | Multi-Agent, Workflow   | Minimal              | Minimal                  | 25    | ~1KB   |
|. . . | . . .  | . .. | . ... | . .... | . ..... |

## 🛠️ How toUse  
To get started withPocketFlow:  
1. **Install via pip**:  
   ```bash  
   pip install pocket-flow  
   ```

2. **Or manually**: Copy the [core source code]( https:// github .com /The -Pocket/Pocket Flow /blob /main /pocketflow /__init __.py ) into your project (only ~10 lines).  

3. **Explore documentation**:  
  - [Official Documentation](https ://the-pocket .github .io /Pocket Flow /)  
  -- [Video Tutorial](https: //youtu.be /0Z r3 Nw cv pA0 )

4. **Join community**:  
 - [Disc ord Server](https:/ /discord.gg /hUH HE9 Sa6 T)  

Example usage snippet:  
```python  
from pocketflow import Agent, Workflow  
agent = Agent(name="MyAgent", model="gpt-3.5-turbo")  
workflow = Workflow(steps=[agent])  
result = workflow.run("What's the weather like today?")  
print(result)  
```

## 📘 Citation  
No citationprovided