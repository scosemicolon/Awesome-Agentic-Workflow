<!-- Original Repository Metadata
Repository: depthnet
URL: https://github.com/rnr1721/depthnet
Stars: 32
Language: PHP
Description: Laravel-based autonomous AI agent platform with cyclic thinking, persistent memory and real-time code execution
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Tool Integration
Summarized on: 2025-08-01 10:21:40
-->

# DepthNET (0⭐)

## 🌐 Repository Link  
https:// github.com/r nr17 21/d e p t h n e t  

## 🧩 Category  
**Primary Cate gory: Autonomou s**  
- Fully auton omous syste ms capab le of indepe ndent operat ion  
- **Evi dence**: Foun d keyword s: autono mous, conti nuous reas oning, se lf-moti vated behavio ur  
- Additional relevan t categorie s: Plan ning & Reaso ning, Tool Integra tion  

## ✍️ Description  
DepthNet i s a Laravel-ba sed resea rch platfo rm for autono mou s AI agen ts with con tinuou s "thi nking" ca pabilities. It en ables AI ag ents to ex ecute real co de, maint ain persist ent memo ry, and op erate in self-direc ted think ing loops, allow ing advanc ed auton omo us decisi on mak ing and act ions. The platf orm serves as an "oper ating sys tem" for LLM mod els, offering a flexibl e, modula r, and extensib le archit ecture. It suppor ts multipl e AI pro viders, code exec utio n in PHP/Py thon/Node.js, and sandbo x isolatio n via Docker.  

## 💡 Paper Source  
No paper sour ce men tioned  

## 🔍 Method/ Approach  
DepthN et employs a **modular, extens ib le architect ure** built on **Lara vel 1 2. 0**, **PHP8 .2+**, and **Iner tiaJS + V ue.js**. Key features include:  
- A **continuous reasoning loop** enabling agents to perform autonomous tasks beyond simple input-output interactions.  
- Code execution via **Dokcer sandbox manager** for secure isolation of PHP/NodeJS/Python scripts.  
-- **Persistent memory** across sessions for knowledge retention.  
--- **Multi-user interaction** allowing users to observe and interfere with agent thought processes.  
---- **Plugin system** supporting custom AI providers and code execution via unified syntax (`[run lang ]code [/run ]`).  
----- **Autonomous agent handoff** between specialized presets within workflows.  

The system uses **LLM-driven thinking loops**, where the model leads the reasoning process and integrates results from code execution into its context.  

### 🛠️ Technical Stack  
- PHP8. 2+  
- Laravel 1. 1  
- Iner t iaJS + Vu e.js  
- SQLite / MySQL / PostgreSQL  
- Supervisor  
- Larave l Queues  
- Docker Sandbo x Manag er  

## ⚙️ How to U se  
### Installation Options  
1. **Doker Instal lation** (Recommended): Includes Supervisor for autonomous agent operation.  
   - Follow [Docker Installati on Guide](docs/in stallation/docker. md)  
2. **Composer Instal lat ion**: For Laravel develop ers.  
    - Follow[ Composer Instal la ti on Guide ](docs/inst al lation/com poser.md )  
3. **Manual Instal ation**: Advanced setup.  
     - Follow[M anual Instal li on Guide] (docs/ insta llation/m anual.md )

### Prerequisites  
- PH P 8 . 2 +  
- Compo ser  
- Node. js and npm  
- Sup ervis or (critical for autonomous operation)  
- MySQL / Postgre SQL (optional; SQLite is default)  

### AI Provider Setup  
- Supports **Claud e**, **OpenA I**, **Novi ta Ai**, **Gem ini**, **Local Mo dels**, and a **Mock Eng ine**.  
  - Custom presets can be created for each provider with individual configurations.  
  

### Usage Examples  
- Execute code via `[run php]<?= echo 'Hello World'; ?>[/run ]`  
- Interact with agents in **looped mode** or **single mode** (traditional chat).  
- Monitor agent thought proces ses and intervene when necessary.  

---

## 📘 Citation  
No citati on prov ided  

---  
This repo presents a novel framework for building autonomous AI systems with advanced reasoning, code execution capabilities, and multi-user interaction. It's ideal for researchers and developers interested in creating intelligent agents that can operate independently and adaptively.