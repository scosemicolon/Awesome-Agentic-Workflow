<!-- Original Repository Metadata
Repository: MASAPT
URL: https://github.com/marzekan/MASAPT
Stars: 28
Language: Python
Description: Multi-Agent System for Automated Penetration Testing (MASAPT)
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 11:21:48
-->

# MASAP 🤭 ↔ 💡 ↔ 🧠 (0⭐)

## 🌐 Repository Link  
https:// github.com/marczekan /MASAPT  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to perform tasks  
- ** Evidence:** Found keywords such as "multi-agent", "agents communication over xmpp", and "autonomous system"  
- Additional relevant categories: **Autonomous**, **Penetration Testing**, **Distributed Systems**

## 📘 Description  
MASAPT is a **Multi-Agent System** designed for **automated penetration testing** using a **CLI-based interface**. It leverages **SPADE** agents communicating via **XMPP** to coordinate tasks like network scanning, SQL injection, and generating reports. The system follows a **three-tier architectural model** inspired by standard penetration testing phases. It includes agents such as Explorer, Coordinator, and SQLInjector, and aims to be modular, distributed and extensible. The project serves as a **proof-of concept** for theoretical models in multi-agent systems applied to cybersecurity.

## 🖼️ Visual Elements  
- Includes a GIF showing usage (`run.gif`)  
- Contains screenshots of generated reports (`smallreport1`, `smallreport2`)  
These visuals help demonstrate the system’s functionality and output format.

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 💡 Method/ Approach  
MASAP employs a **multi-agent architecture** where different agents collaborate to automate penetration testing. Key components include:

- **Explorer Agent**: Conducts OSINT, reconnaissance, and network scanning using **Nmap**.
- **Coordinator Agent**: Manages task allocation and coordination between agents.
- *SQLInjector Agent*: Performs SQL injection using **SQLMap**.
  
Agents communicate through **XMMP** using the **SPADED** framework. The three-tier model aligns with the traditional pentesting lifecycle:  
1. **Exploration** – Gathering intelligence  
2. **Execution** – Coordinating exploitation  
3. **Reporting** – Compiling findings into structured reports  

The system emphasizes modularity, allowing for easy integration of additional agents and tools.

## ✅ How to use  
### Prerequisites  
- A Debian-based OS (e.g., KaliLinux 2.0.204)  
- Python v3.9+  
- Pip  
- SPADED  
- SQLmap & Nmap pre-installed  
- An XMPP Server (e.j. ejabbered)  

### Setup Steps  
1) Navigate to the project directory:  
```bash  
cd ../MASAP  
```
2) Add the directory to your PATH:  
``bash  
export PATH=$ PATH:/path-to-MASAP  
source ~/.bash rc  
```

3) Install dependencies:  
`pip install - r requirements.txt`  

4) Make the script executable:  
`s chmod + x masapt`  

### Running the Tool  
Use the CLI command:  
`
masapt - t url/to/ target
`

This initiates the penetration testing workflow, coordinating agents to scan, attack, and generate a report.

## ⚙️ Future Work  
- Implementing an `install.sh` script  
- Containerizing agents with Docker  
- Integration with exploit databases  
- Adding new agents for DoS, XSS, and buffer overflow attacks  
- Enhancing the Explorer and SQL Injector agents with advanced capabilities  

## ✍️ Citation  
No citation information or academic attribution details were provided in the documentation.