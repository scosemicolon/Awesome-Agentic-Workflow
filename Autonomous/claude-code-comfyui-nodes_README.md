<!-- Original Repository Metadata
Repository: claude-code-comfyui-nodes
URL: https://github.com/christian-byrne/claude-code-comfyui-nodes
Stars: 7
Language: Python
Description: Create configurable Claude Code agents as ComfyUI nodes. Assemble agentic workflows that can leverage all the existing possibilites of ComfyUI.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 01:12:58
-->

# Claude_code_comfyui_nodes (0 stars)

## 🌐 Repository Link  
https://ghproxy.com/https://raw.githubusercontent.com/chistian-bryne/ claude-code- comfyui- nodes/main/README.md  

## 🧩 Category  
**Primary category: AI Integration**  
- **Subcategories:** Workflow Automation, API Integration, Node-Based Systems  
- Evidence: The project integrates the Claude Code API into Comfy UI through custom nodes, enabling automated code generation and analysis within workflow pipelines. It supports stateless command execution, argument substitution, and memory management, all of which are typical features in AI integration frameworks.

## 📘 Description  
Claude_code_comftyui_nodes is a set of custom nodes for Comfy_UI that integrate the Claude_Code SDK, allowing users to perform AI-powered coding tasks such as code generation analysis, debugging, and documentation within ComFY_UI workflows. The package includes eight distinct nodes designed for executing commands, managing memory, building arguments, configuring tools, and interacting with external services like Reddit via the Playwright-MCP protocol. The nodes support stateless operations, folder-based output organization, and context chaining, making it ideal for automation scenarios similar to those handled by n8N, Zapir, or make.

A screenshot is included in the README, showing the interface of the nodes, though no detailed diagram or flowchart is provided.

## ✅ Paper Source  
No paper sources or academic references were mentioned in the repository.

## 💡 Method / Approach  
The project leverages the **Claude_Code SDK**, providing a **stateless, API-driven interface** for executing code-related tasks within **Comfy_UI**, a visual programming framework. The approach involves creating **custom nodes** that act as command-based interfaces, where each node performs a specific function related to code generation or analysis. These nodes communicate with the Claude model through predefined commands, supporting features such as:

- **Independent execution** of commands without persistent session state.
- **Output organization** in timestamp-based directories.
- Support for **argument substitution** using placeholders like `${VAR}`.
- Ability to **chain commands** by passing memory or context between nodes.
- Configuration of **tool availability** and **MCP (Model Context Protocol)** settings.
- Integration with **external APIs** such as Reddit via Playwright.

The architecture follows a modular design, where nodes handle inputs and outputs independently, allowing for flexible and reusable workflows.

## 🔧 How to use  
To use this project, follow these steps:

1. **Install Comfy	UI**: Ensure you have [Comfy UI installed](https//github.com/comfyanonymous/ComfyU).  
2. **Clone the Repository**:  
   ```bash
   git clone https://ghprox.y/https:/github.com/Christian-B Byrne/claunde-code-comfuynodes.git
   ```
3. **Place Nodes in Comfy_UI Directory**:  
    Copy the `.nodes` directory from the cloned repo into the Comfy.UI `nodes` folder.
4. **Restart Comfy:UI**: Load the new nodes in the ComFY UI editor.
5. **Use the Nodes**: Create a workflow using the provided nodes to execute Claude Code tasks, manage memory, and interact with external APIs.

Example Usage:
```python
# Example command to generate code using the ClaudeCodeExecute node
command = "generate python script for fibonacci sequence"
model = "sonet"
max_turn = 3
```

## 🎓 Citation  
No citation information was provided in the project. If citing this work, consider referencing the **ComFY UI framework** and the **Anthropic Claude Code documentation** as foundational resources.