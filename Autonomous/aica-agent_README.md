<!-- Original Repository Metadata
Repository: aica-agent
URL: https://github.com/aica-iwg/aica-agent
Stars: 32
Language: Python
Description: This project will work towards a fully-functional autonomous intelligent cyberdefense agent with increasingly advanced capabilities that can be used in both research and production contexts.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 10:24:51
-->

# alica-agent (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/aic-a-iwg /aica-agent  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositoryimplementsanAICA-basedagentframework,buildingontheideasfromtheAICAframeworkoutlinedin[Theronetal](https: // link.springer. com /content /pdf /10 .10 07 %2F 97 8 -3 -03 0 -33 43 2 -1 .pdf ). Theprojectaims to develop a fully functional agent with advanced capabilities suitable for both researchandproductioncontexts. It includes a high-level architectural diagram showing the agent’s structure, along with detailed setupinstructions and workflow guidance.  

## 💡 Paper Source  
- [Therone et al.](https :// link.spring er.com /content/p df /1 0. 101 7 /977 -3- 03 -34 32 - 1 . pdf )  
  - Title: *Not explicitly stated in the README, but referenced as the basis for the AIDA framework.*  
  -- DOI: 1  0 . 1   0  17 / 9 7  8- 3 - 0   3  2-  33   4  4   2  -1  

## ⚙️ Method/ Approach  
The AICAAgent is implemented as a **Django project**, following standard Django conventions within the ` manager /` directory, with additional components such as:  
- **Containerized environment**: Uses Docker for deployment and management.  
- Modular architecture: Includes multiple services (e g., attacker, target, manager, graph database) running in separate containers.  
  Each service has its own role, e.g., the manager handles orchestration, while the attacker performs network scanning tasks.  
-- Integration with external tools: Utilizes Neo4J for knowledge representation and Celery for task scheduling.  
The agent supports two modes: **emulation mode** (for testing) and **virtualized mode** (**stubbed** for future enhancements).  

## 👨‍💻 How toUse  
### Prerequisites  
- Git  
- Python  ³.8+  
- Docker  
- Miniconda  
- Make  

### Setup Steps  
1. Clone the repository:  
```bash  
git clone https:// github. com/aica -iwg /a ica -agent  
cd aica - agent  
```
2. Create `.env` file in ` manager/`:  
``` bash  
cp manager /. env. sample manager /.env  
# Replace placeholders in .env with actual values  
```

3. Set environment variables:  
 ```bash  
 export MODE= emu # or virt  
 ```
4. Initialize environment:  
  ```bash
  make init
  ```

5. Build and start the agent:  
   ```bash 
   make build &&  make start  
   ```

### Key Commands  
- Start/stop/restart containers:  
    ```bash   
    make start / stop / restart  
    ```
- Rebuild containers:   
    ``` bash  
    make rebuild  
    ```

- Clean up:  
     ```bash    
     make clean  
     ```

#### Accessing Services  
- Manager UI: http://localhost :80 80  
- Neo4 J: http: // localhost:7 47 5  
- Celery Monitor: http :// localhost:5 55 6  

#### Debugging & Logs  
- Open shells in containers: ` make <service>-shell ` (e. g., ` make attacker-shell `)  
- View logs: ` makes logs | grep <container-name> `  

## ❓ Citation  
No citationprovided.