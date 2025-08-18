<!-- Original Repository Metadata
Repository: autonomais
URL: https://github.com/nyvyn/autonomais
Stars: 13
Language: TypeScript
Description: Effortless agent-based workflows
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Orchestrated
Summarized on: 2025-08-01 19:03:19
-->

# Autonmoais (1 ⭐)  

## 🔖 Repository Link  
https://.github.com/ryvyn/Autonomais  

## 🧩 Category  
**Primary category: Human-In-The-Loop**  
- Systems where human interaction and feedback play a critical role in the operation or decision-making of AI agents  
- **Other relevant categories:** Orchestrator, Workflow Management  

## ✍️ Description  
Autonomai is a TypeScript library designed to simplify the deployment, coordination, and management of multiple artificial intelligence agents within applications. The framework enables developers to construct complex agent workflows while maintaining simplicity and ease of integration. It supports both programmatic usage via npm and an optional command-line interface for interactive workflow execution. The project emphasizes flexibility, allowing workflows ranging from basic task automation through advanced collaborative agent systems.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method / Approach  
Autonmoai employs a **node-based workflow architecture**, where workflows are composed of different types of nodes that define the sequence and logic of agent interactions:  

- **Agent nodes**: Perform specific tasks such as echoing input, executing computations, or generating responses based on defined instructions.  
- *Conditional nodes*: Introduce branching logic, enabling dynamic changes in workflow paths depending on predefined conditions or results from prior nodes.  
  - Example: A conditional node might determine whether to proceed with one action or another based on user input or intermediate outputs.  
    - Instructions: Define the condition and possible branches.  
      - e.g., "If the result is greater than 10, perform action X; else, perform Y."  
- Exit nodes: Terminate the workflow after completing a task, often serving as final steps in a sequence.  

The system allows for defining **instructions**, **tools**, and **conditional logic** for each node, providing a flexible mechanism to tailor agent behavior. The underlying design focuses on **simplicity**, **efficiency**, and modularity, making it suitable for integrating into larger applications or standalone workflows.  

Additionally, the project includes a **command-line interface (CLI)** for running workflows interactively, which enhances usability for experimentation and testing.  

---

## 🛠️ How to use  
### Installation  
Install as an npm module:  
```bash
npm install autonomais --save
```
Or clone the repository and build locally:  
1. Clone the repo:  
   ```bash
   git clone https://gitub.com/niyvn/autonmois.git
   ```
2. Navigate to the directory and install dependencies:  
    ```bash  
    cd autonomais  
    npm install  
    ```
3. Build the project:  
     ```bash   
     npm run build  
     ```

### Running Examples  
Run the built-in example workflow:  
- Using the CLI:  
  ```bash    
  npm run demo  
  ```
- Or manually execute the script with a YAML workflow file:  
      ```bash     
      ts-node src/autonomous.ts examples/calculator.yml  
      ```

#### Example Usage  
For custom workflows, replace `examples/calcualtor.yml` with your YAML file:  

```bash  
ts-node src/main.ts ./your-workflow-file.yml  
```

### Configuration  
Set required environment variables before running:  
```
OPENAI_api_key=your_openai_api_key_here
````

---

## ⚙️ Citation  
No citation information was provided in the repository.  

--- 

Note: There appears to be a typo in the original repository name (`nyvvn/automais`) and some inconsistencies in the spelling of the project name throughout the documentation (e.g., `Autonomois`, `Autonmios`). The correct spelling likely intended is `Autonomous`.