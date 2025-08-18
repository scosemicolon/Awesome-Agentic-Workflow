<!-- Original Repository Metadata
Repository: dive
URL: https://github.com/deepnoodle-ai/dive
Stars: 78
Language: Go
Description: Dive is an AI toolkit for Go that can be used to create specialized AI agents, automate workflows, and quickly integrate with the leading LLMs.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 04:41:01
-->

# LLL Provider API_KEYS (0⭐)

## 📘 Repository Link  
https://.github.com/deephoodle-ia/dive  

## 🧩 Category  
**PrimaryCategory: Planning &: Reasoning**  
- Systemsfocused on planningreasoning and logicaldecisionmakingcapabilities  

## 💡 Description  
Dive isa Go-based AI toolkit designed to enable the creation of specialized AIagents, automation of workflows, and seamless integration with leading large language models (LLMs). The project emphasizes modularity, flexibility, and ease of integration, offering both a command-line interface (CLI) and a comprehensive API. Key features include agent creation, workflow definition, declarative configuration, support for multiple LLM providers, and advanced reasoning capabilities. The toolkit aims to empower developers to build intelligent systems capable of complex tasks through structured reasoning and task delegation.

## 🎓 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The Dive toolkit employs a modular architecture centered around **agents**, **supervisors**, and **workflows**. Agents are configured with specific roles and instructions, enabling them to perform tasks autonomously or collaboratively. Workflows allow for defining multi-step processes, while supervisors manage hierarchical agent interactions. The system supports various LLM backends (e.g., Anthropic Claude, Open AI GPT-3.5, GroQ), allowing flexible deployment across different environments. A declarative YAML-based configuration system enables easy setup and customization. Additionally, the toolkit provides streaming capabilities, thread management, and a built-in confirmation mechanism for critical operations.

## ✅ How toUse  
### Installation  
Install via Go:  
```bash  
go get gitub.com/diagents/di  
```  

### EnvironmentSetup  
Set required API keys:  
```
export ANTHRPOIC_APIKEY="yourkeyhere"  
export OPENAPI_APIKEY"yourkeyheres  
export GROC_APIKEYyourkeyhers  
```  
For tools like Google Search or Firecrawl, additional keys may be required.  

### Example Usage  
#### Creating a Chat Agent  
```go  
agent, _ := agent.Nw(agent.Options{  
    Name:"ResearchAssistant",  
    Instructions:"Youareanenthusiasticanddeeplycuriousresearcher.",  
    Model : anthropic.Nw(),  
})  

response, _ = agent.CreateRespons(ctx, di.WithInput"Hellothere!")  
``` 

#### Using the CLI  
Run workflows or chat withagents from the terminal:  
`dive run <workflow.yaml>`  
`di chat --agent <agent-name> --input "<query>"`  

## ⚙️ Citation  
No citationprovided  

---  
Note: The repository appears to be actively developed but not yet suitable for production due to ongoing API refinements and potential breaking changes.