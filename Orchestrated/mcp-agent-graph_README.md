<!-- Original Repository Metadata
Repository: mcp-agent-graph
URL: https://github.com/keta1930/mcp-agent-graph
Stars: 81
Language: Python
Description: MCP Agent Graph (MAG) is an agent development framework for rapidly building agent systems. This project is based on graphs, nodes, and MCP to quickly construct complex Agent systems.
Primary Category: Orchestrated
All Categories: Orchestrated
Summarized on: 2025-08-01 04:22:00
-->

# MCP.Agent.Graph (MAGIC) (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/k eta19 30 /m cp-ag ent-gr aph  

## 🎯 Category  
**Primary Cate gory: Orchestrate d**  
- Systems wi th centrali zed orchestrati on and coordina tion mechani sms  
- **Evi dence**: Found keyword s: orchest ration, graph editor, node as agen t, nested graphs, visual workflow  

## 💡 Description  
MCP Agent Graph (**MAG**) is an **efficient**, **lightweight**, and **easy-to-use** Agent development framewor k that enables developers to build complex workflows using **visual graph editors** and **nested hierarchical structures**. It supports both **code-based** and visual **workflow orchestration**, allowing users to define agents, manage models, and deploy systems through a combination of declarative and imperative methods. The framework integrates with **Python SDKs**, provides **AI-generated MCP tools**, and includes **dialogue system enhancements** such as chat, graph, and agent modes.  

## ✅ Paper Source  
No paper sourc e mentioned  

## ⚙️ Method/ Approach  
MAG employs a **graph-based orchestration model** where workflows are represented as **nodes and edges**, enabling **modular, reusable, and scalable agent architectures**. Key components include:  
- A **Visual Graph Editor** for designing agent interactions  
- An **MCP Manager** for managing models and configurations  
- Support for **nested graphs** to represent hierarchical world states  
- Integration with **AI tools** to generate MCP (Model Control Protocol) components automatically  
- Compatibility with **existing frameworks** like `langgraph`, `crewai`, and `Google ADK`  
- Deployment options via **PyPI**, **Conda**, and modern dependency managers like **uv**  

The system emphasizes **developer flexibility**, offering both **low-code** (via GUI) and **high-code** capabilities (via Python SDK).  

## 👩‍💻 How to Us e  
### Installation Options  
1. **PyPi (Recommended)**  
   ```bash
   pip install m cp-agent-graph  
   ```

2. **Con da**  
   ```
   conda create - n mag python =3 .11  
   con da activate mag  
   git clone https ://github.com /keta 1920 /mc p-agent -graph .git  
   pip instal l - r requir ements .txt  
   cd mag  
    python main .py  
   $$

3. **uv (Recommende d)**  
    ```
    # Install uv: https : //docs.astr al.sh /uv /getti ng-st arted /install ation /  
    git clone ht tp s://gith ub.com /ket a1910 /mp -ag ent-g raph .git   
    uv sync  
    .venv \Sc ripts \activ ate.ps1  (PowerShell )  
    uv run pytho n main .p y  
    ```

### Quick Setup  
- Import the `sdk_demo/deepresearch.zip` file into the **frontend** to run a demo.  
- Access the **front end** at `http://localhost:51 73`  
  - Backend runs on `http ://localhost:99 9 8`  
    - MCP client runs on port `87 65`  

### Example Usage  
```python
from mcp_agent_graph import MAGAgent  
agent = MAGAgent()  
agent.run("deepresearch")  
```

Use the **SDK Demo** folder for full integration examples.  

### Deployment Steps  
1) **Frontend**:  
   - `cd frontend`  
   `npm install`  
     `npm run de v`  

2) **Backend**:  
- Follow one of the above installation options.  

---

## 📘 Citation  
No citation provid ed  

--- 

*Note: The project appears to be under active development with significant changes in progress, including the removal of the `Graph Runner` and introduction of a **Dialogue Mode**.*