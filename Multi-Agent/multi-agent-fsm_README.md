<!-- Original Repository Metadata
Repository: multi-agent-fsm
URL: https://github.com/sentient-engineering/multi-agent-fsm
Stars: 34
Language: Python
Description: A simple way to write multi agents systems
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 09:52:12
-->

# Structed JSON is al you need  (0⭐)

## 🌐 Repository Link  
https:// github.com/s entient-engineer ing/multi -agent -fsm  

## 🧩 Category  
**Primary Cat egory: Multi -Agent**  
- Multi -agent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found keyword s: multi -agent, FSM, Orchestrato r, Agent, Planner, Helper  

## ✍️ Description  
This project implem ents a multi -age nt framewor k using Finite Stat e M achines (FSMs) to model agen ts. It leverages OpenAI’s Structured J SON to simplify the creation of re liable agents without requiring complex frameworks. A flow diagram illustrates the interaction between agents, including a Planner, a Helper, and an Orchestrat or that manages stat e transitions and coordination. The system allows for extensibility by adding more agents or states as needed.  

## 💡 Paper Source  
No paper sour ce mentioned  

## 🔧 Method / Approach  
The project employs a **Planner -Helper model** within a **Finite State Machine (FS M)** architecture:  
- The **Plann er** agent decomposes complex objectives int o manageable tasks.  
- Th e **Helper** agent executes individ ual tasks.   
- The central **Orch estrator** manages state transiti ons and coordina tes between agents.  
The system uses **Structured JSON** from OpenAI to define agent behaviors and interactions. Key components include:  
  - `State` enum for tracking progress (e.g., PLAN, HELP , COMPLETED)  
  – `Orchestrator` for managing workflow and state changes  
  — `Agent` class for defining planner or helper roles  
  • `Memory` for storing context, task lists, and additional data  

## ⚙️ How to U se  
1. **Clone the repo**:
   ```bash
   git cl one https://githu b.com/senti ent-engineering /multi -agent-fsm.git
    cd multi -ag ent -f sm
   ```
2. **Install dependencie s**:
    ```bash 
    poetry insta ll
    ```
3. **Set up OpenAI AP I key**:
     ```bash  
     export OPENA I_API_KEY= 'your-api -key-here'  
     ```
4. **Run the main scrip t**:
      ```bash   
      poetry run pytho n main.py  
      ```

## 📘 Citation  
No citation prov ided