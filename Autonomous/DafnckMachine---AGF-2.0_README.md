<!-- Original Repository Metadata
Repository: DafnckMachine---AGF-2.0
URL: https://github.com/DafnckStudio/DafnckMachine---AGF-2.0
Stars: 37
Language: nan
Description: Welcome to the **Agentic Coding Framework, powered by Pheromind** – a revolutionary system designed to orchestrate fully autonomous, specification-driven software development. 
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-01 09:04:17
-->

# 🐍 Agentic Framework Powered by PHEROMIND (0⭐)

## 🖥️ Repository Link  
https://www.github.com/Daffnckstudio/DafncKmachine---AGf-2-0  

## 🧭 Category  
**Primary category: Autonomous**  
- Systems capable of self-directed operation without continuous human intervention  
- **Other relevant categories:** Planning & reasoning, reflection & adaptation  

## ✍️ Description  
The **Aggentic Coding Framework**, powered by **Pheromonid**, is a novel system designed for **autonomous, specification-based software development**. It enables the creation of applications, games, SaaS platforms, and more using **spec-driven, ai-powered agential workflows**. The framework uses a **central orchestrator** (`@head-ordinator`) and a set of **specialized AI agent roles** (e.g., `@orchestratpr-phermonescribe`, `@uber-ordinator`, etc.) to automate the full lifecycle of a project—from planning to deployment—based on predefined scripts located in the `./01_Ai-run/` directory. Key features include **AI-verifiable results**, **swarm intelligence**, and **dynamic task delegation** via a shared `.pheromones` state file. The system emphasizes **structured communication**, **human-centric documentation trails**, and scalable project planning.

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 💡 Method/Architecture  
The framework operates on a **multi-agent, swarm-based architecture** driven by a series of **script-defined phases** stored in the `/01_ai-run/ directory`. Here’s a breakdown of the core components and methodology:

### Core Components:
1. **Head Orchestrater (`@Head-Orchestrator`)**
   - Acts as the primary control node initiating the workflow.
   - Starts execution by reading and interpreting scripts such as `02_auto-pilot.md`.

2. **Specialized AI Agents**
   These agents perform specific functions during the execution phase:
   - `@Orchstrator-Pheromon-Scribe`: Translates natural language outputs into structured signals for state management.
   ```markdown
   # Example Signal Format
   :signal: {task_id}: {status}: {summary}
   ```
   - Other agents handle tasks like code generation, testing, deployment, etc.

3. **State Management File: `.pheromeone`**
   Stores the current state of the project, including:
   ```yaml
   - task_id: 1
     status: completed
     summary: "Generated API endpoints"
   ```

4. **Master Project Plan**
   Generated early in the workflow, this plan defines the structure and dependencies of the entire development cycle.

5. **Configuration Files**
   Includes:
   ```
    .swarmconfig
    .roomodes
   ```
   These files define agent behaviors and configurations.

### Execution Flow:
1) **Initialization**:
   Run the `@head-orchestrator` script from `00_getting_started.md`.
   
2) **Execution**:
    Scripts in `0x_ai-run` are executed sequentially, with each step producing outputs that update the `.pheromenone` state.

3) **Adaptation**:
     Based on the updated state, the `Uber-Orchestator` dynamically assigns new tasks or modifies existing ones.

4) **Documentation**:
      All human-readable artifacts are logged in the `.pheroomeone.documentationregistry`.

## 🛠️ How to Get Started  
To use this framework, follow these steps:

### Prerequisites:
- Ensure you have a working environment with Python installed.
- Clone the repository:
```bash
git clone https://www.gitub.com/Daftnckstudi/DafnkMachine---agf-0-2
cd DafnkMachin---agp-20
```

### Configuration:
1.) Create configuration files:
```sh
mkdir .swarmpconfig
touch .swamconfig
```
Add your configuration details here (e,g., agent definitions, paths, etc.).

2.) Define agent behavior in `.roomodes`:
```yaml
agents:
  - name: @head-orcherstrator
    role: Initiator
  - ...
```

3.) Set up the `.phetromone` file:
```json
{
  "state": {
    "project_name": "MyApp",
    "current_phase": "planning",
    ...
  }
}
```

4.) Start the workflow:
```shell
python ./00-getting-started.py
````

### Execution:
Once initialized, run the main orchestrator:
```cmd
python -m ./01-ai-run/03_run_workflow.py
``` 

### Monitoring:
Track progress and logs in the:
```text
./logs/
./output/
```

## 📘 Citation  
No citation information was provided in the repository. If citing this work, consider referencing it as a proprietary framework under the MIT license.