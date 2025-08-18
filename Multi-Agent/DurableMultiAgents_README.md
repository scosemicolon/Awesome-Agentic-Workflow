<!-- Original Repository Metadata
Repository: DurableMultiAgents
URL: https://github.com/Cloud-Jas/DurableMultiAgents
Stars: 45
Language: JavaScript
Description: Durable Multi Agents is an attempt to make use of Azure Durable Functions with Semantic Kernel to build Multi-Agents workflows.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 07:46:26
-->

# Architecture  

## 🔊 Repository Link  
https:// github.com/ Cloud-Js/Durable MultiAgents  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with distributed workflows using Azure D durable functions and semantic kernel  
- ** Evidence:** Found keywords like "multi-agents", "Azure Durable functions", "Semantic Kernel", and mentions of agent-based architectures  

## ✍️ Description  
This repository explores the implementation of a **multi-agent workflow system** leveraging **Azure D durable Functions** and **Semantic Kernel**. The project demonstrates how to build complex, scalable, and intelligent multi-agent applications that can perform tasks such as natural language processing, database querying, and distributed tracing. It includes architectural diagrams, screenshots, and detailed documentation about its components, including fan-out/fan-in patterns, function chaining, and vectorization techniques.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method / Approach  
The project uses **Azure Functions** with **Durable Functions** to orchestrate long-running, stateful workflows. These workflows are enhanced by integrating **Semantic Layer** capabilities through **SemanticKernel**, enabling advanced reasoning and interaction among agents. Key features include:  
- Implementation of **Fan-Out/Fan-In** and other multi-agent communication patterns  
- Integration with **Azure Cosmos DB** for storing and retrieving semantic data  
- Support for **NL2SQL** via semantic layer  
- Vectorized similarity-based query handling  
- Distributed **Jaeger tracing** and monitoring with **Application Insights**  
The system also supports **Managed Identity** for secure access to Azure resources like OpenAI APIs and Cosmos DB.  

The architecture emphasizes **scalability**, **modularity**, and **monitoring** of agent interactions, making it suitable for enterprise-level applications requiring complex AI-driven workflows.  

---

## 🛠️ How to use  
To set up and run the application, follow these steps:  

### ✅ Prerequisites  
1. **Install Azure Developer CLI**  
   ```bash
   azd install
   ```
2. **Azure Function Core Tools**  
3. **PowerShell** (for managing Azure resources)  

### 🔧 Local Development Setup  
1) Add a `local.setting.json` file to the Azure Function project with the required configuration:  
   ```
   {
     "Is Encrypted": False,
     "Values":
       {
         "Azure Web Jobs Storage": " UseDevelopmentStorage = true ",
         "FUNCTION WORKER RUNTIME": " dotnet-isolat ed ",
         ...
       }
   }
   ```

2) Ensure the `. env` file contains `HAR D_RELOAD = true` to reset data during testing.  

3) Run the application locally:  
```bash 
func host start
```

### 🌐 Deployment to Azure  
1.) Use the Azure DeveloperCLI to deploy:  
```
azd u p
````

2.) Update configurations in the **Azure Portal** for things like Postmark tokens, user IDs, and connection strings.  

Note: Some features may require specific Azure regions (e.g., `swedencentral`) for real-time API access.  

---  

## ⚙️ Citation  
No citation information was provided in the repository.  

Let me know if you'd like further assistance!