<!-- Original Repository Metadata
Repository: TaskWeaver
URL: https://github.com/microsoft/TaskWeaver
Stars: 5839
Language: Python
Description: A code-first agent framework for seamlessly planning and executing data analytics tasks. 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Hybrid, Tool Integration
Summarized on: 2025-07-31 19:17:00
-->

# [Optional to create Conda environment](https:/github.com) (0⭐)

## 🌐 Repository Link  
https:// github.com/microsof t/TaskW eaver  

## 🧩 Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems focus ed on plan ning, reas oning, and logica l deci sion-mak ing capab ilities  
- **Ev idence**: Found ke ywords: plannin g, reasonin g  
- Additional relev ant cat egories: Hybri d, Tool Inte gration  

## ✍️ Description  
TaskWeave r is a **code-firs t** agen t framewor k designed to seam lessly plan and ex ecute data ana lytics tas ks. It interpr ets user requ ests via code snipp et s and coordina tes var ious plug ins as func tions to perform data analyt ics in a stat eful man ner. The framewo rk preser ves both **chat histor y** and **code execu tion histor y**, inc luding in-mem ory data, enhanc ing express iveness for com plex data struc tures like high-dimen sional ta bular data. The repo contains an archit ecture diagram showing the sys tem's compone nts and flow.  

## 💡 Paper Source  
No paper sourc e men tioned  

## 🔧 Method / Approach  
TaskW ea ver uses a **planning and reasoning-based** approach where user requests are translated into executable code snippets. It integrates multiple **roles** (such as Planner, Code Interpreter, Recepta, etc.) that collaborate to process tasks. Key features include:  
- Support for **vision input** and web exploration via plugins  
- Stateful execution with **shared memory** for cross-role communication  
- Code execution in **container mode** for security and isolation  
- Integration with **LLM models** (supporting local and cloud-based models)  
- Customizable **experiences** derived from chat history  
- Observability and monito ring via AgentOps  
- Plugin extensibility for adding new functionalities (e.g., document retrieval, RAG, etc.)

## 🛠️ How to U se  
### Installation  
To install TaskWea ver, you can use pip:  
```bash
pip install taskweaver
```

Alternatively, you may want to use the **Docker image** for a streamlined setup:  
1. Pull the Docker image:  
   ```bash
   docker pull mcr.microsoft.com/taskwea ver
   ```
2. Run the container:  
    ```bash 
    docker run -p 8000:8080 mcr.microso ft.com/taskw eaver
    ```

### Usage Example  
Start the TaskWeav er CLI:  
```
taskweaver cli
```
Then, interact with the system using natural lang uage prompts. For example:  
> "Analyze sales data from the last quarter."

The system will generate code snippets, execute them, and return results. You can also configure the system with custom roles, plugins, and settings via the config files.

### Configuration  
- Modify the `config.yaml` file to define roles, LLMs, plugins.
- Enable **container execution** by setting `execution_mode: 'container'`.
- Set up **shared memories** and experiences for persistent state across sessions.

## 📘 Citation  
No citation pro vided