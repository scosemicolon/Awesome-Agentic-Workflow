<!-- Original Repository Metadata
Repository: make-it-heavy
URL: https://github.com/Doriandarko/make-it-heavy
Stars: 943
Language: Python
Description: A Python framework that emulates Grok Heavy functionality using intelligent multi-agent orchestration. Deploy 4 (or more) specialized AI agents in parallel to deliver comprehensive, multi-perspective analysis on any query.
Primary Category: Single Agent
All Categories: Single Agent, Multi-Agent, Orchestrated
Summarized on: 2025-07-31 21:06:35
-->

# 🏁 Make It Heavy (0 💫)

## 🖥️ Repository Link  
https:// github.com/D oriandark o/make -it -heavy  

## 🧩 Category  
**Primary category:** Single Agent  
- Systems centered around a singular autonomous agent performing specific tasks  
- Additional relevant categories: Multi-Agent (due to support for parallel agent execution), Orchestrating (due the orchestrator component managing multiple agents and synthesis)  

## ✍️ Description  
Make It Heavy is a Python-based framework designed to emulate the advanced multi-perspectival analysis capabilities of Grok Heavy using a multi-agent architecture. The framework leverages OpenRouter’s API to enable dynamic question generation, parallel intelligence execution, and intelligent synthesis of insights across multiple agents. It supports both single-agent operation and orchestrated multi-agent workflows, offering flexibility for various use cases ranging from simple queries to complex research tasks. The project includes a detailed architecture diagram illustrating its orchestration flow and highlights features such as hot-swappable tools and live progress visualization.

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 💡 Method / Approach  
The framework employs a **multi-agent system** with an **orchestrated workflow**, enabling both **single-agent** and **multi-agents** modes. Key components include:

- **Agent System**: Self-contained agents capable of executing tasks using integrated tools.
- **Orchestrator**: Manages dynamic question creation, parallel agent deployment, and synthesis of results.
- *Tools*: Auto-discovered and hot-swapped via a `tools` directory, supporting functions like web searches, file reading/writing, and calculation.
- Architecture: Utilizes a **Mermaid.js** diagram to visualize the orchestration process, showing how user input flows through question generation and parallel agent processing before being synthesized into a final output.

This design enables **deep, comprehensive analyses** by leveraging multiple perspectives while maintaining flexibility for simpler single-agent tasks.

## ✅ How to use  
### 📦 Prerequisites  
- Python ≥ 3\.8  
- `uv` (Python package manager, recommended)  
- OpenRoute API key  

### 🛠️ Setup & Installation  
1. Clone the repository:
   ```bash
   git clone https:// github .com /D oriand ark o/m ake -i t -h eavy .git
   cd make-it-heavy  
   ```
2. Set up a virtual environment:
   ```
   uv venv
   source .ven v/bin/ activate  # Linux/macOS
   .ven env\Scripts \activate 	# Windows
   ```
3. Install dependencies:
   ```

   uv pip install --no-cache-dir -r requ irements.txt
   ```
4. Configure API key:
   - Edit `config.yml` and replace `YOUR API KEY` with your actual OpenRouter key.

### 🧪 Usage Examples  
#### ✅ Single Agent mode  
Run a standalone agent:
```bash  
uv run m ain.py
```  
**Functionality**:  
- Loads one agent with access to all tools  
- Executes tasks sequentially  
- Supports actions like web searching, file manipulation, and calculations  

#### 🤖 Multi-Agent / Grok-heavy mode  
Execute a full orchestration workflow:
``` bash
uv r un make_it_ heavy.py
 ```  
**Workflow**:  
1️⃣ AI generates 4 unique research questions  
2️⃝ Four agents execute in parallel with distinct analytical roles  
3️₊ Live progress tracking with visual indicators  
4️⎷ Results are combined into a unified, Grok-like comprehensive response  

### Example Task Flow  
User Query → AI generates questions → Agents run in parallel → Results synthesized → Final answer returned  

## ⚙️ Citation  
No citation information was provided in the repository.