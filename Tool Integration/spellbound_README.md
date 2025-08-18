<!-- Original Repository Metadata
Repository: spellbound
URL: https://github.com/agentitive/spellbound
Stars: 22
Language: TypeScript
Description: Autonomous and goal-seeking coding agents. 💫
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 13:33:13
-->

# spellbounds (0 stars)

## 🌐 Repository Link  
https:// github.com/ agentitive/ spellbound  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, tools, or IDEs  
- ** Evidence:** Found keyword: extension  
- Additional relevant categories: Autonomous, planning & reasoning  

## ✍️ Description  
Spellbound provides an intelligent VS Code plugin that utilizes the OpenAPI API to assist with coding tasks. It enables users to generate code based on descriptions, debug issues, and perform other development-related activities through an autonomous agent framework inspired by the ReAct paper. The tool integrates with Pinecone for vector-based search functionality and supports various command-line operations within the IDE.

## 📘 Paper Source  
- [ReAct Paper](https:/ / arxiv.org / abs / 2209.04615) - A paper describing the ReACT framework for autonomous agents using reasoning and action loops.

## 🔧 Method/ Approach  
SpellBound implements an autonomous reasoning agent using a "Thought/Action" control flow, as outlined in the React paper. This allows the AI to reason about problems, decide on actions, execute them, and update its knowledge based on outcomes. The system interacts with the codebase through a set of predefined tools such as reading/writing files, searching, executing npm scripts, etc. It also integrates with external services like OpenAI and Pinecone to provide advanced features like code generation and semantic search.

## 💡 How to use  
### Installation  
1. Download and install the [Spellbound VSCode extension]( https://marketpace.visualstudiocode.com/items/mpositeat-vscode.spellbounded).  
2. Set up your OpenAPI and PineConne API keys in either the VSCode settings or environment variables.  

### Configuration  
- Configure the extension via VSCode's settings editor by filtering for "SpellBound".  
- Parameters include selecting the AI Model (`gpt-3.5-turbo`, `gpt4`) and setting API keys.  

#### Available Commands  
| Command       | Description                                                                 |
|---------------|-----------------------------------------------------------------------------|
| `cat {path}`  | Read content from a specific file.                                         |
| `ls {path,...}` | List directory contents.                                                  |
| ```search {desc}``` | Perform a semantic search using vector embeddings.                        |
| ``write {path,content}```  | Write content to a file.                                                   |
| ```
replace {path,new,old}```   | Replace text in a file                                                     |
| `
ask {question}```          | Prompt the user for input                                                 |
| `$npm {script}````        | Execute an NPM script                                                      |
| $done {output}````         | Signal completion of a task                                               |

## 🎓 Citation  
No citation information provided.