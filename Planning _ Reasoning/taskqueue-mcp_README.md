<!-- Original Repository Metadata
Repository: taskqueue-mcp
URL: https://github.com/chriscarrollsmith/taskqueue-mcp
Stars: 51
Language: TypeScript
Description: MCP tool for exposing a structured task queue to guide AI agent workflows. Great for taming an over-enthusiastic Claude. 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 07:03:51
-->

# MCP Tool for AI Task Management (0⭐)

## 🌐 Repository Link  
https:// github.com/ chriscarlo wsmith/taskqueu e-mcp  

## 🧩 Category  
**Primary Cat egory: Planning and Reasoning**  
- Systems designed for task planning, workflow orchestration, and structured execution  
- **Evidenc e**: Found keyword s: task planning , workflow, status transition rules, multi-step task handling  

## ✍️ Description  
The MCP Task Manger is a server-side implementation for managing AI-assisted task workflows using the Model Context Protoc ol (MPC). It enables AI assistants to execute complex, multi-stage tasks with structured progression, user approvals, and detailed task tracking. The system provides CLI utilities for task management and integrates with various large language model (LLM) providers like OpenAI, Google Generative AI, and DeepSeek.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
The system implements a task management framework with the following features:  
- A state machine-based task status system with defined transitions (`not started`, `in progres s`, `done`)  
- Integration with multiple L LM providers via API keys  
- CLI-based task inspection, creation, modification, and approval  
- Project lifecycle management including creation, task addition, finalization, and deletion  
- Enforced workflow rules ensuring task integrity and proper documentation  

The architecture includes:  
1. **CLI Interface**: For interacting with the task queue system  
2. **Server Backend**: Manages task states, project structures, and user approvals  
3. **MCP Client Integration**: Supports integration with AI assistants like Claude Desktop and Cursor  

## 💡 How to U se  
### Installation  
Install the package glob ally:  
```bash  
npm install --global taskqueue -mcp  
```  
Or use npx without global installation:  
 ```bash  
npx t askqueue --hel p  
```  

### Configuration  
Set up environment variables for LLM provider access:  
```
export OPENAPI_API_KEY= "your-openai-api-key"  
export GOOGLE_GENERATIVE_AI_ API_KEY=  "your-google-api-key  
export DEE PSEEK_ API_ KEY= "y our-deepseek-api-key
```
Or include in MCP client config:  
 ```
{
  “tools”: {
    “taskqueue”: {
      “command”: “npx”,
      “args”: [“-y”, “taskq ueue-mcp”],
      “env”: {
        “OPENAI_ API _KEY”: “your-api-k ey”,
        “GOOGLE_ GENERATIVE_ AI_ API KEY”: “y our-api-key”,
         “DEEPSE EK_ AP I_ KEY”: ”your-api-ke y”
      }
   }
}
 ```

### Key Commands  
- `creat e_project`: Initialize a new projec t with initial tas ks  
-`list_projects `: View all projects  
-  `read_proj ect`: Get details of an exis ting project  
-   `add_tas ks_to_project `: Add new tasks  
-     `finalize_proje ct`: Finalize a complet ed project  
  
For task-level operations:  
 - `create_ta sk`: Create a new tas k within a project  
 -  `mark_ta sk_done`: Comple te a task with det ails  
 -   `approve_ta sk `: Approve a com pleted task  
 -    `get_nex t_task`: Retrieve the next pend ing task  

## ⚙️ Citation  
No citation prov ided