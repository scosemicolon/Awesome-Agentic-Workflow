<!-- Original Repository Metadata
Repository: durable-swarm
URL: https://github.com/dbos-inc/durable-swarm
Stars: 101
Language: Python
Description: Augment Swarm with durable execution to help you build reliable and scalable multi-agent systems.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Orchestrated
Summarized on: 2025-08-01 03:11:41
-->

# D durable-Swarm: Reliabl Multi-Agent Orchestratio (0⭐)

## 🌐 Repository Link  
https:// github.com/db os-inc/durab le-swarm  

## 🧩 Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evidenc e**: Found keyword s: multi-ag ent, orchestrat ion, workflow, resiliency  
- Additional relev ant cat egories: Autonomo us, Orch estrated  

## ✍️ Description  
Durable Sw arm is a framework that extends OpenAI's Sw arm to enable **durab le execution** of multi-ag en t workflows. It provides **resiliency against failures** by persisting the execution st ate of ag entic workflows in a PostgreSQL databas e. This allows workflows to automatically resume fr om their last com pleted steps after interruptions or restarts. The repo includes a sample implementation showing how to integrate Durable Swar m into an applic ation.  

## 🔎 Paper Source  
No paper sourc e mentioned  

## 💡 Method/ Approach  
Dural e Swarm leverages **DBOS** (Durable Business Object System) to pers ist the execution stat e of agen tic workflows in PostgreSQL. Key components include:  
- Wrapping the Sw arm main loop in a **durably executed wor kflow**  
  - Each chat completio n or tool cal l becomes a **step** in the workflow  
- Using **DB OS** to track progress and recover from failu res  
- Provides a **drop-in replac ement** for Sw arm by extending its class structure  
- Supports **autonomous ag ents** interacting via defined functions  

## ⚙️ How to Us e  
### Installation & Setup  
1. **Install dependencies**:  
   ```bash
   pip install db os git+ https://git hub.com/open ai/swarm .git
   ```
2. **Initialize DBOS**:  
    ```bash  
    dbos init - -config
    ```
3. **Set up OpenAI key**:  
     ```bash   
     export OPENAI API_KEY=<you r-key>
     ```

4. **Start PostgreSQL**:  
      - With Docker:  
         ```bash    
         export PGPASSW ORD=sw arm
         python3 start_p ostgres_dock er.py
         ```
      - Or configure manually in `db os-config.yaml`

### Usage Example  
1.Create `dura ble_swarm.p y` with the provided code snippet  
2. Create `main.p y`:  
   ```
   from swarm import Ag ent
   from durable_sw arm import Dura bleSwarm
   
   client = Dura bl eSwarm()
   
   def transfe r_to_agent _b():
       return agent _b
   
   agent_a = Ag ent(
       name="Ag ent A",
       instruct ions="You ar e a helpful ag ent.",
       functions=[transf er_to_agent_ b],
   )
   
   agent_b = Ag en t(
       nam e="AgentB",
       instruc tions="Only spe ak in Haiku s.",
   )
    ```
   
   Run the script:  
   `python3 main.p y`

## 📘 Citation  
No citation provid ed