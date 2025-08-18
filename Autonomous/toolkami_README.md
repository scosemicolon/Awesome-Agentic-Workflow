<!-- Original Repository Metadata
Repository: toolkami
URL: https://github.com/aperoc/toolkami
Stars: 544
Language: Python
Description: Minimal AI agent framework that just works with only seven tools.
Primary Category: Autonomous
All Categories: Autonomous, Hybrid
Summarized on: 2025-07-31 22:04:21
-->

# ToolKAMI (https:/toolkam.com)  (0 stars)

## 🌐 Repository Link  
https:// github.com/ aper oc/toolkam

## 💡 Category  
**Primary category: Autonomous**  
- Fully automated systems capable independent operation  
- ** Evidence:** Found keywords such as "autonomous", "Turbo Mode", and "Hot-reload" indicating self-directed behavior without constant human intervention  
- Additional relevant categories: Hybrid  

## 📘 Description  
ToolKAMI is a minimal AI Agent Framework designed for creating structured workflows using only seven core tools. It emphasizes autonomy through features like "Turobo mode" and "hot-reloading," allowing agents to modify themselves dynamically. The framework follows the UNIX Philosophy, promoting composability and scalability with large language models (LLMs). Key components include declarative YAML workflows, node-based editors for non-tech users, and support for both Gemini and OpenAI-compliant APIs. Visual assets such as GIFs and diagrams illustrate its functionality and architecture.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔍 Method/ Approach  
Toolkami employs a modular, declarative approach to building AI workflows. Its core design principles include:

- **Minimalism**: Only seven essential tools are required to construct complex AI workflows.
- **Declarative Workflow Definition**: Users define AI tasks in YAML files, specifying tools and steps.
- Autonomy: Features like "turbo mode" enable agents to operate independently by disabling certain tools (like `ask`) for fully autonomous execution.
- Composability: Tools can be combined and reused across different projects, aligning with the UNIX principle of small, focused utilities.
- Hot-reload: Agents can self-modify their configuration and code in real-time without restarting.
- Integration with LMS: Supports integration with various LLMs via API compatibility, including Gemini and openAI-compatible services.

The framework also includes a **node editor**, enabling non-technicians to customize prompts and workflows visually.

## ✅ How to use  
To get started with Toolkam:

1. **Set up environment variables**:
   - Place credentials in `.env` files under `servers/` and `/clients/`.

2. **Install UV** (Python package manager):
   ```bash
   # macOS/Linux
   curl -L sSf astral.sh/u v/install.sh|sh

   # Windows
   powershell -E xByPass - c "irm astral.s h/u v/i nstall.ps1|i ex"
   ```

3 **Start the MCP Server**:
``` bash
cd serv ers && PYTHON PATH= . uv run ap p.py -- reload -- directories /work spaces/toolk am/projects
```
For browser use (Linux), additional dependencies may be required.

4. **Launch the MCP Client**:
Use either the Gemini or OpenAI client scripts:
``` shell
./clie nts/gem ini_client.py ht tp://loc alhost:8 08 1/s se # -- debug
./cli ents/o penai_client.p y http://local host:8o81/ss e # -- deb ug
``

5. **Beta Version Setup** (Migration to S HTTP):
``` bash 
uv run ser ver/__ main__.py 
```

6. **Troubleshoot**:
Delete `content_histor y.json` if issues arise with message history or performance.

## ⚙️ Citation  
No citation information or academic attribution was provided in the documentation.