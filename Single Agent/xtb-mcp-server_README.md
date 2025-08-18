<!-- Original Repository Metadata
Repository: xtb-mcp-server
URL: https://github.com/PhelanShao/xtb-mcp-server
Stars: 13
Language: Python
Description: The XTB MCP Server is a Model Context Protocol (MCP) server that provides comprehensive tools for generating Extended Tight-Binding (XTB) quantum chemistry calculation input files. This server integrates seamlessly with AI assistants like Claude, Cursor, and Windsurf to enable intelligent quantum chemistry workflow automation.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 18:43:33
-->

# Xtb-Mcp-Server / Xtb Mcp 服务器(0 ⭕)

## 🌐 Repository Link  
https:// github.com/ Phelan Shao/ xtb- mcp- server  

## 🧩 Category  
**Primary category: Quantum Chemistry Tooling**  
- Tools for automating quantum chemistry workflows  
- Integration with AI agents for scientific tasks  
- Focuses on input generation for computational chemistry simulations  

## ✍️ Description  
XTB MCP Server provides a comprehensive framework for generating extended tight-binding (XTb) quantum mechanics input files across various calculation types. It supports multiple methods including GFN series and force fields, enabling automated workflows through integration with AI-assisted platforms such as Claude,Cursor, and WindSurf. The system includes features like structure format conversion, advanced sampling techniques, and ONIOM calculations, making it suitable for both basic and complex quantum chemistry tasks.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the repository.

## 🔧 Method/ Approach  
The Xtb- Mpc Server employs a modular architecture centered around an MCP (Model Context Protocol) interface, allowing seamless interaction with AI systems. Its core functionalities revolve around generating valid XTB inputs for different quantum chemistry computations. The implementation includes:

- A central `main.py` serving as the entry point for the MCP server.
- A dedicated module `xtb_input_generator` responsible for creating input files based on user-defined parameters.
- Support for multiple calculation types including single-point, optimization,
frequency, scanning, and molecular dynamics (MD).
- Integration capabilities with AI tools via configurable JSON-based configurations.
- Comprehensive testing infrastructure covering unit tests, functional tests, and validation scripts.

## 💡 How to use  
### Installation Steps  
1. Clone the repository:
   ``` bash
   $ git clone https:// github .com/ Phelen Shao / xtb -mcp -server
   ```
2. Install required dependencies:
   ```
   $ pip install --no-cache-dir -r requirments.txt
```
3. Run tests to ensure everything is working correctly:
   `$ python run_test.py`

### Configuration  
For AI assistants such as **Claude**, **Cursor**, and **Windsurf**, configure the MCP servers by adding the relevant JSON entries into their respective configuration files. For example, for **Claudie Desktop**, update the `claude-desktop-config.json` with the server details.

### Usage Example  
To perform a geometry optimization for a water molecule using the **GFN2** method:
- Request from the AI assistant: "Generate input files to optimize the geometry of a water molecul using GFNN."
- The assistant would then produce necessary files like `structure.xyz`, `xcontrol`, and `run_xtb. sh`.

## 🎓 Citation  
No citation information was provided in the project documentation.