<!-- Original Repository Metadata
Repository: AgentSims
URL: https://github.com/muraneth/AgentSims
Stars: 5
Language: nan
Description: A sims game/architecture to simulate multi LLM powered autonomous agents.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 05:42:55
-->

# AI小镇 (lll_mtown) (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/mulaneth/Agentsim  

## 🧩 Category  
**Primary category**: Multi-Agent Simulation  
- **All relevant categories**: Multi-agent simulation, Interactive sandbox environment, LLM integration, Game development  

## ✍️ Description  
This project is an interactive sandbox game called *AI Town*, inspired by *The Sims*. It features 25 agents instantiated as generative agents that interact with users through natural language. The game includes various locations such as the Lin family's house, Johnson Park, Harvey Oak Supply Store, Willow Market and Pharmacy, Hobbs Café, and Rose & Crown Bar. The project is built using multiple technologies including Go, Node.js, Python, and Docker, making it a complex multi-component system.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository.  

### 🧠 Method/Architecture  
The project uses a combination of **multi-agent systems**, **natural language processing (NLP)**, and **game development frameworks**. Key components include:  
- A set of **25 autonomous agents** that simulate human-like behavior and interact via natural language.
- **Backend services** written in **Go** and **Node.js**, which manage agent logic, communication, and game state.
- A **Docker-based deployment** structure for containerizing different parts of the application (e.g., clients, servers, smart contracts).
- **Smart contracts** implemented in **Solidity** (via `contracts/` directory), likely for managing interactions within the game world.
- Integration with **LLMs** (Large Language Models) to enable natural language interaction between agents and users.

The architecture supports both **client-server communication** and decentralized **smart contract execution**, allowing for flexible and scalable gameplay.

## 🛠️ How to use  
To get started, follow these steps:  

1. **Clone the repository:**  
   ```bash
   git clone git@github.com:muraneth/AgenSim.git
   ```

2. **Navigate into the project folder:**  
```bash
cd llm-town
```

3. **Initialize submodules:**  
```
git submodule init && git submodule pull
```
4. **Install dependencies:**  
Ensure you have the required tools installed:  
   - Golang >= 16+  
   ```
   go mod tidy
   ```
   
5. **Build the client service image:**  
    ```
    make clean
    make docker-build
    ```

6. **Start the application:**  
Run the following command to launch all services:  
```

make run
````

7. **Deploy smart contracts (optional):**  
If you want to deploy the smart contracts locally:  
```shell
cd contracts && npm install && npm run dev
``

## ✅ Citation  
No citation information was provided in the repository. If you wish to reference this project, consider citing it as:  
> "AI Town" – An open-source multi-agent simulation game integrating LLMs and blockchain technology. Available at: https:/github.com/Muraneth.AgentSims  

---  
Note: There appears to be some inconsistency in the project name and repository path (`muraneth / Agentsim`). Please verify the correct repository details before proceeding.