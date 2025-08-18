<!-- Original Repository Metadata
Repository: jai-workflow
URL: https://github.com/czelabueno/jai-workflow
Stars: 143
Language: Java
Description: Build programmatically custom agentic workflows, AI Agents, RAG systems for java
Primary Category: Orchestrated
All Categories: Orchestrated
Summarized on: 2025-08-01 01:44:56
-->

# JAVAI Workflow ✨: Build Programmatically Custom Agentic Workflows, AIAgents, RAg Systems for Java (0 🌠)

## 🖥️ Repository Link  
https:// github.com/cz elabuen o/jai -workflow  

## 🧩 Category  
**PrimaryCategory: Orch estrated**  
- Systemswithcentralizedorchest rationandcoordinationmechanisms  

## ❓ Description  
Jav AI Workflow is an open-sourceJava library that enables developers to build,stateful, and customizableagentic workflows for AI applications. It supports the creation of complex workflows withconditional logic, loops, and modular components, making it ideal for developingRAG (Retrieval-Augmented Generation) systems and AI agent architectures.The library is inspired by projects like LangFlow and LangGraph, and offers a graph-based approach to workflow management. Key features include support for streaming processing, state management through POJOs, and integration with various AI models via plugins.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method / Approach  
The library uses a **graph-based workflow engine**, where workflows are defined as directed graphs composed of **nodes**, **modules**, and **transitions**. Each node represents a specific task or function, which can be either synchronous or streaming. The workflow engine supports:  
- **Conditional transitions** between nodes based on evaluation criteria.  
- A **stateful mechanism** allowing developers to manage application state through POJOS.  
Integration with external AI models (e.g., OpenAI) is facilitated through pluggable interfaces, enabling seamless use of LLMs for tasks like document retrieval and answer generation.  

Key architectural components include:  
1. **Nodes**: Units of work that process data and update the state.  
2. **Modules**: Reusable groups of nodes for higher-level functionality.  
3. **Workflows**: Directed graphs defining the sequence and dependencies between nodes.  

The library emphasizes **flexibility**, **modularity**, and a **code-as-configuration** paradigm, allowing developers full control over their AI workflows.  

### Example Code Snippet:
```java  
StreamingChat LanguageModel model =
    OpenAi StreamingChatModel builder()
            .apiKey( System.getenv(" OPENAI API KEY "))
            .modelName( GPT_ 4 O MINI )
            .build();  

var parser DocsNode = N ode.from(" Docs ", obj -> trans formDocsFrom Url(obj, urls));  
var retrieve Node = Node from(" Vector DB ", obj-> extractRelev antDocumentsFrom VectorDB(obj));  
 var generate AnswerNode = Stream ingNode.from (" Generate ", obj ->
generateAnswer(obj ), model);  

var j AiWorkflow = ne w DefaultJA iWorkflow<My StatefulBean >(
        new M yStateful Bean(),  
        List of(Transition from(parser DocsNode, retriev eNode),  
                Transition from(retriev eN ode, Conditional eval(" enoughData",  
                        obj-> obj.is EnoughData()? generate AnswerN ode : parser DocsN ode,
                        List of(parser DocsN od e, generate Answer Node))),  
                Transiti on from(generate Answer Node, Workflow StateName END)),  
        retriev enode, // St art node  
        true  // Runin streaming mode  
);  
```

## 🛠️ How toUse  
### Installation  
Add the dependency to your Maven project:  
```xml  
<dependency>  
    <groupId>io.github.cz elabu eno</groupId>  
     <artifactId>j ai -workflow -core</artifactId>  
   <version>1.0.0</version> <!-- Check latest version on Maven Central -->  
</dependency>   
```  

### Setup Steps  
1 Ensure you have Java 17+ installed.  
1 Set up environment variables for AI model access keys (e g, `OPENAI APIKEY`).  
1 Import the library into your project and start defining workflows using the fluent API.  

#### Usage Example  
Define a workflow with nodes and transitions:  
Use the `DefaultJAi Workflow` class to instantiate and execute workflows.  
For streaming responses, use `answerStream()` to get reactive Flux output.  

To run tests or CI builds, refer to the GitHub Actions workflow at:  
https: //github.com /cz elab ueno /lang chain4j -workflow /actions/workflows /ci.yaml  

## ✅ Citation  
No citationprovided