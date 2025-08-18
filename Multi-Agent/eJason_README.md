<!-- Original Repository Metadata
Repository: eJason
URL: https://github.com/avalor/eJason
Stars: 14
Language: Erlang
Description: eJason: a Framework for Distributed and Fault-tolerant Multi-Agent Systems
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 18:04:08
-->

# : avalor/e Jason (16 ⭐)  

## 🔖 Repository Link  
https:// github.com/ avalor/ eJason  

## 🧩 Category  
**PrimaryCategory: Multi-Agentsystem**  
- Multi-Agent System framework implemented in Erlange  
- ** Evidence**: Found keyword: "MAS" (Multi-Agent System), "multi-agent"  

## ✍️ Description  
eJason is an experimental implementation framework for building distributed and fault-tolerent multi-agent systems using Erlang and Jason. It provides tools for compiling, running, and managing agents within a containerized environment. The framework supports supervision, distribution, and communication between agents, making it suitable for complex AI-based applications requiring robustness and scalability.  

## 💡 Paper Source  
No paper sources or academic references mentioned in the README.  

### 🧠 Method / Approach  
e Jason leverages Erlang's concurrency model and fault tolerance features to implement a distributed multi-agent system. Key components include:  
- A **Distribution Manager** for handling agent communication across nodes.  
- An **Supervvision Manager** to monitor and manage agent lifecycles.  
The framework integrates with Jason, a high-level agent programming language, allowing developers to define agents in `.asl` files. Agents can be compiled, parsed, and executed through the `ejason` toolchain.  

The system supports dynamic agent creation, termination, and supervision, aligning with principles from the developer’s PhD thesis on multi-agent supervision and monitoring.  

---

## 🛠️ How to use  
### Installation & Setup  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/ avalo r/ e Jason
   ```
2. Compile the source code:  
    ```bash  
    make
    ```
   This generates `.beam` files in the `./eJason /ebin` directory.  

3. Place `.asl ` files (Jason agent source code) in the `"agents"` folder or add additional directories via `-pa` flag.  

4. Start the e Jason system:  
     ```bash   
     ./ejason [-c <ContainerName>]
     ```
     Example:  
      ```bash    
     ./ ejason - c myContainer
     ```

### Running Agents  
Use the Erlang shell to interact with the system:  

```erlang
ejason:start().
ejason:create_agent("agentName").
ejason:disable_agent(" agentName").
```

Or use convenience functions:  
```er lang
ejasons: crun("agent Name"). % Compiles, runs, and starts the agent.
ejason :kill("agentN ame"). % Terminates an agent.
```

### Testing  
Run tests by checking individual test READMEs, which may require specific node configurations or startup parameters.  

---  

## ⚙️ Citation  
No citation information or BibTeX entry provided.  

Let me know if you'd like help analyzing further details or generating documentation!