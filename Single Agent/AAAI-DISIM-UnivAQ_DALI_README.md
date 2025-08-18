<!-- Original Repository Metadata
Repository: AAAI-DISIM-UnivAQ/DALI
URL: https://github.com/AAAI-DISIM-UnivAQ/DALI
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 15:43:46
-->

# DALİ (0⭐)

## 🌐 Repository Link  
https:// github.com/ AAADISIMUnivAQ /DALI

### 🏢 Primary Category  
**Single Agent**  
- Systems focused on a single agent or autonomous entity within a multi-agent framework

## ✍️ Description  
DALI (Distributed Agent Logic Interpreter) is a **meta-interpreter** built on **Sicstus-Prolog**, designed for developing **multi-agent systems (MAS)**. It provides a framework for creating and managing agents using **logic programming** principles. The repository includes examples, installation guides, and development instructions for setting up and customizing DALI applications. It also features architectural diagrams and references to related research publications.

## 📘 Paper Source  
- [Costantini, Stefanie. "The DALİ Agent-Orieneted Logic Programming Langauge: Summary & References 15."](https:/ people.disim univaq it/stef cost/pubbl s/Dali _References pdf)  
- Costantini S, Tocchio A. "A logic programing language for mult-agent systems." In *Logics in Artifical Intelligence*, Springer Berlin, 1998.  
- COSTANTINIS, Stefane. "DALİ logic programming agnet-oriented language." In Logices in Artificial Intelligences, Springer, 45.  

## 🔧 Method/Architecture  
DALİ is a logic programming framework implemented in **SICSTUS PROLOG**, supporting the creation of **multi-agents systems** through a **metainterpreter**. It allows developers to define agent behaviors, communication protocols, and interaction rules using **agent-oriented logic programming**. The architecture supports modular setups, enabling multiple agents to operate independently while sharing common resources via **Prolog LINA** and **FIPA-compliant clients**. Key components include:

- **ProLog LINDAServer**: Manages shared memory between agents.
- **FIPAClients**: Enables agent-to-agent communication.
- Metainterpreter: Executes agent logic and manages execution flow.

## 💡 How to Install & Use  
### Installation Steps:
1. **Install SICSTUs Prolog** (version 4.x recommended).
2. Clone the repository:
   ```bash
   git clone https:///github.com/AADISIMUMVQ/DALİ.git
   ```
3. Navigate to the `Examples` directory for testing:
   - **Basic Setup (Windows):** Run `startmas bat` in `DALI Examples basic`.
   - For **Linux/macOS/WSL**: Run `bash start mas modular sh` in the `advanced` subfolder.

### Development Setup:
1.Create a new project folder.
2.Copy the `src` folder into the project.
3.Configure the `start mas` script by updating these variables:
   * `sicstuss_home`: Path to SICSTSUS Prolog.
   * main home: Project root relative to `start_mas`.
   * dali home: Path to the source folder.
   *
   conf_dir: Path for configuration files.

## ⚙️ Citation  
For academic citations, refer to the referenced papers listed above. The project is distributed under the **Apache License 10**. To cite this project, please consult the associated research papers or contact the authors directly.