<!-- Original Repository Metadata
Repository: SemanticKernel.Agents.DatabaseAgent
URL: https://github.com/kbeaugrand/SemanticKernel.Agents.DatabaseAgent
Stars: 28
Language: C#
Description: Powerful tool designed to generate SQL queries from natural language (NL2SQL) using Microsoft’s Semantic Kernel framework. This project aims to bridge the gap between human-readable queries and SQL, enabling easy and efficient database interactions with AI-driven language models.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 11:24:19
-->

# Semantickernel.Agents.databaseagent (0 stars)

## 🌐 Repository Link  
https:// github.com/kb eaugrand /SemanticKernel.Ag ents.DatabaseAgent  

## 🧩 Category  
**Primary category:** Single Agent  
- Systems that focus on a single AI agent or autonomous entity for specific tasks like natural language processing and database interaction  

## 💡 Description  
The **Database Agent for semantic kernel** is a specialized service built on the [microsoft semantic kernel](https:/ /github.com/ microsoft/ semantic-kernel), enabling natural language to SQL (NL-to-SQL) conversion through AI models. It manages database schema, relationships, and query execution using memory connectors, aiming to improve efficiency and accuracy in database operations. The project includes performance metrics across various models, emphasizing the use of GPT-4O-Mini as the primary model due to its high performance and accuracy. A diagram illustrating the system architecture is included in the repository.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/ Approach  
The system leverages the **Microsoft Semantic Kernel** framework to build an AI-driven database agent capable of converting natural language into SQL queries. Key components include:  
- **Natural Language Processing (NLP):** Utilizes large language models (LLMs) to interpret user input and generate SQL queries.
- **Database Schema Management:** Uses memory connectors to store and retrieve database schemas and relationships.
- Model Testing: Evaluates multiple models (e.g., GPT series, Phi, Llama, Mistral, Qwen) for their ability to convert natural language queries into SQL, focusing on accuracy and speed.
- Configuration: Requires setting up a database connection via `SqliteConnection`, integrating with the semantic kernel pipeline.

## ✅ How to use  
### Prerequisite  
- [.Net 8 SDK]( https:// dotnet.microsoft. com/download/d otnet/ 8/0 )

### Installation  
Install the package via NuGet:  
```bash  
dotnet Add package Semantickernel.agents.databaseAgent  
```

#### Usage Example  
Initialize the semantic Kernel and configure the database agent:  
1. Create a kernel builder and register the database connector:  
   ```csharp  
   var kernelBuilder= Kernel.Create Builder()  
                           ...  
                           .Build();  

   kernelBuilder.Services.AddSingleton<Db Connection>((sp)=>  
   {  
       return new SQLiteConnection(configuration. GetConnectionString(" DefaultConnection"));  
   });  
   ```

2. Build the kernel and create the database Agent:  
    ```c sharp  
    var kernel =kernelBuilder.Build();  
    Var agent =await DBMS Agent Factory.CreateAgent Async(kernel);  
    ```

3. Execute a natural language query:  
     ```c#  
     var responses =agent.InvokeAsync(new[] { new ChatMessage Content{ Content =question, Role=AuthorRole.User} }, thread:null);  
     ```

## 🖋️ Citation  
No citation information was provided in the documentation.