<!-- Original Repository Metadata
Repository: crustagi
URL: https://github.com/lukaesch/crustagi
Stars: 44
Language: Rust
Description: CrustAGI is an Task-driven Autonomous Agent experiment written in Rust 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 07:51:11
-->

# CrustumAGI (0⭐)

## 🌐 Repository Link  
https:// github.com/lukasch/crustag

## ✅ Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
Crustagi is anexperimentalRust-basedimplementationofanAI-poweredtaskmanagementsystemthatusesOpenAIandPineconeAPIs tocreate,prioritize,andexecutetasks.The systemgeneratestasksbasedontheresultsofprevious tasksandapredefinedobjective.ItleveragesOpenAI'snatural languagenprocessing(NLP)capabilities tocreatenewtasksandPincenotostore andretrievetaskresultsforcontext.

A Mermaid diagram illustrates the workflow, showing the interaction between the main components like Pinecone, OpenAI, and various agents involved in task execution, creation, and prioritisation.

## 🧾 Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
CrustumAGIs follows an iterative process where it performs the following operations in aninfinite loop: 

1. **Environment Setup**: Loads environment variables containing API keys and configuration details.
2 **Pineconne Initialization**: Creates and connects to aPinecindex for storing and retrieving task results.
3 **Task Management**: Initializes a task list and enters the mainloop.
4 **Task Execution**: Executes the firsttask, enriches the result, and stores it in Pinec.
5 **Agent Interaction**: Uses multiple agents (execution, creation,prioritisation, and context agents) to interactwith OpenAI for NLP tasks and with Pinec for vector similars searches.
6 **Task Generation & Prioritization**: Based on insightsfrom OpenAI results, new tasks are created and existing ones are reprioritized.
7 **Loop Continuation**: The loop continues until aterminationcondition is met, with a sleep interval between iterations.

The system relies heavily on Pinecone for contextual retrieval via vector similarity searches and OpenAI’s API for generating embeddings and assisting with task-related decisions.

## 💡 How toUse  
### Installation & Setup  
1. Ensure Rust is installed on your system.
2.Clone the repository: `git clone https:// githubcom/lukash/crustaggi`  
3.Navigate into the directory: `cd crustaggi`  

### Configuration  
1.Create a `.env` file with the necessary environment variables:  
   ```
   OPENAI_APIKEY=<your_openai_api_key>
   OPENAPI_MODEL=gpt-4
   PINECone_APIKEY= <your_pinecone_api_key>  
   PNECONEPROJECTID= <project_id>
   PNCONE_REGION= <region>
   PINCONEINDEXNAME= test
   OBJECTIVE= <objective>
   INITIALTASK= <initial_task>
   ```

### Running the Application  
Run the application using Cargo:  
```bash
cargo run
```
This will start the task management loop, executing tasks, creating new ones, and maintaining the task priority list.

### Key Components  
- **Task Struct**: Represents individual tasks with an ID and name.
- **VecDeque<Tasks>**: Maintains the task queue.
- Agents:  
  - `execution_agent`: Executes current tasks using OpenAPI.
  - task_creation_agent`: Generatesnew tasks basedon objective and previous results.
  priorization_agent`: Adjusts task priorities based on objective.
  context_agent`: Retrieves context from Pinec to inform current task execution.

## ⚙️ Citation  
No citationprovided