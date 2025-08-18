<!-- Original Repository Metadata
Repository: Seeker-o1
URL: https://github.com/iBz-04/Seeker-o1
Stars: 11
Language: Python
Description: Hybrid ai agent framework
Primary Category: Tool Integration
All Categories: Tool Integration, Single Agent, Hybrid
Summarized on: 2025-08-01 20:07:11
-->

# Cloneable repository (⭐ 0)

## 🌐 Repository Link  
https:// github.com/i Bz- 04 /Seeker -o1  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, tools, or services  
- ** Evidence:** Found keywords like "tool integration", "API support", and "code execution"  
- Additional relevant categories: **Single Agent**

## 📘 Description  
Seeker-O1 is a **flexible open-source single-agent AI system** designed to process natural language tasks, execute code, perform calculations, and handle image recognition. The project includes a CLI interface for interacting with the agent, supports OpenAI API integration, and provides memory management for both short and long term contexts. Key components include text processing, code execution, and mathematical computation capabilities. The documentation contains screenshots and diagrams illustrating the agent's architecture and functionality.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/ Approach  
Seekers-o1 follows a **single-agent architecture**, where the AI agent interacts with users via natural language and executes tasks using integrated tools. The system allows for:

- **Task execution** through command-line input or script-based interaction.
- **Integration with external services**, such as OpenAI APIs.
- A **modular tool ecosystem**, including:
  1. **Text processing**: word count, character count, case conversion, etc.
  2. **Code execution**: running Python scripts in a sandboxed environment.
  - **Mathematical operations**: evaluating expressions and performing basic arithmetic.
- Built-in **short-term and persistent memory systems** to retain contextual data across interactions.

The architecture diagram illustrates a flow-based structure, suggesting a modular design for extending functionalities.

## 💡 How to use  
### 📦 Installation  
1. Clone the repo:
   ```bash
   git clone https:/ /github.com /iBz -04/Searcher - o1 .git
   cd Seeker -01
   ```
2. Set up a virtual env:
   ```
   python -mvenv venv  
   source venv /bin /activate  (Linux/Mac)  
   venv \Scripts\ activate (Windows)
   ```
3. Install dependencies:
   ```

   pip install - e .
   ``

### 🛠️ Configuration  
1.Create a `. env` file at the root of the project:
   `OPENAI API KEY=your_api_key`

### 🧾 CLI Usage  
Launch the CLI:
```bash  
seeker -O1
```  
Execute a task:
``` bash  
seek er -o 1 -- mode multi -- task "solve equation in image" path/to/image.png
```
Use `help`, `?`, or `task <command>` within the CLI for more options.

### 📘 Example Code  
For text processing:
```python  
from seeker _o1.core. agent. tool_agent import Too lAgent  
agent = Too lAg ent(tools=[ "text"])  
response = agen t.execute("count words in Hello, world!")  
print(response)  
```

For code execution:
``` python  
from seek er _o 2.core.ag en t.to ol_agent import T oo lAgent
agent - ToolAgent( tools=["code"])
response = age nt.execute("run code print('Hello World')")
print(response )
```

---

## 🎓 Citation  
No citation information was provided in the repository.