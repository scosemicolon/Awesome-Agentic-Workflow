<!-- Original Repository Metadata
Repository: Medical-Research-Assistant
URL: https://github.com/abhigyanpatwari/Medical-Research-Assistant
Stars: 5
Language: TypeScript
Description: A multi-agent system for processing complex medical queries. It decomposes queries into sub-queries, gathers information from specialized agents (MedILlama (using finetuned medical SLM, web search, RAG), and refines outputs iteratively for accuracy.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent, Orchestrated
Summarized on: 2025-08-02 03:37:01
-->

# MedicalResearchAssistant (0⭐)

## 🌐 Repository Link  
https:// github.com/abhiyganpatwani/MedicaResearchAssistant

## ✅ Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofselfreflection,learning,andadaptationovertime  
- **Additionalearn categories**:Multi-Agent,Orchestrated  

## 📘 Description  
MedicalResearchAssistantisamulti-agentsystemdesignedtoanswercomplexmedicalquerieswithaccuracy,depth,ande-up-to-dateinformation.ItachievesthisbydynamicallyorchestratingspecializedAIagentsbasedontheuserqueryandsubsequentfeedback.TheprojectusesTypeScript,Deno,v2.2.6,LangGraphforagentworkflow,LangChainforprompt-basedpipelines,OllamaforlocalLLMusage,Tavilyforwebsearch,andaRAGagent(WIP)forPubMedabstractsearching.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The system employs a **multi-agent architecture** where different agents collaborate to process and respond to medical queries. Key components include:

- A **Langgraph**-based workflow that orchestrates agents through a directed acyclic graph (DAG), enabling conditional transitions and dynamic task decomposition.
- A set of **specialized agents** such as:
  * **EvaluationAgent**: Determines whether a query is simple or complex.
  * OrchestrationAgent: Decomposes complex queries into subtasks and assigns tasks to appropriate specialists.
  *
  * MedILlamaAgent: Utilizes a medical large-scale model (LightEternallLlama3MergeBiomed8BGgufQ80) for domain-knowledge.
  *

  * WebSearchAgent: Fetches and summarizes current medical information using Tavilly.
  *


  * CompileAgent: Merges results from various agents into a coherent response.
  */


  * ReflectAgent: Performs quality checks and provides feedback loops for iterative refinement.

The system also includes a **RagAgent (WIP)** that will search PubMed abstractsin the future, leveraging a vectorDB for efficient retrieval and filtration.

## 💡 How toUse  
To use this project, follow these steps:

1. Ensure you have **DENO v2.x installed**.
2.Install required dependencies (if any):
   ```bash
   deno install --unstable
   ```
3.Run the application:
   ```typescript
   // Example command to start the assistant
   await runAssistant();
   ```

For detailed installation and setup instructions, refer to the `Installation & Setup` section in the README. Usage examples are outlined in the `Usage` section, including interaction patterns with the evaluation, orchestration, and reflection agents.

## ⚙️ TechnicalNotes  
- The project is implemented in **TypeScript** and runs on Deno v2.
- It leverages **Langchain** for modular prompt templating and structured parsing.
- The **Langraph** framework enables flexible agent workflows with conditional branching.
- Local LLMs like **GroqlLlama 7B** and **Light Eternal Llama3 Merge Biomed 8B GGUF Q8_** are utilized for specialized tasks.
- Integration with **TAVILY** allows for real-time web searches and information retrieval.

## ✍️ Citation  
No citationprovided  

## 👨‍💻 Additional Notes  
- This project emphasizes **parallel processing** and agent specialization to improve efficiency and accuracy.
- Iterative refinement through the **reflect agent** ensures high-quality responses.
- Future enhancements include integration with **PubMed** and advanced **vector databases** for more robust research capabilities.